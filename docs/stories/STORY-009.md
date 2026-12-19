# STORY-009 — Assign Dedicated Technical Support

As a support manager, I want to assign a dedicated support individual, so that DFR needs are met efficiently.

**Release:** r3 · Integration and Support (weeks 13–16)
**Owner:** Technical Support Coordinator
**Blocked by:** STORY-008

## The requirement this satisfies

- **REQ-082** (Functional, must) — A dedicated technical support individual must be assigned to the DFR account.

## How to build it

Assign and train a dedicated support individual for DFR.

## Failure paths you must handle

- Support request is not assigned
- Escalation fails
- Response times are too slow

## Where this fits

**Workspace:** Support Dashboard · assign support

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a support request, when assigned, then the dedicated individual should respond promptly.
- [ ] Given a support issue, when escalated, then it should follow the escalation matrix.
- [ ] Trust: Support interactions are logged.

When every box above is ticked, stop and show the demo.
