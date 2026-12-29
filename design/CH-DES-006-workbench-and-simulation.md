# Simulation and workbench design

| Control | Value |
|---|---|
| ID / revision | CH-DES-006 / 0.1-r2 · 2026-12-30 |
| Owner / scope | Chariot engineering / host test plant, perception and target parity |
| Status | Proposed, owner-confirmed current CARLA retention |

[chariot-workbench](https://github.com/chariot-ai-dev/chariot-workbench) contains ChairSim, KinSim and the [SUMO street bench](https://github.com/chariot-ai-dev/chariot-workbench/tree/main/sumo). Run dataset trajectories before SUMO and keep CARLA last under [ADR-003](../adr/ADR-003-verification-stages-and-carla.md).

## V1 host proving ground: distinct variants

| Variant | Available inputs | Required scope |
|---|---|---|
| V1-CONTROL | Kinematic ChairSim can supply ArduRover physics. KinSim uses front steering for Ackermann commands. | Separate chair and car results. ChairSim lacks mass and brakes. Drive values are estimates. |
| V1 SUMO | Intent rules on a drawn street with sidewalks and reacting cars | Check kerb stops, handover and human crossings. The limits in `chariot-testing/v1/sumo/limits.yaml` are proposed. |
| V1-VIS-TRUTH | Drawn SprScene boxes labelled `SIM_TRUTH` | Keep simulated truth distinct from learned evidence. CARLA integration remains planned. |
| V1-VIS-LEARNED | No fitted model | Require CARLA images through the complete chair loop. |
| V1 camera-ingest integration | Raw UDP views | Verify projection, timings and coverage through IF-05–09. |
| V2 | [Hand-carried rig](../hardware/CH-HW-001-camera-rig-v2.md) | Recording and replay only |
| V3 | Future complete chair | Separate approval required for bench, HIL and physical operation |

## Proposed comparable test architecture

```mermaid
flowchart LR
  Cases["Versioned scenario / test card"] --> Plant["Chair plant / CARLA world"]
  Plant --> Sensors["CARLA RGB / synthetic RTSP"]
  Plant --> Truth["Truth referee / explicit SIM_TRUTH"]
  Sensors --> P["Learned perception path"]
  P --> S["Application under test (named composition)"]
  Truth -.->|"Truth-only variant"| S
  S --> FC["ArduRover SITL"]
  FC --> Plant
  S --> Obs["Trace / results"]
  Truth --> Obs
```

Record model/normalization/view/artifact hash, geometry, source, scenario seed, plant/code pins, expected outcomes, effective grid_stop, time domains and real/simulated labels. Retain truth as test oracle except explicit truth-mode test. Verify actual WC composition rather than claiming car-stack performance transfers. Comparability includes observation coverage, fault/latency, freshness, command/actual state and surround; no simulator proof of physical stopping or collision qualification.

## Integration strategy

The master composes the system. Workbench supplies plants, scenarios, simulator capture, replay and truth. Testing owns system assertions. Record the older simulated camera mount as a difference from the device geometry. The [release check](../verification/CH-VV-001-verification-strategy.md) leaves the integrated camera, planning, motion and display loop open.
