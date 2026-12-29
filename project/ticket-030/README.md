# Ticket 030: Add read-only CoTutorial bottleneck report guide for Atlas r6.56

- **ID**: ticket-030
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-29

## Goal and scope

Publish the declarative read-only `cotutorial.tutorial/v1` guide
`docs/guides/cotutorial-bottleneck-report.md` covering Atlas r6.56
`COTUTORIAL-BOTTLENECK-REPORT.md` and `THROUGHPUT.md`, linked from
`docs/README.md`.

Binds the merged `wellmanifest/report` (`34d6b8e`, PR #24,
`proc://wellmanifest-report/build-bottleneck-report/v1`) and
`wellmanifest/conversation-atlas` (`2a781f6`, PR #15,
`src/bottleneck_projection.py`), separates confirmed symptoms from causal
hypotheses, prohibits imputing missing timestamps, and keeps all `UNKNOWN` /
`HOLD` boundaries explicit.

Authorization: `SESSION_EXECUTION_AUTHORIZATION` (user request to continue
using `cotutorial` for decisions and operations).

## Acceptance criteria

- [ ] AC-01: `docs/guides/cotutorial-bottleneck-report.md` exists, is non-empty, binds `proc://wellmanifest-report/build-bottleneck-report/v1` and `src/bottleneck_projection.py`, documents pipeline stages A–D, the declarative read-only `cotutorial.tutorial/v1` scenario, and explicit `UNKNOWN` / `HOLD` boundaries without host paths or secrets.
- [ ] AC-02: `docs/README.md` links to `guides/cotutorial-bottleneck-report.md`.
- [ ] AC-03: `./project/governance-check.sh` reports `GOV-PASS` with 0 errors.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
