# STORY-007 — Provide Compliance Reports

As a compliance officer, I want to generate compliance reports, so that I can ensure adherence to regulations.

**Release:** r2 · Reporting and Analytics (weeks 9–12)
**Owner:** Reporting System Developer
**Blocked by:** STORY-006

## The requirement this satisfies

- **REQ-047** (Safety, must) — Payments and settlements must be subject to City audit rights.

## How to build it

Develop compliance report templates and generation logic.

## Failure paths you must handle

- Compliance report is inaccurate
- Report generation fails
- Regulatory changes are not reflected

## Where this fits

**Workspace:** Compliance Dashboard · generate compliance report

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a compliance report request, when generated, then it should meet all regulatory requirements.
- [ ] Given a report, when reviewed, then it should be accurate and complete.
- [ ] Trust: Compliance report generation is logged.

When every box above is ticked, stop and show the demo.
