# Architecture review of perception, cameras, driving and behaviour rules

| Control | Value |
|---|---|
| ID / revision | CH-ARC-004 / 0.1 · 2027-01-02 |
| Status | Review findings and proposed directions. Nothing here is accepted until the owner decides |
| Owner / scope | Chariot engineering / what is built today against what the documents describe, and what to change |
| Method | Reading of the code on the main branches and of the local work not yet published, 2027-01-02. Nothing was run for this review. Each finding names where it was read |

The plans that follow from this review are in [CH-PLN-001](../plan/CH-PLN-001-work-plan-and-milestones.md). The target designs are in [CH-DES-008](../design/CH-DES-008-attention-range-and-motion.md) (perception), [CH-DES-009](../design/CH-DES-009-near-field-sensing.md) (near field) and [CH-DES-010](../design/CH-DES-010-behaviour-and-planning.md) (rules and planner).

## 1. The main finding

**There are three systems today, and they share no interface.**

| System | What it is | What it proves |
|---|---|---|
| The package on the board | MAVLink connector, a path follower with canned paths, an arbiter, lamps and sounds. Installed on the BeagleBone AI-64 under the supervisor | start, restart, stop on a lost command or link |
| The cockpit | Python: cost map, sharing the way with people, parking, the one-button stick, the last check. Fed by the simulator's true ground | how the chair should behave |
| The board experiments | Scripts: CARLA pictures over Ethernet, the network on the accelerator | timing of the network |

None of the behaviour of the cockpit is in the package. None of the network's output reaches a map. The rules run in none of the three as they are meant to run.

Each part was the right thing to build first. The risk is now the opposite one: **to refine each part further while the ends do not meet.** The attention scheme, stereo and the surround picture are refinements of a chain whose middle is missing.

**Direction.** First a thin chain from picture to wheel command with product code at every stage, however simple each stage is. Then improve the stages behind fixed interfaces. [CH-PLN-001](../plan/CH-PLN-001-work-plan-and-milestones.md) calls this the spine.

## 2. Perception and cameras

### As built

| Stage | State | Where |
|---|---|---|
| Camera source | Product code for raw UDP pictures of 384 × 288. The sender on a real camera does not exist. RTSP code is in no build | chariot-perception `camingest/` |
| Newest picture, health | Product code, never started in a composition | same |
| Rectify and crop to the 100° view | Product code on the CPU. One lens measured, three borrow its values | chariot-perception `calib/` |
| The same on the board's picture hardware | Experiment. The scaler finishes no job on our firmware set | board experiments |
| Network | Product: an empty slot that reports `NO_MODEL`. Experiment: runs on the C7x | chariot-perception `meteor/` |
| Network output | Per cell of 48 × 36 and view: class, distance bin, use of the ground. No boxes, no persons as objects | board experiments |
| From cells to the ground map | **Missing** | |
| Persons as tracks | A filter library that nothing feeds | chariot-motion `trajplan/` |
| Stereo range | Not migrated | chariot-spatial `stereo/` |
| Memory of the ground | Library with tests. No node, no history of the chair's motion | chariot-spatial `terrain/` |
| Cost map | Cockpit only, from simulator truth | chariot-workbench |
| Consumer | Path node with the obstacle stop off and its reader of the map not connected | chariot-motion |

Measured on the board, four views per call, pictures replayed from CARLA:

| Picture sets per second | Whole way, median | Worst | C7x busy | Lost |
|---|---|---|---|---|
| 15 | 54 ms | 64 ms | 61 % | 0 |
| 20 | 60 ms | 85 ms | 89 % | 0 |
| 25 sent | 74 ms | 121 ms | 100 % | 22 sets |

### Findings

| # | Finding | Why it matters |
|---|---|---|
| P-1 | **No code turns the network's cells into a map.** CH-DES-002 shows this step as existing | Nothing measured on the board can reach the planner |
| P-2 | **Two clocks that cannot be matched.** Pictures carry the board's wall clock. The chair's pose carries the controller's time since its start. The path node looks one up by the other | Every picture would count as "no pose". Motion compensation is impossible until one time base exists. Read in the code, not run |
| P-3 | **A picture with an implausible sender time silently gets the receive time** | An old picture can look fresh. Against CH-REQ-06 and NFR-03 |
| P-4 | **One time stamp for four views** in the map's header | Views taken at different moments cannot be corrected one by one |
| P-5 | **The chain is fixed to four views of one size.** No message names a view, a crop or its direction | Looking in turn, side crops and stereo pairs all need a change of the picture stream, the model files and the compiled network |
| P-6 | **The network sees cells, not persons.** No grouping step, no detection head | Tracks, stereo per person and prediction have no input |
| P-7 | **No room on the C7x at 20 sets per second** (89 %) | Anything more must run elsewhere or the rate must fall to 15 (61 %) |
| P-8 | **The board's picture hardware is not usable yet.** Rectifier and scaler finish no job; the stereo and flow blocks are untried | The free hardware the plan counts on is not proven. Until then one A72 core rectifies, about 8.5 ms per set |
| P-9 | **The network's 100° views leave the sides unseen** between about 75° and 90°, and the ground next to the chair everywhere | A person beside the armrest or a foot before the footplate is not seen. See [CH-DES-009](../design/CH-DES-009-near-field-sensing.md) |
| P-10 | **One lens of four is measured,** and only to 56.9° off its axis. The offsets from mount point to lens are zero in the files. The rear cameras sit on a backrest that moves | Side crops need 65° or more. Stereo needs the pair's angle to a few thousandths of a radian |
| P-11 | **No message for the IMUs** of the camera nodes, no producer of odometry, no service that gives the pose at a given time | Motion compensation has no input |
| P-12 | **Exposure, rolling shutter and a common trigger of the Ethernet cameras are unknown** | 10 ms between left and right at a fast turn is twice the whole error budget of stereo |
| P-13 | **The memory of the ground asks for 2.5 cm position accuracy over 20 s.** The chair has no wheel sensors | Demand and supply do not meet. The memory must work in a local frame that drifts slowly, not in a map frame |
| P-14 | **No perception process is in any composition.** No test runs from camera to path node. No test uses a real picture; no recording exists | The chain has never run, on any machine |
| P-15 | **The surround picture has no source.** The camera stream carries only the cropped view, which CH-DES-004 forbids for display | The "egg" needs a full-lens stream of its own |

### Contradictions in the documents

| Subject | Says | Fact |
|---|---|---|
| Camera stream | 1920 × 1080 at 15/s, 640 × 480 RTSP, and 384 × 288 raw, in three places | Only the 384 × 288 receiver is built. The real camera's stream is not decided |
| CH-DES-002 diagram | "CamSource: RTSP and decode", "C++ depth-gated lift" | neither is in the build |
| Network outputs | two heads in CH-DES-002 | three in the network under test |
| Layers of the map | six in CH-DES-003 | eighteen layer numbers in the contract |
| Kerb height | "from other sensors" in CH-DES-002 | the ground memory names a kerb from camera height steps of 10 cm |
| Frames | pose at the rear axle, camera poses at the ground point under it, lens offsets zero | one frame and measured offsets are needed |
| Camera IMUs | wired to the controller in the wiring files | on Linux by SPI in the camera node draft |

## 3. Driving

### As built

| Stage | State | Where |
|---|---|---|
| World for the planner | Cockpit only | chariot-workbench |
| Decision what to do | Rules and a last check in Python. Only the cockpit and the benches call them | chariot-intent |
| Planner | **Missing in the product.** The path node emits straight, circle, eight, stop. The cockpit uses Python stand-ins. Solver libraries are pinned; no model and no generated code yet | chariot-motion `planner/` is empty |
| Speed limits | Product: 1.5 m/s and 1.0 rad/s in connector and follower | chariot-vehicle, chariot-motion |
| Distances to people, road, things | Rules and cockpit only | chariot-intent |
| Setpoint | Product: follower → arbiter → connector → controller at 20 per second | |
| Controller | ArduRover on Zephyr. The locked commit is older than the commit with the brake, the stop and the stick rules | chariot-firmware |
| Stick | Firmware has the older grip rule. The one-button rule exists only in the cockpit | chariot-firmware, chariot-workbench |

### Findings

| # | Finding | Why it matters |
|---|---|---|
| D-1 | **No product planner.** CH-REQ-17 to 21 exist only in Python | What was tried among people in simulation is not the code that will drive. The owner's rule "real code in simulation" is not met |
| D-2 | **As packaged, perception cannot stop the chair.** The obstacle stop is off, the package carries no settings, and the shared-memory service is held back | Even a finished perception would change nothing |
| D-3 | **The stop on loss of Linux is not in the locked controller.** The 300 ms limit and the brake latch are in a later commit. The locked one has plain ArduRover's 3 s and no latch | At 1.5 m/s, 3 s are 4.5 m. CH-REQ-02 and NFR-01 rest on a commit that is neither locked nor on a board |
| D-4 | **No contract from the rules to motion.** The car's message has keep, follow and lane change, but no hand-over, detour, parking or stream. No permission to drive that expires | The rules and the last check cannot gate the product |
| D-5 | **The path node checks neither the age of the map nor the age of the pose.** No common fault handler | CH-REQ-06 and CH-REQ-13 are not implemented |
| D-6 | **The numbers are scattered.** Braking: 0.7, 0.9, 1.0, 1.0 and 2.5 m/s² in five places. Turning: 0.7, 1.0 and 1.5 rad/s. Two sets of distances to people. Wheelbase 0.600 and 0.570 m. The 5 s for the brake in three places | Results from one simulator do not carry over to another, or to the chair |
| D-7 | **The arbiter does not know the parking brake,** and reads the connector's events by number | After the controller parks, the arbiter probably sees an unexplained stop and latches an emergency stop. Inferred from the code, not run |
| D-8 | **The one-button rule and the sharing of the way are unpublished Python.** Stick firmware, receiver and frame still have the old rule | CH-REQ-11 has no product code |
| D-9 | **No message from the stick to Linux** | The rules need "a person drives"; the lamps need the wish to turn |
| D-10 | **The speed limit is not in the controller** | CH-REQ-16 names the firmware. By hand nothing limits 1.5 m/s except the stick's scale |
| D-11 | **In dense crowds the whole simulated chair mostly stands** (1 of 24 runs arrived at 0.3 persons/m²) while its planner alone arrives in 48 of 48 | The guards around the planner are too coarse. This is the freezing problem and needs the stream rules |

### Stale statements

| Document | Says | Fact |
|---|---|---|
| CH-ARC-001 runtime view | names compositions of the prototype; "no target rig" | the master has one chair composition and a rig for the board; the package is installed |
| CH-DES-001, CH-IF-001 | yaw rate left zero | it is filled |
| CH-REQ-16 | speed limit in firmware | not found there |
| CH-DES-001 | generated C solver in every simulation | no solver code exists yet |

## 4. Behaviour rules (the Metis composition)

### As built

Seven rule domains in chariot-intent:

| Domain | Rules | Decides | In the composition |
|---|---|---|---|
| responder | 14, the car's own | safe distance to traffic | yes |
| planner | 22, the car's own | going on, yielding at zones, following | yes |
| nav | 24 | people: slow, creep, wait, yield, detour | yes |
| wc | 13 | start, reach, hand over | yes, without a ticket |
| park | 31 | look, offer, yes, park, three corrections | **no** |
| stream | 16 | join, follow, leave, change a stream of people | **no** |
| task | 9 | one rule per spoken wish | **no** |

The composed image is played by the Metis agent's Python runtime, one decision per 0.5 s. It runs in tests, ten drawn scenes and the SUMO street. It runs on no board and not in the cockpit. The cockpit runs the parking domain alone, by starting the compiler once per tick, and decides everything else in Python.

### Findings

| # | Finding | Why it matters |
|---|---|---|
| B-1 | **Two architectures.** Four domains under a director; three stand-alone programs glued by Python | Parking against people, streams against the road planner: these conflicts are decided in cockpit code, not in rules. That is the part the rules exist for |
| B-2 | **No way to the board.** Python runtime and a compiler process per tick | The direction "generated C on the board" has no counterpart for the rules yet. Metis has a C++ runtime; whether it plays this composition like the Python one is being tried |
| B-3 | **The hosts hold logic.** Thresholds, hysteresis, latching, facts that are used once, facts that must never come together | The rules are only correct if each host keeps these promises. Three hosts exist and a fourth is needed for the chair |
| B-4 | **No fact has a producer outside simulation.** Among them: a person drives, may start, room beside the chair, person close, stream and gap, place seen and fits | The port to perception is not defined as a contract |
| B-5 | **Commands are names of rules.** The host splits the name at the underscore | Renaming a rule changes behaviour |
| B-6 | **The car's planner on a sidewalk.** About 60 readings of a road must be made up in every tick. A missing one silently lets the chair speed up | The chair mostly drives where no road rule applies. The road domains are needed only on a road (CH-REQ-24) and at a road's edge |
| B-7 | **Rules and last check share the map and the motion function** | The last check is meant to be independent of the rules (CH-REQ-17) |
| B-8 | **Hard rules sit outside the logic.** The parking brake, the 0.30 m and the time a "yes" stays valid are numbers in Python | Acceptable if said plainly: rules see bands, one table holds the numbers. Not acceptable in three copies |
| B-9 | **Two ways to slow for a person** (`slow_for` and the room beside the chair) | Two sources for one decision drift apart |
| B-10 | **No test plays parking, streams or wishes together with the image.** In the random cases the commands are drawn, not decided | The composition as a whole is untested |

### What is sound

- The road rules are included from the car's catalogue by name and pinned. Nothing is copied. A table of same, parameter, added and left out is held true by a test.
- Priorities are explicit: the safe-distance rules go before people, people before the road planner. A pre-emption keeps the goal; only the person's stop cancels.
- The rules see words (`ok`, `close`, `too_close`, `critical`), not metres. This keeps them free of tuning.
- Ten scenes with byte-for-byte records, and about 3,600 random cases for the last check.

## 5. Across all three

| # | Finding | Direction |
|---|---|---|
| X-1 | Interfaces between the three areas are missing or the car's | Seven contracts, listed in [CH-PLN-001](../plan/CH-PLN-001-work-plan-and-milestones.md) |
| X-2 | One time base is missing | The board's monotonic clock for everything. Every other clock is mapped to it with a stated error, or the data is invalid |
| X-3 | Numbers of the chair are in many files | One table in chariot-device; every program reads a generated copy |
| X-4 | What is decided where is not written down | The table below |
| X-5 | Unpublished work: workbench 22 commits, display 9, rules 5 ahead of the published state; the lock pins older ones | Publish after a scan, then move the lock |
| X-6 | Requirements whose sensor does not exist: a 20 mm step (CH-REQ-22), a kerb going down in time, the ground at the feet | [CH-DES-009](../design/CH-DES-009-near-field-sensing.md); until shown, only a drawn map clears the ground |

### Proposed: who decides what

| Layer | Runs on | Decides | May be wrong without harm to a person? |
|---|---|---|---|
| Controller | R5F | accepts or drops a setpoint by its age; parking brake; arming; stick and radio before Linux; speed limit | no: this is the last layer in software |
| Last check | A72, C++, own process | the stopping way stays off the road, off unknown ground and off persons, from the raw map and the near-field sensors. Shares no code with rules or planner | no |
| Planner | A72, generated C | the way and the speed inside the permission; always keeps a way to stop | yes, the last check holds it |
| Rules | A72 | what to do: go on, slow, wait, yield, detour, join, park, hand over. Gives a permission that expires | yes |
| Wishes | phone, voice, stick alone | what the person wants | yes |

Physical protection (a stop that cuts power) stays outside this table and is still open (R-02).

## 6. Decisions

The owner answered on 2027-01-02: 1, 2, 4 and 5 yes. **3 is changed: no scripting on the board, everything there is C++.** 6 yes, bought together with the motor driver's parts. The questions as they were asked:

### As asked

| # | Question | Recommendation |
|---|---|---|
| 1 | Build the thin chain from picture to wheel command before attention, stereo and the surround picture? | Yes. About two weeks; the experiments on motion compensation can run beside it because they need no board |
| 2 | Baseline of 15 picture sets per second with all four views, leaving about a third of the C7x for side crops and sharper crops? | Yes, until a measurement says otherwise |
| 3 | The rules run on the board in the Python runtime at first, as a supervised process, with the last check in C++ beside them? | Yes for the bench. Ask the keepers of Metis for a compiled runtime before a person sits in the chair |
| 4 | A chair domain for the way on a sidewalk replaces the car's planner there; the road domains stay for the road and its edge? | Yes, as a proposal to the keepers of the road rules |
| 5 | Lock the controller commit that has the 300 ms stop, the brake latch and the stick rules, after its review? | Yes. Nothing is written to a board without a separate yes |
| 6 | Buy a small test kit of near-field sensors (about 100 EUR) and try it in sun, rain and at a kerb? | Yes, see [CH-DES-009](../design/CH-DES-009-near-field-sensing.md) |
