# Interface control baseline

| Control | Value |
|---|---|
| ID / revision | CH-IF-001 / 0.1-r3 · 2027-01-01 |
| Owner / scope | Chariot engineering / cross-component and external contracts |
| Status | Proposed interface register, 2027-01-01 |

[chariot-contracts](https://github.com/chariot-ai-dev/chariot-contracts) owns `system.mavlink`, `system.contracts` and the recording schema. The vehicle connector terminates MAVLink 2 through its transport and protocol libraries. MavCtrl and MavLink belong to `system.vehicle`. Vehicle owns the L2 localization adapter, motion owns application arbitration and the master composes both.

The table describes intended interfaces. In [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim), only the connector and simulated autopilot ran together in the connected check. Cadences are reference values pending verification.

## Frame/time conventions

- Proposed local chair geometry frame: rear drive axle midpoint at axle height, X forward, Y left, Z up; meters; heading/yaw counter-clockwise positive. The [contract](https://github.com/chariot-ai-dev/chariot-contracts/blob/main/system/contracts/package.art) calls the ground point `base_link`. This is the geometry master’s `base_footprint`. Their planar coordinates agree. Verify the vertical transform before using height. Specify optical conventions per calibration.
- Map frame: ENU (east/north/up), heading CCW from east. MAVLink LOCAL_POSITION_NED is north/east/down; observed conversion x=E, y=N, z=-D; heading = π/2 − yaw; omega = −MAV yaw_rate. Wrap semantics and origin invalidation require tests.
- v m/s signed forward, omega rad/s positive CCW in Chariot. Angles in radians for message contracts unless schema explicitly states otherwise; hardware geometry tables may use degrees with labels.
- Distinguish sim_ns, wall_ns, sensor acquisition, receiver monotonic time and publication; declare clock identity, quality, conversion, age and pose interpolation. Do not equate receiver time, autopilot boot time and image acquisition. Require an explicit mapping before comparing poses and views.
- Declare validity, expiry, version, identity and transport behavior for each stream.

## Internal interface register

pg = TIPC nanopb broadcast, rpc = typed TIPC client/server, rds = ara::rds iceoryx, ext = external.

| Interface ID | Producer → consumer | Transport / contract | Historical cadence | Required review |
|---|---|---|---|---|
| IF-01 | CamSource → CamCtrl | Local newest frame buffer | Camera rate | decode/frame drop and capture stamp provenance |
| IF-02 | CamCtrl → SprMeteor | RDS cam_ctrl.cam0..3, CAM1 header + 384×288 RGB24; CamFrameFeed pg | Per frame | calibration/view ID, size, source, age, sequence, pool |
| IF-03 | CamCtrl → health/diagnostics | CamHealthFeed pg, CamCtlIf.Status rpc | 1 Hz health | per-camera validity and absent/wrong-time states |
| IF-04 | CamCtrl → experimental stereo | RDS st0..3 up to 640×480 | Per frame | no current consumer; calibration/sync, pools |
| IF-05 | SprMeteor (planned) or SprScene (SIM_TRUTH) → WcTraj / SprCheck | SprFrameFeed + spr_meteor.grid RDS, WC six layers | 10 Hz nominal | header/payload identity, units/unknown, age, per-view validity; verify actual consumption |
| IF-06 | MavCtrl → WcTraj/WcCtrl | EgoStateFeed: ENU pose, heading, velocity, temporal validity | ~25 Hz when EKF valid | origin, covariance/quality, stale/missing/pause; current yaw_rate field reportedly left zero despite computed value |
| IF-07 | WcTraj → WcCtrl | TrajectoryFeed ≤80 points | 10 Hz | feasibility, expiry, frame/pose, stop/invalid semantics |
| IF-08 | WcCtrl → WcArbiter | WcProposalFeed v, omega, traj_seq, stale; diagnostic output | Per EgoState | missing/stale/invalid values, consent separate |
| IF-09 | WcArbiter → MavCtrl | MavDriveCmdFeed, only AUTO; MavRequestFeed | 20 ms arbiter tick; connector sends 20 Hz | sole owner, sequencing, authentication/fault handling |
| IF-10 | MavCtrl → WcArbiter | MavHealthFeed (2 Hz + change), MavStateFeed (10 Hz), MavEventFeed | Mixed | mode/armed/drive vs physical stop, lost source and reply |
| IF-11 | Authorized **onboard** controller client → WcArbiter | WcCtlIf.Request rpc: STATUS, ENGAGE, DISENGAGE, ESTOP, RELEASE, DISARM | Event | not a phone/Nina port; explicit authorization, no self-rearm, caller feedback |
| IF-12 | Behavior → motion intention | **Proposed**, not established contract | TBD | bounded goal, expiry, source, status/cancel, no bypass |
| IF-13 | SPR terrain → planner | Proposed SprFusedFeed + spr_terrain.fused RDS. Terrain library only | TBD on chair | common clock, confidence, age, unknown |
| IF-14 | Cameras/vehicle/state → HMI | EGG display engine, example web data only | TBD | Live feed, synchronization, validity and access control |
| IF-27 | Person or automatic → ChairSignals → display, lamp and sound outputs | `SignalRequestFeed`, `SignalStateFeed` of `system.signals` (not published yet) | Request at least twice a second. State 10 Hz and at each change | a request ends after its time. Only a person asks for the horn. Nothing that drives waits for it |

## Vehicle and peripheral boundaries

| Interface ID | Boundary | Current protocol | Review |
|---|---|---|---|
| IF-15 | Linux → R5F | MAVLink2 over serial or RPMsg tty, TCP/UDP alternatives in SITL | exclusive owner, version/signing, partial frames, link-loss/heartbeat, FS_* |
| IF-16 | R5F → Linux | ATTITUDE, LOCAL_POSITION_NED, HEARTBEAT, GPS/EKF/SYS_STATUS/RC/servo/ACK | transform, quality, state & acknowledgements; TIMESYNC unhandled |
| IF-17 | R5F sensor → A72 | RPMsg imu-cam; sim-state HIL-only | explicit version/time, no real use of sim-state. Camera IMUs are planned to move to IF-28 |
| IF-18 | Camera network → CamSource | Ethernet cameras: settings by protocol, video by streaming. Raw UDP only in this build. RTSP pending | clock and bitrate, availability, authentication, decode |
| IF-19 | Passenger physical stick → R5F | Force stick UART with grip and mode flags. The one-button rule of CH-REQ-11 is not in this frame yet | independent eligible control, validity and reclaim policy deferred |
| IF-20 | R5F → physical drive/brake state | Candidate design only | No approved electrical contract; qualify actual traction and independent stop |
| IF-21 | Deploy/management → runtime | Theia bundle, Colony proposed | artifact schema, exact versions, signing/authorization, inhibit during update |
| IF-22 | Remote human helper → R5F | ELRS. Separate channels for arming (5), brake release (7) and driving mode (8) planned | independent of A72; identity, role, takeover/reclaim, lost-link policy deferred |
| IF-23 | Independent VTX camera/video → helper | Concept selected, equipment/protocol TBD | independent video source, power, access, availability and loss status |
| IF-24 | Nina on phone ↔ onboard chair intent/status service | Proposed high-level semantic requests, clarification/cancel, scoped state/observed outcome; transport TBD | session/expiry/identity/order, revoke, no raw command or arming, resume via actual snapshot |
| IF-25 | Surround/status service → independent phone display | Proposed scoped stream on phone, live server pending | no implied clearance/stop, per-client routing/load/freshness, phone/Nina independent |
| IF-26 | Physical protection → traction boundary; state feedback as reviewed | Independent hardware concept; no approved electrical interface | qualify stop state, faults and recovery; not inferred from software acknowledgment |
| IF-28 | Camera nodes ↔ Linux | SPI7 owned by Linux, draft frame of 512 bytes, 100 Hz for each node, lamps down, IMU and sound up. Not built | no interrupt wire, so time comes from the chip select. CRC, lost node, restart. The R5F has no part in it |

## Command and safety interface ownership

`MavDriveCmd` carries speed and yaw rate and can request a pivot. `AckermannCmd` cannot turn in place. Separate drive requests, controller acknowledgements and observed brake state. Verify source-specific expiry on Linux loss and continued eligible human control. The default `mavcli` is read-only. Keep service and bench builds separate.

Verify IF-05 through IF-09 with real producer identities, frame, epoch, calibration and unknown-enum checks. SprMeteor has no fitted model and emits no frames. Drawn truth cannot verify learned vision. Obstacle stopping defaults off. [Phone intent](../design/CH-DES-007-phone-and-nina.md) and display remain separate contracts with no direct MAVLink access.
