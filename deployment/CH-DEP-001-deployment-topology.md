# Deployment topology, execution variants and delivery

| Control | Value |
|---|---|
| ID / revision | CH-DEP-001 / 0.1-r2 |
| Owner / scope | Chariot engineering / target and verification environments |
| Status | Proposed, 2027-01-01 |

## Target physical allocation

```mermaid
flowchart TD
  C["4× Ethernet cameras"] --> SW["5-port gigabit switch"] --> A72
  subgraph Device["BeagleBone AI-64 / TI TDA4VM"]
    A72["A72 x2: Linux / Theia<br/>CamIngest, Meteor, WcDrive, MavLink"]
    DSP["C7x + MMA: TIDL acceleration candidate"]
    R5["MAIN R5FSS1 lockstep: Zephyr + ArduRover"]
    Other["C66x / MAIN R5FSS0: TI vision_apps"]
    A72 <-->|"RPMsg / MAVLink2"| R5
    A72 -.-> DSP
    DSP --- Other
  end
  J["Passenger joystick / vehicle sensors"] --> R5
  H["Remote human helper"] -->|"ELRS"| R5
  VTX["Independent VTX camera/video concept"] --> H
  R5 --> P["Unqualified traction/brake boundary"]
  subgraph Phone["Personal phone"]
    N["Nina intent"]
    UI["Independent remote display"]
  end
  N -.->|"Scoped semantic service"| A72
  A72 -.->|"Display stream"| UI
```

Prototype report identifies Debian 13.5, kernel 6.12.57-ti-arm64-r64 and eMMC on A72; verify actual image/board revision. MAIN R5FSS1 lockstep main_r5f1_0 (mcu3_0/1) running Zephyr 4.5 / ArduRover firmware bench; TI vision_apps rebuilt leaving this cluster to Zephyr. C7x/MMA TIDL candidate, C66x and R5FSS0 reserved for vision. Linux does not own real-time header pins. Partition memory, overlays, interrupt/routing, firmware and boot ownership are revision-coupled; recover exact repeatable setup from source. On-board Theia rig still absent. Reported board firmware/restart/RPMsg measurements do not prove complete device runtime. No SK-TDA4VM HIL role supported by code.

## Board on 2027-01-01

| Item | State |
|---|---|
| System | Debian 13 with TI's vision firmware. Runs on the bench |
| Kernel | fixed version, because TI's firmware and a patched module depend on it. Automatic updates are off |
| R5FSS1 | an older image that simulates the chair, without motor code |
| Accelerator | a 16-bit network with four cameras: about 40 ms, the network alone |
| Fan | 5 V, kernel control: always slow, faster at 50, 60, 70 and 80 °C. The overlay is not published yet |
| Overlays | the boot loader takes three, all in use. New ones must be merged |
| Driving software | not installed yet |

## Next: driving software as one package

The owner agreed on 2027-01-01 to install the driving software on the board. It comes as one Theia package. The supervisor starts and watches every process. Updates over the air from the ground station follow.

| Step | Open |
|---|---|
| Composition in the master | the signals process is the first, tried on a PC. Connector, motion, perception and rules follow |
| Theia for the board | the board's version is older than the one that supports the update. Which version to install is not decided |
| Update | identity of the package, refusal while driving, interrupted update, way back: VT-12 |
| CARLA | on the bench PC, asynchronous. It sends pictures over Ethernet and does not wait for the board |

An update or a restart of the connector closes the brake. A person must be at the chair to release it.

## Source-verified firmware identity

| Source observed on ai64 branch | Result / limit |
|---|---|
| [perotheia/ardupilot Rover/version.h](https://github.com/perotheia/ardupilot/blob/f7866851223e9f8467c3622d44e8e8508240c29f/Rover/version.h) | ArduRover V4.8.0-dev source, not PX4 |
| [AI-64 hwdef.dat](https://github.com/perotheia/ardupilot/blob/f7866851223e9f8467c3622d44e8e8508240c29f/libraries/AP_HAL_Zephyr/hwdef/beaglebone_ai64/hwdef.dat) | BeagleBone-AI64-R5F, beaglebone_ai64/j721e/main_r5f1_0; HAL README earlier R5FSS0 example is not current hwdef |
| [Zephyr VERSION](https://github.com/perotheia/zephyr/blob/19c6ae24437d096f0ce87bd7d4f041c930bcdc08/VERSION) | Zephyr 4.5.0 source |
| [joy_arb.c](https://github.com/perotheia/ardupilot/blob/f7866851223e9f8467c3622d44e8e8508240c29f/libraries/AP_HAL_Zephyr/joy_arb.c) | Joystick arbitration/source-aware radio gating exists in branch; no owner-approved priority or qualified failsafe |

These are GitHub source study commits, **not** release lock entries or evidence of the image running on AI-64. The [E1 follow-up](../research/README.md#evidence-that-is-not-published) identifies:
- Update of 2026-12-29: the published ai64 branches now contain the complete prototype patch series: 51 commits for ArduPilot up to 10729151834d01cbd1811f60bae24b596ec47ff6 and 43 for Zephyr up to acd7993b39535ef8730fc00f27bbec49438218ec. The study commits in the table are older. A reproducible build from the two heads is still needed before lock/migration.
- The existing bench, joystick and HIL firmware images were built just before the corresponding commits, so their embedded IDs show the previous commit. Byte-equivalence to rebuilds and the exact Zephyr base are not proven. Which image and overlay are on the board now is unknown; the survey had no board access.
- Lockstep is Linux DT configured (not Zephyr alone); that overlay still has to come under version control with the firmware. Linux reboot/remoteproc shutdown behavior and effective parameter persistence still unverified.
- E2 found no current reproducible green baseline for the host workbench.

These are historical source/host observations. No flash, operation, firmware migration or release lock asserted.

## Workload allocation review (R-17)

| Unit | Planned ownership | Evidence / budget gap |
|---|---|---|
| A72 x2 | Theia, camera networking/H.264 decode/remap, current CPU ORT/lift, planner/vehicle bridge, candidate CPU surround | The source review reports four software H.264 streams ~34.5% one core, vxd-dec ~48% due to copy; isolated measurements only. Measure CPU, memory, latency, concurrent load/thermal and resource isolation |
| C7x/MMA | TIDL model inference | 16-bit network, four cameras, about 40 ms alone on the board, 2027-01-01. Not integrated |
| VPAC/LDC / GPU | Candidate remap/display acceleration only | No validated port, quantify and review before selection |
| R5FSS1 | Embedded vehicle control; eligible human paths | Independent of Linux at logical level; actual shared-power fault containment and configuration unverified |
| Personal phone | Nina and independent display | No on-chair separate display, no target phone transport/extension qualification |

## Variant matrix

| Variant | Composition / location | Evidence and scope |
|---|---|---|
| V3 target chair | A72 application + R5F vehicle + real cameras + qualified traction + personal phone, ELRS/VTX helper | Future only; no aarch64 Theia rig; power stage open |
| AI-64 board bench | R5F firmware + static host tools/bench reader | Implemented bench tools; no complete app/physical motion evidence |
| Isolated HIL, current step | Actual AI-64 with the R5F `hil` image, perception on the accelerators, CARLA on the bench PC with pictures over Ethernet | In work. Owner's go for installing the driving software, 2027-01-01. No motor power, no V3 authorization |
| V1 control/kinematic SITL | x86 Theia WcRig/WcGridRig/Accept5Rig + ArduRover SITL / ChairSim | Distinct from CARLA visual loop; WcGridRig synthetic boxes; Accept5 camera-derived producer not proven stopping. Exact logs needed |
| V1 CARLA cockpit | Simulated chair driven from a browser. Stand-in planner, simulator's truth | Runs. Not the product composition |
| V1 CARLA visual workbench/SITL | SimTick + worker/perception/viz + chair profile; distinguish truth vs learned | Retained by owner; runs car decision path or test mavcli, not complete WC app; actual chair-loop integration open |
| V2 hand-carried camera frame | Four cameras + separate capture equipment, no chair traction/controller requirement | Near-term design ([CH-HW-001](../hardware/CH-HW-001-camera-rig-v2.md)); no real recordings yet |
| SK-TDA4VM | TI reference evaluation board | TIDL/R5F comparison only |
| July SIL | Historic apps, telecast, older compositions | Stale; archive with pointer |

## Platform integration tasks (after review)

1. Recover clean prototype dependency closure, record full SHAs, build/toolchain/container/sysroot revisions, hardware/firmware and model/checksum/calibration; baseline reproducible host tests.
2. Select compatible Theia ai64 target and sysroot. Report notes upstream commits d043519d, 8e050fd5, 1afc4f25 have ai64 target while old 36c97f4e pin lacks it. These are reported abbreviations, not lock entries. Obtain actual full SHA and verify compatibility.
3. Proposed aarch64 machine/rig composition built from reviewed WC topology; identify generated process manifests, lifecycle supervision and health. Validate TIPC kernel/network namespace, iceoryx RouDi config and pools, FFmpeg dependency reproducibility, CPU/memory/thermal margin and RPMsg ownership on isolated bench.
4. Integrate pinned RTOS/ArduRover patches, TI vision_apps, device tree and compatible kernel artifacts under reviewed boot/setup procedure; no flashing or motion under this documentation task.
5. Establish release artifact manifest (source revisions, target ABI/config, firmware/image/model/calibration integrity). Replace manual copying and untracked FFmpeg recipe with reproducible builds. The old amd64 central.deb and SWP/Mender packages are stale, not current product release.
6. Review Colony provisioning, Ground Station management and recovery/update semantics on isolated target. A Colony fixture named ai64-proto is not a successfully provisioned Chariot. No automatic update while driving; verify rollback and inhibited startup.
7. Document and validate operator/management authentication/signing, local transport ownership and access boundaries before anything remote is enabled. No credentials in docs or Git.

## Evidence and gate
See [source review, topology §§2–6 (report A)](../research/README.md#evidence-that-is-not-published) and [platform/repositories](../architecture/CH-ARC-002-platform-and-repositories.md). Every run must specify variant, machine(s), image/kernel/firmware, source lock, config, verified artifact hash, model/view/calibration, and result. Use [verification gates](../verification/CH-VV-001-verification-strategy.md); owner approval/qualified review required before motion.

[CH-VV-001](../verification/CH-VV-001-verification-strategy.md) defines project V1–V3 separately from evidence gates G0–G5. [Security model](../security/CH-SEC-001-security-architecture.md) governs separate phone, human-helper and management boundaries. All deployment/hardware decisions remain subject to review.
