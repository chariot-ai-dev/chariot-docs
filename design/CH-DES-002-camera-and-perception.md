# Camera and perception design

| Control | Value |
|---|---|
| ID / revision | CH-DES-002 / 0.1-r3 · 2027-01-01 |
| Owner / scope | Chariot engineering / imaging, inference, SPR publication |
| Status | Proposed, 2027-01-01; source evidence is unqualified |

[chariot-perception](https://github.com/chariot-ai-dev/chariot-perception) includes raw UDP ingest, rectification, RDS views, per-camera health, calibration tools and live capture using the contracts schema. RTSP is outside this build. **No visual model is fitted.** SprMeteor has no inference runtime and publishes no frame. SprScene supplies drawn boxes marked `SIM_TRUTH`.

**Board timing.** On the BeagleBone AI-64 a 16-bit network with four camera pictures takes about 40 ms (2027-01-01). That is the network alone. With receiving and preparing, the whole way took 54 ms at 15 picture sets per second and 60 ms at 20, with pictures replayed from CARLA (2027-01-02). Publishing to a map is not in it, because that step does not exist yet. The current step sends CARLA pictures over Ethernet to the board and measures the whole way: [CH-VV-001](../verification/CH-VV-001-verification-strategy.md).

**Camera nodes (planned).** A small controller beside each camera carries an IMU, a microphone and lamps. It is not connected to the camera. Linux reads it over an SPI port of its own. The time between a picture and an IMU sample is unknown until calibrated. The rear cameras sit on the backrest, which moves a little. Correcting this with an IMU is an untested idea.

**Kerbs.** The cameras only need to detect a kerb. Its height must come from other sensors. A kerb of unknown height blocks self-driving.

## Proposed architecture and data path

**Superseded in part.** The diagram below shows two boxes that are in no build: RTSP with decoding, and the lift from the network's output to the grid. The network under test has three outputs per cell (class, distance bin, use of the ground), not two. The target data path is in [CH-DES-008](CH-DES-008-attention-range-and-motion.md); the findings are P-1 to P-15 of [CH-ARC-004](../architecture/CH-ARC-004-architecture-review-2027-01.md).

```mermaid
flowchart LR
  C["FL / FR / RL / RR<br/>IP fisheye"] --> D["CamSource: RTSP and decode"]
  D --> R["CamCtrl: calibrated view remap<br/>latest frame + health"]
  R -->|"RDS RGB + timestamp"| M["SprMeteor: 4-view student<br/>sem + depth logits"]
  M --> L["C++ depth-gated lift"]
  L --> S["SPR WC grid + header"]
  R -.-> ST["Stereo / raw views (research)"]
  S --> W["WcTraj (grid_stop optional)"]
  S -.-> T["Terrain fusion (future integration)"]
  R -.-> V["Surround display (target)"]
```

Verify the four camera and lens identities, clocks, stream settings and capture cadence against the [BOM](../hardware/BOM.md).

## Geometry and calibration

The geometry master is [`geometry/chair-geometry.yaml`](https://github.com/chariot-ai-dev/chariot-device/blob/main/geometry/chair-geometry.yaml) v4 in chariot-device. Simulation retains an older mount while the holders are redesigned.

[Geometry table](../hardware/geometry-and-camera-placement.md) describes the rear-axle FLU frame, and the measured camera mount points; the offset from each mount point to the lens centre is unknown. CARLA-specific alternative and placeholder rigs cannot silently overwrite the master. Proposed control: retain one versioned machine-readable measured geometry and calibration bundle, generated outputs stamped with it. Record camera serial/lens, image size, individual distortion model, validity range, extrinsics, time offsets and mounting revision.

Only FL has a reported provisional measured intrinsics fit (0.40 px RMS, valid 56.9° off-axis); the other three borrow its values. Synthetic rig fitting is not real calibration. Use ChArUco/checkerboard intrinsics and whole-rig extrinsics with floor/closure checks, then verify actual lens edges, occlusions from rider/frame, overlap and near-field coverage. Camera-IMU calibration is missing. Lens FOV is not proof of obstacle observability.

## Ingestion and timing

Record acquisition and receipt time separately. Check age, clock alignment and loss for each view before fusion. Reject stale data even on a connected stream.

## Model lineage and artifact contract

| Stage | Candidate design | Review decision |
|---|---|---|
| Teacher | Frozen DINOv3 ViT-S/16 or B/16, DPT-lite, 13 semantic classes, 33 depth bins for chair; wider road variants | Training labels/data rights and teacher revision |
| Student | METEOR image branch with MobileNetV2, s8/16/32 backbone and FPN-lite | Select exact model artifact, matching data/view and license |
| Input | Float32 [4,3,288,384] with external ImageNet normalization; pinhole HFOV 100°, fx/fy ~161.1 | Pin preprocessing, channel order, image layout, calibration and view ID |
| Outputs | sem [4,13,36,48], depth [4,33,36,48], logits at stride 8 | Version class IDs, bin edges and units with contract; no silent remapping |
| Export | ONNX opset 11, PTQ/QAT and TI TIDL emulation | Pin model/checksum, quantization and TI SDK; parity and end-to-end board evidence |
| Runtime | None fitted in the product. TIDL on the C7x is under test on the board | Baseline CPU fit, fail/recovery policy; add reviewed TIDL backend after reproducible comparison |

Bind depth scale to the exact network view. Measure end-to-end time from decode through publication and consumption.

## SPR production

The proposed WC output preserves each contributing view’s age. Keep unknown steps distinct from flat ground and depth gates distinct from class probabilities. See the [layer contract](CH-DES-003-spatial-representation.md).

## V1/V2 integration and verification

- V1 retains CARLA visual perception and labeled simulated truth/learned paths. V2 hand-carried frame is the first planned real recording source; see [CH-HW-001](../hardware/CH-HW-001-camera-rig-v2.md). Recorded individual calibration does not establish real chair video data. Validate all camera intrinsics/extrinsics/clock source and coverage; prove per-camera fault and recovery visibility.
- Match model version and network view; run reproducible FP32/quantized parity, representative real-chair domain cards and uncertainty analysis.
- Validate RDS chunk/header matching, overrun and configured mempool bounds; real target latency under concurrent load, no processed stale data masquerading as fresh.
- Compare C++ lift to reference; test obstacle/unknown integration with WcTraj, step/kerb/occlusion cases. Trace IF-05 through IF-09 under coverage loss and continued steering intent.
- Verify HIL synthetic camera deformation separately; test RTSP recovery in isolated host/board rig.
- R-04/06/07/09 in [review register](../architecture/CH-ARC-003-review-register.md).
