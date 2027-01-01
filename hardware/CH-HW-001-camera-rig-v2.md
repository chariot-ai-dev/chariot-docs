# V2 hand-carried camera rig — near-term design brief

| Control | Value |
|---|---|
| ID / revision | CH-HW-001 / 0.2 |
| Status | Proposed design task; not a measured assembly or manufacturing release |
| Owner / scope | Chariot engineering / camera-only frame and real recordings |
| Date | 2027-01-01 |

Owner direction: design the camera frame in the next days; no real recordings exist yet. V2 reproduces the chair camera geometry without motors or complete chair board/traction. Its results support calibration, model/training data and surround replay, not closed-loop motion or real stop performance. CARLA visual V1 remains necessary meanwhile.

## Geometry and equipment baseline

Reuse the [measured geometry v4](geometry-and-camera-placement.md) as the **reference**, not calibrated CAD. Mount points on the tubes: FL/FR (0.425, ±0.290, 0.500) m, rear pair (−0.005, ±0.210, 0.700) m in the axle-height geometry frame, or 0.659/0.859 m above flat ground; front yaw ±25°, rear ±140°, pitch −15°, roll 0°. These are not lens centres: the holders are being designed and the offset from tube to lens is unknown. The ground-frame origin differs from the axle frame. These values supersede the photo estimates of revision 0.1. Four Ethernet fisheyes with reported SSC377D/IMX335/MCL12D2_AF and ~135×100.7° FOV are the configuration reference; exact modules and lenses to verify. Actual 640×480 H.264 RTSP substream differs from prior desired resolution. Confirm whether higher-resolution recordings are needed, supported and sustainable with measured stream/encoding options. No newly selected structural material, power component, dimensions beyond existing reference or fabrication instructions.

## Deliverables and checklist

- [ ] Owner-approved geometry and purpose, measured donor chair if available, defined axle and ground reference transform; list uncertain dimensions.
- [ ] Physical frame CAD/drawing with adjustable mount positions, rigid retention, cable/handling and mounting/measurement provisions; confirm portability and stable handling. Do not treat generated profile visualization as CAD.
- [ ] Exact camera/lens IDs, brackets, recorder/storage, switch and independently reviewed low-power supply/budget, safe handling; no motor/traction pack needed.
- [ ] Per-camera intrinsic calibration and valid optical range, whole-rig extrinsics and independent measured positions; version calibration and frame ID.
- [ ] Timestamp source, per-stream sequence, frame/pose association and time quality; exposure vs receipt measured; no synchronization claim from approximate receive times.
- [ ] Recording format: four separate original video streams, metadata, session/rig/calibration/model-view IDs, time source, geometry and consent/provenance; scene labels, missing/corrupt frame and drop bookkeeping. Preserve raw capture and derived views separately.
- [ ] Representative recording plan for indoor/outdoor candidate scenes, kerbs/steps/doorways, occlusion/lighting/near-field, without unsafe physical testing; obtain privacy/consent and training-data rights.
- [ ] Offline validation/replay path and coverage/quality/label checks; network-view 100° preprocessing and model artifact mapping. No claim camera observations alone guarantee clearance.

## Acceptance scope

A frame design review authorizes no chair motion. V2 evidence targets capture/calibration/replay, measured geometry, real data/annotation and model/domain comparison; no physical braking/closed-loop evidence. See [CH-VV-001](../verification/CH-VV-001-verification-strategy.md), [CH-DES-002](../design/CH-DES-002-camera-and-perception.md) and R-06/07/09/10/20. Owner and development to confirm actual parts and recording readiness; exact CAD, BOM and acceptance thresholds follow measurements. CAD and print files go to [chariot-hardware](https://github.com/chariot-ai-dev/chariot-hardware). Use the same camera holders as the chair, with room for the camera node and its microphone.

## E2 readiness findings (read-only)

[Source review E2 §3](../research/README.md#evidence-that-is-not-published) found a prior tabletop test frame description, no hand-carried frame CAD/BOM or portable power/recorder; no real four-camera rig recording session. Historical record_rig.sh stamps mkv files using receiver wall clock, not exposure; camera NTP/RTCP quality open. Front camera IMUs are reported, reader outputs statistics only (no synchronized file recorder); camera-IMU calibration and real recording→100° network-view index tooling absent. Add explicit timestamp/IMU logger (if IMUs included), calibration and derived dataset conversion tasks. The provisional FL calibration is not whole-rig confirmation. No proposed calibration thresholds accepted yet.
