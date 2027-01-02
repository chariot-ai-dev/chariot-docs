# Architecture and design review register

| Control | Value |
|---|---|
| ID / revision | CH-ARC-003 / 0.1-r2 |
| Status | Changes incorporated for review; v0.1 not accepted |
| Owner / scope | Chariot engineering / owner decisions, source evidence, document review |
| Date | 2027-01-01 |

This is the single register of the architecture review. It combines a source review, a review of R-01–22, a document review and the owner's clarification, all of 2026-12-28 and not public. New discussion goes to the [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues). Latest owner direction supersedes CARLA-free interpretation. Priority P0 blocks affected physical-motion qualification; P1 blocks representative integration; P2 evolution. **Every row remains open** for evidence and/or decisions; an owner-confirmed direction or documentation correction is not a verified requirement.

| ID | Priority | Status / disposition | Document(s) | Evidence / closure condition |
|---|---|---|---|---|
| R-01 | P0 | Direction confirmed: passenger-directed manual, directional/destination assistance, human helper; ODD open | CH-SYS-001, CH-REQ-001 | Owner-reviewed ODD/load/environment, user roles and interaction; actual chair label |
| R-02 | P0 | Open: traction, braking, pack, independent stop; driver NOT READY | CH-DES-005, BOM, CH-SAF-001 | Actual nameplates, pack/BMS, reviewed compatibility, stop and physical qualification |
| R-03 | P0 | Independent human control on Linux loss directed; arbitration/takeover/failsafe pending security. Software stop ≠ physical state | CH-ARC-001, CH-DES-001, CH-IF-001, CH-SEC-001 | Actual R5F firmware/config, RC/GCS/both loss matrix, restart, source expiry and eligible independent control verified |
| R-04 | P0 | Open blocker: grid_stop defaults off; WcGridRig SCENE only; ground-band mismatch, unknown/stale coverage | CH-DES-001/002/003, CH-SAF-001 | Trace effective IF-05→09 camera path, obstacle while input persists, coverage/fault cases, unknown/step semantics and independent safety review |
| R-05 | P1 | AI-64 target rig absent, ArduRover source identity checked; exact deployed image open | CH-DEP-001, CH-ARC-002 | Full source/toolchain/ELF hashes and actual board identity, TIPC/RDS/RPMsg, health/latency smoke evidence |
| R-06 | P1 | Near-term V2 rig design; chair and camera mount points measured (geometry v4, 2026-12-29), lens offsets unknown; clock/frame conflicts open | CH-HW-001, geometry, CH-IF-001, CH-DES-002 | Lens offsets and remaining measurements, four intrinsics/extrinsics/clock/coverage, common pose transforms, rig revisions |
| R-07 | P1 | 100° model vs 137° older artifact; TIDL not integrated | CH-DES-002 | Model/view/preprocess/classes/bin hashes, licenses, parity, board backend/end-to-end timing |
| R-08 | P1 | CARLA retained for visual V1; chair planner and car planner differ; reuse candidate | CH-DES-001/006, CH-ARC-002 | Exact pins/compositions, chair-specific cards, verify WC path; decouple reusable control libs from sim workspace |
| R-09 | P1 | Terrain/range/step experimental; time/pose/unknown open | CH-DES-003 | Aligned V1/V2 evidence, fusion/uncertainty, original research, WC integration |
| R-10 | P1 | EGG display-only: V1 CARLA visual, then V2 recordings; target stream/replay gap | CH-DES-004/007 | Source/time/occlusion/stale tests, client privacy/load, no clearance claim |
| R-11 | P1 | Lock, exact dependency closure and repo partition open; retain CARLA; selective extraction subject to review | CH-ARC-002, migration | Full SHA graph, Bazel lock resolution, ORT pin, move integration rigs to master, licenses, secret scan and approved history policy |
| R-12 | P0/P1 | **Security-first**: authority model P0; transport/deployment P1 | CH-SEC-001, CH-IF-001, CH-DEP-001 | Role/session/identity/revocation/replay/loss model before R-16/19; threat review, scoped signing/access/rollback tests |
| R-13 | P1 | Nina on personal phone selected, adapter/skills/UX not implemented | CH-DES-007, CH-SYS-001 | Actual Metis-wheelchair and Nina mobile capability contracts; no direct actuation |
| R-14 | P2 | Archive completeness open; no historical CARLA deletion | research | Recover original TERRAIN-MEMORY, SEMANTIC-PLAN and attachments with provenance |
| R-15 | P0 | Localization / ego-motion explicitly named; indoor GUIDED position constraint | CH-ARC-001, CH-DES-001, CH-IF-001 | Confirm actual encoders/GNSS, EKF behavior indoors, quality/pose and candidate odometry |
| R-16 | P0 | Two human authorities direct to L1; **deferred until security model** | CH-SEC-001, CH-DES-001, CH-SAF-001 | Owner-reviewed takeover while grip held, lost-helper behavior and passenger reclaim; verify actual transitions |
| R-17 | P1 | TDA4VM workload allocation/budget open | CH-DEP-001, CH-DES-002/004 | Measure CPU/DSP/thermal/queue latency under concurrency; no assumed offload |
| R-18 | P1 | Phone display independent of Nina confirmed, transport/identity/staleness open | CH-DES-004/007, CH-IF-001, CH-SEC-001 | Pairing/authorization, per-client load and routing, stale/lost indication, no motion authority |
| R-19 | P0/P1 | Assisted steering realization deferred until security/authority review; no ASSISTED state established | CH-DES-001, CH-SEC-001, CH-IF-001 | Decide advisory vs L1 limitation vs Linux/GUIDED; pose prerequisites, independence/degradation and command admission |
| R-20 | P1 | **V1 CARLA-backed perception SITL retained**, kinematic/control-only distinct; V2 rig; V3 eventual prototype | CH-DES-006, CH-DEP-001, CH-VV-001 | Reproducible CARLA perception/actual WC loop, source labels and identical scope; separate test gates, no physical motion claims |
| R-21 | P1 | Independent ELRS + VTX helper concept; hardware selection/independence still open | CH-DES-005, BOM, CH-SEC-001 | Actual VTX camera/source, power/fault independence, link and loss evidence |
| R-22 | P1 (authority P0) | Nina selected on phone; proposed capability-specific integration, no established plugin or direct actuation | CH-DES-007, CH-SEC-001, CH-IF-001 | Pin versions/actual handset, mobile extension and scoped intent interface, status/expiry/cancel, privacy/license and loss tests |

## News up to 2027-01-01

No row is closed.

| Rows | News |
|---|---|
| R-02, R-21 | Parts on hand, to buy and open are listed in [chariot-hardware](https://github.com/chariot-ai-dev/chariot-hardware). Motor driver still open |
| R-03, R-16, R-19 | One-button rule replaces the squeeze (owner, 2026-12-31). By hand the system only warns (2027-01-01). Not decided for a person in the real chair |
| R-04, R-09 | Room beside the chair reaches the rules as words. No adapter feeds the grid yet. Cameras alone have not been shown to see a kerb going down in time |
| R-05, R-07, R-17 | Network timing measured on the board. Hardware in the loop is the current step |
| R-06 | Camera cables and nodes decided in outline. Holders and lens offsets open |
| R-08, R-20 | CARLA cockpit and crowd hall run with a stand-in planner |
| R-11 | Foreign sources are pinned in chariot-third-party. They are not in the master's lock yet |
| R-13, R-22 | The rules take a list of intents. The link to Nina is open |
| R-15 | Probably no wheel sensors. Fusion of cameras, GPS, map and IMUs is the direction |

## News of 2027-01-02

The [architecture review CH-ARC-004](CH-ARC-004-architecture-review-2027-01.md) adds findings to these rows. No row is closed.

| Rows | News |
|---|---|
| R-03 | The stop on loss of Linux within 300 ms, with the brake, is in a controller commit that is not the locked one (D-3) |
| R-04 | As packaged, perception cannot stop the chair; no code turns the network's output into a map (D-2, P-1) |
| R-05 | The driving package is installed on the board under the supervisor as a signed package; rollback tried in a virtual copy of the board |
| R-06 | Two clocks that cannot be matched; one lens of four measured (P-2, P-10) |
| R-07, R-17 | Whole way 54 ms at 15 picture sets per second, C7x 61 % busy; 89 % at 20 (P-7) |
| R-08 | No product planner; five values for braking in five programs (D-1, D-6) |
| R-09 | Near-field proposal [CH-DES-009](../design/CH-DES-009-near-field-sensing.md); no sensor shown for a 20 mm step |
| R-13, R-22 | Three of seven rule domains are outside the composition; no fact has a producer outside simulation (B-1, B-4) |
| R-15 | Pose history in an odometry frame proposed; speed indoors is the main risk ([CH-DES-008](../design/CH-DES-008-attention-range-and-motion.md)) |

## Review sequence and disposition

1. **Security / safety and system use:** R-01/02/03/04/12/15/16/19, security model before authority policy. This is not an implementation freeze for other studies.
2. **Near-term V1 and V2:** R-05/06/07/08/09/10/17/20 and V2 rig specification. Verification stages are distinct from evidence gates (CH-VV-001).
3. **Interfaces and integration:** R-11/13/18/21/22; pin platform/repository graph and phone capability. R-14 research hygiene remains incremental.
4. Evidence requests E-01 onward in CH-VV-001. Development provides source/build/test evidence; a reviewer checks docs/structure; owner approves decisions. Record dispositions by stable ID; do not close a row for text alone.

## Follow-up evidence received

[Source reviews E1 and E2](../research/README.md#evidence-that-is-not-published) arrived during this revision. E1 supports R-03/05/11/15/16/19/21 with source and historical firmware evidence; current board image/params, remoteproc shutdown and board authority tests still open. E2 supports R-04/06/07/08/10/11/13/18/20/22: no full WC/CARLA visual loop found, V2 frame/recording/logger gaps, Nina pinned API differs from main and Metis lacks integrated authenticated chair transport. No rows closed. See linked subsystem documents for updated consequences.

The review revision documents owner-confirmed scope, reported evidence, proposals and open choices. No tests run for this revision, no merge/physical motion authorized.
