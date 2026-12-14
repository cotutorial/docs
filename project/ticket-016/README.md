# Ticket 016: Update deployment descriptor to 40f190d and artifactDigest after showcase guide deploy

- **ID**: ticket-016
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-14

## Goal and scope

Update `deployment.json` in `cotutorial/docs` (tracking `PLF-001`) with the deployed revision `40f190d02068514210022a5d6da6beac745d2482` and canonical `artifactDigest` computed from `docs/**` and `site/{index.html,style.css}` served on `https://docs.cotutorial.com/`.

## Acceptance criteria

- [x] AC-01: `deployment.json` records `source.revision` = `40f190d02068514210022a5d6da6beac745d2482` and `source.artifactDigest` = `sha256:768cb11f588d5dcd177879324e6390a858a5ac5ea72447f0cc1e7b5f8d518056`.
- [x] AC-02: `./project/governance-check.sh --actor agent --base origin/main --head HEAD` passes (`GOV-PASS`).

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
| Estimated effort | 48 min |
| Planning budget | 30 min |
| Split recommended | yes |

Diagnostics: RADAR-ACCEPTANCE-MISSING, RADAR-BUDGET-EXCEEDED.
<!-- ticket-radar:end -->
