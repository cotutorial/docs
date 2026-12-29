# Ticket 031: Add Atlas r6.57 session continuity and shared artifact registry guide

- **ID**: ticket-031
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-29

## Goal and scope

Publish the read-only synthetic `cotutorial.tutorial/v1` guide
`docs/guides/session-continuity-and-artifact-registry.md` covering Atlas r6.57
Priorities 5 and 6 (`SESSION-CONTINUITY-PLAN.md`, `INTERSYSTEM-DOCS.md`, and
`ARTIFACT-REGISTRY.md`), linked from `docs/README.md`.

Documents the `PT3M` / `PT6M` overlapping signed metadata continuity boundary
(referencing `wellmanifest/scope` `standard/session_continuity.py:evaluate_session_continuity`),
the InterSystem deterministic `README.md` rendering and shared static artifact
registry rules, the declarative `cotutorial.tutorial/v1` scenario, and explicit
`UNKNOWN` / `HOLD` boundaries.

Authorization: `SESSION_EXECUTION_AUTHORIZATION` (Atlas r6.57 continuation).

## Acceptance criteria

- [ ] AC-01: `docs/guides/session-continuity-and-artifact-registry.md` exists, is non-empty, references `evaluate_session_continuity`, documents `PT3M`/`PT6M` continuity and InterSystem artifact projection rules, and keeps explicit `UNKNOWN`/`HOLD` boundaries without host paths or secrets.
- [ ] AC-02: `docs/README.md` links to `guides/session-continuity-and-artifact-registry.md`.
- [ ] AC-03: `./project/governance-check.sh` reports `GOV-PASS` with 0 errors.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
