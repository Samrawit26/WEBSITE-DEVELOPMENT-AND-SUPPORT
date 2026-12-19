# STORY-008 — Integrate with City Platforms

As a system integrator, I want to integrate the LMS with City platforms, so that data is centralized and consistent.

**Release:** r3 · Integration and Support (weeks 13–16)
**Owner:** Integration Specialist
**Blocked by:** STORY-007

## The requirement this satisfies

- **REQ-084** (Functional, must) — The LMS must support seamless integration with existing platforms used by the City of Dallas.
- **REQ-121** (Functional, must) — The LMS must include network integration, user training, and driver updates.

## How to build it

Use City platform APIs for integration and data sync.

## Failure paths you must handle

- Integration fails
- Data inconsistency detected
- API changes break sync

## Where this fits

**Runs headless:** Data Sync Job — no page shows this; it is background work.

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given City platform APIs, when integrated, then data should sync correctly.
- [ ] Given a data sync, when it completes, then all records should be consistent.
- [ ] Trust: Integration actions are logged.

When every box above is ticked, stop and show the demo.
