# Ticket 019: Link adaptive task router and benchmark guide from docs.cotutorial.com index

- **ID**: ticket-019
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-14

## Goal and scope

Add the link to `/docs/guides/adaptive-task-router.md` under **Guides & Runbooks**
in `site/index.html` on `docs.cotutorial.com`.

## Acceptance criteria

- [x] AC-01: `site/index.html` links `/docs/guides/adaptive-task-router.md`.
- [x] AC-02: `./project/governance-check.sh --actor agent --base origin/main --head HEAD`
      passes cleanly after commit (`GOV-PASS`).
