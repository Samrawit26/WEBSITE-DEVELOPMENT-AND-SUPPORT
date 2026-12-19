# STORY-019 — Implement Force Majeure Clause Handling

As a contract manager, I want contract obligations to be excused due to uncontrollable events, so that we can manage risks effectively.

**Release:** r3 · Integration and Support (weeks 13–16)
**Owner:** Contractual and Legal Handler
**Blocked by:** STORY-015

## The requirement this satisfies

- **REQ-188** (Safety, must) — Contract obligations may be excused due to uncontrollable events like acts of God or civil riots.

## How to build it

Develop a mechanism to identify and log uncontrollable events. Ensure audit logging captures the excusal of obligations.

## Failure paths you must handle

- Uncontrollable event not recognized due to missing data.
- Obligation excused incorrectly due to system error.
- Audit log fails to capture excusal decision.

## Where this fits

**Workspace:** Contract Management · excuse

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a contract is active, when an uncontrollable event occurs, then the system must allow obligations to be excused.
- [ ] Given an event is logged, when it is not recognized as uncontrollable, then the system must notify the contract manager for manual review.
- [ ] Trust: Given an obligation is excused, then an audit log must record the event and the decision.

When every box above is ticked, stop and show the demo.
