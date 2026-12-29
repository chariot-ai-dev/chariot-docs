# Research notes

**Status:** historical, non-normative. Proposals, estimates and reported results in this directory are not requirements or accepted decisions. When a decision follows from a note, record the decision in an [ADR](../adr/README.md) or a design document and link it here.

| Note | Scope |
|---|---|
| [Surround view v1](SURROUND-VIEW-design-v1.md) | November 2026. Projection surface, layouts, seams and acceptance checks for one view made from four cameras |

New notes should state their provenance, status (hypothesis, proposal, implemented, verified, superseded), assumptions, limits and the next validation step.

## Evidence that is not published

The documents cite surveys of the prototype, made on 2026-12-28. The surveys only read source code, configuration and logs; they ran nothing. They are not published because they describe private machines and list code and internal results from private repositories.

| Label | Subject |
|---|---|
| Report A | Deployment topology and hardware |
| Report B | Component interfaces |
| Report C | Perception and surround view |
| E1 | R5F firmware identity and command flow |
| E2 | V1 and V2 composition, phone and assistant interfaces |
| E3 | Build dependencies, configuration copies and external artifacts |

A statement that rests only on these surveys is **reported, not verified**, and readers cannot check it here. The [review register](../architecture/CH-ARC-003-review-register.md) and the tasks E-01 to E-09 in [CH-VV-001](../verification/CH-VV-001-verification-strategy.md) say which new evidence is needed.

References such as `chariot_ws@7a03231` name commits in private prototype repositories. They are kept as provenance.
