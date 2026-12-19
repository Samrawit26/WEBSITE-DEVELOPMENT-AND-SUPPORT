# STORY-010 — Implement Performance Monitoring Dashboards

As a performance manager, I want to monitor LMS performance, so that I can ensure service level adherence.

**Release:** r4 · Performance Monitoring and Training (weeks 17–20)
**Owner:** Performance and Training Facilitator
**Blocked by:** STORY-009

## The requirement this satisfies

- **REQ-088** (Functional, must) — The LMS must include performance metrics and dashboards for monitoring contractor performance.

## How to build it

Develop dashboards displaying key performance metrics.

## Failure paths you must handle

- Metrics are inaccurate
- Alerts do not trigger
- Dashboard fails to load

## Where this fits

**Workspace:** Performance Dashboard · view metrics

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given performance metrics, when displayed, then they should reflect real-time data.
- [ ] Given a performance issue, when detected, then it should trigger an alert.
- [ ] Trust: Performance data is logged and auditable.

When every box above is ticked, stop and show the demo.
