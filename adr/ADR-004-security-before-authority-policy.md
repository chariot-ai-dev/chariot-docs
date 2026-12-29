# ADR-004: Security before takeover and assistance policy

- Status: Owner-confirmed direction only; detailed architecture/verification not accepted
- Date: 2026-12-28
- Decision authority: Project owner
- Scope: Security before takeover and assistance policy
- Provenance: owner direction and design review of 2026-12-28. The review thread is not public.

## Context
Owner expressly deferred takeover priority and recovery to review after security model. Intended remote helper radio/VTX and local assistant via embedded autopilot; ArduRover source verified, actual deployed version pending.

## Decision
Sequence security/authority and safety review before selecting helper takeover, passenger reclaim, lost link and assisted steering realization. No final policy or mode chosen. Existing joystick arbitration is evidence, not normative.

## Consequences and validation
CH-SEC-001, CH-SAF-001, CH-DES-001, R-12/16/19. Owner reviews identity, scope, session, revocation, conflict/loss; verify controller/firmware and actual hardware.

This ADR captures the bounded owner direction on the draft branch. It does not accept a physical design, risk, qualification result or the whole v0.1 architecture.
