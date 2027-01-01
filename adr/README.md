# Architecture decision records

Status: proposed, accepted, superseded or rejected. Use unique IDs and one record per consequential decision. [Engineering governance](https://github.com/chariot-ai-dev/.github/blob/main/ENGINEERING-GOVERNANCE.md); [ADR template](template.md).

These records capture owner-confirmed **direction only**, not the acceptance of the overall architecture or verified physical behavior.

| ADR | Bounded decision | Remaining review |
|---|---|---|
| [ADR-001](ADR-001-personal-phone-and-nina.md) | Nina on personal phone; independent remote display | Actual integration |
| [ADR-002](ADR-002-independent-human-control.md) | Independent passenger/ELRS control remains eligible on Linux loss, app requests expire | Actual controller behavior and authority policy |
| [ADR-003](ADR-003-verification-stages-and-carla.md) | V1 CARLA visual SITL, V2 frame recordings, V3 future prototype | Test gates, exact variants, migration |
| [ADR-004](ADR-004-security-before-authority-policy.md) | Security review before helper takeover/recovery and assistance mode decisions | Security/authority and safety model |
| [ADR-005](ADR-005-repository-layout-and-locks.md) | Repository layout, dependency allowlist, single configuration owners, source and artefact locks (accepted). Amended 2027-01-01: chariot-hardware, chariot-third-party | Per-component migration, B1 allowlist confirmation |
| [ADR-006](ADR-006-source-lock-schema.md) | Proposed versioned source-lock schema, immutable inputs and generated build resolution | Owner acceptance, master implementation and scoped validation |

[Review register](../architecture/CH-ARC-003-review-register.md).
