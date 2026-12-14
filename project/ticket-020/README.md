# Ticket 020: Refresh deployment.json to 9a766a3 with real artifactDigest and bindingDigest (PLF-003)

- **ID**: ticket-020
- **Owner**: antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-14

## Goal and scope

Refresh `deployment.json` in `cotutorial/docs` to match the live `main` deployment revision `9a766a329f32f484bcaa19d5a0615ccb536806e7`, real `site/index.html` SHA-256 (`artifactDigest`), and non-placeholder deterministic `target.bindingDigest` (`PLF-003`) so `GOV-RUNTIME-DRIFT-003` clears cleanly.

## Acceptance criteria

- [x] AC-01: `source.revision` and `source.artifactDigest` match live `main` commit `9a766a3` and `site/index.html`.
- [x] AC-02: `target.bindingDigest` is a non-placeholder SHA-256 bound to `plesk:prototypowanie.pl:docs.cotutorial.com`, revision, and artifact digest.
- [x] AC-03: `./project/governance-check.sh` passes (`GOV-PASS`) and `wellman check` reports zero `GOV-RUNTIME-DRIFT-003` warnings.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
