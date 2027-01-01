# Hazard analysis and safety concept

| Control | Value |
|---|---|
| ID / revision | CH-SAF-001 / 0.4 · 2027-01-01 |
| Owner / scope | Systems engineering and qualified safety reviewers · passenger, helper, bystanders, service personnel and V2 rig operator |
| Status | Preliminary hazard analysis. Every residual risk is open. No authorization for physical operation, passenger trials or release. |

## Scope and method

Assess the entire chair from startup, transfer and manual driving through assistance, degraded operation, stopping, maintenance and restart. Include indoor operation with poor localization, reversing, tight spaces, occlusion, slopes, kerbs, loading, folding and foreseeable misuse. These are situations to analyze. The permitted operating conditions, chair identity, loads, surfaces, speeds, users and exclusions still require an owner decision under R-01.

For each hazard, identify the initiating event, exposure and harm, the function that can detect or contain it, the evidence needed and the remaining uncertainty. Assess normal use and credible combinations of failures, including faults that disable the proposed detector. Prefer removal of the cause, then independent protective controls. Document remaining limitations and accessible warnings. Evaluate any new hazard introduced by a control, including abrupt deceleration, loss of a valid human control or stranding the passenger.

The [review register](../architecture/CH-ARC-003-review-register.md) sets engineering priorities. A P0 item blocks the affected physical qualification. It does not estimate probability or severity. Intended use, exposure, as-built protections and approved risk criteria are incomplete. Do not assign numerical risk scores or infer low risk from missing incidents. For each row the named engineering owner supplies evidence, qualified reviewers evaluate the risk and control effectiveness, and the project owner records disposition under [governance](https://github.com/chariot-ai-dev/.github/blob/main/ENGINEERING-GOVERNANCE.md).

## Hazard register

All rows start **OPEN**. VT identifiers refer to [CH-VV-001](../verification/CH-VV-001-verification-strategy.md). Software tests address only their observable portion of a hazard. Hardware-dependent claims require separately authorized evidence.

| ID | Sequence and foreseeable harm | Required risk control and observable response | Evidence owner, trace and remaining gap |
|---|---|---|---|
| H-01 | A queued goal, stuck input or competing publisher survives startup or reconnect. Unexpected travel strikes or traps a person. | Inhibit automatic engagement. Reject old epochs and unauthorized publishers. Observe effective source and require fresh valid authorization after stop or restart. | Motion and firmware · CH-REQ-02/04 · VT-03/04/05 · R-03/16. Target boot and reset state unverified. |
| H-02 | Brake, driver, control output or power interruption defeats a stop or holding function. Chair rolls, traps or injures a person, especially on a slope. | Provide a qualified independent protective function. Distinguish request, controller response, energy state, standstill and continued holding. Unknown or contradictory feedback precludes a confirmed-stop indication. | Device and firmware · CH-REQ-04 · VT-05/13 · R-02/03. Independent stop, driver, brake and feedback design unresolved. |
| H-03 | Missed low obstacle, occlusion, stale/empty grid or incompatible camera/model view permits collision with a person or object. | Validate the entire view, pose, grid and swept path. Preserve unknown coverage. Withhold affected clearance-dependent authorization on invalid evidence. Assess missed detection and hazardous false stop. | Perception, spatial and motion · CH-REQ-06 · VT-06/07/08 · R-04/06/07/09. End-to-end protection unproven. |
| H-04 | Drop-off, slope, caster movement, load transfer or abrupt braking overturns the chair or ejects the passenger. | Keep unobserved ground and unknown steps distinct from traversable surface. Define and qualify the stability and braking envelope by configuration and load. Exclude unsupported environments from a claim. | Device and motion · CH-REQ-04/06 · VT-07/13 · R-01/02/09. Stability limits and step coverage open. |
| H-05 | Grip fault, helper contention, radio loss, frozen VTX or Linux failure removes control or passes it unexpectedly. Passenger cannot steer away from danger. | Validate each source independently. Indicate actual owner and loss. Expire invalid authority, preserve eligible human paths and avoid implicit transfer. Evaluate loss of video separately. | Firmware, vehicle and HMI · CH-REQ-02/03/05 · VT-04/05/10 · R-03/16/19/21. Priority and recovery open. |
| H-06 | Incompatible pack, motor driver, charging, regeneration, short circuit or overheating causes fire, burns or sudden loss of power and braking. | Verify actual ratings, protection coordination, thermal limits, fault containment and the effect of power loss on holding. Escalate incompatible or unknown parts for qualified review. | Device · CH-REQ-04 · VT-11/13 · R-02/17. Driver selection and the reported 8S/BTS candidate mismatch remain open. |
| H-07 | Indoor EKF invalidity, wrong origin, clock jump or stale pose shifts the planned path into a hazard. | Check pose quality, frame, epoch and age at use. Invalidate affected plans on discontinuity. Require fresh coherent state before a new pose-dependent request. | Vehicle, spatial and motion · CH-REQ-06 · VT-06/07 · R-06/09/15. Sensor availability and indoor position source unresolved. |
| H-08 | Unauthorized change, failed update, overloaded computer or shared reset removes protective behavior or restores old commands. Injury follows lost control. | Enforce service separation, verify compatible release, isolate essential resources, detect deadline and supervision loss, recover inhibited and retain audit evidence. | Integration and firmware · CH-REQ-02/04/08 · VT-01/04/11/12/13 · R-05/11/12/17. Common-cause independence unverified. |
| H-09 | Stale surround stream, misleading overlay, misheard goal or ambiguous status causes a passenger/helper to act on an incorrect belief. | Identify source, age, unavailable coverage, effective mode and outcome. Clarify ambiguity and provide accessible cancellation. Never present an inference as physical clearance. | HMI and intent · CH-REQ-01/03 · VT-03/10 · R-10/13/18/22. Human comprehension and actual handset evidence open. |
| H-10 | Mount displacement, cable snag or folding interference changes calibration, restricts transfer, obstructs controls or injures the rig carrier. | Review mounting, retention, routing, access and clearance. Bind calibration to measured rig revision and invalidate after movement. Record deviations and inspect before reuse. | Device and perception · CH-REQ-06/07/08 · VT-09/13 · R-01/06. Actual mounts, rig and as-built measurements open. |
| H-11 | Late detection, an unmapped crossing or a kerb ramp lets the chair enter a car road by itself. | Treat unknown ground as road. Stop before the kerb even at lights, explain and hand over. Require a human restart beyond the road. Distinguish driveways and cycle paths. | Intent and motion · CH-REQ-09/14 · VT-07/10. Simulation has yet to prove containment. The cameras have not been shown to see a kerb going down in time, so they alone do not permit self-driving beside or towards a road. |
| H-12 | A car strikes the chair during a human crossing. The helper has poor sight, delayed video or a lost radio link. | Warn the driver of approaching cars without steering or braking in response. Check visibility, delay and loss of each link separately. | HMI and firmware · CH-REQ-05/10 · VT-05/07/10. Acceptable delay and loss response open. |
| H-13 | The 12 V camera cable is plugged into an SPI socket, or the other way round. The computer is destroyed and assistance is lost. | Use connectors that do not fit each other. Colour and label alone are not enough. | Device · CH-REQ-04 · VT-13. Connector open. |
| H-14 | In a crowd the chair passes too near, or backs into a person or off a kerb. | Same rules backwards as ahead. Slow, creep and stop by distance. Keep a way to stop. Do not back into ground that no camera sees. | Motion and perception · CH-REQ-18/19 · VT-07/13. The distances were reduced on 2027-01-01, for simulation only. Braking and rear view unmeasured. |
| H-15 | By hand nothing holds the chair back. A wrong push, a spasm or a faulty stick drives it into a person, a wall or over a kerb. | Warn early. Stop on release and on a lost stick link. Limit speed. Provide an independent stop that does not pass through the stick. Decide before a person rides whether full control stays. | Motion, firmware and device · CH-REQ-11/15/16 · VT-05/13. Owner decision for the real chair and independent stop open. |
| H-16 | A lamp shows the wrong side, or stays dark when Linux has failed, and a person misreads the chair. | End a request when its time is over. Without a link both sides blink. State that the stop lamp then shows nothing. | Vehicle and device · CH-REQ-23 · VT-10/11. No lamp exists. |

## Critical decisions and failure sequences

### Application loss and common causes · H-01, H-02, H-05, H-08

Separate a silent application with a live connector from complete loss of A72/Linux or RPMsg. The connector can issue a fallback only while it is alive. L1 must independently bound the lifetime of an application command. Continued GCS or radio traffic cannot extend an unrelated request. On restart discard queued motion and old consent. Preserve independent eligible control when L1 remains healthy. Do not silently select a new driver.

A shared power loss or a kernel remoteproc action that also resets L1 defeats the premise of independent control. Trace the reset domains, power, actual output behavior and independent protection as a separate case. If L1 is unavailable, report controller state unknown and evaluate L0. A missing heartbeat alone proves neither braking nor retained authority. See [SEC-04](../security/CH-SEC-001-security-architecture.md) and VT-04.

### Obstacle response and indoor localization · H-03, H-04, H-07

In [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim), obstacle stopping is off by default. No visual model is fitted.

A fresh grid alone says nothing about whether WcTraj actually consumes the relevant layer. Trace a persistent goal through IF-05 to IF-09 with an obstacle on the swept path, a clear comparison, a low obstacle, a coverage gap, and a stale or occluded view. Check both false clearance and inappropriate sudden intervention. Verify the ground-band convention, camera view, model digest, predicted footprint, geometry and effective configuration on every run.

For a proposed protective claim, the usable observed distance along the entire swept footprint must cover worst-case travel during sensing, processing, communication and actuation delay, subsequent braking travel, and approved uncertainty margins. Use compatible reference instants and units so delay is counted once. Include load, slope, surface, turning, reverse and model/calibration uncertainty. The resulting limit needs independent measurement and review. A simulated stop supplies no physical braking distance. Outside the crossing warning rule, manual intervention policy remains open.

Position-dependent guidance requires a valid position source and current frame transform. The [E1 survey](../research/README.md#evidence-that-is-not-published) reports a position prerequisite and lacks confirmed encoder evidence. Exercise loss, frozen pose, origin reset and restoration. Heading alone cannot establish position. A rejected guidance request must be visible and cannot fall back to a different motion mode automatically.

### Camera loss in assisted drive · H-03, H-04, H-07, H-09

One common fault handler must switch to defensive driving if one camera is lost. Loss of all usable views requires a stop request. Neither response is in the tag.

Proposed response under CH-REQ-06/13 and VT-07 uses per-view validity and freshness. Report affected views, mode and reason to motion and display. Invalidate dependent coverage, including remembered clear cells. Slow down and allow only maneuvers supported by current observations. Withhold an unsupported maneuver and request an assisted stop. Preserve independent protection and eligible human control.

R-04/R-06 remain open for speed, loss timeout, coverage thresholds, two or three lost cameras, recovery criteria and observations. A returning frame alone cannot restore clearance or restart a stopped drive.

### Position without wheel sensors · H-07, H-11

The chair will probably have no wheel sensors. The direction is to combine cameras, GPS, a map and IMUs, so that no single sensor has to be right. A first simulated test was useful and also showed a dangerous case: the position can lock onto a wrong place and look certain. A reliable "I am not sure" and a stop on it are needed before any use.

### Stop evidence and recovery · H-01, H-02, H-09

Record independently the stop request, acknowledgement, selected controller state, physical output/drive state, observed speed and holding state, each with source and freshness. A zero command, HOLD or disarm is evidence at the controller layer only. Contradictions or missing feedback require an explicit unknown indication and investigation before any physical claim. Recovery must address the initiating fault, revalidate eligibility and obtain new authorization. Resetting a stop and starting motion are separate actions.

Under CH-REQ-11/12, a press of the stick's button alone must stop assisted travel. The stick alone conveys a wish. Button and stick together take over, so a startled grab can also start a takeover: test it. Letting both go stops, except after 2 s of driving ahead, when the chair goes on by itself. Test that this is understood. Check reverse steering on the chair. Keep the magnetic parking brake on except for motion. In self-driving it closes after 5 s at rest. In all modes only deliberate human release, including a caregiver’s separate radio action, may reopen it. Arming by radio without Linux, a held grip at arming, zero command, cleared fault, software mode change or Linux request must never release it. Which Linux stop requests apply during passenger control remains open.

Apply CH-REQ-14 to the whole swept path. Its box excludes protruding limbs, bags, pose and map error and stopping distance. Assess these separately before claiming clearance.

## Closure record and review triggers

For each hazard record the affected variant and users, evidence-linked severity and probability assessment with uncertainty, acceptance criteria and authority, controls and implementation revisions, test results, secondary hazards, residual risk, independent reviewer and dated owner decision. Record missing evidence as open. Reassess after an incident or near miss, new operating environment, change in control policy, firmware, geometry, model, timing, power, mounting or maintenance behavior. Link implementation defects to their hazard even after a fix merges.

[G0–G5 criteria](../verification/CH-VV-001-verification-strategy.md) · [Requirements](../requirements/CH-REQ-001-initial-requirements.md) · [BOM](../hardware/BOM.md) · [Hardware design](../design/CH-DES-005-hardware-integration.md) · [V2 rig](../hardware/CH-HW-001-camera-rig-v2.md)

Scope references for qualified review are [ISO 14971:2019](https://www.iso.org/standard/72704.html) for risk management and [ISO 7176-14:2022](https://www.iso.org/standard/72408.html) for powered wheelchair power and control systems. Check applicability, amendments and jurisdiction before a conformity assessment. This analysis claims no compliance.
