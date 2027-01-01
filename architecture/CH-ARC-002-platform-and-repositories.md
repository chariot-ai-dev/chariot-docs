# Adaptive platform and repository boundaries

| Control | Value |
|---|---|
| ID / revision | CH-ARC-002 / 0.4 · 2027-01-01 |
| Owner / scope | Chariot engineering / adaptive architecture and source ownership |
| Status | Repository layout accepted by the owner 2026-12-28, two repositories added 2026-12-31 and 2027-01-01 (ADR-005); platform integration rows remain proposed |

## Perotheia / Adaptive AUTOSAR

The external [Perotheia](https://github.com/perotheia) ecosystem is the intended platform. [Theia](https://github.com/perotheia/theia) is an AUTOSAR Adaptive Platform-style C++ framework, not a ROS 2 stack and not a claim of AUTOSAR compliance/certification. Theia provides execution-supervised components, functional-cluster abstractions, communication and runtime service infrastructure. [Artheia](https://github.com/perotheia/artheia) defines .art models: atomic/runnable nodes and typed interfaces, compositions (processes), clusters (distribution), and generates C++/protobuf and deployment artifacts. TIPC/nanopb forms the control plane; ara::rds uses iceoryx for bulk data. Bazel builds the runtime and application. The platform is an external pinned dependency, not copied into Chariot. These details are based on the public upstream descriptions inspected, not on independent conformance testing.

| Platform concern | Proposed Chariot integration | Evidence / status |
|---|---|---|
| Functional clusters / execution | Theia supervisor manages modeled process lifecycle and diagnostics; drive consent remains with vehicle control | Host test compositions. The signals process runs as the first in the master's own composition. Target not deployed |
| ara::com-style communication | .art declares typed sender/receiver and RPC via TIPC; contract versions canonical | Source found; TIPC target configuration unverified |
| ara::rds | RouDi shared-memory pools for cameras and SPR | Theia pins iceoryx for RDS. Check stereo chunk sizing |
| Health / logging / diagnostics | Map component health to supervisory diagnostics with explicit inhibited recovery | MavHealth, CamHealth, diagnostics exist; system-level policy open |
| Time | Specify source/acquisition/receipt/monotonic/simulation domains and transform validity | Clock inconsistencies; no accepted time service mapping |
| Update / configuration | Manifest/model/software/config/calibration bundle with version integrity and rollback review | Prior x86 packaging stale; no board release |
| Security / network management | Separate local data plane and management plane; authorize operator/deployer, no remote traction bypass | MAVLink signing and GCS transport work not implemented |

[Colony](https://github.com/perotheia/colony) consumes deployment artifacts for Ansible provisioning/Mender management via external coordination. [Ground Station](https://github.com/perotheia/ground-station) belongs in the management domain. Do not equate fixture support with a deployed AI-64 rig; target provisioning and rollback need evidence. [Zephyr](https://github.com/perotheia/zephyr) and [ArduPilot](https://github.com/perotheia/ardupilot) forks stay outside Chariot to preserve upstream contribution paths.

## Product repositories (owner-accepted layout, 2026-12-28)

The [layout](../adr/ADR-005-repository-layout-and-locks.md) assigns one repository per boundary. Subsystems now live there. The table assigns responsibility, including planned work. See the [migration record](../migration/README.md) and [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim) for implementation scope.

| Repository | Boundary and responsibility | Governing docs |
|---|---|---|
| .github | Governance, templates, shared CI workflows | CH-GOV-001 |
| chariot-docs | System, architecture, ADR, design, IF, SAF, SEC, VV, research | all |
| chariot-skills | Engineering-agent working guides | — |
| chariot | Master integration: `sources.lock.json`, `addresses.yaml`, profiles (v1-carla, v1-control, v2-recorder, v3-chair), every deployable system composition, deploy layers, effective-config generation, integration checks | DEP-001, IF-001 |
| chariot-contracts | All cross-repository .art messages and interfaces; frames, clocks, units, versioning; the perception model contract, recording schema and contract fixtures | IF-001 |
| chariot-vehicle | L2 side of the L1 boundary: MAVLink connector (protocol lib, MavLink/MavCtrl), rules and node for lamps and sounds, L2 localization adapter, unit, protocol and SITL tests | DES-001, SEC-001 |
| chariot-motion | trajplan, tracking control, wc (WcTraj/WcCtrl/WcArbiter), one planner with a parked-car regression | DES-001 |
| chariot-perception | Runtime: camingest, meteor (SprMeteor), calibration algorithms and tools, live capture on the deployed recorder | DES-002 |
| chariot-spatial | SPR libraries (grid, layers, unknown/stale semantics), terrain, stereo | DES-003 |
| chariot-hmi | Surround engine (display only), display server (per-client streams, stale/lost state), phone web client | DES-004 |
| chariot-intent | Sidewalk and handover rules, chair intent service, behaviour adapter, Nina Pocket plugin (after R-22) | DES-007, ADR-001 |
| chariot-firmware | L1 integration: R5F build from the pinned perotheia ai64 forks, overlays, **the ArduRover parameter baselines**, bench/HIL fixtures, the firmware of the joystick and the camera nodes (ESP32) | DES-005 (L1), ADR-002 |
| chariot-device | Electrical and numbers: pin table, KiCad, wiring and its generators, parts list of the schematic, **the geometry master** and safety limits, protocol of joystick and camera nodes, L0 protection design. Firmware and simulators are generated from it | DES-005, CH-HW-001 |
| [chariot-hardware](https://github.com/chariot-ai-dev/chariot-hardware) | Mechanics: CAD, STL and 3MF print files, hardware as configured, BOM for people, print list. Links to chariot-device for pins and geometry numbers and names the source of each number it repeats | DES-005, CH-HW-001 |
| chariot-learning | Training and data: dataset registry, offline import/curation/splits, teacher, student, export (ONNX to TIDL), eval, `models.lock.json` | DES-002, VV-001 |
| chariot-workbench | External V1 simulation, with CARLA kept (ADR-003): harness, chairsim, kinsim, truth producers, the CARLA camera adapter, SUMO street bench, CARLA cockpit, crowd hall, cards, road clients, devviz, simulator capture and replay, nightly | DES-006, VV-001 |
| [chariot-third-party](https://github.com/chariot-ai-dev/chariot-third-party) | Foreign sources that Chariot builds itself, as pinned Git submodules with their licences: the planner's solver libraries, and a planner for comparison in simulation | DES-001 |
| carlaviz | Fork of upstream carlaviz | DES-006 |
| chariot-testing | Project-owned system and profile suites, gate traceability, run manifests | VV-001 |

Externals stay pinned and are not copied. Sources that Chariot builds itself are submodules in chariot-third-party:
- perotheia: theia, artheia, colony, ground-station.
- Only chariot-firmware may consume the external ArduPilot and Zephyr forks. Both ai64 branches include the required patches. Pin the SDK, west modules and ESP-IDF with firmware inputs.
- metis-lang-dev: metis-lang, metis-catalog, metis-worlds, metispy.
- nina-ai-dev: nina-core, nina-pocket, nina-plugins.

Keep secrets and build outputs outside source control.

### Dependency rules (allowlist)

1. **Shared libraries only on an explicit allowlist.** A component may depend on `chariot-contracts`, the platform, and an approved lower-level library. Each library on the list must be a pure library: no node, transport, process or producer dependency, a versioned ABI, and its own tests. The approved edges sit in the master's dependency allowlist (`chariot/manifests/dependencies.yaml`) and form a directed acyclic graph.
2. **Library edges**:
   - chariot-spatial `spr` (pure grid/layer/geometry lib) → consumed by perception, motion and hmi;
   - chariot-motion `trajplan`, `control` and `wc` → consumed by workbench.
   - Allow workbench → spatial only for pure `spr` library targets used for truth and replay. The master allowlist still needs this entry. Nodes remain excluded.
3. **Forbidden edges:**
   - no service-to-service compile coupling;
   - no production → workbench, testing or learning dependency;
   - no component holding a system composition.
4. **Who composes and consumes.** The master owns every deployable composition. The workbench and testing may consume product components, or compose through the master.

### Single owner per configuration

| Item | Owner (source of truth) | Others hold |
|---|---|---|
| ArduRover parameters | chariot-firmware (baselines per board and target) | master: profile overrides only; it generates the effective config and records its hash |
| Mechanical CAD, print files, hardware as configured, BOM | chariot-hardware | chariot-device: parts list generated from the schematic |
| Geometry, pinout, camera mounting | chariot-device | master selects a device revision and generates camera, simulation plant and firmware inputs, compares them in CI and records hashes |
| Calibration | algorithms and tools in chariot-perception | measured calibration bundles are versioned artefacts tied to the device geometry revision and the recording |
| Recording | live capture: chariot-perception; simulator capture: chariot-workbench; offline import, curation and splits: chariot-learning | one agreed recording schema in chariot-contracts |

### Locks and artefact manifests

[ADR-006](../adr/ADR-006-source-lock-schema.md) separates chair inputs (`product`) from non-shipping benches and tools (`scope`).

- `chariot/manifests/sources.lock.json` is the canonical source graph. It records each repository's URL, full SHA, role and licence review, and the Bazel resolution is generated from it. MODULE.bazel files carry no hand-kept local overrides.
- Non-Git externals are pinned by immutable version and digest, with provenance. This covers:
  - the CARLA engine release and its maps/assets, kept separate from the workbench source;
  - the ONNX Runtime binary;
  - the TI SDK and tidl-tools;
  - toolchains, sysroots and containers.
- chariot-learning owns `models.lock.json` and the dataset registry.
  - Datasets carry relocatable logical IDs, content manifests and hashes, resolved to storage by a resolver. Storage paths are not baked into interfaces.
- A master profile or release selects explicit artefacts: model ID and sha256, contract version, board build and calibration hashes. Nothing resolves to "latest" at runtime.

### Verification ownership

| Level | Owner |
|---|---|
| Unit and contract tests | each component repository, with its source |
| Connector unit, protocol and SITL tests | chariot-vehicle |
| Board, bench and HIL fixtures | chariot-firmware (V3 bench/HIL/physical cases: **held, not run**) |
| Lock, address, config and composition validation | chariot (master) |
| System and profile suites, gate traceability (G0–G5), immutable run manifests | chariot-testing |
| Scenario, plant and truth fixtures | chariot-workbench (no duplicate system tests) |

Large logs and media go to controlled storage; Git holds only hashes and pointers. The master may invoke testing in CI, but production code never imports testing.

## Integration dependency model

```mermaid
flowchart TD
  Master["chariot: master + lock"] --> WC["wc application"]
  Master --> Bench["CARLA workbench / test"]
  Master --> Dev["chariot-device config"]
  WC --> Contract["contracts"]
  Master --> MV["vehicle connector"]
  MV --> Contract
  WC --> Plan["planner libraries"]
  WC --> SPR["spr"]
  Per["perception: camingest / meteor"] --> Contract
  Per --> SPR
  Master --> Per
  Master --> Viz["viz"]
  Viz --> Contract
  Viz --> SPR
  Bench --> Plan
  Bench --> Road["road"]
  Master -.-> Metis["metis-wheelchair adapter"]
  Nina["External Nina / Pocket on phone"] -.-> Metis
  Platform["External Theia / Artheia"] -.-> WC
  Platform -.-> Per
  Platform -.-> MV
Master --> FW["chariot-firmware"]
  FW --> External["ArduPilot / Zephyr"]
```

Arrows show composition and build dependencies. Motion and vehicle exchange typed messages at runtime. Validate the selected graph against the master lock and allowlist.
