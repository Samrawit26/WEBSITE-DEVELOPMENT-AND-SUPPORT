# STORY-013 — Implement Escalation Matrix and Termination Protocols

As a city official, I want an escalation matrix and termination protocols, so that critical issues are managed effectively and contracts can be terminated if necessary.

**Release:** r0 · Initial Setup and Compliance (weeks 1–4)
**Owner:** Compliance Manager
**Blocked by:** nothing — you can start this now

## The requirement this satisfies

- **REQ-022** (Safety, must) — City may terminate the contract with at least ten days' notice for cause or convenience.
- **REQ-115** (Safety, must) — An escalation matrix must include key contacts available 24/7 for critical issues.

## How to build it

Create an escalation matrix with 24/7 contact details for key personnel. Implement a protocol for issuing termination notices with at least ten days' notice.

## Failure paths you must handle

- Escalation contact is unavailable
- Termination notice is not logged
- Audit log fails to record

## Where this fits

**Workspace:** City management portal · manage escalations and terminations

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a critical issue arises, when it is reported, then the escalation matrix must be used to contact key personnel 24/7.
- [ ] Given a decision to terminate a contract is made, when the notice is issued, then it must be at least ten days before termination.
- [ ] Trust: All escalations and terminations must be logged for audit purposes.

When every box above is ticked, stop and show the demo.
