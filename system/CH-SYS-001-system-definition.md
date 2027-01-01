# Chariot system definition and operational concept

| Control | Value |
|---|---|
| ID / revision | CH-SYS-001 / 0.1-r3 |
| Date | 2027-01-01 |
| Status | Proposed v0.1 review revision; owner directions incorporated, architecture not accepted |
| Owner / scope | Chariot engineering / whole system |

## Mission and scope

Chariot is an intelligent powered wheelchair in which the passenger directs their mobility, not a fully autonomous chair by default. The passenger may steer physically, ask Nina for directional assistance (for example through a doorway), or request a destination (for example church). A remote human helper may assist via the independent radio and video channel. The physical chair is the product; CARLA and the car-based workbench support current visual simulation. No passenger-carrying operation or unqualified feature is authorized.

User population, indoor/outdoor operating domain (ODD), gradients, surfaces, load, speeds, stopping limits, environmental conditions and supervision remain open (R-01/02/15). Confirm position availability indoors; existing ArduRover GUIDED depends on a valid EKF position.

**System boundary:** chair chassis, traction, energy/protection, onboard AI-64, sensors, embedded controller and application, plus passenger-owned phone with Nina and remote display as an external client. The human helper's ELRS control and independent VTX video link are separate external interfaces directly associated with L1; provisioning and simulation infrastructure are not real-time actuation authorities. The transport, pairing, credentials and VTX equipment are not selected here.

## Owner-confirmed direction (scope only)

See the [decision records](../adr/README.md).
- Passenger-directed steering and assistance, including voice intent; distinguish passenger from remote human helper.
- Personal phone hosts Nina; remote display on the same personal phone is functionally independent of Nina; no dedicated chair display.
- L1 shall remain able to accept eligible independent human control when A72 Linux fails. Linux-originated requests expire; recovery cannot replay or implicitly authorize motion. This requirement awaits verification.
- V1 CARLA-backed visual SITL retained; V2 hand-carried camera rig first real recordings; V3 full prototype later. Control-only SITL is a different variant, not a substitute for visual V1.
- Security/authority model before deciding active helper takeover, return/reclaim and assisted steering realization.

## Proposed drive levels

| Level | Who directs travel | Stick and handover |
|---|---|---|
| Manual | Passenger | Full control while the button on the stick is held. The chair only warns |
| Remote | Authorized helper with radio and video | Explicit handover under the authority policy |
| Assisted | Chair follows a destination or supports a free walk | The stick alone gives a wish. Its one button stops. Button and stick together take over. No extra buttons. |

Plan a route as assisted legs between car roads. Driveways and cycle paths are allowed. Treat unknown ground as road. At a car-road edge, light or crossing, stop before the kerb, explain why and hand over. The passenger or helper drives across. Warn of approaching cars without braking or steering. A person starts assistance again on the far side.

Among people the chair shares the way instead of stopping and waiting for each person. It can park at a place that the person touches or names, after a question and a yes. See CH-REQ-18 and CH-REQ-20.

The passenger may switch to manual drive explicitly. A radio switch allows arming without Linux. Brake release is a separate human action. See [CH-REQ-09 through CH-REQ-24](../requirements/CH-REQ-001-initial-requirements.md) for the required behavior and limits. These levels describe a proposal. They run in the simulated cockpit, with a stand-in for the product planner. The road rule is not proven. Nothing has driven a real chair.

## Operational concept

| Use case | Intended interaction | Evidence / unresolved design |
|---|---|---|
| Passenger manual | Physical steering reaches R5F; independent stop available in qualified design | Grip-enabled stick reported; actual final priority and stop qualification open |
| Directional assistance | Nina clarifies a short request, the onboard application evaluates feasible intent and reports status | No established phone-to-chair contract or approved ASSISTED behavior |
| Destination assistance | Nina handles semantic goal/clarification/cancel; application plans only when state, authority and operating domain allow | Localization/ODD, destination mapping and admission not verified |
| Helper control | Human sees VTX and can provide radio steering/stop via independent path | Role, control handover while grip held, lost link/reclaim deferred to security model |
| Parking | Touch or say a place. The chair looks, asks, and moves after a yes | In simulation. Needs 1 to 2 cm accuracy beside a real bay |
| Startup / service | Inhibit unapproved motion; version and health checks, actual control state presented | Bench firmware and host supervision; target application not installed/verified |
| Fault / loss | Separate loss of phone, Linux, R5F, radio and physical power; Linux request expiry does not remove independent human paths | See [fault containment](../architecture/CH-ARC-001-system-architecture.md) and [safety](../safety/CH-SAF-001-safety-concept.md) |
| Stop / reset | Stop dominates according to reviewed physical and logical authority; confirm actual state; explicit recovery | Software HOLD/disarm/ESTOP not proof of actual physical stop |
| Development | V1 simulated proving ground; V2 camera frame; V3 eventual chair | [Verification stages and gates](../verification/CH-VV-001-verification-strategy.md); no motion authorization |

Assistance is described as a capability, not a settled state/mode. Local stick through R5F with application constraints, Linux/GUIDED assistance, and advisory-only first increment remain review alternatives. No phone/cloud dependency for native human control. Clarification, request, acceptance/denial, confirmed effect and cancellation are distinct; a voice response alone cannot authorize motion.

## Actors and relationships

- Passenger: direct steering, intent, status, cancellation, and stop.
- Human helper: authorized radio/VTX operation subject to distinct security and safety conditions.
- Nina: personal, voice-first semantic assistant on passenger phone; candidate Pocket deployment, no direct traction interface. [Phone/Nina design](../design/CH-DES-007-phone-and-nina.md).
- Onboard application: Theia/Artheia typed interfaces, perception, motion requests and eligibility. Metis-wheelchair adapter candidate.
- R5F ArduRover/Zephyr: existing source implementation of embedded vehicle controller; board deployment version not verified.
- Service engineer: separately scoped maintenance/provisioning with motion inhibited.
- CARLA and SITL: engineering test variants; model/data provenance preserved.

## System engineering sequence

Review [system architecture](../architecture/CH-ARC-001-system-architecture.md), [security model](../security/CH-SEC-001-security-architecture.md), [requirements seed](../requirements/CH-REQ-001-initial-requirements.md), [safety](../safety/CH-SAF-001-safety-concept.md) and [review register](../architecture/CH-ARC-003-review-register.md). Near-term V2 camera rig is a scoped engineering deliverable, not motion qualification. Formal requirements/decisions, actual hardware qualification and objective gates must precede physical operation.
