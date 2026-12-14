# Ticket 018: Add guide for cotutorial route, --executor auto, and measured 20-tool ecosystem router

- **ID**: ticket-018
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-14

## Goal and scope

Add `docs/guides/adaptive-task-router.md` and link it from `docs/README.md`,
documenting `cotutorial route`, `--executor auto`, the 6 environment presets,
the 14-adapter ecosystem catalog, fail-closed `human_gate` rules, and the
verified local benchmark (`20/20` tools, `18/18` = `100.0%` routing accuracy).

## Acceptance criteria

- [x] AC-01: `docs/guides/adaptive-task-router.md` created without machine-local
      paths (`GOV-PATH-001` clean).
- [x] AC-02: Linked in `docs/README.md`.
- [x] AC-03: `./project/governance-check.sh --actor agent --base origin/main --head HEAD`
      passes cleanly after commit (`GOV-PASS`).
