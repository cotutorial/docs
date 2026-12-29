# Ticket 032: Publish versioned criterion evidence PR-23.json for CT-01

- **ID**: ticket-032
- **Owner**: tom-sapletta-com
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-29

## Goal and scope

Publish versioned read-only criterion evidence `docs/evidence/PR-23.json` (`wellmanifest.urg/criterion-evidence-record/v1alpha1`) binding `cotutorial/docs/ct-01#primary:fb6d132c844b7cd6` (`P01`) to merged PR #23 (`db76f732484723eee8eb7318af790bd7c5e0974a`, `app/ifuri-validator-agent` review `PRR_kwDOK1rlN88AAAABgxJ5mw`), pinning `docs/runbooks/oql-cotutorial-uribus.md` SHA-256 without granting execution authority or formal acceptance (`production_gate: HOLD`).

## Acceptance criteria

- [x] AC-01: `docs/evidence/PR-23.json` passes strict duplicate-key JSON, SHA-256 pin, distinct verifier, and `HOLD` flag checks.
- [x] AC-02: `./project/governance-check.sh` and `wellman check` pass with 0 errors.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
