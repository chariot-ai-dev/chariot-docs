# ADR-003: Verification stages and CARLA retention

- Status: Owner-confirmed direction only; detailed architecture/verification not accepted
- Revision: 2
- Date: 2026-12-30
- Decision authority: Project owner
- Scope: Verification stages and CARLA retention
- Provenance: owner direction and design review of 2026-12-28. The review thread is not public.

## Context
Use repeatable planning checks before the full visual simulation.

## Decision
V1 progresses from planner and decision scenes to recorded trajectory datasets, SUMO navigation, ArduRover SITL and finally CARLA with perception. Keep control-only and visual evidence separate. V2 uses a hand-carried camera rig. V3 covers the complete chair.

## Consequences and validation
[CH-VV-001](../verification/CH-VV-001-verification-strategy.md) defines the levels and places the software-only pre-release [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim) between G2 and G3. Licence reviews remain pending. The tag passes no gate and authorizes no HIL or physical operation.
