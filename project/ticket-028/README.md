# Ticket 028: Add read-only Exchange-Bridge CoTutorial scenario binding merged DockURI URIs

- **ID**: ticket-028
- **Owner**: antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-29
- **Authorization**: `SESSION_EXECUTION_AUTHORIZATION` (user request `kontynuuj` continuing Scope Ecosystem Atlas r6.50)

## Goal and scope

Add a read-only, synthetic `cotutorial.tutorial/v1` scenario guide
(`docs/guides/exchange-bridge-read-only-scenario.md`) for Scope Ecosystem Atlas
r6.50 proposal `cotutorial/docs/atlas-exchange-exchange-scenario` and link it
from `docs/README.md`.

The guide binds verified, merged DockURI URIs and repository callables across
`wellmanifest/scope`, `semcod/planfile`, `wellmanifest/urg`,
`wellmanifest/report`, `wellmanifest/conversation-protocol`,
`anonflow-com/anonflow-handoff`, and `tellmesh/tellmesh`, while recording
explicit `UNKNOWN`, stale-wheel, and `HOLD` gaps without granting execution or
auto-import authority.

## Acceptance criteria

- [ ] AC-01: `docs/guides/exchange-bridge-read-only-scenario.md` defines a 6-stage synthetic read-only `cotutorial.tutorial/v1` scenario binding only verified merged callables/URIs with exact commit SHAs and non-authoritative invariants (`grants_execution_authority: false`, `auto_import: false`, `acceptance_granted: false`, `production_gate: HOLD`).
- [ ] AC-02: Explicit `UNKNOWN`, stale-wheel, and `HOLD` gaps (`tellmesh/uriexchange`, `tellmesh/uritransport`, `urirun-connector-planfile`, `cotutorial/cotutorial`, `semcod/planfile` OneDev pin mismatch, live cloud-local transport) are documented honestly.
- [ ] AC-03: `docs/README.md` links to the new guide and `./project/governance-check.sh` passes with 0 errors.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
