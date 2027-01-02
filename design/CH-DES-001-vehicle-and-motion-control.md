# Vehicle integration and motion-control design

| Control | Value |
|---|---|
| ID / revision | CH-DES-001 / 0.1-r3 · 2027-01-01 |
| Owner / scope | Chariot engineering / motion, localization, command arbitration |
| Status | Proposed, 2027-01-01; integration unverified |

## Design intent

Use a compact rear differential-drive chair with passive front casters. The real-time R5F controller handles vehicle I/O, independent eligible passenger and ELRS helper paths, feedback and vehicle state estimation; Linux produces bounded motion intent. Chariot's chair control path, not the car's Ackermann planner, is the integration reference. No validated motion, velocity/acceleration or stopping-distance limits have been established. The nominal chassis is described in [geometry](../hardware/geometry-and-camera-placement.md); track and caster positions are measured there. The effective rolling radius, loads and caster behavior still have to be measured before a plant is qualified.

## Software in the simulation pre-release

[chariot-vehicle](https://github.com/chariot-ai-dev/chariot-vehicle) terminates MAVLink 2 and owns the L2 localization adapter. Only the connector and simulated ArduRover ran together in the release check. [chariot-motion](https://github.com/chariot-ai-dev/chariot-motion) builds planning libraries, pure pursuit, chair logic and the three WC nodes. WcTraj follows preset paths. The optimal-control solver and TrajPlanner node are absent. Intent rules do not yet direct the planner. The speed limit in connector and motion is 1.5 m/s (owner, 2027-01-01), on no board yet.

## Intended logical pipeline

```mermaid
flowchart LR
  AP["ArduRover EKF / mode / RC"] --> M["MavCtrl"]
  M -->|"EgoState"| T["WcTraj"]
  S["SPR + validity"] --> T
  T -->|"Trajectory"| C["WcCtrl"]
  M --> C
  C -->|"WcProposal"| A["WcArbiter"]
  M -->|"MavState / Health / Event"| A
  A -->|"MavDriveCmd / MavRequest"| M
  M -->|"MAVLink2"| AP
  J["Passenger stick"] --> AP
  Helper["Human helper ELRS"] --> AP
  Nina["Phone Nina intent via reviewed onboard admission"] -.-> T
  Stop["Independent physical stop concept"] --> I
  AP --> I["Actuation boundary (unqualified)"]
```

| Function | Component reference | Proposed review/design direction |
|---|---|---|
| Ego state | MavCtrl transforms LOCAL_POSITION_NED and ATTITUDE to EgoState, normally 25 Hz when EKF valid | ArduPilot EKF3 is the baseline localization producer; define quality, origin, covariance and invalid-state signals. The yaw rate is filled (read in the code, 2027-01-02). The pose carries the controller's time since its start, which no picture time can be matched to: see P-2 in [CH-ARC-004](../architecture/CH-ARC-004-architecture-review-2027-01.md). No claim GPS always available, especially indoors |
| Trajectory generation | WcTraj 10 Hz; test profiles off/straight/circle/eight/stop; grid_stop off by default | Accept a versioned behavior intent and valid footprint/terrain; generate feasible bounded path or explicitly decline |
| Tracking | WcCtrl ChairPursuit, 0.6 m lookahead, proposes v, omega from steer-equivalent geometry | Validate differential-drive kinematics, low-speed/pivot/reverse, caster hysteresis and tracking |
| Arbitration | WcArbiter: MANUAL, ENGAGING, AUTO, OVERRIDE, ESTOP; 20 ms tick | Explicit consent, local authority and no implicit re-engagement; review assisted mode before adding it |
| Vehicle connector | MavCtrl sole writer, MavLink owns endpoint reads and reconnection; BODY_NED velocity/yaw rate | Single autonomous publisher; no RC override injection by runtime; preserve transport neutrality |
| Low-level state | ArduRover/Zephyr driver patches and joystick/ELRS priority | Qualification and configuration review before energization; local hardware stop concept independent of autonomy |

For ideal differential drive, command-level v and omega specify planar center motion, not independent actuator voltages. The ideal kinematic relation v_left = v − omega·b/2, v_right = v + omega·b/2 (b effective rear track) is a simulation abstraction. Real contact, casters, backlash, traction, slope and braking require identification; no power-stage parameters follow from this relation.

## Driving behaviour, as tried in the cockpit

These rules run in the simulated cockpit ([CH-DES-006](CH-DES-006-workbench-and-simulation.md)). Its planner is a stand-in. The product nodes have none of this yet.

| Subject | Behaviour |
|---|---|
| Stick | Button and stick drive. Button alone stops. Stick alone is a wish in automatic and nothing at rest. See [CH-REQ-11](../requirements/CH-REQ-001-initial-requirements.md) |
| By hand | Full control. The chair steers like a car and turns on the spot when the stick is hardly pushed ahead. It only warns |
| To automatic | After 2 s of driving ahead, when both are let go. It starts at 0.8 m/s. The stick changes this up to the limit |
| Cost map | The way with the lowest cost. In a narrow place both sides count alike |
| People | Each one is predicted: goes on, left, right, stops. Both ways are planned. A way to stop is always kept |
| Standing for a person | It goes on when the way is free. After 5 s the parking brake closes and a person starts it again. It may back up 0.5 to 0.8 m to get round a person who stands still |
| Tight corner | A search finds a car's manoeuvre. In the simulator it then keeps only 0.10 m from a kerb. This is not decided for the real chair |
| Parking | Nose first, back first or along a wall. It asks before it moves. At most three corrections |
| Car road | Automatic enters none. Taken there by hand it follows the right edge and hands over before a crossing |

The planner under test must be the generated C solver that will run on the board, in every simulation. Python is for developing the model only (owner, 2026-12-31). Its solver libraries are pinned in [chariot-third-party](https://github.com/chariot-ai-dev/chariot-third-party).

The target structure from rules to wheel command, and the list of numbers that differ between programs today, are in [CH-DES-010](CH-DES-010-behaviour-and-planning.md).

## Mode and consent proposal

```mermaid
stateDiagram-v2
  [*] --> MANUAL: inhibited startup
  MANUAL --> ENGAGING: explicit authorized request
  ENGAGING --> AUTO: checks and acknowledgements succeed
  ENGAGING --> MANUAL: request denied / cancel
  AUTO --> OVERRIDE: operator takes priority
  AUTO --> MANUAL: controlled disengage
  AUTO --> ESTOP: fault or stop
  ENGAGING --> ESTOP: fault or stop
  MANUAL --> ESTOP: stop
  OVERRIDE --> ESTOP: stop
  OVERRIDE --> MANUAL: explicit handback, no auto
  ESTOP --> MANUAL: reviewed reset / inhibit
```

Illustrative application-only mode diagram, not normative priority/transfer logic, a byte-for-byte reconstruction or physical safety state machine. OVERRIDE refers to the application's relinquishment, not an accepted passenger/helper takeover protocol. Verify the one-button stick rules separately from application state. Positive joystick steering means right even in reverse. Verify the sign conversion on the chair. A software stop state cannot confirm physical isolation.

## Spatial limiting, planner and behavior

**Obstacle stopping is off by default.** With `grid_stop` enabled, WcTraj needs the generated limits file. Checking cells along the path does not establish swept clearance or stopping distance. Verify unknown cells, stale pose and grid, terrain bands and persistent intent through IF-05–09. Automatic continuation after an obstacle clears conflicts with human release once the parking brake engages. See [CH-REQ-12–14](../requirements/CH-REQ-001-initial-requirements.md).

## Verification & open decisions

- Test interface mapping and frames; replay timestamped state, invalid EKF, RC/manual override, stop, link loss and process restarts with a simulated plant.
- Test no command while not authorized; sequence wrap/restart, request acknowledgements, mode conflicts and stale data.
- Maintain one planner and retain the parked-car regression; prove unknown and ground-band obstacle handling.
- Confirm actual vehicle electronic interfaces and measured plant before any physical qualification.
- R-02/03/04/08/13/15/16/19/22 in [review register](../architecture/CH-ARC-003-review-register.md).

## Localization and two human authorities

GUIDED requires valid position. The chair will probably have no wheel sensors. The direction is to fuse cameras, GPS, a map and IMUs (owner, 2027-01-01). This needs a speed measured from the cameras and a reliable sign of uncertainty. Both are open. Verify indoor localization, sensor availability and source-specific expiry. Continued radio traffic cannot renew a Linux request. Preserve eligible independent control on Linux loss. Resolve passenger and helper takeover, return and Linux stop authority under [security review](../security/CH-SEC-001-security-architecture.md).
