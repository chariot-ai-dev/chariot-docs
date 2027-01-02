# Phone link specification

| Control | Value |
|---|---|
| ID / revision | CH-IF-002 / 0.1 · 2027-01-02 |
| Owner / scope | Chariot engineering · the link between the phone application and the chair: vocabulary, frames, the service on the chair, the plugin on the phone |
| Status | Draft for review. Nothing is built. It replaces the proposals IF-24 and IF-25 of [CH-IF-001](CH-IF-001-interface-baseline.md) when accepted |
| Requirements | [CH-REQ-002](../requirements/CH-REQ-002-phone-application.md) |

## Decision in short

The phone application is Nina Pocket with a **wheelchair plugin**. The chair runs a **link service**. The two exchange **facts in one shared vocabulary**, so each side keeps its own semantic world and its own rules, and both speak the same words.

```mermaid
flowchart LR
  subgraph Phone["Phone · Nina Pocket"]
    R1["Her rules"] <--> W1["Her semantic world"]
    W1 <--> P["Wheelchair plugin"]
    P --- D["Dashboard page"]
  end
  subgraph Chair["Chair · Linux side"]
    L["Link service"] <--> W2["Chair's facts"]
    W2 <--> R2["Chair's rules"]
    S["Display service"]
  end
  P <-->|"facts and wishes, one vocabulary"| L
  S -->|"pictures"| D
  V[("chair_link vocabulary")] -.-> P
  V -.-> L
```

## Why this form: three ways to connect rules on two machines

| | A. One image, transport ports | B. Own message protocol | C. Shared vocabulary, two worlds |
|---|---|---|---|
| What crosses | atoms of one linked image | messages with names of their own | atoms of one interface package |
| Vocabulary | one, by construction | two, mapped by hand: they drift | one, declared once, checked on both sides |
| Update of phone and chair | always together: both must load the same image | free | free while the vocabulary's version is the same |
| A lost link | the waiting side reports `stuck` | own rule | every reading falls to its "unknown" word |
| Translation | none | in rules and code, twice | in runtime code, from one generated table |
| Exists today | the line format and a two-process proof on one machine; not on a phone, not in C++ | nothing | her plugin ports and world contracts exist; the link is new |

**C is chosen.** A is the language's own answer, but it binds two products into one image and one rhythm: the phone's image changes with every plugin, and the chair's rules must never wait for a phone. B is what the first draft of the design had, and it would give two ontologies.

C keeps the door open for A: the frames below are the transport lines of the language's image and link proposal, with three additions (identity, age, a receipt). When transport ports exist on a phone, the carrier can change and the vocabulary stays.

## The vocabulary

One interface package, `chair_link`, is the only place where a word that crosses is declared. It has a version and a hash.

- **Home:** chariot-intent, beside the rules that already use these words. The phone plugin takes it by pinned hash.
- **Form:** type and predicate declarations in the rule language, and one contract file with, for each reading: its family of words, the word for "unknown", its oldest allowed age.
- **Generated from it:** the table for the chair's service (C++), the table for the plugin, and the plugin's port onto Nina's ontology. Nobody writes a word twice.
- **Checked:** at build time on both sides, and in the handshake.

The words are the chair's own, as its rules have them today.

**Readings, chair to phone**

| Reading | Words | Unknown |
|---|---|---|
| `drives(who)` | person, self, nobody | unseen |
| `brake(b)` | set, released | unseen |
| `pace(p)` | stand, creep, slow, free | unseen |
| `may_start` / `no_start(end)` | end: crossing, road, unknown, over_edge, no_room, near, lost, person, stop | no_start(lost) |
| `leg_end(end)` | as above | not said |
| `margin(side, kind, band)` | left, right · road, object, person · ok, close, too_close, critical | critical |
| `asks(what)` | start, park(spot, stand, room), way | not said |
| `fault(system, event)` | system: brake, battery, motors, controller, cameras, map, stick, radio, computer, signals · event: came, back, worse, cleared, silent, check | silent |
| `advice(a)` | on, carefully, stop, unknown | unknown |
| `weather(w)` | fair, careful | fair until told |

A band of numbers may cross as a word (battery: full, half, low, empty). A number itself never crosses as a fact.

**Wishes, phone to chair.** They are the intents the chair's rules already take:
`stop_now`, `go_on`, `resume_plan`, `set_pace(pace)`, `turn_at(way)`, `park_at(spot, stand)`, `agree`, `never_mind`, `goal(dest)`, `careful(until)`.

No wish arms, releases the brake or sets a speed. The vocabulary has no such word, so no frame can carry one.

**How the words reach Nina.** The plugin's port says what each verb and reading is in her ontology. Her ontology has no class for riding yet; it gets a field for the chair, with every wish marked "ask": the chair asks, a person agrees. That change goes through her ontology's own gate.

## Frames

Text lines over one connection. Each frame begins with a letter and ends with a line holding one dot.

| Frame | Direction | Content |
|---|---|---|
| `H` | both, first | protocol version, vocabulary hash, chair identity, boot number of the chair, session number |
| `S` | chair → phone | sequence number, chair time, then `+ atom` and `- atom` lines: what became true and what ended. The first `S` after `H` is the whole state |
| `C` | phone → chair | wish number, chair time when made, valid for how long, the question it answers if any, then one atom line |
| `R` | chair → phone | wish number and one of: asked, refused with the reason, confirmed, overtaken, not_seen |
| `F` | chair → phone | figures for the page only: speed, battery, pose, the planned way, people near. Never read by rules |
| `T` | both | clock question and answer, so the phone can state ages in chair time |

Rules of the frames:

1. **Handshake.** A vocabulary hash that differs is told in words: which side is older. Then only `F` frames flow: the page shows, no wish is taken.
2. **Copies.** A reading is a copy. Each side's rules read it at their own next tick. Nothing waits for the other side.
3. **Age.** A wish is dead after its time. The chair judges that with its own clock. `stop_now` is the one exception: it is taken at any age, because it only takes away.
4. **Once.** Wish numbers only grow within a pairing. The chair keeps the last one across restarts and refuses anything not newer.
5. **Receipts.** `confirmed` comes from what the chair then does, never from the echo of the wish. After `not_seen` the phone reads the state again and asks the person; it never sends the wish again by itself.
6. **Silence.** One second without `S`: the phone sets every reading to its unknown word and shows the link as lost. Two seconds without any frame: the chair closes the session. Its driving does not change.
7. **Stop first.** On both sides a stop passes every queue.

## The link

- **Carrier:** a WebSocket on the chair's own network, found by service discovery. The plugin facility of the phone has this today.
- **Identity and secrecy:** a Noise XX handshake with one fixed key per chair and one per phone. No certificates, no internet.
- **Pairing:** the chair's key is on a label on the chair, as a code the phone scans. The chair accepts a new phone only in a pairing mode that a person starts at the chair, and only one at a time. Taking a phone away is done at the chair.
- **Pictures** do not use this connection. The display service sends them on its own, at the lowest priority, to the paired phone only.

Other carriers stay possible under the same frames: Bluetooth, USB.

## The service on the chair

| | |
|---|---|
| Processes | two under the supervisor: `link` (facts, wishes, figures) and `display` (pictures). A full picture queue cannot delay a stop |
| Language | C++, as everything on the board |
| May publish | the person's wish, on the same port the stick's wishes use. Nothing else |
| May read | rules' state, plan state, faults, battery, pose, map and tracks for the figures |
| May not reach | the vehicle controller, the arbiter, arming, the brake |
| Keeps | pairing keys, the last wish number, a bounded record of wishes and refusals |
| When it dies | the chair drives as before; the supervisor starts it again; the session starts anew with a handshake |

## The plugin on the phone

- Holds the connection, turns `S` frames into readings of her world and her deeds into `C` frames, from the generated table.
- Brings the dashboard page and the chair's field for her ontology.
- Takes the stop button and the on-device stop word directly, not through the voice service.
- The application's local control port must ask for a token that only the application holds, before a chair is paired.

## Navigation is a plugin of its own

Maps, search, GPS and the router are a second plugin of the application, and a separate piece of work. It does not speak to the chair.

- It knows places and ways. It tells her world the route as steps, in her wayfinding words.
- The wheelchair plugin turns the next step into a wish (`turn_at`, later `goal`), and tells back where the chair could not get through.
- The two meet only in her world, through her ontology. Either works without the other: the dashboard and the voice without a map, the map without a chair.

## What must be built, and by whom

| Piece | Where |
|---|---|
| `chair_link` package and the generator | chariot-intent |
| `link` service | chariot-intent, service |
| `display` service | chariot-hmi, display |
| Wheelchair plugin, dashboard page, token on the local port | Nina Pocket side |
| Navigation plugin: offline map, search, a wheelchair profile of the router, GPS | Nina Pocket side, a separate task; router and map building from the IVX navigation plugin |
| The chair's field in her ontology | her ontology, through its gate |
| A fake chair that speaks these frames, for the plugin's development | chariot, first |

## Open

1. Is one fixed key on a label enough for the chair's identity, or must it be changeable?
2. The bands of the figures that may cross as words (battery, distance to the goal).
3. `goal(dest)`: the navigation plugin knows places, the chair knows only "the next fork". The form of a route step is not settled.
4. Whether both sides should later run as one image with transport ports, as an experiment. This specification does not need it.
