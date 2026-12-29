# ADR-002: Independent human control on Linux loss

- Status: Owner-confirmed direction only; detailed architecture/verification not accepted
- Revision: 2
- Date: 2026-12-30
- Decision authority: Project owner
- Scope: Independent human control on Linux loss
- Provenance: owner direction and design review of 2026-12-28. The review thread is not public.

## Context
The passenger steers locally. A helper uses independent ELRS control and VTX video.

## Decision
Preserve eligible independent human controls when Linux fails; expire application requests, no automatic re-engagement. Keep separate physical protection and controller admission. This is owner direction and a requirement awaiting verification, not approval of any grip/override priority.

The radio arming switch must work without Linux. Arming cannot release the parking brake. After engagement only a deliberate human action can release it, including a caregiver’s separate radio action. See [CH-REQ-12](../requirements/CH-REQ-001-initial-requirements.md).

Which Linux stop requests the controller must obey during passenger driving remains open.

## Consequences and validation
CH-REQ-02, CH-ARC-001, CH-SEC-001, R-03/16/19/21. Verify actual firmware/params, links, power, restart and qualified physical protection.

This ADR captures the bounded owner direction on the draft branch. It does not accept a physical design, risk, qualification result or the whole v0.1 architecture.
