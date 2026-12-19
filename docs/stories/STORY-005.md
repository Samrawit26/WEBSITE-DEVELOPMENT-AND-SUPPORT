# STORY-005 — Enable Live Online Lectures

As a learner, I want to attend live lectures, so that I can engage with instructors in real-time.

**Release:** r1 · Course Management and Live Lectures (weeks 5–8)
**Owner:** User and Course Management Implementer
**Blocked by:** STORY-004

## The requirement this satisfies

- **REQ-076** (Functional, must) — The LMS must provide live, online lectures within the platform.

## How to build it

Integrate live streaming capabilities for lectures.

## Failure paths you must handle

- Lecture streaming fails
- Recording does not save
- Learners cannot join

## Where this fits

**Workspace:** Live Lecture · join

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a scheduled lecture, when it starts, then learners should be able to join.
- [ ] Given a live lecture, when it ends, then it should be recorded for later access.
- [ ] Trust: Lecture attendance and recordings are logged.

When every box above is ticked, stop and show the demo.
