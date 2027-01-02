# Verification criteria and evidence gates

| Control | Value |
|---|---|
| ID / revision | CH-VV-001 / 0.4 · 2027-01-01 |
| Owner / scope | Integration and verification engineering · component migration, host, recorder and future target evidence |
| Status | Proposed acceptance criteria. The evidence table of this revision lists what results rest on. It passes no gate. G3–G5 remain held. Hardware in the loop without motor power is the current step. |

Use this document to decide **what a result demonstrates**. Record a separate result for each case, configuration, stimulus and claim. A component can meet its migration checks while the complete visual chain remains blocked. [Requirements](../requirements/CH-REQ-001-initial-requirements.md) define NFR and budget IDs. [Security](../security/CH-SEC-001-security-architecture.md) and [hazard analysis](../safety/CH-SAF-001-safety-concept.md) define authority and risk controls.

## Select the scope before running

| Project stage and profile | Evidence in scope | Exclusions |
|---|---|---|
| V1 · `v1-control` | Host kinematic or ArduRover SITL control, arbitration and fault cases. Identify the actual composition and any synthetic grid. | No learned vision or physical stop credit |
| V1 · `v1-carla` | CARLA visual chain, actual chair software, SITL and plant feedback. Label truth, replay and learned runs separately. | Car decision stack, truth-only run or stand-alone camera producer cannot establish the complete learned chair loop |
| V2 · `v2-recorder` | Hand-carried camera frame and offline replay with measured geometry, calibration and timing. Apply G0/G1 and G2 only to recording/replay integration. | No traction or closed-loop chair claim. Historical imagery does not establish a V2 session. |
| V3 · `v3-chair` | Future installed hardware. Separate isolated bench/HIL, physical engineering and human-carrying assessments | No operation permission from this document or a software result |

## Test levels for planning and motion

Run these in order. Resolve a regression before advancing. These checks do not award G gates.

| level | purpose | input | measures | Progression criteria and frequency |
|---|---|---|---|---|
| 1. Planner alone | Correct stopping, following and obstacle handling | Lane maps, scripted obstacles | Contacts, smallest gap, manoeuvre sequence, planning time | No contact on every push |
| 2. Decision scenes | Correct choices on sidewalks, ramps and crossings | Small sidewalk scenes with people, cyclists and cars | Waiting, handover, road refusal, consent, safe distance | Identical replay records on every push |
| 3. Trajectories on scenario datasets | Drivable trajectories in many layouts | CommonRoad scenarios, fixed list and version | Goal reached in time, collision, leaving the road, feasibility, planning time | No nightly scenario regression |
| 4. Behaviour in traffic simulation | Rules over whole routes with reacting traffic | SUMO networks and scenario cards | Arrival, collisions, safe-distance violations, route completion | Retain all stored passes nightly |
| 5. Software in the loop | Command path, arbitration, failsafe, chair model | ArduRover SITL | Response to commands, stop on loss of signal | All steps pass before CARLA |
| 6. Full simulation | Perception and the complete stack together | CARLA scenarios | Collisions, clearance, task completion | Meet approved full-stack criteria before release |

Report rear-end contacts separately because replay traffic cannot react. Car-model runs at levels 3 and 4 check shared planning code only. Wheelchair claims need a chair model and sidewalk networks. The separate SUMO street bench runs chair rules with reacting cars under proposed limits. No simulation replaces real-chair verification.

## What the current statements rest on

State of 2027-01-01. **Nothing has driven a real chair.** Code marked * is not published yet. Results marked L are local runs without a published run record.

| Statement | Rests on | Does not show |
|---|---|---|
| One-button joystick rule, hand drive with warnings only, automatic after 2 s * | unit tests and hand drives in the CARLA cockpit | the real stick, whose firmware has the older rule |
| Speed limit of 1.5 m/s * | setting in connector, motion nodes and simulators | the chair's real speed |
| Distances to road, things and people | unit tests and random drawn streets; cockpit * with the simulator's true ground | real sensors, real braking. Assumed are 1.0 m/s² and 0.1 s |
| The chair enters no car road by itself | drawn scenes and one SUMO street | proof: known faults are listed in chariot-intent, `behaviour/ROAD.md` |
| Sharing the way with people * | the cockpit's planner alone, in a simulated hall: arrived in 48 of 48 runs, up to 0.45 persons/m². It drove at nobody. Some people touched it from the side or from behind (L) | the whole chair, see the next row |
| The whole simulated chair in the same kind of hall, with guards and waiting * | arrived in 21 of 24 runs at 0.1 persons/m², 10 of 24 at 0.2, 1 of 24 at 0.3 (L). In dense crowds it mostly stands | real people, whose reactions are assumed |
| Backing up for a person who stands still * | unit tests and the simulated hall | rear cameras, real space behind |
| Parking by touch and word * | rule tests, made places, cockpit. 80 runs with a position error of 1 or 2 cm, one contact (L) | the real position accuracy |
| Lamps and sounds service * | unit tests on a PC. Composed as a process of its own for the Theia supervisor | lamps, sounder, board |
| Camera node frame and lamp logic * | host tests | any chip, cable or clock |
| A 16-bit network with four cameras takes about 40 ms | board measurement of the network alone, median of 200 runs, 2027-01-01 (L) | the whole way from picture to decision, or accuracy |
| Camera pictures over Ethernet | programs tried on a PC with a stand-in for the accelerator (L) | the board |
| Controller image that simulates the chair | builds reproducibly; an older image ran on the board in November 2026 | the released image on the board, motors, brakes |
| Fan control | installed on the board, 2027-01-01 | temperature in a closed box under full load |

## Gate decisions

| Gate | Evidence necessary for a scoped pass | Claims that remain outside it |
|---|---|---|
| G0 · reproducible inputs | VT-01 for the declared scope, pinned inputs, migration record where applicable, reviewed criteria and exact clean build recipe. Report empty or unresolved selections as BLOCKED. | A schema check, fixture or developer override alone cannot qualify a real profile. |
| G1 · component and contract | Reproduce applicable positive and negative cases on the pinned build. Verify actual consumer behavior and record failures, gaps and unsupported features. | No inference about unexercised components or the integrated loop |
| G2 · host integration | G0/G1 for relevant components plus repeatable profile-specific nominal, loss and recovery cases. Show the input, decision and output chain including negative controls. | No physical braking, target timing or installed firmware claim |
| Simulation pre-release | Record pinned sources, checks and known faults in the release note. | No gate credit or board authorization |
| G3 · isolated target bench/HIL | Separate owner-approved plan, qualified isolation and actual board/firmware, reset-domain, parameter, health, timing and fault evidence | Held. No physical movement authority |
| G4 · physical engineering | Separate qualified plan, reviewed physical protections, operating envelope and specific owner authorization. Require measured stopping, holding, stability, electrical and failure results for the tested configuration. | Held. Passenger use excluded |
| G5 · human-carrying/release | Independent safety and applicable regulatory review, intended-use and accessibility evidence, residual-risk disposition and explicit owner decision | Held. Earlier gates confer no automatic release |

Before execution, bind each claim to the applicable tests, variants, thresholds and exclusion rationale. Record **PASS** only when the expected outcome is satisfied with complete, attributable evidence. **FAIL** means an observed violation, even when another check is blocked. **BLOCKED** identifies a missing prerequisite, decision, threshold or observation. **NOT RUN** means no execution. A gate needs all applicable required cases to pass. Retain the individual results and disclose excluded cases. Record whether each result is reported or reproduced, and distinguish source inspection from execution. A missing threshold need not stop observation or unrelated checks. Keep incomplete quantitative claims separate from functional verdicts.

## Simulation pre-release between G2 and G3

The [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim) release note records a PC-only check connecting the MAVLink connector to simulated skid-steer ArduRover. Keep component tests, the separate chair simulation and post-tag work distinct. Rules, motion, perception, map and display have yet to run together. Drawn scenes carry `SIM_TRUTH`. No visual model is fitted. Learned vision and camera-loss handling remain unverified.

No gate is credited. Licence reviews and a reviewed resolution snapshot are pending under ADR-006. G3 requires owner authorization and isolation review. Use the tag as the HIL reference and record the separate firmware `hil` recipe, source and image identities and any deviations. The image is outside this pre-release and contains no motor code.

## Hardware in the loop · current step

The owner set this step on 2027-01-01 and agreed to install the driving software on the BeagleBone AI-64. This is no permission for motor power and no G3 pass.

| Order | What runs | What to record |
|---|---|---|
| 1 | CARLA on the bench PC, in asynchronous mode, sends four camera pictures over Ethernet. Perception runs on the board's accelerators | age at each stage, lost pictures, load, temperature |
| 2 | The `hil` controller image simulates the chair on the R5F, without motor code | start, loop time, link to Linux, behaviour when Linux stops |
| 3 | The driving software as one Theia package. The supervisor starts and watches every process | start, restart, a stopped process, no motion after a restart |
| 4 | Updates over the air from the ground station | VT-12: wrong target, broken package, interrupted update, rollback |

CARLA does not wait for the board. A late answer therefore counts as late. Keep motor power disconnected. VT-04, VT-08, VT-11 and VT-12 give the cases. State of 2027-01-02: step 3 is installed on the board by hand as a signed package; its start and the refusal of three wrong packages were observed there; restart, rollback and cold start were observed only in a virtual copy of the board. Step 1 has timing with replayed pictures (54 ms at 15 sets per second). Steps 2 and 4 have no result on the board. The order of the further work is in [CH-PLN-001](../plan/CH-PLN-001-work-plan-and-milestones.md).

## Verification cases

### VT-01 · Dependency closure and provenance · G0

For each component and selected profile, resolve the exact master commit, source lock, expected resolution snapshot where applicable, pinned sources, generated Bazel resolution, build inputs, toolchain and effective config. Check licensing and secret-history results, old-to-new commit map and a clean build for each migration. Verify target-level direct edges and forbidden reachability, including an allowed two-hop dependency and a forbidden shortcut. Exercise provider conflicts in both orders, missing transitive input, changed cold-cache content, dirty checkout and deterministic regeneration per [ADR-006](../adr/ADR-006-source-lock-schema.md). A valid fixture builds reproducibly. Invalid fixtures are rejected for the expected reason. No promotion of a scoped result to an unresolved full profile.

**First migration slices.** Contracts must retain producer/consumer compatibility or a declared version break with a migration test. Spatial must expose only approved pure library targets to product consumers. Inspect the selected target graph for truth, recorder and CARLA dependencies, including indirect imports. Record build and test outputs at the commit actually selected by the master. See [migration record](../migration/README.md).

### VT-02 · Contract and data validity · G1

Use pinned producer and consumer fixtures for valid and incompatible revisions. Change one condition per case, including dimensions, frame, units, clock epoch, payload/header identity, source mode and calibration. Verify a known transform in both directions and a point off the origin. Require the expected values within declared tolerance on valid input and explicit rejection or invalid state on each incompatible input. Record the consuming decision. Round-tripping a bad convention through matching encoders is insufficient. Verify unknown cells remain unknown in the consuming spatial library.

### VT-03 · Request authorization · G1/G2

In an isolated service fixture, grant a scoped client one action on one chair. Exercise a valid request, wrong chair, unauthorized mode, replay, revoked grant, cancelled queue item, out-of-order delivery, conflicting ID contents and restart into a new session. Observe both request outcome and downstream admission count. For an eligible permitted fixture action, observe the expected effect once and confirm that retrying cannot repeat it. Invalid, stale or revoked work has zero new effects and an attributable denial. A late cancellation must reflect the actual completed or unknown outcome. Confirm that voice content or a display credential cannot issue raw commands. Inspect audit output for unnecessary private data.

### VT-04 · Independent human control on Linux loss · G1/G2, later G3

First complete trace for **CH-REQ-02** → [ADR-002](../adr/ADR-002-independent-human-control.md) → [DES-001](../design/CH-DES-001-vehicle-and-motion-control.md) → IF-09/15/16/19/22 → SEC-04 → H-01/02/05/08 → NFR-01/02/10/13 → E-09. Run each variant in a host model or SITL that actually implements the mechanism. Record unsupported paths as BLOCKED. Never credit a simulated joystick, RF link or remoteproc event as target evidence.

| Stimulus | What to observe | Pass criterion for the modeled scope |
|---|---|---|
| Application stops publishing while connector runs | Last valid application command, fallback and L1 acceptance | Application command loses eligibility by B-01. Identify any connector action separately. |
| Connector disappears without a final message, or RPMsg fails | L1 state clock, last accepted sequence, selected source, output request, heartbeat sources | L1 expires stale application input independently. Continued GCS/radio heartbeat cannot extend it. |
| Linux unavailable with an eligible passenger, then repeat with an eligible helper in a separate case | L1 health, source validity, admission and observed modeled response | The independently eligible path remains available without A72. No unsolicited switch to another source. |
| Linux outage with no eligible human source, then combined radio loss | Source validity, permission and output history | No ineligible source is selected. Expired motion is never reused. Report the modeled fallback and any unresolved physical response separately. |
| Restart, reconnect and deliver a queued old command before a fresh request | Generation, stop state, owner, mode and request trace | Old work rejected, no automatic re-engagement, independent stop retained. A fresh request still passes all normal checks. |
| Shared reset also removes L1 | Reset cause, availability, independent feedback | Report L1 unavailable. No claim of independent control or physical stop. Target protection remains a separate G3/G4 question. |

Repeat with a stop already active, plus independent GCS-only, RC-only and combined loss. Verify the effective failsafe parameters and system IDs, including differences from SITL defaults. Record B-01 last-receipt and withdrawal instants with uncertainty. A surviving connector test cannot answer the complete-silence case. If the R5F itself resets during the intended independent-control scenario, record the lost availability against CH-REQ-02 and investigate the common cause. Do not mask it as a reconnect pass.

### VT-05 · Human authority and stop semantics · G1/G2, later G3/G4

Model simultaneous passenger and helper requests, helper request during active grip, grip invalidation, radio loss, independent video loss, stop coincident with an application request and subsequent stop release. Capture every transition and output. Require at most one effective drive source, no stale carry-over, no command accepted against active inhibition and no restart from stop release alone. Record the separate software request, acknowledgement and available physical state. Mark priority, passenger reclaim, loss during handover and assistance mode verdicts BLOCKED pending R-16/R-19/R-21. Keep independent protective action outside ordinary network admission.

Exercise the one-button rule of CH-REQ-11: button alone, button and stick, stick alone at rest and in assisted drive, release before and after 2 s, release after driving back, and one of the two let go first. Check that hand drive only warns. Also exercise arming with the stick already held, five seconds at rest in assisted drive and separate passenger and radio brake releases. Check that arming, fault clearance and software requests cannot release the brake.

### VT-06 · Localization and synchronization · G1/G2

Begin with a coherent pose and current grid. Independently remove the indoor position source, freeze position while timestamps advance, reset the origin, jump wall time, change epoch, delay one camera and misalign pose and grid. Check the actual consumer for freshness and quality diagnostics, invalidation of the affected guidance request and absence of an implicit substitute mode. Restored data alone cannot reactivate a stale plan. Apply B-02 to matched observations with known timestamp quality. A plausible but undetectable fault remains an open limitation.

### VT-07 · V1 visual chair loop and obstacle evidence · G2

1. Record map, scenario, weather, seed, camera projections, geometry, plant, model, contract, calibration and active configuration. Verify the real data path in the run trace. The CARLA camera adapter must account for the configured projection. A pinhole render relabelled as a fisheye source is incompatible.
2. Follow CARLA observation → ingest → SprMeteor → SPR → WcTraj → WcCtrl → WcArbiter → MavCtrl/MavLink → ArduRover SITL → chair plant → next observation. Require causal IDs at IF-05 through IF-09 and controller/plant response over successive cycles. Record the actual grid producer and consumed layers. Keep truth restricted to the evaluator in a learned case.
3. Hold the same simulated intent through matched clear-path, obstacle, low-obstacle, occluded, dropped-view, stale-grid and unknown-ground cases. Compare learned input with an explicitly labelled synthetic control. Log effective grid-stop configuration, consumer branch, reason, trajectory, accepted request and plant response.
4. Adjudicate separately **loop continuity**, **use of learned evidence**, **unknown-data handling** and **protective response**. Require a trace through every hop for continuity, causal consumption for learned-use credit and no unknown-as-clear classification. A bypass, disabled consumer or truth substitution cannot support a learned constraint claim. A protective pass requires the approved response and timing envelope, including false-intervention criteria. A missing policy blocks that claim. No result here establishes physical stopping.

**Camera loss in a host fixture.** Drop each view in turn, freeze a connected stream, lose all views and restore them. Record per-view validity, loss time, coverage, mode, displayed reason, motion request and controller response. Check for one defensive transition on single loss, no stale clearance, a stop request on total loss and no restart on the first returning frame. Log two- and three-view cases separately. Mark unresolved policy and timing claims BLOCKED under [CH-SAF-001](../safety/CH-SAF-001-safety-concept.md). Synthetic transitions give no learned, hardware or physical stop evidence.

**People, parking and backwards.** Test a person who gives way, one who does not, one who stands still and one who walks into the chair. Record contacts, smallest distance, time standing and hand-overs, for the whole chair and not only its planner. Test parking with a position error, a consent that lapses, a stop during the manoeuvre and a person in the way. Test backing up with a person, a kerb and unseen ground behind.

Test mapped and missing car-road edges, lights, kerb ramps, unknown ground, driveways and cycle paths. Check the swept limits, stop location, explanation, human crossing with a car approaching, warning without automatic control and deliberate restart beyond the road.

### VT-08 · Model compatibility and parity · G1/G2, target claims at G3

Exercise known aligned and deliberately mismatched input view, model digest, class/bin mapping, calibration, backend and artifact provenance. Incompatible pairs must be refused before use. Compare outputs on the same recorded inputs against declared numeric and semantic tolerances, including unknown and boundary classes. Report per-backend differences and downstream decision changes. A CPU result cannot earn target TIDL credit. Pin the runtime origin, ABI and provider. Missing parity threshold or backend blocks that comparison.

### VT-09 · V2 recording and replay · G1/G2

For an authorized camera-only session, bind four camera identities to the measured [rig](../hardware/CH-HW-001-camera-rig-v2.md), geometry, calibration, timestamps, clock mapping, capture settings and content hashes. Record consent, access and data-use scope. Account for all per-view gaps, skew, resets and unusable intervals. Replay a synchronized segment and an intentionally incomplete copy. Require correct association of all views, unchanged hashes on originals, visible invalidation of unusable intervals and reproducible replay within declared tolerances. Apply B-02. A missing session blocks real-data credit. A synthetic fixture may still validate the importer.

### VT-10 · Display, privacy and intent loss · G1/G2

Use two clients with disjoint subscriptions and a separate simulated Nina identity. Test frozen video with a healthy transport, delayed overlay, revoked subscriber, lost phone, lost cloud, unavailable VTX and ambiguous goal. Observe delivered frames per client and the visible state. Require zero unauthorized streams. Mark stale coverage and unknown results explicitly. Show cancellation status and verify that reconnect produces no new motion. For lamps and sounds test a lost source, a lost link, a restart without a horn sound, and that driving does not change when the service stops. Check source and loss indication under B-04 and revocation enforcement under B-06. Record accessible comprehension as a separate user-evaluation gap.

### VT-11 · Resource contention and supervision · G1/G2, target claims at G3

Compare the nominal workload with simultaneous camera ingest, inference, planning, HMI, recording and diagnostics. Model a slow subscriber, unresponsive producer with live heartbeat, saturated log sink and missing backend. Capture B-03/05/06 and queue high-water marks, drops and recovery. Each backlog is bounded and losses observable. Critical consumers reject invalid inputs and indicate degraded service. A missed hard deadline fails its timing claim even when fault handling works. Distinguish host load from deployed board performance.

### VT-12 · Maintenance and recovery · G1/G2 fixture, target claims at G3

In an isolated update model, present an approved coherent set and then a wrong target, corrupted artifact, unauthorized change, interrupted activation and disallowed rollback. Confirm active identity, motion inhibition and outcome at each transition. Reject unsafe mutations before activation. Recovery selects a verified compatible set or remains inhibited with a recorded fault. Require fresh authorization after recovery. No test here installs an image on a chair.

### VT-13 · Independent protection and physical hazards · G3–G5 held

Review the actual chair, load limits, mounting and transfer clearance, power/brake compatibility, shared failure modes, protection design and independent state sensing. For each H-02/04/06/08/10/13/14/15 claim require a qualified protocol with operating envelope, acceptance limits, independent measurements, responsible personnel, abort criteria and explicit authorization. Evidence must distinguish output inhibition, speed, braking, stability and continued holding under relevant conditions. Software acknowledgements alone cannot close these hazards. No physical procedure or approval is issued here.

## Evidence record and feedback

For each case publish the following in the owning test system. Link immutable artifacts and digests, keeping private logs under controlled access.

| Record | Required contents |
|---|---|
| Identity | Run ID, date, producer, case and stimulus, claim, requirement, hazard, security and register IDs, profile, gate, execution environment and reported/reproduced status |
| Reproduction | Exact source revisions, master and lock digest, resolution snapshot, effective configuration and overrides, test revision/command, target and actual firmware if applicable, model, calibration, geometry, input hashes, scenario and seed |
| Observations | Precondition, expected result and tolerance revision, timeline, clock mapping and error, selected authority, events, actual output, independent observations and limitations |
| Disposition | PASS, FAIL, BLOCKED or NOT RUN per claim, reason, applicable exclusions, trace/log digest, defect or decision link, accountable component and rerun scope |

Report contradictions against the relevant requirement and exact implementation revision in the [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues) or the owning component repository. Keep the failing trace and reference the corrected run. Changes to a lock, configuration, contract or requirement require an impact check and repeat of affected cases. Never sum results across incompatible profiles.

## Existing evidence assignments

Preserve the E-01 through E-09 task identifiers. Historical reports E1, E2 and E3 are source material for these tasks. Each task still needs a scoped result.

| Task | Linked review items | Deliverable |
|---|---|---|
| E-01 Exact checkout survey | R-05/08/11/20 | Full source SHAs/submodule closure incl. Theia, firmware forks/patch equivalence and carla_ws dependencies. Exact variants, clean checkout and license/artifact plan |
| E-02 Reproduce V1 control/authority | R-03/04/08/16/19 | WcCore/WcGrid/MavCtrl tests, WcRig SITL, Accept5/WcGrid. Effective config, exact source-specific RC/GCS/both loss, restart and authority simulation. No final takeover choice |
| E-03 Interface and coverage | R-03/04/06/09/15 | Schema/time/frame/pose checks, effective IF-05→09 learned camera-derived grid consumption vs SCENE. Test stale/lost/occluded camera and obstacle while intent persists. Unknown semantics |
| E-04 Model/compute/target artifacts | R-05/06/07/17 | Model/view/bin/class/license/checksum, export and CPU/CUDA/TIDL comparative evidence including output parity, SDK. Recorded board timing or absent. Integrated resource budget |
| E-05 Hardware/V2 inventory | R-01/02/03/06/15/21 | Actual labels/geometry/recording readiness, V2 frame design/calibration/record plan, schematic revisions and VTX/stop candidates. No electrical changes |
| E-06 V1 visual and control variants | R-08/09/10/20 | Pinned CARLA perception/SimTick, truth vs learned, exact WC/SITL path vs car stack, EGG status and real/replay gap. Cannot replace visual loop with truth-only |
| E-07 Target deployment plan | R-05/12/17 | Exact already-existing ELF/hash/build config, lockstep/source/params, compatible target rig, health and RDS/TIPC, recovery. No flash/motion without authorization |
| E-08 Phone/Nina and security model | R-12/13/16/18/19/21/22 | Actual mobile/Metis interface capabilities, scoped identity/session/loss/cancel/status proposal, role and takeover alternatives for owner review, independent display privacy/load. No implementation choice assumed |
| E-09 Independent control on Linux loss | CH-REQ-02, R-03/16 | Existing code/config and isolated host simulation of source expiry vs eligible independent human paths, app restart/no re-arm. Record actual board evidence only if already available. Later qualified target test separate |

[Review register](../architecture/CH-ARC-003-review-register.md) · [Interface register](../interfaces/CH-IF-001-interface-baseline.md) · [Workbench](../design/CH-DES-006-workbench-and-simulation.md) · [ADR-003](../adr/ADR-003-verification-stages-and-carla.md)
