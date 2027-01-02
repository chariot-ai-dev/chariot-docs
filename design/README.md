# Detailed subsystem designs

**Status:** CH-DES-001 through 006 are proposed revision 0.1-r3, CH-DES-007 is 0.1-r2, all 2027-01-01. CH-DES-008 to 010 are proposals of 2027-01-02.

| Document | Scope |
|---|---|
| [CH-DES-001 Vehicle / motion control](CH-DES-001-vehicle-and-motion-control.md) | ArduRover, EKF, trajectory, controller, arbitration, MAVLink |
| [CH-DES-002 Camera / perception](CH-DES-002-camera-and-perception.md) | Four-camera rig, calibration, ingest, METEOR, ONNX/TIDL |
| [CH-DES-003 Spatial representation](CH-DES-003-spatial-representation.md) | SPR, range, terrain memory and uncertainty |
| [CH-DES-004 Surround / human interface](CH-DES-004-surround-and-human-interface.md) | EGG display, cockpit page, lamps and sounds, interaction |
| [CH-DES-005 Hardware integration](CH-DES-005-hardware-integration.md) | Chassis, camera cables and nodes, device ownership, power, motor selection still open |
| [CH-DES-006 Simulation / workbench](CH-DES-006-workbench-and-simulation.md) | V1 control, SUMO, CARLA cockpit, crowd hall, V2/V3, reproducibility |
| [CH-DES-007 Phone and Nina](CH-DES-007-phone-and-nina.md) | Nina personal-phone selection, independent remote display, proposed capability contract |
| [CH-DES-008 Views in turn, range, motion](CH-DES-008-attention-range-and-motion.md) | Target data path on the board: table of views, pose history, tracks, range from two views, surround picture, experiments |
| [CH-DES-009 Near-field sensing](CH-DES-009-near-field-sensing.md) | Feet, the strip behind, the ground beside the wheels: comparison and proposal |
| [CH-DES-010 Behaviour and planning](CH-DES-010-behaviour-and-planning.md) | Facts adapter, one composition of rules, permission to drive, planner, last check, one table of numbers |
| [CH-DES-011 Phone side and link service](CH-DES-011-phone-implementation.md) | What exists in Nina Pocket, IVX and Chariot, what is built, in which order |

Start with [system architecture](../architecture/CH-ARC-001-system-architecture.md) and [review register](../architecture/CH-ARC-003-review-register.md). The prototype [source surveys](../research/README.md#evidence-that-is-not-published) are not published. Formal acceptance requires owner review.
