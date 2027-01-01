# Surround view and human-interface design

| Control | Value |
|---|---|
| ID / revision | CH-DES-004 / 0.1-r3 · 2027-01-01 |
| Owner / scope | Chariot engineering / operator display and feedback |
| Status | Proposed for review, 2027-01-01 |

## Purpose
Provide an interpretable surrounding view from the four calibrated cameras, accompanied by clear mode/health indicators. Display is **not a basis for clearance** or a replacement for independently validated perception, manual control or stop. Every display of mode, stop or obstacle must distinguish intended command, actual controller status and unknown/stale data.

## Evidence baseline

[chariot-hmi](https://github.com/chariot-ai-dev/chariot-hmi) contains the display-only EGG surround engine and a local web page for example or simulation data. The page has no login or live chair feed. The display server remains to be implemented. See the [surround study](../research/SURROUND-VIEW-design-v1.md) for projection design.

A second page, the cockpit, drives the **simulated** chair from a browser. It shows the view from above, the state, a log and the stick with its button. Colours on the floor give the cost map: yellow little room, red none, violet where people may be within 2 s, grey where no camera sees. A touched place starts parking. It never reaches a real chair. It is not published yet.

## Proposed dataflow
```mermaid
flowchart LR
  A["Calibrated frames + stamps"] --> S["Surround projection / seams"]
  G["Geometry + occlusion + validity"] --> S
  E["Actual vehicle state + mode + warnings"] --> O["Display overlays"]
  T["Planner proposal + provenance"] --> O
  S --> O
  O --> U["Personal phone: independent remote display"]
```

Review a distinct calibrated raw/rectified view source suitable for display; do not use cropped network view and claim full optical coverage. Ensure source profile identifies real/synthetic/replay. Match timestamps or display age/misalignment visibly; retain unseen regions, occlusion, stale/failed camera marking. Render footprint, orientation, sweep/trajectory as a proposal (not safety clearance), measured/estimated status, and explicit unknown. EGG motion-adaptive centering is a reference; review visual stability, seams, reverse, stationary, accessibility and disorientation with user. Separate actual stop hardware from UI stop intent; no status implies physical stop confirmation without evidence.

## Performance and privacy

Avoid broadcasting one client’s requested streams to others.

Review scoped streams/authorization, local-only defaults, data minimization, explicit recording consent, bandwidth, CPU while inference/control run, frame drops and backpressure. Visualization must not starve motion-control or perception; bounded resource budgets and degradation are needed. GPU port and replay are open, not assumed built.

## Human interaction
Personal phone is the owner-selected display; no dedicated chair display. Independent remote display remains available without Nina subject to link/stream availability. Nina intent uses separate scoped service ([CH-DES-007](CH-DES-007-phone-and-nina.md)); the display has no raw actuation authority. Independent stop and human control are distinct from phone/Nina; helper priority and recovery remain open until [security review](../security/CH-SEC-001-security-architecture.md). Show actual ownership, startup/inhibit, manual/override, engagement pending, actual auto, faults, unavailable data and reset required. Determine exact handset/UI, access and transport. Prevent automatic re-engagement when phone connects or service restarts.

## Lamps and sounds

The signals service decides what the chair shows and sounds. Its rules are in chariot-vehicle, its messages in chariot-contracts (`system.signals`), neither published yet. All numbers are proposals until tried with people.

| Output | When |
|---|---|
| Blinker left or right | the chair is about to turn, or a person wishes it |
| Both blinkers | fault, or the link to the controller is lost |
| Stop, tail, reversing lamp | slows or stands; dark; goes backwards |
| Chime | stands for a person for 2 s, a few times, then quiet |
| Horn | only when a person presses it |
| Beeps | goes backwards |

There is no front light. Nothing that drives waits for this service. Lamps and sounder do not exist yet.

## Verification
V1 CARLA visual surround, synthetic calibration/blanking/seam cards; V2 real camera recordings once collected, with known occlusion, timestamp mismatch and lost-stream tests, display latency/load tests under full application, mode/stop feedback correctness and qualitative accessibility review. No physical test authorization granted. R-03/06/10/12/13/18/22.
