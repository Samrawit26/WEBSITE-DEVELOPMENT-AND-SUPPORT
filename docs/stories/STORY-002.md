# STORY-002 — Ensure Compliance with City Codes

As a contractor, I want to ensure compliance with City codes, so that I meet legal requirements.

**Release:** r0 · Initial Setup and Compliance (weeks 1–4)
**Owner:** Compliance Manager
**Blocked by:** nothing — you can start this now

## The requirement this satisfies

- **REQ-013** (Safety, must) — The LMS must comply with all applicable City codes and ordinances, and State and Federal laws.
- **REQ-014** (Safety, must) — Contractor must maintain independent contractor status and not be an agent or employee of the City.
- **REQ-016** (Safety, must) — Contractor's actions must not make them an agent or employee of the City, nor eligible for City employee benefits.

## How to build it

Review and implement compliance requirements as per City codes.

## Failure paths you must handle

- Non-compliance detected during audit
- Failure to update compliance requirements
- Incorrect compliance logging

## Where this fits

**Runs headless:** Compliance Audit — no page shows this; it is background work.

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given the LMS, when it is audited, then it should comply with all applicable City codes.
- [ ] Given a compliance requirement, when it changes, then the system should update to reflect the change.
- [ ] Trust: Compliance changes are logged and auditable.

When every box above is ticked, stop and show the demo.
