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
| [Hardware](hardware/README.md) | As-built hardware, selected parts, BOM, chassis and camera geometry |
| [Safety](safety/README.md) | Hazard and risk evidence, safety concept and test constraints |
| [Security](security/README.md) | Identity, scope, session authority, trust boundaries, revocation and link-loss model |
| [Verification](verification/README.md) | Requirements verification strategy, test cases and evidence |
| [Deployment](deployment/README.md) | Hardware/software topology, versions, deployment and provisioning |
| [ADRs](adr/README.md) | Architecture Decision Records |
| [Migration](migration/README.md) | Component review and migration records |
| [Research](research/README.md) | Historical evidence and non-normative prototypes |

## Implementation guidance · revision 0.3 · 2026-12-30

Start with the [system and non-functional requirements](requirements/CH-REQ-001-initial-requirements.md). Each row links to a verification case by ID. The [security architecture](security/CH-SEC-001-security-architecture.md) defines admission and revocation. The [hazard analysis](safety/CH-SAF-001-safety-concept.md) tracks open hazards and the evidence needed to evaluate them. The [verification criteria](verification/CH-VV-001-verification-strategy.md) separate reproducibility, simulation, recorder and physical claims.

For migration checks use VT-01 and VT-02. For independent human control during Linux loss follow CH-REQ-02 through VT-04. Report an implementation conflict with the requirement ID, exact revision and observed behavior in the [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues).

## Architecture and design references

- [System definition and operational concept](system/CH-SYS-001-system-definition.md)
- [System architecture](architecture/CH-ARC-001-system-architecture.md) and [Perotheia platform/repositories](architecture/CH-ARC-002-platform-and-repositories.md)
- [Detailed subsystem designs](design/README.md), [interface baseline](interfaces/CH-IF-001-interface-baseline.md), [deployment topology](deployment/CH-DEP-001-deployment-topology.md)
- [System requirements](requirements/CH-REQ-001-initial-requirements.md), [owner-direction ADRs](adr/README.md), [security model](security/CH-SEC-001-security-architecture.md), [hazard analysis](safety/CH-SAF-001-safety-concept.md) and [verification stages/gates](verification/CH-VV-001-verification-strategy.md)
- [Owner review register R-01–R-22](architecture/CH-ARC-003-review-register.md) — open decisions and evidence tasks; discussion in the [issue tracker](https://github.com/chariot-ai-dev/chariot-docs/issues)
- [Research notes](research/README.md): the surround-view study, and what the prototype source surveys cited as A, B, C, E1, E2 and E3 are

## Start here

- [Living hardware and BOM checklist](hardware/BOM.md)
- [Wheelchair geometry and camera placement](hardware/geometry-and-camera-placement.md) (measured reference geometry v4, not a calibration)
- [V2 hand-carried camera rig (near-term design brief)](hardware/CH-HW-001-camera-rig-v2.md) and [Nina/personal phone](design/CH-DES-007-phone-and-nina.md)

The [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim) pre-release covers software simulation only. It confers no gate approval. The engineering criteria remain proposed and physical qualification remains open. V1 retains CARLA visual SITL; V2 real camera frame; V3 future chair. Security precedes takeover/reclaim and assisted steering policy. Research is historical; only reviewed requirements and accepted decisions are normative. The owner's approval of governance does not promote prototype figures, configurations or behavior into approved requirements.

## Provenance and licence

This repository starts with the documents as of 2026-12-29. They were written in a private repository, whose history and review threads are not public. The documents mark what is accepted, proposed or only reported.

`assets/auriga.png` was made with an image generator.

Licensed under the [Apache License 2.0](LICENSE).
