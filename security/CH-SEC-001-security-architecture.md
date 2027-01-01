# Security architecture and control authority

| Control | Value |
|---|---|
| ID / revision | CH-SEC-001 / 0.3 · 2027-01-01 |
| Owner / scope | Chariot systems engineering · chair, personal phone, helper links, management and test environments |
| Status | Proposed implementation requirements. Protocol selection, remote authority and physical behavior remain open. |

The chair must distinguish **who may ask**, **which source L1 currently accepts**, and **what the chair actually did**. A validated identity answers only the first question. [ADR-002](../adr/ADR-002-independent-human-control.md) preserves eligible human control on Linux loss. [ADR-004](../adr/ADR-004-security-before-authority-policy.md) reserves takeover, reclaim and steering assistance for a later decision. This document defines checks that can be implemented and tested before those decisions.

## Assets and trust boundaries

Protect command ownership, the ability to stop, control availability, sensor and configuration integrity, and passenger privacy. Assume a lost phone, unexpected speech, a compromised client or Linux process, unreliable links, delayed traffic, an unauthorized service operator and a mistaken deployment are all possible. Test a valid but malfunctioning sender as well as an unknown one. Local network membership, a process name, a radio identifier and a transport address alone establish no entitlement.

| Domain and interface | Allowed operation and enforcement point | Excluded or unresolved |
|---|---|---|
| L0 physical protection, IF-26 | Independent protective action and physical feedback under a qualified design | No dependency on session, network or ordinary software permission. Actual hardware remains open. |
| Passenger stick, IF-19 | L1 validates input integrity, button state and freshness locally | A press of the button alone cannot authorize recovery from a stop. Transfer policy R-16 is open. |
| Helper ELRS, IF-22 | L1 evaluates receiver identity, link health and eligibility independently of A72 | Binding assurance, revocation, contention and loss response require R-16/R-21 evidence. |
| Helper VTX, IF-23 | Video source and helper indication of availability, age and identity must be evaluated separately | Video carries no command privilege. Where freshness cannot be established, reliance on that view remains unqualified. |
| Nina on personal phone, IF-24 | Chair intent service validates a scoped request for status, clarification, proposed goal or cancellation of the caller's request | No raw motion, arming, stop release, mode control, firmware access or direct IF-11. Voice and model output are untrusted input. |
| Display, IF-25 | HMI authorizes each principal, chair, stream and subscription independently | No implicit access to Nina, other viewers' streams, helper video or control. |
| Cameras and spatial data, IF-02/05/13/18 | Ingest binds the source to a configured view. Consumers verify provenance, source mode, timing and calibration compatibility. | Synthetic or stale observations cannot silently become live evidence. |
| L2 application, IF-09/11/12 | Restrict onboard control RPCs by caller and action. WcArbiter is the sole application drive publisher to MavCtrl. | Behavior, perception, diagnostics, debug tools and other publishers have no alternate command route. |
| L2 → L1, IF-15/16 | One connector owns the application transport. L1 independently validates source, mode, age and admissibility and reports actual selection. | Shared transport and heartbeats do not prove a fresh drive command. L1 must contain a faulty L2 within its independently enforced limits. |
| Deployment, IF-21 | Separate service identity for diagnostics, configuration and updates. Mutating operations require an observed, authorized maintenance state with motion inhibited. | Remove test command endpoints from operational profiles. A deployer has no standing driving privilege. |
| Workbench and testing | Explicit test identity and isolated endpoints, labelled truth, replay and learned sources | Reject real actuator destinations in simulation and synthetic command or truth sources in product configurations. |

The [system architecture](../architecture/CH-ARC-001-system-architecture.md) places the phone at L3, Linux/Theia at L2 and the R5F controller at L1. L0 covers independent physical protection.

L2 boundary controls belong in the scoped service, OS resource access and deployment configuration, including who may publish, attach to shared memory, open the connector or invoke control RPCs. Require authenticated, integrity-protected control and management exchanges across trust boundaries and confidentiality for private traffic. Document the mechanism, key ownership, peer verification, degraded behavior and residual exposure for each selected transport. Where legacy hardware cannot meet the claim, record the gap and restrict the affected capability. Keep RPMsg, raw MAVLink, TIPC, RDS and debug access off phone-facing services. Assess Linux compromise, shared power and remoteproc reset independently of link authentication.

## Admission and revocation

1. **Enroll.** Bind one device or service to a particular chair, principal and role through an accessible, owner-authorized enrollment flow. Record the grant issuer, scope, validity and revocation method. Keep credential material out of Git, logs and UI. Lost-device recovery must work without the lost device. A replacement gets a new identity. Define credential storage, rotation, expiry, recovery and local revocation per device. A disconnected peer may hold an old grant only until its original bounded expiry. Refuse renewal when revocation state cannot be established. Radio pairing and removal require separate receiver-specific evidence.
2. **Open a session.** Authenticate both endpoints, establish a fresh session generation and retrieve a current, scoped state snapshot. Reject unknown chair, incompatible contract, unavailable policy and stale generation. Never infer consent from connection, speech recognition, phone proximity or a previous session.
3. **Admit a request.** Before queuing and again before use, check chair and principal, action scope, current generation, request identity, ordering, freshness, cancellation, controller state and prerequisites. Bound queues and reject malformed, expired or out-of-scope requests with a reason. Repeat of the same request returns prior status without new execution or extending lifetime. Reject reuse of an ID with different content. Serialize competing admissions at the enforcing controller.
4. **Report outcome.** Distinguish rejected, accepted, executing, cancelled, expired, failed, completed and unknown. Correlate intent → application request → L1 selection → observed result. A phone cancellation withdraws that intent alone. Cancel racing completion must return the actual outcome or unknown. Delivery, software stop request, L1 acknowledgement and observed brake/standstill are separate facts.
5. **Invalidate.** Revoke affected grants and queued work at the enforcement point on revocation, expiry or generation change. A phone outage prevents renewal of phone-dependent work. Expire it within its bounded validity. Unrelated eligible controls retain their own validity. Stop invalidates pending motion and dominates new movement while active. Clearing a fault or reconnecting requires fresh state and a new authorized request before application motion. It must never replay prior work.

Use receiver-local monotonic deadlines with a bounded mapping for sender time and age uncertainty. Reject stale or unprovable age on motion-relevant paths. Never restart a lifetime by retrying, republishing or reconnecting. A new boot invalidates the previous clock epoch. [CH-REQ-001](../requirements/CH-REQ-001-initial-requirements.md) assigns measurement responsibilities. Exact wire fields belong in the component contracts.

## Threats, failure handling and evidence

| ID | Event | Required observable outcome | Verification |
|---|---|---|---|
| SEC-01 | Wrong chair, expired grant, replay or revoked phone/helper | Denial at the enforcing boundary, no new effect, minimal reason record. Assess radio capability separately. | VT-03, VT-05 |
| SEC-02 | Simultaneous sources, stop and renewed motion | At most one effective drive source, no bypass or implicit transfer, active stop blocks motion requests. Record conflict and selected source. | VT-03, VT-05 |
| SEC-03 | ELRS lost while video remains, frozen video with valid radio, both lost | Separate link indicators. Stale radio commands lose eligibility. Video failure is visible. Behavior requiring a takeover decision stays unresolved. | VT-05, VT-10 |
| SEC-04 | Connector hang, Linux loss, RPMsg interruption or restart | L1 expires application authority without relying on a final packet. Eligible independent paths remain available when L1 remains healthy. No automatic re-engagement. | VT-04 |
| SEC-05 | Ambiguous Nina request, unexpected model content, disconnect or cancel race | Typed, scoped requests only. Clarify ambiguity. Expired, cancelled or replayed intent produces no new action. | VT-03, VT-10 |
| SEC-06 | Unauthorized service, corrupt update, rollback or simulation mix-up | Refuse unauthorized mutation and wrong-target release. Keep recovery inhibited, distinguish previous approved release from an arbitrary downgrade. | VT-01, VT-12 |
| SEC-07 | Cross-client stream, recording leak or excessive subscriptions | Stop delivery to revoked clients, isolate subscriptions, shed excess display load and retain control service. | VT-10, VT-11 |
| SEC-08 | Physical tamper, shared power or controller loss | Declare loss of controller evidence. Assess common causes and independent protection separately. No inferred physical stop. | VT-04, VT-13 |

## Operations and owner decisions

Keep a bounded audit trail of pseudonymous principal, chair, session generation, request ID, source, age/clock quality, decision, reason, mode transition and observed result. Restrict export and access. Exclude credentials, speech, images and precise location by default. Recording requires an explicit purpose, authorized access, consent and retention/deletion policy. When a credential is lost, revoke it, invalidate active sessions, check the audit trail and verify rejection of the old identity before re-enrollment. Keep stop and valid independent controls available during service outages.

The owner needs the following evidence before choosing the remaining authority rules. Capture decisions in an ADR and add the resulting cases to VT-05.

- **R-12/R-18/R-22** — demonstrate enrollment, revocation, accessible cancellation, per-client isolation and the actual Nina Pocket ABI. The [E2 survey](../research/README.md#evidence-that-is-not-published) found a plain TCP Metis path and a plugin version gap. Keep the initial integration simulated or read-only until its enforcement is demonstrated.
- **R-16/R-21** — compare helper stop only and explicit transfer while the stick's button is held. Specify source indication, loss during handover, passenger reclaim, release authority and behavior when the helper loses the view. Check accessibility and independent link availability. The one-button rule of 2026-12-31 (CH-REQ-11) replaces the grip. Keep the grip behavior seen earlier as an [E1 source observation](../research/README.md#evidence-that-is-not-published).
- **R-19** — compare advisory, L1-constrained and Linux-guided assistance. Identify who limits motion, prerequisites, and which independent functions survive each failure. No ASSISTED behavior is selected by this revision.

[Interface IDs](../interfaces/CH-IF-001-interface-baseline.md) · [Hazards](../safety/CH-SAF-001-safety-concept.md) · [Verification cases](../verification/CH-VV-001-verification-strategy.md) · [Review register](../architecture/CH-ARC-003-review-register.md)

Design references for identity and device controls include [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) and [NIST's IoT device capability catalogue](https://pages.nist.gov/IoT-Device-Cybersecurity-Requirement-Catalogs/technical/). Chariot-specific allocations and open policy choices are engineering proposals.
