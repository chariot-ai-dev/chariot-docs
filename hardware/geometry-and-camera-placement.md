# Wheelchair geometry and camera placement

**Status:** Measured prototype reference (chair geometry v4). Not a calibration and not an as-built CAD assembly.  
**Source:** the geometry master, [`geometry/chair-geometry.yaml`](https://github.com/chariot-ai-dev/chariot-device/blob/main/geometry/chair-geometry.yaml) in chariot-device, with [its notes](https://github.com/chariot-ai-dev/chariot-device/blob/main/geometry/CHAIR-GEOMETRY.md). This page repeats it; the master wins. The measured values come from tape and caliper photos of the real chair (2026-11-22). They replace the photo estimates of the prototype research of November 2026 (not published).

Stated accuracy of the measured values: X ±0.02 m, Y and Z ±0.01 m. No photo measures X directly; it is solved from several photos. Left/right symmetry is assumed.

## Reference chassis

| Parameter | Value | Evidence |
|---|---:|---|
| Overall length × width × height | 1.000 × 0.640 × 0.960 m | Manufacturer nominal; height is the top of the push bar |
| Outline length | 1.007 m | Measured, rear tyre to footrest tip |
| Seat height | 0.510 m | Nominal |
| Seat width × depth | 0.460 × 0.460 m | Nominal |
| Front caster diameter / radius | 0.2032 / 0.1016 m | Nominal |
| Rear driven wheel diameter / radius | 0.3175 / 0.15875 m | Nominal, not effective rolling radius |
| Rear track | 0.565 m | Measured; one assumption, see below |
| Rear tyre width | 0.060 m | Measured |
| Rear axle to caster swivel axis | 0.630 m | Measured |
| Caster trail | 0.060 m | Measured |
| Wheelbase: rear axle to caster wheel centre, driving forward | 0.570 m | Measured (0.630 − 0.060) |
| Front caster spacing | 0.560 m | Measured |
| Ground clearance | Unknown | Measure |

The track rests on one assumption: in its photo the tape's zero end is out of frame and was taken to lie on the outer face of the right tyre. The nominal width only bounds it from above, at 0.580 m.

Coordinate convention: origin at midpoint of rear driven axle; X forward, Y left, Z up. Nominal base height from flat ground 0.15875 m. Wheel centres rear (0, ±0.2825, 0), front (+0.570, ±0.280, −0.05715) driving forward, metres. Outline −0.159 to +0.848 m in X, ±0.320 m in Y.

**The outline is not a safety envelope.** It has no margin. Casters turned across reach up to ±0.442 m in Y; the joystick, the cameras with their holders and the passenger's feet can also stick out. What stands behind the axle is not measured: the drawing shows no anti-tippers, but a related model (XFGW25-203, identity not confirmed, see the master's notes) has two at the rear. The owner decided the safety limits on 2026-12-29: 0.95 m ahead of the axle, 0.25 m behind, 0.45 m to each side ([source](https://github.com/chariot-ai-dev/chariot-device/blob/main/geometry/safety-limits.yaml)). They are not measured.

## Four camera mounts (points on the tube centrelines, relative to the rear-axle frame)

| Camera | X (m) | Y (m) | Z (m) | Height above ground (m) | Yaw | Pitch | Roll |
|---|---:|---:|---:|---:|---:|---:|---:|
| FL | +0.425 | +0.290 | +0.500 | 0.659 | +25° | −15° | 0° |
| FR | +0.425 | −0.290 | +0.500 | 0.659 | −25° | −15° | 0° |
| RL | −0.005 | +0.210 | +0.700 | 0.859 | +140° | −15° | 0° |
| RR | −0.005 | −0.210 | +0.700 | 0.859 | −140° | −15° | 0° |

**These are mount points, not optical centres.** The holders are being designed; the offset from tube to lens is unknown and counts as zero until then. Each holder also needs room for a camera node and an opening for its microphone ([print list](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/PRINT-LIST.md)). The backrest with the rear cameras moves a little. Yaw, pitch and roll are design decisions, not measurements. Front mounts: front of the armrest loop. Rear mounts: back tube just below the push bar's foam. The former open range of the front X (0.36–0.54 m) is closed at +0.425 m.

Nominal camera lens specification 135° H × 100.7° V, four 1920 × 1080 Ethernet streams at 15 FPS, pitch allowed −15° to −20° historically, roll zero. Reported horizon overlap front 82°, rear 52°, side seams ~18°; simplified geometric sectors from nominal yaw/FOV differ and do not prove physical coverage. Confirm actual camera movement, lens distortion, self-occlusion, close-range blind spots and individual ChArUco calibration.

The [organization profile](https://github.com/chariot-ai-dev/.github/tree/main/profile) shows a conceptual visualization and a drawing of these mount points. The drawing's frame outline is simplified. The concept picture shows two push handles; the real chair has one continuous bar.

## Measurement checklist

- [ ] Actual chair label/model.
- [ ] Offset from each tube to the lens centre, and per-camera yaw/pitch/roll and optical model.
- [ ] Loaded (rolling) rear wheel radius.
- [ ] Rear track directly, with both ends of the tape in the picture.
- [ ] Axle to caster swivel axes and to the footrest tip, directly along X.
- [ ] Anti-tippers: present or not, how far back, how low.
- [ ] Mass and centre of mass, with and without a rider.
- [ ] What stands furthest back and furthest out sideways, and at which height.
- [ ] Tube profiles, mounting retention and folding/armrest clearance.
- [ ] Individual calibration, timing, calibrated FOV, occlusion/overlap at relevant ranges.

## Source-evidence cross-check (2026-12-28, geometry v3; superseded by the measured values above)

[Source review, perception §1 (report C)](../research/README.md#evidence-that-is-not-published) reports that the prototype's geometry file v3 (wc-hardware@b792402) agreed with this page's table of that date, then photo estimates. The prototype's sync_geometry.py generates camingest/config/rig.json and config/rig_sitl.json. HIL/CARLA/placeholder variants disagree; they must not become the geometry master. Camera modules SSC377D + IMX335 with MCL12D2_AF lens; documented runtime RTSP H.264 substream is 640×480, not the earlier research 1920×1080 value. Only FL has provisional real calibration (0.40 px RMS, valid to 56.9° off-axis as reported); cameras 2–4 nominal. Whole-rig extrinsics were synthetic-only. These statements describe reported code/config evidence, not newly verified physical measurements. See [camera design](../design/CH-DES-002-camera-and-perception.md).

## V2 next stage

Use this table as the geometry reference for the [hand-carried camera rig](CH-HW-001-camera-rig-v2.md). Measure the lens offsets and calibrate, resolving axle vs ground frame. No as-built frame or real recording evidence yet; CARLA remains necessary in V1.
