# Chariot Engineering Documentation

This repository is the authoritative documentation home for Chariot, an intelligent powered-wheelchair engineering project. Engineering governance is established in [CH-GOV-001](https://github.com/chariot-ai-dev/.github/blob/main/ENGINEERING-GOVERNANCE.md).

## Documentation map

| Area | Purpose |
|---|---|
| [System definition](system/README.md) | Intended use, stakeholders, operational concept and system boundaries |
| [Requirements](requirements/README.md) | Traceable functional, performance, safety and non-functional requirements |
| [Architecture](architecture/README.md) | Functional/logical/physical/runtime views and responsibilities |
| [Interfaces](interfaces/README.md) | Message and API contracts, units, frames, timing, faults |
| [Design](design/README.md) | Detailed subsystem designs |
| [Hardware](hardware/README.md) | Chair and camera geometry, camera frame, and where configuration, BOM and CAD are |
| [Safety](safety/README.md) | Hazard and risk evidence, safety concept and test constraints |
| [Security](security/README.md) | Identity, scope, session authority, trust boundaries, revocation and link-loss model |
| [Verification](verification/README.md) | Requirements verification strategy, test cases and evidence |
| [Deployment](deployment/README.md) | Hardware/software topology, versions, deployment and provisioning |
| [Plan](plan/README.md) | Milestones to the end of the project, work packages, order |
| [ADRs](adr/README.md) | Architecture Decision Records |
| [Migration](migration/README.md) | Component review and migration records |
| [Research](research/README.md) | Historical evidence and non-normative prototypes |

## State on 2027-01-02

Nothing has driven a real chair. The evidence behind each line is in [CH-VV-001](verification/CH-VV-001-verification-strategy.md).

| Area | State |
|---|---|
| Simulation | A cockpit drives the simulated chair in CARLA: by hand, by itself among people, backwards, and into a parking place that a person touches. A crowd hall measures it among many people |
| Joystick | One push button on top of the stick. By hand the system only warns |
| Limits | 1.5 m/s. 0.30 m from roads and unknown ground. Near people slow, creep and stop at 0.30, 0.20 and 0.10 m |
| Not connected | product planner, rules, perception, controller and display do not drive the simulated chair together yet |
| On the board | the driving software runs as one signed package under the supervisor on the BeagleBone AI-64, without motor power. The network is measured there with CARLA pictures |
| Review | [CH-ARC-004](architecture/CH-ARC-004-architecture-review-2027-01.md): the package, the cockpit and the board experiments share no interface yet |
| Current step | the spine: one thin chain of product code from picture to wheel command, hardware in the loop. See the [plan](plan/CH-PLN-001-work-plan-and-milestones.md) |
| After that | the product code drives the simulation; views in turn, range and tracks on the board; real cameras; then a bench test with wheels off the ground |
| Hardware | cables, lamps, horn and camera nodes decided in outline. Nothing of it is built |

## Repositories

| Repository | Holds |
|---|---|
| [chariot](https://github.com/chariot-ai-dev/chariot) | integration, source lock, compositions, [status](https://github.com/chariot-ai-dev/chariot/blob/main/STATUS.md) |
| [chariot-device](https://github.com/chariot-ai-dev/chariot-device) | pins, schematics, wiring, geometry numbers |
| [chariot-hardware](https://github.com/chariot-ai-dev/chariot-hardware) | CAD, print files, hardware as configured, BOM |
| [chariot-third-party](https://github.com/chariot-ai-dev/chariot-third-party) | pinned foreign sources |

All repositories and their boundaries: [CH-ARC-002](architecture/CH-ARC-002-platform-and-repositories.md).

## Implementation guidance · revision 0.4 · 2027-01-01

Start with the [system and non-functional requirements](requirements/CH-REQ-001-initial-requirements.md). Each row links to a verification case by ID. The [security architecture](security/CH-SEC-001-security-architecture.md) defines admission and revocation. The [hazard analysis](safety/CH-SAF-001-safety-concept.md) tracks open hazards and the evidence needed to evaluate them. The [verification criteria](verification/CH-VV-001-verification-strategy.md) separate reproducibility, simulation, recorder and physical claims.

For migration checks use VT-01 and VT-02. For independent human control during Linux loss follow CH-REQ-02 through VT-04. Report an implementation conflict with the requirement ID, exact revision and observed behavior in the [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues).

## Architecture and design references

- [System definition and operational concept](system/CH-SYS-001-system-definition.md)
- [System architecture](architecture/CH-ARC-001-system-architecture.md) and [Perotheia platform/repositories](architecture/CH-ARC-002-platform-and-repositories.md)
- [Detailed subsystem designs](design/README.md), [interface baseline](interfaces/CH-IF-001-interface-baseline.md), [deployment topology](deployment/CH-DEP-001-deployment-topology.md)
- [System requirements](requirements/CH-REQ-001-initial-requirements.md), [owner-direction ADRs](adr/README.md), [security model](security/CH-SEC-001-security-architecture.md), [hazard analysis](safety/CH-SAF-001-safety-concept.md) and [verification stages/gates](verification/CH-VV-001-verification-strategy.md)
- [Architecture review of 2027-01-02](architecture/CH-ARC-004-architecture-review-2027-01.md) and the [work plan with milestones](plan/CH-PLN-001-work-plan-and-milestones.md)
- [Owner review register R-01–R-22](architecture/CH-ARC-003-review-register.md) — open decisions and evidence tasks; discussion in the [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues)
- [Research notes](research/README.md): the surround-view study, and what the prototype source surveys cited as A, B, C, E1, E2 and E3 are

## Start here

- [Hardware as configured](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/CONFIGURATION.md) and [bill of materials](https://github.com/chariot-ai-dev/chariot-hardware/blob/main/BOM.md)
- [Wheelchair geometry and camera placement](hardware/geometry-and-camera-placement.md) (measured reference geometry v4, not a calibration)
- [V2 hand-carried camera rig (near-term design brief)](hardware/CH-HW-001-camera-rig-v2.md) and [Nina/personal phone](design/CH-DES-007-phone-and-nina.md), with its [requirements](requirements/CH-REQ-002-phone-application.md)

The [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim) pre-release covers software simulation only. It confers no gate approval. The engineering criteria remain proposed and physical qualification remains open. V1 retains CARLA visual SITL; V2 real camera frame; V3 future chair. Security precedes takeover/reclaim and assisted steering policy. Research is historical; only reviewed requirements and accepted decisions are normative. The owner's approval of governance does not promote prototype figures, configurations or behavior into approved requirements.

## Provenance and licence

This repository starts with the documents as of 2026-12-29. They were written in a private repository, whose history and review threads are not public. The documents mark what is accepted, proposed or only reported.

`assets/auriga.png` was made with an image generator.

Licensed under the [Apache License 2.0](LICENSE).
