# STORY-017 — Provide End-to-End Architecture Diagram

As a vendor, I want to provide an end-to-end architecture diagram of the proposed solution, so that the city can understand the system architecture.

**Release:** r4 · Performance Monitoring and Training (weeks 17–20)
**Owner:** Specification and Architecture Provider
**Blocked by:** STORY-015

## The requirement this satisfies

- **REQ-199** (Functional, must) — The vendor must provide an end-to-end architecture diagram of the proposed solution.

## How to build it

Create and maintain an end-to-end architecture diagram of the proposed solution. Ensure it is updated with any changes to the architecture.

## Failure paths you must handle

- Diagram is incomplete
- Updates are not reflected
- Audit log fails to record

## Where this fits

**Workspace:** Vendor portal · provide architecture diagram

## Acceptance — your stop condition

Tick each box as it genuinely passes. This file is yours — the platform reads
the same criteria out of `.colaberry/progress.json`, which Claude Code keeps in
step (see the managed block in CLAUDE.md). Ticking something you have not
actually met only misleads you.

- [ ] Given the proposed solution is finalized, when the architecture diagram is requested, then it must be provided to the city.
- [ ] Given updates to the architecture are made, when they are completed, then the diagram must be updated accordingly.
- [ ] Trust: All diagram provisions and updates must be logged for audit purposes.

When every box above is ticked, stop and show the demo.
