# STORY-018 — Ensure Proposals Reflect Best Terms

As a proposal manager, I want proposals to reflect the best terms from both a technical and pricing standpoint, so that we can offer competitive and compliant solutions.

**Release:** r1 · Course Management and Live Lectures (weeks 5–8)
**Owner:** Compliance Manager
**Blocked by:** STORY-005

## The requirement this satisfies

- **REQ-136** (Safety, must) — Proposals must reflect the best terms from both a technical and pricing standpoint.

## How to build it

Implement logic to evaluate and select the best terms from available options. Ensure audit logging captures the decision-making process.

## Failure paths you must handle

- System fails to select optimal terms due to outdated data.
- Proposal flagged incorrectly due to misconfigured rules.
- Audit log fails to capture decision rationale.

## Where this fits

**Workspace:** Proposal Management · review

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a new proposal is being created, when the system evaluates terms, then it must select the best technical and pricing terms available.
- [ ] Given a proposal is submitted, when terms are not optimal, then the system must flag it for review.
- [ ] Trust: Given a proposal is finalized, then an audit log must record the terms selected and the rationale.

When every box above is ticked, stop and show the demo.
