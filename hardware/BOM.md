# Chariot selected hardware and living BOM checklist

Revision 2 · 2026-12-30

**Status:** Working inventory, to be maintained incrementally with the project owner.  
**Rule:** Checked means selected as a design reference or confirmed configuration, **not** purchased, installed, electrically qualified or verified. Unchecked means open/awaiting confirmation, not necessarily absent. Record actual supplier/part number, quantity, evidence, status and revision as each decision is made. Do not order or connect parts based on this checklist alone.

## 1. Mechanical platform

- [x] **Reference wheelchair:** MobilityPlus+ Ultra-Lightweight Instant Folding Electric Wheelchair — owner previously chose it as a close geometric match. [Reference product](https://mobilitypluswheelchairs.co.uk/products/mobilityplus-ultra-lightweight-instant-folding-electric-wheelchair?variant=55714122793338).
- [ ] **Actual donor chair:** confirm label, exact manufacturer/model, revision/serial (retain sensitive identifiers privately), delivered assembly, differences from reference and original photos.
- [ ] **2 rear driven wheel/motor assemblies:** identify existing motor nameplate, rated voltage/current/power, gearbox, brake, speed, encoder/Hall feedback and connectors. Nominal reference wheel diameter 317.5 mm; verify actual.
- [ ] **2 front swivel casters:** confirm actual diameter (reference 203.2 mm), contact geometry (trail measured: 60 mm) and replacement details.
- [ ] **Frame, seating and folding mechanisms:** main dimensions, wheelbase and track measured ([geometry v4](geometry-and-camera-placement.md)); verify the safety envelope, ground clearance, load, access and cable movement through folding.
- [ ] **4 camera brackets:** front pair on the armrest loops, rear pair on the back tubes just below the push bar's foam ([mount points](geometry-and-camera-placement.md)); holders being designed. Confirm tube profiles, mounting material/fasteners, folding clearance and tested retention.
- [ ] **Electronics enclosure and mounting plate**, strain relief, environmental/mechanical protection and service access.

## 2. Compute and control

- [x] **BeagleBone AI-64** (TI TDA4VM/J721E) main compute platform selected; one-board baseline. Exact board revision, storage, SDK and as-built deployment still to verify.
- [ ] **Storage / boot medium:** verify installed eMMC / microSD and image/partition requirements.
- [ ] **Thermal management:** heatsink, cooling/enclosure airflow and thermal test evidence.
- [ ] **Real-time motor/IMU control:** ArduPilot on R5F. Confirm precise core assignment, required IO/firmware and actual physical controller/bridge hardware.
- [ ] **Any external MCU/interface board:** confirm whether actually required, selected or already present; no part assumed.

## 3. Camera, perception and localization

- [x] **Four Ethernet fisheye cameras**, historical configuration 1920 × 1080 at 15 FPS each, nominal lens FOV 135° H × 100.7° V. FL, FR, RL, RR orientation specified; [geometry](geometry-and-camera-placement.md).
- [ ] **Exact camera make/model, sensor and lens SKU**, quantity purchased/installed, connector, input voltage, independent measured optics, IP/transport and cable length.
- [ ] **Camera power/communications equipment:** identify PoE vs separate supply, network switch capability, port count, camera bitrate and power budget; no PoE assumption.
- [ ] **Camera calibration:** ChArUco board/target, four independent intrinsics, extrinsics, individual timing and overlap evidence.
- [ ] **IMU(s):** identify exact selected/installed module(s), range, noise, sample rate, mounting, transport and synchronization.
- [ ] **Wheel encoders / feedback sensors:** existing motor feedback or external encoders, resolution, interface, mounting and calibration; verify what is present.
- [ ] **GNSS / position sensors if selected:** identify receiver, antenna, interface and evidence; do not assume installed based on the earlier EKF3 discussion.
- [ ] **Other near-field sensors if required by safety concept:** not yet selected.

## 4. Drive electronics

- [ ] **Motor drivers / traction controller — NOT READY / selection open.** Confirm motor type, brake interface, voltage/current envelope, feedback, regenerative behavior, fault/stop response and control interface before selecting. No model or ratings established.
- [ ] **Motor feedback interface** (encoder/Hall, signal levels, isolation, diagnostics).
- [ ] **Independent control/override and stop hardware:** determine actual original joystick and stop pathways and project safety concept; no new stop circuitry assumed approved.
- [ ] **Original controller/joystick retained or replaced:** inspect existing chair and document compatibility, safe manual mode and ownership of drive commands.
- [ ] **Electromechanical brakes:** verify existing brakes, release/hold behavior and fault handling; selection and validation pending.

## 5. Electrical power, protection and interconnect

These are engineering review items, not a finalized electrical design.

- [ ] **Traction battery pack:** existing or candidate chemistry, nominal/max voltage, capacity, charge/discharge limits, exact model and condition.
- [ ] **Battery management/protection:** ascertain existing BMS, compatible charging, protection and telemetry needs.
- [ ] **Charger / charging connector:** actual matched model, charger/BMS compatibility and isolation.
- [ ] **Main disconnect / emergency power isolation architecture:** define from reviewed safety concept and hardware.
- [ ] **Overcurrent protection:** fuses/breakers/appropriate distribution and enclosure, engineering ratings after load/fault analysis.
- [ ] **DC-DC conversion / compute supply rails:** AI-64, cameras, switch, auxiliary loads; confirm voltage range, continuous/transient power and protections.
- [ ] **Power distribution board or terminal distribution:** review connector types, current capability, grounding, cable retention.
- [ ] **Motor and power harness:** cable types, exact wire/connector part numbers, strain relief, mechanical protection, separation and serviceability.
- [ ] **Signal/communication harness:** Ethernet, sensor, joystick, driver and debug cables; identify shielding, connectors and grounding by design.
- [ ] **Enclosure, cable glands and mounting hardware:** environmental conditions, access, thermal performance, vibration and folding clearance.
- [ ] **Electrical drawings, pin table, WireViz, KiCad and BOM:** review chariot-device records and reconcile against actual hardware.

## 6. User interface, connectivity and development bench

- [x] **Passenger's personal phone** as Nina host and independent remote display (owner-confirmed concept; exact device/OS, transport and implementation open). No dedicated chair display.
- [x] **Independent ELRS radio + VTX video helper channel** (architecture concept selected; no exact VTX or receiver variant confirmed, no operational qualification). R-21.
- [ ] **Helper VTX/video equipment:** exact camera source, transmitter/receiver, independent power, link/privacy/visibility and failure handling. Do not assume one of the four Linux cameras provides independent video.
- [ ] **User controls and status interface:** physical steering, indicators, accessibility and helper takeover/reclaim policy unqualified; owner defers policy until security review.
- [ ] **Network/access hardware:** verify onboard Ethernet switch, Wi-Fi/other connectivity if selected, service port and harness.
- [ ] **HIL/SITL bench:** record machine roles, test hardware, motor emulator/plant, wiring isolation, exact build and test versions.
- [ ] **Calibration and verification tools:** physical measurements, calibration target and safe test fixtures, as appropriate.

## 7. Selection ledger

| Item | Qty | Selection status | Current evidence / open issue |
|---|---:|---|---|
| MobilityPlus+ Ultra-Light Instant Folding reference chair | 1 | Reference selected | Actual donor chair/serial and dimensions to confirm |
| BeagleBone AI-64 | 1 | Platform selected | Board revision, actual peripherals and power details pending |
| 135° × 100.7° Ethernet fisheye cameras | 4 | Configuration selected | Exact supplier/model/lens and transport pending |
| Front/rear camera mounts | 4 | Leave room for microphones in the camera holders | Mechanical design/measurements not verified |
| Rear drive motors / gearbox / brake | 2 | Existing chair assemblies to inspect | Electrical properties unknown |
| Motor drivers | TBD | Open | No selection ready |
| Battery/BMS/charger | TBD | Open | Existing hardware and ratings unknown |
| IMU / encoder / GNSS | TBD | Open | Confirm actual hardware, not just implemented software |
| Power distribution and protection, cabling, switch | TBD | Open | Electrical design pending |

Update the ledger incrementally when the owner supplies photos/labels/part numbers or a source survey identifies documented evidence. Keep manufacturer data, reference geometry, selected values and measured/as-built results distinct. Unknown is preferable to a guessed part number.

## 8. Hardware evidence supplement — proposed selections pending owner confirmation

Confirm item, exact model and quantity with the owner before checking a row. Record procurement, installation and qualification separately.

| Check | Item | Qty reported | Evidence / status |
|---|---|---:|---|
| [ ] | SSC377D + Sony IMX335 Ethernet modules, MCL12D2_AF fisheye | 4 | Documented camera configuration; confirm exact module/lens label; 640×480 H.264 substream used (historical 1920×1080 at 15 FPS not established as runtime stream) |
| [ ] | HORACO LG720S-4T1GT gigabit switch | 1 | Listed 5 ports, no spare after camera+board links; confirm model and supply |
| [ ] | ESP32-C3 force-stick controller | 1 | Firmware/priority logic reported; verify physical build |
| [ ] | HX711 load-cell ADC | 2 | Joystick candidate; exact modules and load cells open |
| [ ] | Load cells / grip switch | TBD | Bar cells on current stick. Three-dimensional load cells planned |
| [ ] | ExpressLRS receiver | 1 | Reported MAVLink mode, exact model open |
| [ ] | u-blox GNSS receiver + antenna | 1 | Exact SKU not reported; verify actual installed hardware |
| [ ] | GY-521 / MPU-6050 | 1 | Candidate I2C IMU listed |
| [ ] | LSM6DSOX and LIS3MDL | 1 each | Candidate I2C IMU/compass listed |
| [ ] | LSM6DS3 | 3 | Cape + two front-camera IMUs; integration not qualified |
| [ ] | Powered USB 2.0 hub and phone interface | TBD | Historical bench report only; phone role selected (personal Nina/remote display), actual hub/link/power not confirmed |
| [ ] | BTS7960 IBT-2 | 2 | Historical candidate **not selected**; incompatibility with proposed pack, regen unresolved; no power-stage approval |
| [ ] | 8S LiFePO4 traction pack | 1 | Historical candidate, actual pack/BMS and charger unknown |
| [ ] | 24 V spring-applied electromagnetic brake assembly | 2 | Historical design assumes; inspect actual motors/brake labels |
| [ ] | SN74AHCT541, CD74HCT123, PC817, IRF9540N-family components | TBD | Historical cape logic/design candidates; some logic bench tested, no approved electrical design |
| [ ] | Independent stop, isolator, contactor | TBD | Design only; stop and contactor reported not yet purchased; selection and safety review open |
| [ ] | DC-DC rails (5 V, 12 V), protection and harness | TBD | Candidate architecture, no ratings/parts accepted here |

**Motor drivers remain explicitly OPEN / NOT READY.** The 8S pack full-charge voltage (reported 29.2 V) exceeds the candidate BTS7960 reported lockout (27.6 V), with regenerative behavior unresolved. This is a review blocker, not a recommendation to assemble or energize. Confirm actual donor chair, motor/brake specs and qualified electrical design before choosing components. [CH-DES-005](../design/CH-DES-005-hardware-integration.md).

## 9. V2 near-term camera frame inventory (not the V3 chair)
- [ ] Geometry/reference transform and adjustable frame/brackets, mounting retention and portable handling review.
- [ ] Four actual camera/lens IDs, Ethernet switch, independently reviewed portable supply, recorder/storage and calibration target.
- [ ] Versioned four-camera calibration and capture metadata; actual real recordings not yet available.

See [CH-HW-001](CH-HW-001-camera-rig-v2.md). Traction motor drivers remain **NOT READY / OPEN**, and V2 has no traction build. Security precedes takeover/assistance selection ([CH-SEC-001](../security/CH-SEC-001-security-architecture.md)).
