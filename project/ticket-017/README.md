# Ticket 017: Link Twinerd TUI ASCII showcase guide from docs site index

- **ID**: ticket-017
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-14

## Goal and scope

Link `/docs/guides/twinerd-tui-ascii-showcase.md` and `https://cotutorial.com/app/showcase/` from `site/index.html` (`docs.cotutorial.com` landing page) so visitors can reach the published `twinerd-tui` split-screen DAG (`-g`), theme, and interactive ASCII browser guide and showcase directly from the index.

## Acceptance criteria

- [x] AC-01: `site/index.html` links to `https://cotutorial.com/app/showcase/` in `<nav>` and `/docs/guides/twinerd-tui-ascii-showcase.md` in the `Guides & Runbooks` list.
- [x] AC-02: Target file `docs/guides/twinerd-tui-ascii-showcase.md` exists in the repository.
- [x] AC-03: `./project/governance-check.sh --actor agent --base origin/main --head HEAD` and `wellman check` pass with 0 errors.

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
| Estimated effort | 44 min |
| Planning budget | 30 min |
| Split recommended | yes |

Diagnostics: RADAR-ACCEPTANCE-MISSING, RADAR-BUDGET-EXCEEDED.
<!-- ticket-radar:end -->
