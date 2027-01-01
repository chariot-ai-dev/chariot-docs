# Personal phone, remote display and Nina assistant design

| Control | Value |
|---|---|
| ID / revision | CH-DES-007 / 0.1-r2 |
| Status | Owner selection/placement confirmed; integration design proposed |
| Owner / scope | Chariot engineering / passenger HMI and semantic intent |
| Date | 2027-01-01 |

## Selected direction and reuse

Nina runs on the passenger's personal phone; no separate chair display. Phone remote display must work independently of Nina, and neither is needed for independent passenger stick, ELRS helper or physical protection. This is [ADR-001](../adr/ADR-001-personal-phone-and-nina.md), not a mobile implementation claim.

| Existing source reviewed at exact revision | Reuse / difference |
|---|---|
| [Nina Core](https://github.com/nina-ai-dev/nina-core/blob/383ff7a34d4599bd39c3f8f1c1453cb7beb46b90/README.md) | Common domain-independent dialogue, semantic world, event log, tasks and persona; Apache-2.0 |
| [Nina Pocket](https://github.com/nina-ai-dev/nina-pocket/blob/0204922a171b81613ae56ded742785484c9cde9f/README.md) | Candidate Android deployment with on-device rules/tasks and voice via FSTTM/Gemini Live; not entirely offline; handset and exact extension support unverified |
| [Nina Live plugin design](https://github.com/nina-ai-dev/nina-live/blob/6168608b2fdb963d6e937456253141c223a25eb0/docs/design/plugins.md), [marketplace](https://github.com/nina-ai-dev/nina-plugins/blob/38e42f056dab67e175ce3704b450176b11982edd/README.md) | One Nina, many skills; certified/pinned Metis domain and WASM plugin model; verify actual mobile extension and licensing |
| [IVX intelligence architecture](https://github.com/ivx-dev/ivx-docs/blob/06c28cc6fbb581a8164993db9e6fe7de5ef22352/design/IVX-AI/IVX_Intelligence_Architecture_v0.1.md), [nina-car](https://github.com/ivx-dev/nina-car/blob/0249e9da08492da4e107ec513a0067e247c6da12/README.md) | Independent agent, native features survive agent loss, request/receipt/effect distinct; car gRPC/cabin/AGL/Qt product is not the phone deployment |

Chariot-specific domain/capability plugin and onboard metis-wheelchair adapter are candidates; don't duplicate Nina or transplant car-specific code without review. Actual plugin host/mobile connection, license compatibility (Nina Live GPL-3.0 vs Core Apache-2.0), release version/pins and repository owner remain open.

## Logical services

```mermaid
flowchart LR
  Person["Passenger"] <--> N["Nina on phone"]
  Person <--> D["Independent remote display"]
  N <-->|"Scoped intent / cancellation / status"| G["Chair-facing service (proposed)"]
  G --> B["Onboard behavior / motion request admission"]
  B --> C["WcTraj / WcCtrl / WcArbiter"]
  C --> R["R5F · final vehicle controller"]
  R --> G
  V["Surround / controller status"] -.-> D
```

Intent contract proposals (not schema): requested direction/destination, request ID and provenance, clarification rather than guessing, validity/expiry, cancel, refusal reason, admitted/executing/completed/unknown with source and freshness. A destination request alone is not consent or proof of effect. Controller admission under reviewed authority is separate. No raw velocity, arming/disarming or RC overrides exposed to Nina. High-level goal service and display are independent scoped capabilities. Avoid automatically repeating a goal after reconnect or reboot; resync actual status first. Display actual control ownership, freshness/disconnect, and status/stop confirmation distinction. Phone may show surround but not imply clearance.

## Words that the chair's rules take

Since 2027-01-01 chariot-intent has a list of intents that a voice assistant may hand over, such as park, turn, stop and yes (`behaviour/domains/task/intent.yaml`, not published yet). The simulated cockpit takes them on the same path as a touch on the page. Words have no power of their own: the chair asks, a person agrees, and no word releases the brake. The link to Nina is not built.

## Verification and gaps (R-13/18/22)

- Survey Nina Pocket, Metis-wheelchair and actual handset; choose compatible plugin contract and pin version, domain, artifacts and license.
- Establish reviewed identity/scope/session, delivery and revocation as in [CH-SEC-001](../security/CH-SEC-001-security-architecture.md); no network choice yet. Local control independent of cloud and phone.
- Begin read-only/simulated state, intent clarification, cancel/refuse and confirmed outcome. Verify duplicate/old requests, expired session, disconnect/reconnect, stale status and no replay.
- Separately verify phone display stream allocation, freshness, camera loss, privacy and resource use; current CARLA viz broadcast issue not resolved.
- Define accessible interaction/feedback, consent and minimization of conversation/camera/position data with owner. No real motion permission.

[Interface baseline](../interfaces/CH-IF-001-interface-baseline.md); [review register](../architecture/CH-ARC-003-review-register.md).

## E2 actual interface survey

[Source review E2 §4](../research/README.md#evidence-that-is-not-published) finds metis-wheelchair uses a Metis chair composition and SocketCarrier plain TCP, no authentication/TLS in inspected transport, historical ROS bridge to simulated robot; no Theia/TIPC integration found. Do not expose this socket as a phone-control service. Nina Pocket source @0204922 embeds nina-live @4d97256b, older than inspected main @6168608; main WASM ABI has HTTP/WebSocket/service streams but pinned version differs (service:// unavailable at pin). No external Android IPC extension API or Chariot plugin found; candidate WASM capability integration requires exact pin/ABI and proof. Near/BLE presence retired as consent; not authorization. Phone panel auth against other apps unknown. No direct actuation or automatic replay; build read-only/simulated contract first after security review.
