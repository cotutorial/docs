# Ticket 029: Add read-only Wellman-Reactor acceptance gate CoTutorial guide for Atlas r6.55

- **ID**: ticket-029
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-29

## Goal and scope

Publish the read-only synthetic `cotutorial.tutorial/v1` guide
`docs/guides/wellman-reactor-read-only-gate.md` covering Atlas r6.55
`WELLMAN-GATE.md` and `COTUTORIAL-PUBLIC-AUDIT.md`, linked from
`docs/README.md`.

Binds verified merged heads and DockURI URIs, documents the Report #20 vs
Validation Attestation #24 contract disambiguation drift, and keeps all
`UNKNOWN` / `HOLD` invariants explicit.

Authorization: `SESSION_EXECUTION_AUTHORIZATION` (user continuation request
for Atlas r6.55 using `cotutorial` for operational tasks).

## Acceptance criteria

- [ ] AC-01: `docs/guides/wellman-reactor-read-only-gate.md` exists, is non-empty, contains the declarative read-only `cotutorial.tutorial/v1` scenario, verified merged bindings table, contract drift note, and explicit `HOLD` / `UNKNOWN` boundaries without host paths or secrets.
- [ ] AC-02: `docs/README.md` links to `guides/wellman-reactor-read-only-gate.md`.
- [ ] AC-03: `./project/governance-check.sh` reports `GOV-PASS` with 0 errors and 0 warnings.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
