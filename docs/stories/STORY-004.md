# STORY-004 — Implement Course Management

As an instructor, I want to manage courses, so that I can organize and deliver content effectively.

**Release:** r1 · Course Management and Live Lectures (weeks 5–8)
**Owner:** User and Course Management Implementer
**Blocked by:** STORY-003

## The requirement this satisfies

- **REQ-076** (Functional, must) — The LMS must provide live, online lectures within the platform.

## How to build it

Develop course creation and management features.

## Failure paths you must handle

- Course creation fails
- Course updates do not save
- Course deletion does not remove content

## Where this fits

**Workspace:** Course Management

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given a new course, when I create it, then it should appear in the course list.
- [ ] Given an existing course, when I update it, then changes should reflect immediately.
- [ ] Trust: All course changes are logged with timestamps.

When every box above is ticked, stop and show the demo.
