# Spatial representation, terrain memory and range design

| Control | Value |
|---|---|
| ID / revision | CH-DES-003 / 0.1-r3 · 2027-01-01 |
| Owner / scope | Chariot engineering / SPR contract and fusion |
| Status | Proposed, 2027-01-01 |

## Purpose and contract

SPR is the shared spatial representation between perception, motion planning and visualization. It is not intrinsically a safety occupancy proof. Preserve source/pose/time, profile, observed status, semantic class, height and uncertainty. A fresh grid cell can be observed but not safe; unseen, missing or invalid layers are not free space.

Proposed WC profile uses 160×160 cells at 0.10 m with six layers described in [camera/perception design](CH-DES-002-camera-and-perception.md), with only semantic/depth-gated evidence. SPR header travels on TIPC and payload over RDS; metadata includes layer definitions and grid geometry. Producer and consumer must match frame/header identity, dimensions/stride, profile, source (PERCEPTION vs SIM_TRUTH), transform and timestamp domain. Reject unknown schema/invalid data; do not make stale payload appear new.

| Layer/evidence | WC convention under review | Target interpretation proposal |
|---|---|---|
| OBSERVED | 0 seen, 255 unseen | Unknown is distinct from observed-clear; validity and occlusion retained |
| CLASS | 13 classes mapped to SprClass | Version mapping; ambiguity and terrain class behavior explicit |
| CLASS_CONF | depth-gate ×255, not class probability | Rename/define metric; calibrated certainty separate |
| HEIGHT_BAND | bit for winning band | Ground-only obstacle mismatch with grid_stop must be corrected and validated |
| ELEVATION_CONF / STEP | 0 / unknown -128 | Unknown, not flat or step-free |
| Objects/range/terrain | Separate optional experimental paths | Track source, age/uncertainty; never infer unobstructed space from missing tracks |

## Terrain and range pipeline

[chariot-spatial](https://github.com/chariot-ai-dev/chariot-spatial) contains SPR wire, frame pairing, cadence, grid and range checks plus terrain memory and packet mapping. Supply finite camera poses explicitly. There is no default rig. The terrain node, odometry history and stereo integration remain open.

The post-tag `objects3d` reference estimates static side objects from masks and odometry outside the build. The proposed semantic world combines front and rear detections with stereo range, intersects side masks across posed views into 3D boxes, tracks objects and updates probabilities by Bayesian inference. It also holds user preferences and navigation methods. Derive a navigation cost map from these layers.

The grid's distances reach the rules as words: `ok`, `close`, `too_close`, `critical`, for each side and for road, thing and person. The numbers stand in one table of the host, not in a rule. Unknown ground counts as road.

Open: no adapter feeds the grid, kerbs or position error to the rules. The grid names no step under 0.10 m, while the chair may take only 20 mm by itself. Until then only a drawn map can clear the ground. What hangs over the way is known only as a band from 1.20 to 2.20 m, so a branch at 1.75 m stops the chair as well.

Terrain memory should expose observation time, pose/interpolation validity, uncertainty, stale timeout, invalidation on localization jump/calibration change and memory bounds. Preserve unknown and distinguish static terrain from moving object evidence. Do not fuse incompatible clocks or claim memory as current camera observation.

## Proposed consumer boundaries

Before perception, motion or HMI uses SPR, close the header gaps for frame ID, clock source, epoch and calibration identity. Specify handling of unknown enum values. Test incompatible inputs at each consumer. Round trips alone cannot establish compatibility. Motion owns clearance decisions. The display must preserve validity and cannot authorize motion.

## Verification

Unit contract/ABI and shape checks; frame/time/pose interpolation and discontinuity tests; stale/unknown/missing stream, occlusion, moving objects, steps, low obstacles and source mixing cards; comparative unfused/fused results on aligned simulated and recorded real data; chair-specific acceptance gates. Open items remain under R-04/06/08/09.
