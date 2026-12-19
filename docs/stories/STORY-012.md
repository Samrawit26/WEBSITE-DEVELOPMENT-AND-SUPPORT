# STORY-012 — Obtain Necessary Permits and Disclose Conflicts

As a contractor, I want to obtain necessary permits and disclose any conflicts, so that I comply with legal and contractual obligations.

**Release:** r0 · Initial Setup and Compliance (weeks 1–4)
**Owner:** Compliance Manager
**Blocked by:** nothing — you can start this now

## The requirement this satisfies

- **REQ-010** (Safety, must) — Contractor must obtain necessary permits required by City ordinance or State or Federal law before commencing services.
- **REQ-025** (Safety, must) — Contractor must disclose any significant outside interests that may conflict with contract performance.

## How to build it

Ensure all necessary permits are obtained from relevant authorities before commencing services. Implement a system for contractors to disclose any significant outside interests that may conflict with contract performance.

## Failure paths you must handle

- Permit application is rejected
- Disclosure is incomplete
- Audit log fails to record

## Where this fits

**Workspace:** Contractor dashboard · manage permits and disclosures

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given the contractor is preparing to commence services, when they apply for necessary permits, then they must obtain approval before starting work.
- [ ] Given the contractor has significant outside interests, when they are identified, then they must disclose them to the City.
- [ ] Trust: All permit applications and disclosures must be logged for audit purposes.

When every box above is ticked, stop and show the demo.
