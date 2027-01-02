# The rider's phone and Nina

**CH-DES-007 / 0.2 · 2027-01-02 · Chariot engineering · Proposed for simulation**

Basis: [CH-REQ-002](../requirements/CH-REQ-002-phone-application.md), [CH-ARC-001](../architecture/CH-ARC-001-system-architecture.md), [CH-SEC-001](../security/CH-SEC-001-security-architecture.md), [CH-DES-004](CH-DES-004-surround-and-human-interface.md), [CH-DES-010](CH-DES-010-behaviour-and-planning.md). The protocol is settled in [CH-IF-002](../interfaces/CH-IF-002-phone-link.md), which wins where the two differ. What exists and what is to be built: [CH-DES-011](CH-DES-011-phone-implementation.md).

## 1. Who does what

**Owner decisions.** Nina Pocket ships with Chariot and Navigation as WASM plugins. The APK is GPL-3.0. Chair software stays Apache-2.0. The phone has no safety role. The chair can start up, drive, refuse and stop without it.

**Demonstrated separately.** Pocket runs plugins, cards and local rules. Dialogue needs the internet. On arm64, “stop” and “wait” interrupt speech. The simulated cockpit fetches pictures and takes wishes. IVX demonstrated offline car navigation and synthetic faults in emulation.

**Written.** Pocket has an accessory opener. Nina Live has Noise XX and framed streams. The chair has task and parking rules.

**Assumptions.** Streaming while charging and offline outdoor routing need testing. Integration below is proposed.

```mermaid
flowchart LR
  subgraph Phone["L3 · Nina Pocket app process"]
    Page["MainActivity · WebView"] <--> Host["OnlineService · Go host"]
    Host <--> C["Chariot"]
    C <--> N["Nina's world and rules"]
    N <--> Nav["Navigation"]
  end
  subgraph Linux["L2 · supervised C++ processes"]
    Link["link"] <--> Rules["Behaviour · facts adapter and rules"]
    Display["display"] <--> Link
  end
  Host <-->|USB| Link
```

Pocket builds both plugins and adds generic host support for typed world events, priority input and page fetches. Only Chariot opens the stream. Navigation exchanges steps and blocked passages through Nina's world.

Chariot Intent builds `link`. It reads status and passes authorized wishes to the same adapter as stick wishes (IF-24). Chariot HMI builds `display` (IF-25). Authorize each view separately. The phone never speaks TIPC, RDS, RPMsg or MAVLink. Neither service can call IF-11, the arbiter or controller. The embedded controller retains final authority. Physical protection and stick control remain independent.

## 2. One ontology, two worlds

Choose variant C of CH-IF-002. Independent boot excludes proposal 17’s shared image handshake. Remote ports remain experimental.

Intent owns one versioned `chair_link` world contract. Declare each word once with its writer, keys, values, missing value, lifetime and permitted consumers. Nina's ontology team adds riding deeds and readings through its gate. Generate and check the plugin's `port.llp`, `port.rows`, intent card bindings and both runtime tables against the same contract. Translation lives entirely in runtime code.

Replace the draft’s text deltas with generated protobuf snapshots and ordered events. A snapshot can replace its predecessor. Commands retain order and identity. Each reader takes a copy at its own tick. Only finite categories reach rules. Keep numbers and identifiers in the adapters.

## 3. Cable and trust

The owner chose USB accessory mode. The chair is the USB host. One cable charges the phone and carries one byte stream. Android asks once if the rider selects “always”. Manufacturer `Nina` and model `chair` select the service. No network, discovery or radio.

Reuse `Noise_XX_25519_AESGCM_SHA256` with prologue `chair_link 1`. The phone initiates. Use revision 34 including the empty first payload. Prefix each handshake message and subsequent sealed record with a three-byte big-endian length. Reject lengths above 16 KiB before allocation. Close on authentication failure or sequence gaps. Short writes limit stop delay.

Pair one rider phone only. Scan the chair's public key label, verify its handshake key and confirm enrollment physically at the chair. Pin the phone key there. Hosts protect private keys outside plugins. Check both keys and grant expiry on reconnect. Local revocation cuts the session, streams and queued work immediately. Replacement, key change or reinstall requires fresh pairing.

Pocket must authenticate every local panel call with an app-held token. Restrict the WebView to trusted content, isolate cards and verify package digests before loading. Deny other apps, guest pages and unrelated plugins access. A helper can read the rider's screen only.

## 4. Message fields

Proposed protobuf records. P is phone, C is chair. Use unsigned 64-bit counters and monotonic milliseconds, opaque session IDs, closed enums and explicit presence. Missing or stale readings become `unseen`.

| Record and direction | Fields |
|---|---|
| Hello ↔ | Base version, vocabulary version and hash, chair ID, boot epoch, fresh chair session, grant scopes and expiry. Phone echoes the binding. |
| Envelope ↔ | Boot, session, per-direction sequence, send time, one payload. |
| Clock ↔ | Probe ID, phone send, chair receive and send, phone receive recorded locally. Repeat each second as heartbeat. |
| Request P→C | Pairing-wide ID, creation time in chair time, uncertainty, lifetime, origin (touch or voice), one Wish, Answer or Cancel. |
| Wish P→C | One of `go_on`, `resume_plan` (drive as usual), `what_around`, `set_pace(easy/normal/brisk)`, `turn_at(left/right/straight)` with fork ID, or `park_at(touched/ahead/left/right, nose/back/side/any)`. Touched adds egg number and normalized x,y from top left. |
| Question C→P | Question ID, parent request, expiry, start, fork with chosen way, or park with resolved spot, stand and room (roomy/tight/none). |
| Answer / Cancel P→C | Answer carries question ID, parent and `agree` or `never_mind`. Cancel names only the sender's pending request. |
| Receipt C→P | Request ID, parent if any, phase, reason, decision time, goal generation, optional observed state sequence. Phases follow §5. |
| State C→P | Snapshot number, last processed request ID, source (live/simulation/replay), open question or none, recent receipts, active faults, readings with sample time and validity each. |
| Readings C→P | Actual driver (person/self/nobody), mode, brake, standstill, pace (stand/creep/slow/free), start allowed or refusal, leg end, wait/slow reason, margins by side and hazard, fork ID and choices, weather status. |
| Figures C→P | State reference, sample time, signed speed in m/s, battery percent, pose, ground cells, proposed path, people and objects in metres forward and left from rear axle. Routing gets profile revision, automatic/manual step limits in mm and usable battery Wh. |
| Fault C→P | System, episode ID, event number, event, weight, drive advice, reason, observation time. Code only on separate request by episode. |
| RouteStep Navigation→world→Chariot | Route revision, step index, directed passage endpoints, kind (fork/crossing/blocked), optional way, distance in metres, confidence and expiry. Only the matching fork and way cross in a wish. |
| Weather P→C | Warning ID, revision, active/withdrawn, issue time, uncertainty and expiry. |
| Stop P→C | Fixed base tag X, no body. Echo sequence and rules time in StopReceipt C→P. |
| Picture P→C / C→P | Request ID, view, after-number. Reply echoes ID and view with number, capture time, age, source, validity mask, total bytes, offset and JPEG chunk, or no update. |

## 5. Life of a wish

```mermaid
stateDiagram-v2
  [*] --> Sync
  Sync --> Ready: authenticated full state
  Ready --> Pending: new rider request
  state Pending {
    [*] --> Sent
    Sent --> Asking: chair question
    Asking --> Sent: answer
    Sent --> Accepted: chair admits
    Accepted --> Executing
  }
  Sent --> Refused: reason
  Asking --> Refused: declined or expired
  Executing --> Done: observed effect
  Pending --> Failed: cancelled or overtaken
  Pending --> Unknown: link loss or timeout
  Pending --> Unknown: phone restart
  Pending --> Unknown: chair restart
  Unknown --> Sync: new session
```

A phone restart discards its outbox. A chair restart changes epoch and drops permissions. Reconcile from the new snapshot by ID or leave unknown. Never resend automatically.

Bound clock error using round trips and drift. Stamp the original input, including speech end. At admission and use check grant, session, order, prerequisites and cancellation. Reject unknown age. Enforce the shorter of the requested lifetime and the chair’s limit. Refuse and count forged or unknown actions. No request can arm, release a brake or set speed, steering or motors.

Persist the phone counter before sending. Before acting the chair persists the highest ID and bounded receipt history. Return cached status for identical duplicates. Reject reused IDs with changed content and uncached old numbers. Show each phase and refusal reason. Only a later matching observation from the chair permits “Done”.

Only the chair asks for consent to start, turn or park. Allow one question. Recheck conditions. Consume answers once. Replacement, expiry, takeover, stop or disconnect voids consent. Consent also lapses during prolonged waits.

## 6. Stop and conversation

Keep a large Stop in the same place on every page, above dialogues. Show “Phone stop cannot replace the stick button.”

Touch or local word detection → Pocket priority hook registered by Chariot → X → link's dedicated stop slot → `stop_now` → immediate rules tick. Bypass dialogue, plugin polling and ordinary queues. Check priority between records. A separate reader stays available during picture writes. Stop cancels pending movement and parking and wins over start. Accept repeated X without age or wish checks in any authorized session, including during sync or vocabulary mismatch. Show delivery, rules response and observed standstill separately.

Pocket must extend local recognition to stop variants and offline yes/no. Listen through speech. Any possible stop wins without confirmation. Clarify other ambiguity. Keep small talk local to dialogue. Voice and large one-handed controls submit the same intent card. Each works alone. Nina records each command before calling the Chariot tool. Chariot feeds typed readings and receipts into her world. Explain surroundings, waiting, slowing and refusals from fresh chair facts only. Never invent clearance, reasons or consent.

Bind yes/no to the question present when input began. Reject late recognition. For spoken starts propose a wake word and local enrolled-speaker check. Both speaker checks and offline answers need testing. Limit voice starts to supervised simulation. The real chair refuses spoken go and spoken movement consent with “Voice start is simulation only.” A claimed touch alone cannot authorize real movement.

## 7. Dashboard and privacy

Open on the overhead egg. Always show driver, speed, brake, battery, link and the highest priority message. Touch a parking point and orientation or choose a fork. The chair checks the referenced projection or fork and asks. Reject stale or unseen targets.

The chair’s display process projects four calibrated views around the footprint. Mark blind areas and source. Overlay matched tracks and the proposed path. The page pulls egg, front, left, right or rear through Pocket. Ask for the next picture only after the last finishes. Cap each JPEG at 256 KiB. Drop superseded chunks and shed pictures before state. Draw the map and tracks alone when needed. Empty means unknown. Pictures never prove clearance.

Keep pictures in memory on these devices only. Recording requires explicit consent. At first use show what online dialogue sends — audio to Gemini Live, transcript and necessary context to the planner, places only when needed. Exclude images. Retain no speech by default. Limit audit records to pseudonymous IDs, timing, decisions and outcomes.

## 8. Navigation

Pocket adds location permission, GPS and reusable offline mapping services. Navigation adapts IVX regional OpenStreetMap tiles, MapLibre, SQLite address search and Valhalla. Build a wheelchair profile in place of car routing. Speak or tap a destination. Loaded regions support offline maps, search and routing.

Use pavements, paths and marked crossings. Exclude stairs, unknown step heights and excessive kerbs. Read limits from the chair, currently 20 mm automatic and 40 mm manual, slow and straight. Above that require a ramp. Penalize rough surfaces, narrow paths and steep slopes. Mark the share of distance with missing data.

Match GPS and heading to a passage and fresh chair fork. With rider approval Chariot sends one `turn_at`. If uncertain, withhold it. Preview every crossing. The chair hands over before the road. The rider crosses. Resume only on confirmed pavement with fresh permission. Local perception always wins. On blockage offer a detour and save the place locally only with consent.

Before departure compare kilometres × measured Wh/km with usable Wh. Show “Range unknown” until consumption is measured.

## 9. Faults and weather

Chair diagnostics groups IVX events by system. Use `braking`, `traction_battery`, `power_unit` and `vehicle_network`. Propose camera under sensor, map under navigation and stick under input device.

Report `came` after 2 seconds, `back` on recurrence and `worse` on escalation. Emit `cleared` after 60 seconds of reporting without the fault. Pause that count on `silent`. Deduplicate by episode and event across reconnects. Weight (`now/parked/note`) schedules one plain message per change. Translate `on/carefully/unknown/stop` as continue, continue carefully, unknown or do not drive. Suggest inspection on `check`. The chair alone decides driving consequences.

Chariot forwards fresh phone weather alerts as observations. Ignore older revisions. Behaviour applies caution until explicit withdrawal or bounded expiry. Loss cannot withdraw or renew an alert. No rain sensor.

## 10. Failures

Push full state at 10 Hz. Wake the host on arrival. Age samples from capture. Close after two seconds without state at the phone or traffic at the chair. During version mismatch count heartbeats instead.

| Lost | Rider sees | Chair does |
|---|---|---|
| Phone or app | No page | Continues local rules and stick control |
| Voice or internet | Touch dashboard without account, loaded maps and available local words | No change |
| Cable or session | Disconnected, readings unseen. Use stick button | Drops pending inputs. Driving continues under local rules |
| Fresh state or picture | Grey with age from 1 s or 500 ms respectively | Rejects stale selections |
| Vocabulary match | Update needed, stop available | Allows only base heartbeat and stop |
| GPS or map | Guidance paused | Ignores stale steps |
| Fault source | Last issue marked silent | Applies local fault policy |

## 11. Demonstrations against the simulated chair

1. Feed one simulated brake reading into a Chariot card. Freeze it and show its age.
2. Pair over USB. Try another app, revocation, replay and both restarts. Show every receipt phase.
3. Exercise touch and speech under load. Test ten noisy phrasings per wish, zero bystander starts, offline answers and real-mode refusal.
4. Switch all views. Cut phone, app, voice, internet and USB separately. Verify zero new movement or false stops. Check daylight use, privacy, faults and weather loss.
5. Check one town on foot. Simulate three crossings, changed limits, a wrong map and a blocked path.

**Targets, unmeasured.** Touch to rules 150 ms, word end to rules 700 ms offline, other speech to answer 2 s. State age 300 ms, egg at least 10 fps. Allow a tenth of one chair core beyond picture hardware. Verify the board’s host port and net charging with screen on.

## 12. Coverage and owner decision

| CH-REQ-002 | Sections |
|---|---|
| APP-01, APP-02 | 1, 5, 10 |
| APP-03, APP-04, APP-07 | 4–5 |
| APP-05 | 3 |
| APP-06, APP-23 | 6 |
| APP-08, APP-24, APP-25 | 7, 10 |
| APP-10, APP-11, APP-12, APP-13, APP-14, APP-15, APP-16, APP-17 | 4–6, 11 |
| APP-20, APP-21, APP-22 | 7 |
| APP-30, APP-31, APP-32, APP-33, APP-34, APP-35, APP-36 | 4, 8 |
| APP-37 | 8, deferred pending consumption measurements |
| APP-40, APP-41, APP-42, APP-43 | 9 |
| APP-44 | Not covered pending the call policy below |
| APP-50, APP-51, APP-52 | 7 |

Whom should Help call, and what confirmation should precede dialing?
