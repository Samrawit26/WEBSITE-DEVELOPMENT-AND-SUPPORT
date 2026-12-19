# STORY-006 — Enhance Reporting with Historical Data

As an administrator, I want to track historical performance data, so that I can analyze trends over time.

**Release:** r2 · Reporting and Analytics (weeks 9–12)
**Owner:** Reporting System Developer
**Blocked by:** STORY-005

## The requirement this satisfies

- **REQ-079** (Functional, must) — The LMS must track historical performance data.

## How to build it

Implement historical data tracking in reports.

## Failure paths you must handle

- Historical data is missing
- Incorrect data in reports
- Filtering does not work

## Where this fits

**Workspace:** Reporting Dashboard · view historical data

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given past performance data, when I generate a report, then it should include historical trends.
- [ ] Given a historical report, when I filter by date, then it should display the correct data.
- [ ] Trust: Historical data access is logged.

When every box above is ticked, stop and show the demo.
