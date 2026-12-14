# Ticket 014: Add guide for twinerd-tui themes, 3-pane split DAG, ASCII browser and video showcase

- **ID**: ticket-014
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-14

## Goal and scope

Document the new `cotutorial` CLI options (`--theme`, `--x-split`, `--y-split`, and `--gui-mode` `html`/`desktop`/`auto`) and `twinerd-tui` showcase integrations on `docs.cotutorial.com`:
- `docs/guides/twinerd-tui-ascii-showcase.md`: CLI flag reference, theme & GUI mode matrix, Heyasa TUI (`shellmux --preset twinerd` / `twinerd-heyasa`), Docker video showcase commands, and showcase links.
- `docs/README.md`: link the new guide under `## Contents`.

## Acceptance criteria

- [x] AC-01: Guide documents `--theme`, `--x-split`, `--y-split`, `--gui-mode`, Heyasa presets, Docker showcase, and showcase links.
- [x] AC-02: `./project/governance-check.sh --actor agent --base main --head HEAD` returns `GOV-PASS`.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.

<!-- ticket-radar:start -->
## Ticket Radar

Initial planned-scope estimate; advisory only, not execution or merge approval.

| Measure | Initial assessment |
| --- | --- |
| Impact score | 48/100 |
| Complexity | M |
| Estimated effort | 47 min |
| Planning budget | 30 min |
| Split recommended | yes |

Diagnostics: RADAR-ACCEPTANCE-MISSING, RADAR-BUDGET-EXCEEDED.
<!-- ticket-radar:end -->
