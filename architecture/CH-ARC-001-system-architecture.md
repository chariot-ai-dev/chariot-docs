# System architecture

| Control | Value |
|---|---|
| ID / revision | CH-ARC-001 / 0.1-r2 |
| Status | Proposed changes from system review; not accepted |
| Owner / scope | Chariot engineering / functional, logical, deployment and fault-containment views |
| Date | 2027-01-01 |

## Drivers and authority

Passenger-directed intelligent mobility, local steering and remote human assistance; phone-hosted Nina/remote display; separation of high-level intent, application eligibility, embedded control and physical protection. Perotheia/Theia/Artheia is the external adaptive-platform ecosystem. The owner requires the independent human paths to remain available on Linux loss, subject to valid local conditions and independent stop; application-originated requests expire. See [CH-REQ-001](../requirements/CH-REQ-001-initial-requirements.md), [ADR-002](../adr/ADR-002-independent-human-control.md). Security model precedes choice of takeover/reclaim and assisted steering realization.

## Context and logical decomposition

```mermaid
flowchart LR
  Passenger["Passenger"] --> Stick["Physical stick"]
  Passenger <--> Nina
  Passenger <--> Display
  subgraph Phone["L3 · passenger's personal phone"]
    Nina["Nina / semantic intent"]
    Display["Independent remote display client"]
  end
  Helper["Remote human helper"] -->|"ELRS radio"| FC
  VTX["Independent VTX camera/video link (concept)"] --> Helper
  Stick --> FC
  Cameras["Four IP fisheye cameras"] --> Cam
  subgraph Board["AI-64"]
    subgraph A72["L2 · A72 Linux / Theia"]
      Gateway["Chair intent / status service (proposed)"]
      Behavior["Behavior / mission adapter (proposed)"]
      Cam["camingest"] --> Meteor["SprMeteor"]
      Meteor --> SPR["SPR spatial representation"]
      SPR -.->|"grid_stop not enabled by default"| Plan["WcTraj / motion planning"]
      Gateway --> Behavior --> Plan
      Ego["Localization / EgoState"] --> Plan
      Plan --> Control["WcCtrl"]
      Ego --> Control
      Control --> Arb["WcArbiter"]
      Arb --> Mav["MAVLink connector"]
      Cam -.-> Viz["Surround / status service"]
      SPR -.-> Viz
      Ego -.-> Viz
    end
    subgraph RT["L1 · R5FSS1 / Zephyr + ArduRover"]
      FC["Vehicle state / command acceptance / local control"]
    end
    Mav <-->|"RPMsg / MAVLink2"| FC
    Mav --> Ego
  end
  Nina <-.->|"Scoped high-level intent and confirmed status"| Gateway
  Viz -.->|"Separate display stream"| Display
  Sensors["Vehicle sensors"] --> FC
  FC --> Act["Qualified traction and brakes (open)"]
  Stop["L0 · independent physical protection, pending design"] --> Act
  Act --> Motion["Chair motion"]
```

This is a target responsibility view, not a demonstrated composition. Dashed paths require integration/verification; solid paths may also be unqualified. VTX equipment/source/power and independent physical protection are concepts to qualify, not wiring/installation instructions. No phone or perception-to-actuator bypass. Phone loss does not disable native controls. A72 loss cuts the L2→L1 request path, not Stick→FC or ELRS→FC. R5F decides eligible motion; physical protection remains distinct.

| Layer | Responsibility / boundary |
|---|---|
| L0 | Independent physical protection and stop concept; qualified design and actual state evidence pending |
| L1 | R5F embedded controller, local steering and helper radio, sensor and actuator interface, low-level feedback, acceptance and expiry of requests; no final priority policy selected |
| L2 | A72/Theia camera ingest, perception/spatial fusion, localization adapter, motion planning/tracking, authorization eligibility, MAVLink connector, surround/status and proposed chair intent service |
| L3 | Phone Nina for semantic intent/clarify/cancel/status; separate remote display. No raw actuation; phone/network/cloud loss handled without removing L1 authority |
| External | CARLA/SITL, development, provisioning and independent helper radio/video; no management-plane traction bypass |

## Functional allocation and present evidence

| Logical area | Responsibility | Current evidence and gap |
|---|---|---|
| Vehicle control | Embedded I/O, selection of eligible source, final controller | ArduRover on Zephyr source checked; actual ELF/params and protection unqualified |
| Localization / ego-motion | Valid pose, heading, velocity and uncertainty | EKF3 via MavCtrl. Probably no wheel sensors. Direction: fuse cameras, GPS, map and IMUs (owner, 2027-01-01). Indoor GUIDED refusal without position. Confirm actual sensors, origin, quality and alternate odometry (R-15) |
| Camera and spatial | Acquire time-tagged data, depth/semantic lift, SPR evidence | Host code and simulated variants; physical camera data not yet recorded; grid_stop off by default and ground-band mismatch (R-04) |
| Motion | Plan/controller proposals, arbitrate application's request | WcTraj/WcCtrl/WcArbiter, no ASSISTED state; source arbitration/security open |
| Phone and behavior | Nina high-level capability, status; onboard adapter | Nina Pocket and IVX reference verified; metis-wheelchair not validated in chair rig (R-13/22) |
| Lamps and sounds | Service on A72 under the supervisor. Lamps at the camera nodes, horn and chime at L1 | Rules and unit tests, simulator. No hardware. Its loss stops nothing |
| Visualization | EGG display-only, mode/age/unknown | CARLA live path; real/replay not established, per-client broadcast concern |
| Verification | CARLA-backed V1 visual SITL and separate control-only variant; V2 camera frame, V3 eventual chair | Current CARLA car stack differs from WC; integration required |
| Runtime | Supervision, health, logging, contracts, updates | Theia x86 and the BeagleBone AI-64. One signed package with connector, motion and signals runs on the board under the supervisor (2027-01-02), without motor power. Updates over the air follow. Health is not motion consent |

## Runtime/component view

**Stale in part.** The compositions named below are the prototype's. The master has one chair composition of three processes (vehicle, motion, signals) and no perception process. See [CH-ARC-004](CH-ARC-004-architecture-review-2027-01.md).

Accept5Rig is the most complete reported **host test** chair composition: WcLink (MavCtrl/MavLink), WcDrive (WcTraj/WcCtrl/WcArbiter), CamIngest (CamCtrl/CamSource), Meteor (SprMeteor), SprCheck (test consumer). It has a camera-derived SPR producer, but grid_stop defaults false; composition does not prove a camera grid limits motion. WcGridRig enables grid_stop using SCENE/synthetic boxes, not real cameras. Verify effective config, IF-05→IF-09 and coverage-loss response. CARLA visual SITL currently uses car-stack or other adapters; compare exact WC path before crediting results. Move integration composition ownership to master after reviewed dependency work (R-11). No assumption deployed target process topology.

Local Theia TIPC/nanopb pg/RPC; bulk RDS/iceoryx. RPMsg MAVLink2 boundary board and TCP/UDP alternatives in SITL. Phone links are candidate authenticated, scoped services, not exposure of raw TIPC/RDS/MAVLink. No chosen phone transport. See [interface register](../interfaces/CH-IF-001-interface-baseline.md) and [deployment](../deployment/CH-DEP-001-deployment-topology.md).

## Fault containment and recovery (proposed obligations, evidence pending)

| Failed domain | Detector / observable status to verify | Remaining authority and response to review | Recovery condition / gap |
|---|---|---|---|
| Phone/Nina/cloud/display | Session or stream loss, timeout/age; visible unavailable status | Eligible direct human control and L1 remain; expire old phone requests; display is not clearance | Fresh scoped snapshot, explicit authorized new request; no blind replay |
| Camera node, lamps, sounds | No fresh frame, or a silent service | Driving goes on. Without a link both sides blink and the stop lamp shows nothing | Fresh frames; proposal, not built |
| Camera(s) / model / grid | Per-view health, stamp/coverage/model validity | L1 human/stop paths independent; requested assistance unavailable/degraded per approved policy (not yet implemented) | Valid calibration, freshness/coverage and reviewed re-admission; R-04 |
| Individual A72 process | Theia execution/health and application freshness | L1 continues eligible independent human control; no new invalid app motion | Restart does not constitute consent |
| Linux or RPMsg loss | R5F-side source/heartbeat/command freshness (verify) | Expire only L2-originated authority; independent passenger/helper and stop remain available if themselves valid | Actual parameter/failsafe/restart evidence absent; explicit recovery (R-03/16) |
| ELRS / VTX loss | Distinguish radio-command and video/status link failure; observed at helper/controller | No stale helper motion; local control eligible; response/transfer not selected | Security/authority ADR and verified source-specific loss/reclaim |
| R5F/core fault | Independent protection/diagnostics to qualify | Application cannot replace L1, no bypass; physical stop/protection response to verify | Qualified reset/inhibit and physical evidence; lockstep is not a safety case |
| Shared board/power or traction fault | Separate physical feedback/fault analysis | Independent stop concept but actual power/brake design open | Qualified fault containment and safe service/repair |

## Review conditions and evidence

All authority claims describe target obligations or reported source facts, not qualified hardware. Confirm actual firmware against [deployment source identity](../deployment/CH-DEP-001-deployment-topology.md). Security precedes takeover and assisted-policy ADRs; unknown/stale data is not clear; no automatic recovery into motion; a single authorized application publisher; simulated truth explicitly labeled. Keep the [review register](CH-ARC-003-review-register.md) open until evidence and owner disposition. Discussion: [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues). Evidence: [prototype source surveys](../research/README.md#evidence-that-is-not-published).
