# Work plan and milestones

| Control | Value |
|---|---|
| ID / revision | CH-PLN-001 / 0.2 · 2027-01-02 |
| Owner / scope | Chariot engineering / the way from today's state to the end of the project |
| Status | Directions accepted by the owner on 2027-01-02. Months are estimates and move with the hardware. No milestone gives permission for motor power or a ride |

It follows the review [CH-ARC-004](../architecture/CH-ARC-004-architecture-review-2027-01.md) and the designs [CH-DES-008](../design/CH-DES-008-attention-range-and-motion.md), [CH-DES-009](../design/CH-DES-009-near-field-sensing.md) and [CH-DES-010](../design/CH-DES-010-behaviour-and-planning.md). Gates G0 to G5 are those of [CH-VV-001](../verification/CH-VV-001-verification-strategy.md).

## What "complete" means

**The real chair carries its rider along a known sidewalk route by itself: it passes people, stops at every road, parks where it is told, and the rider or a helper can take it at any moment.** Shown in supervised rides, with the evidence of gates G3 and G4 and the owner's decision for G5. There is no commercial intent; a product approval is outside this plan.

## Where we are

| Area | State on 2027-01-02 |
|---|---|
| Board | Driving package installed under the supervisor as a signed package; wrong packages refused. Rollback and cold start tried only in a virtual copy of the board. Network measured with CARLA pictures |
| Simulation | The cockpit drives the simulated chair by hand, by itself among people, backwards and into a parking place, with stand-in code in Python |
| Product code | Connector, follower with fixed figures, arbiter, lamps and sounds. No planner, no perception process, no rules |
| Hardware | Cables, camera nodes, lamps decided in outline. Motor driver open. Nothing built. Nothing has driven a real chair |

## Milestones

```mermaid
flowchart LR
  M1["M1 Spine<br/>Jan"] --> M2["M2 Product drives<br/>the simulation · Mar"]
  M1 --> M3["M3 Attention, range,<br/>tracks · Mar"]
  M2 --> M5
  M3 --> M5
  M4["M4 Real cameras<br/>and near field · Apr"] --> M5["M5 Bench: wheels<br/>off the ground · May"]
  M5 --> M6["M6 First motion,<br/>no rider · Jun"]
  M6 --> M7["M7 Self-driving,<br/>no rider · Aug"]
  M7 --> M8["M8 Rider by hand,<br/>warnings · Sep"]
  M8 --> M9["M9 Rider,<br/>self-driving · Nov"]
  M9 --> M10["M10 Complete<br/>Dec 2027"]
```

| # | Milestone | Target | Done when | Gate |
|---|---|---|---|---|
| M1 | **Spine.** One thin chain of product code from picture to wheel command, hardware in the loop | end of January | CARLA pictures go into the board; a drawn person in the way makes the simulated chair on the R5F stop, through ingest, network, lift, map, path node, last check, connector. Every stage logs the age of what it used on one clock. Linux killed: the controller stops within 0.3 s and closes the brake. Ten runs, no miss | none (G2 on the host part) |
| M2 | **The product drives the simulation.** Planner, rules and adapter replace the cockpit's Python | March | The cockpit shows the product's processes driving: the hall runs and the parking runs reach the Python reference's numbers; the C solver keeps its deadline; no stand-in left on the driving path | G2 |
| M3 | **Attention, range and tracks** on the board | March | Experiments E1 to E5 decided. One track list with range; sector watchdog; side views. The table of views is A or B by the result of E4. Whole chain within the age limits for one hour at full load, under 75 °C | G2, part of G3 |
| M4 | **Real cameras.** Camera frame carried by hand, four lenses calibrated, camera nodes, near-field test | April | Recordings of walks with people, kerbs and roads, with IMU and measured timing. All four lenses measured to 65°. Replay through the board gives a map a person can check against the video. Near-field kit tried; the edge sensor chosen | G0/G1 for recordings |
| M5 | **Bench.** The chair on stands, wheels free | May | Motor driver, brakes, power and stop circuit chosen and wired. The package drives the wheels from CARLA's pictures. Stick with one button, radio, parking brake, loss of Linux, loss of radio, restart: every row of VT-04 and VT-05 observed on the hardware. Updates over the air from the ground station | **G3** |
| M6 | **First motion without a rider,** by stick and radio only | June | On a closed ground: braking distance and delay measured at 0.5, 1.0 and 1.5 m/s with a load; holding on a slope; the stop circuit. The numbers replace the assumed ones in the table | **G4**, first part |
| M7 | **Self-driving without a rider** on a closed course | August | Follows a marked sidewalk, stops for a dummy and for a walking person, stops at a road edge, parks by touch, backs up. Fifty runs without a touch and without entering the road. Every stop explained in the log | G4 |
| M8 | **A rider drives by hand,** the system warns | September | Rides on the course and on a quiet real sidewalk. Warnings for kerb, thing, person judged by the rider. Camera loss and link loss tried with the rider seated. Comfort and fright noted | G5 decision for hand driving |
| M9 | **A rider is driven** on the known route, a helper at the radio | November | Twenty rides of the whole route. People passed at the decided distances. Every road edge handed over. No take-over for a reason the system should have handled, in the last ten rides | G5 decision for self-driving |
| M10 | **Complete** | December 2027 | The documents say what was shown and what was not. Recordings and run records kept. What remains open is listed | |

Two dates outside our hands move this plan: the motor driver and power parts (M5), and a course and people for the rides (M7 to M9).

**No scripting on the board** (owner, 2027-01-02). Everything that runs on the chair is C++ or generated C. Python stays on the build computer, for generators, references and tests.

**Work in parallel.** The software of M1 to M3 is built side by side from 2027-01-02 on, in eight directions: ground map, network, tracks, planner, last check, rules, controller, closed loop. They meet at fixed interfaces: `system.drive` and `include/chair` in chariot-contracts, and the one table of numbers in chariot-device. The hardware can wait.

## The spine in detail (M1)

The order matters: each step makes the chain one stage longer and is tested before the next.

| Step | Work | Test |
|---|---|---|
| S1 | **One clock.** Pictures, controller and nodes are mapped to the board's monotonic clock; a picture whose time cannot be mapped is invalid | a picture with a wrong sender time is refused, not re-dated; the path node finds the pose of a picture's time |
| S2 | **Pose history** service of one second, from the controller's estimate | known motion in: pose at a past time within 1 cm and 2 mrad |
| S3 | **Contracts:** view header, map header with age per view, permission to drive (see below) | producer and consumer fixtures, wrong versions refused (VT-02) |
| S4 | **Perception process** in the chair composition: ingest, view maker with the fixed table A, network, as supervised nodes with the device rights they need | starts and restarts under the supervisor; network timing as in the experiment |
| S5 | **Lift** from cells to the ground map | against CARLA's true ground: obstacle cells within one cell at 3 m |
| S6 | **Obstacle stop on:** settings in the package, shared memory enabled, age checks in the path node | old map, old pose, no map: each stops |
| S7 | **Last check** in C++ beside the follower | random worlds against the Python check |
| S8 | **Controller:** the reviewed commit with the 300 ms stop and brake latch is locked and, on the owner's word, written to the R5F's simulation image | Linux killed, connector killed, old setpoints after reconnect |
| S9 | **Closed loop** with CARLA in real time | the done-when of M1 |

Beside the spine, needing no board: experiment E1 (taking out the chair's motion) and the model of the C solver.

## Work packages

Each has an exit test. "Needs" names what must be done first.

### Perception (P)

| ID | Work | Exit test | Needs | For |
|---|---|---|---|---|
| P-01 | One clock and mapping of camera, controller and node time | S1 | | M1 |
| P-02 | Pose history, odometry frame | S2 | P-01 | M1 |
| P-03 | Perception process under the supervisor | S4 | board restart | M1 |
| P-04 | Lift and ground map in the odometry frame with age per view | S5 | P-02 | M1 |
| P-05 | Sector watchdog and common fault handler | camera unplugged: detected within one call; one lost → defensive, all lost → stop | P-04 | M1 |
| P-06 | Experiment E1, motion compensation in CARLA | pass values of CH-DES-008 | | M3 |
| P-07 | View maker with a table; side views from the front lenses | a view of any direction inside a lens; table changed between calls without a lost call | P-03 | M3 |
| P-08 | Grouping of person cells; one track list; late measurements | E3 | P-02, P-06 | M3 |
| P-09 | Range from two views, per person, on the A72 | E3; then E6 on real cameras | P-08, calibration | M3, M4 |
| P-10 | Board picture hardware: rectifier and scaler finish jobs; stereo and flow blocks tried | E2 | board restart | M3 |
| P-11 | Table B against A | E4 | P-07, P-08 | M3 |
| P-12 | Surround picture on the board, full-lens stream | E5 | P-10 | M3 |
| P-13 | Training: grass and wet ground near the chair, kerbs in side views; if needed an output that separates persons | side views: ground taken for an obstacle no more often than straight ahead | P-08 result | M3 |
| P-14 | Calibration of four lenses to 65°, lens offsets, pair angles, camera-to-IMU delay; a guide for doing it | reprojection error and a closure check round the chair; repeat after a ride | cameras | M4 |
| P-15 | Camera sender: the real camera's stream with capture time; trigger and shutter known | loss and age measured over an hour | cameras | M4 |
| P-16 | Speed of the chair without GPS, from the ground in the pictures | against CARLA, then against a measured walk | P-02 | M4 |
| P-17 | Recordings with the carried frame; replay through the board | M4 | P-14, P-15 | M4 |
| P-18 | Ground memory and kerbs from cameras; GPS and drawn map fused | a kerb going down seen in time at 1.5 m/s, or the finding that it is not | P-04, P-16 | M7 |

### Near field (N)

| ID | Work | Exit test | Needs | For |
|---|---|---|---|---|
| N-01 | Test kit: ultrasonic, multi-zone time of flight, radar | the table of CH-DES-009 filled with measurements | owner's yes | M4 |
| N-02 | Low nodes front and back, frame, message | host tests as for the camera node | N-01 | M5 |
| N-03 | Into the map and the last check | something at the feet refuses the start; a silent sensor is "not seen" | N-02, D-04 | M5 |

### Driving (D)

| ID | Work | Exit test | Needs | For |
|---|---|---|---|---|
| D-01 | One table of numbers in chariot-device; generated copies everywhere | a test fails when any program holds its own value | | M1 |
| D-02 | Path node: age checks, settings in the package, shared memory | S6 | P-04 | M1 |
| D-03 | Arbiter reads the parking brake and events by name | the controller parks: no emergency stop; a person releases: goes on | | M1 |
| D-04 | Last check in C++ | S7 | P-04 | M1 |
| D-05 | Controller: lock the commit with stop, brake latch, stick rules; speed limit; no old setpoints after reconnect; cruise settings | S8; overshoot at a stop under 0.15 m in simulation | review, owner's word | M1 |
| D-06 | Planner model and generated C solver, with the stop path and the deadline | test levels 1 to 4 as the Python reference; worst solve time on the board under 100 ms | | M2 |
| D-07 | Planner node in the composition; manoeuvre search as first guess | hall and parking runs in the cockpit with product code | D-06, B-03 | M2 |
| D-08 | Stick: one-button rule in firmware and receiver; message from the stick to Linux | the rule's table of CH-REQ-11 on the controller in simulation, then on the stick | owner's word for the write | M2, M5 |
| D-09 | Dense crowds: stream rules with the planner | at 0.3 persons/m² the whole chair arrives in at least half of the runs, touching nobody | D-07, B-02 | M2 |
| D-10 | Braking, turning, stopping way measured; table updated; limits fitted | M6 | chair | M6 |

### Behaviour rules (B)

| ID | Work | Exit test | Needs | For |
|---|---|---|---|---|
| B-01 | Facts adapter with a contract per fact; simulators feed it | a missing source never gives the friendly word; the ten scenes replay unchanged | P-04 for real sources | M2 |
| B-02 | One composition: parking, streams and wishes under the director with priorities | conflicts decided by rules; no cockpit code decides between domains | | M2 |
| B-03 | Permission to drive as a contract; commands as a typed list | an old generation is refused; no permission → stop path | | M1 (contract), M2 |
| B-04 | Chair domain for the way on a sidewalk; road domains only on a road and at its edge | the table against the car's rules still holds; scene S10 no longer speeds up on a missing reading | agreed with the keepers of the road rules | M2 |
| B-05 | Rules as a supervised C++ process on the board | one image, no compiler and no interpreter of scripts at run time; killed: the chair stops within 0.5 s | B-01, B-03 | M2 |
| B-06 | C++ runtime for the rules | the ten scenes give the same record as the Python runtime | | M2 |
| B-07 | Voice and touch: the service for wishes, the link to the phone | the eleven wishes reach the rules with scope and expiry (VT-03) | security model | M8 |

### Hardware (H)

| ID | Work | For |
|---|---|---|
| H-01 | Motor driver, brakes, battery, stop circuit: labels read, parts chosen | M5 |
| H-02 | Cameras, holders, cables, camera nodes, power for 12 V and 5 V | M4 |
| H-03 | Lamps, horn | M5 |
| H-04 | Fan and box; temperature at full load | M3 |
| H-05 | Camera frame to carry by hand | M4 |
| H-06 | Course, dummy, measuring of braking | M6 |

### Fleet, security, evidence (F)

| ID | Work | For |
|---|---|---|
| F-01 | Cold start of the board with the package; the later platform version with its closed ports | M1 |
| F-02 | Enrolment at the ground station; one signed update over the air; wrong, broken and interrupted packages (VT-12) | M5 |
| F-03 | Security model: who may ask what, take-over between rider and helper (R-12, R-16, R-19) | M8 |
| F-04 | Publish the local work after a scan; move the lock; run records for every result quoted in CH-VV-001 | M2 |
| F-05 | Hazard analysis updated with the measured numbers; independent look before a person rides | M8 |

## Contracts to write

| # | Contract | Between | Holds |
|---|---|---|---|
| 1 | View header | view maker → network → lift | camera, direction and opening of the view, calibration identity, capture time per view, slot |
| 2 | Pose at a time; IMU samples | controller, nodes → pose history → everyone | pose with error in the odometry frame, or "not known" |
| 3 | Ground map header | lift → map → planner, last check, display | frame, clock, age per view, source per cell, "not seen" |
| 4 | Track list | tracks → adapter, planner, last check | position, speed, uncertainty, last look, predicted-to time |
| 5 | Near-field readings | low nodes → map, last check | range per sensor and zone, age, health |
| 6 | Permission to drive | rules → planner | see CH-DES-010 |
| 7 | Stick state | controller → Linux | button, stick, who drives |

## Risks

| Risk | Sign | Answer |
|---|---|---|
| Speed and position without wheel sensors and without GPS indoors | E1 passes only with true poses | P-16 early; if it fails, wheel sensors come back as a question for the owner |
| No sensor sees a small step down | N-01 | a drawn map clears every route; self-driving stays on known routes |
| The board is full | C7x over 90 % or a deadline missed in M3 | 15 sets per second; surround picture slower; range for fewer persons; the larger TDA4 board as reserve |
| The board's picture hardware stays unusable | E2 fails | rectify on the A72; no hardware stereo; table A |
| The C solver is too slow or not robust | D-06 | simpler model; longer step; the search's path with a speed profile as fallback |
| The C++ runtime plays the rules differently | B-06 | tables generated from the compiled image, with an evaluator of our own |
| The chair stands in crowds | D-09 fails | lower the claim: the route avoids crowds; the rider drives there |
| Calibration moves on flexing tubes | range monitor fires in M4 | stiffer holders; foot-point range as the main cue |
| Parts late | M5 slips | M2 to M4 need no chair and go on |

## The next four weeks

| Week | Work |
|---|---|
| 1 | Board restart and cold-start check. Simulated drive on the R5F. S1 one clock, S2 pose history, S3 contracts. E1 starts. D-01 one table. Test kit ordered if agreed |
| 2 | S4 perception process, S5 lift. D-03 arbiter. Controller commit reviewed. Solver model |
| 3 | S6 obstacle stop, S7 last check, S8 controller on the owner's word. E1 result. Board picture hardware |
| 4 | S9 closed loop, M1 runs. Plan of M2 and M3 revised with what was learned |
