# Ticket 033: Add Atlas r6.57 Markdown artifact hierarchy and lead-time cohort guide

- **ID**: ticket-033
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-29
- **Authorization**: `SESSION_EXECUTION_AUTHORIZATION` (user requested continuing Atlas r6.57 deliverables with `cotutorial` for decisions and operations)

## Goal and scope

Publish the read-only Atlas r6.57 operational guide
`docs/guides/markdown-artifacts-and-lead-time-cohort.md` covering the registered DockURI
contracts for session continuity, same-cohort lead-time measurement, Markdown artifact
hierarchy indexing, bottleneck atlas projection, and independent receipt validation, plus the
`cotutorial` decision/operation workflow, and link it from `docs/README.md`.

## Acceptance criteria

- [x] AC-01: Guide exists, documents all 5 registered Atlas r6.57 DockURI URIs and fail-closed HOLD invariants, with no host paths or secrets.
- [x] AC-02: `docs/README.md` links the new guide.
- [x] AC-03: `wellman check` and `./project/governance-check.sh` pass with 0 governance errors.
