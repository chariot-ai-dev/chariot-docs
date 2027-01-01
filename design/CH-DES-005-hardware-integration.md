# Hardware integration and electrical boundary

| Control | Value |
|---|---|
| ID / revision | CH-DES-005 / 0.1-r3 · 2027-01-01 |
| Owner / scope | Chariot engineering / chair, electronics, mechanical integration |
| Status | Proposed for review, 2027-01-01; **not construction or energization approval** |

The hardware as configured, with the state and source of each item, is in chariot-hardware: [configuration](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/CONFIGURATION.md), [BOM](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/BOM.md), [print list](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/PRINT-LIST.md). Pins, wiring and geometry numbers stay in chariot-device.

## Design intent and partition

Retain the selected MobilityPlus-like folding chair reference, four-camera layout and AI-64 board. Establish the exact donor chair and installed parts from photos, labels and measurement. The owner has not chosen a final motor driver. Personal phone is the display and Nina host; no dedicated chair display. Passenger stick/direct ELRS plus independent VTX helper concept are distinct from A72 and phone. Actual VTX camera, power, link, receiver, protection and fault-containment qualification are open (R-21); no part selected. Treat legacy cape/power designs as historical candidates, not an approved circuit.

| Subsystem | Responsibility | Status |
|---|---|---|
| Frame / motion | Seating, folding, caster and rear motor/gearbox/brake assemblies; retention and load | Main dimensions measured ([geometry v4](../hardware/geometry-and-camera-placement.md)); actual label, rated capacity and brake feedback open |
| Sensors | Four cameras and switch, IMUs, position and manual intent | Candidate parts documented; confirm purchased/installed and calibration |
| Compute | AI-64 A72 Linux, partitioned vision DSP, R5F firmware | Firmware and tools bench level, no whole application target rig |
| Traction | Motor controller, braking, electrical/thermal/current fault behavior | Selection OPEN; power stage not built |
| Energy / protection | Battery/BMS/charger, distribution, isolation, protection, regulated rails | Historical candidate topology; ratings and qualified design open |
| Stop chain | Independent stop and proof of state, manual local override | Concept only, logic bench evidence; no full traction/stop validation |
| Harness / enclosure | Reviewed device pin table, mechanical retention, thermal management, folding clearance and service | Recover wc-hardware source, confirm as-built |

The current force stick uses bar load cells. Three-dimensional load cells are planned. One push button on top of the stick is the only other control ([CH-REQ-11](../requirements/CH-REQ-001-initial-requirements.md)). The electrical design and the stick's firmware still have a grip switch and a mode button.

## Camera cables, nodes and sounds

Owner's direction of 2027-01-01. Nothing here is wired.

| Part | Design |
|---|---|
| Camera | Ethernet camera at each corner. Settings by protocol, video by streaming |
| Cable 1 | Ethernet cable with network and 12 V. 12 V must never reach the switch: how to feed it is open |
| Cable 2 | Ethernet cable only for SPI: clock, data to the node, data from it and chip select, one pair each with ground |
| Camera node | ESP32-C3 beside the camera, 5 V from a converter there. IMU, I2S microphone, 12 V LED strips |
| SPI port | SPI7, owned by Linux. The R5F keeps SPI6 and has no part in the nodes |
| Horn and chime | on the chair controller. Device open |

**The 12 V cable and the SPI cable must not be interchangeable.** A mix-up destroys the computer. Use different connectors.

The node port takes two header pins that the older design gives to the R5F's two front camera IMUs. Only one of the two can be built, and the controller image must match. Sound recognition is a separate project. Here only the microphones' place, link and timing are prepared.

## Hardware evidence

Maintain pin allocation in chariot-device.

Firmware reports R5F ownership of header motor/brake/ADC/manual/sensor buses; Linux owns camera network, USB and RPMsg host endpoints. Pin table must be versioned and reconciled with hardware/firmware and Linux device-tree ownership; avoid conflicting masters. Wiring and part details belong to `chariot-device`; they are not repeated here as assembly instructions.

The prototype considered 2× BTS7960 IBT-2 bridges and an 8S LiFePO4 traction supply. Report identifies incompatibility: proposed pack full-charge 29.2 V versus reported driver lockout 27.6 V, regenerative handling also unresolved. Do not treat either part as selected or proceed with energized integration. Review actual motor/brake specs, pack/BMS and charge/regen behavior with qualified engineering before selection. Independent stop/contactor concept is unqualified; report says main parts not yet purchased. Breadboard logic/bench tests do not establish physical stop performance.

## Review and validation plan

1. Confirm actual chair and drive assemblies, dimensions, load and folding/clearance envelope. Validate camera mounts and cable routes.
2. Inventory existing parts and candidate part numbers in the [BOM](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/BOM.md); owner confirms selections and statuses separately.
3. Qualified reviewer defines traction, battery, brake, stop and protection requirements; resolve compatibility, mechanical/electrical hazards, safe service state and foreseeable faults.
4. Version reviewed KiCad/WireViz, pin map and BOM with traceability to exact firmware/config; retain historical designs independently.
5. Establish safe, explicitly authorized static/bench verification scope before any physical operation; no passenger tests until later separately approved qualification.

Open R-01/02/03/05/06. Evidence: [deployment §§1,2,4,6 (report A)](../research/README.md#evidence-that-is-not-published), [geometry](../hardware/geometry-and-camera-placement.md), [safety concept](../safety/CH-SAF-001-safety-concept.md).

Near-term [V2 hand-carried camera rig](../hardware/CH-HW-001-camera-rig-v2.md) is a non-driving frame for real calibration/recordings, not the complete V3 chair. Confirm actual camera labels and mounts, safe portable equipment and recorder. No traction assembly or energization authorized. [Security architecture](../security/CH-SEC-001-security-architecture.md) must precede selection of human takeover/assist policy.

[E1 §2c](../research/README.md#evidence-that-is-not-published) found no project-specific VTX source, hardware, wiring or configuration. Keep VTX concept selected but parts and independence unverified. No hardware connections authorized.
