# STORY-003 — Generate Initial Reports

As an administrator, I want to generate initial reports, so that I can review system usage and compliance.

**Release:** r0 · Initial Setup and Compliance (weeks 1–4)
**Owner:** Reporting System Developer
**Blocked by:** nothing — you can start this now

## The requirement this satisfies

- **REQ-078** (Functional, must) — The LMS must generate reports in PDF and Excel formats.
- **REQ-047** (Safety, must) — Payments and settlements must be subject to City audit rights.

## How to build it

Implement report generation in PDF and Excel formats.

## Failure paths you must handle

- Report generation fails
- Incorrect report format
- Report data is incomplete

## Where this fits

**Workspace:** Reporting Dashboard · generate report

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given the LMS, when I request a report, then it should generate in PDF format.
- [ ] Given a report request, when the format is Excel, then it should generate correctly.
- [ ] Trust: All report generation requests are logged.

When every box above is ticked, stop and show the demo.
