# Ticket 006: Document v0.7.0 wellmanifest/nl-* federation, System One decide, Lockerless, and 5-mode UriBus

- **ID**: ticket-006
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

1. Add `docs/architecture/nl-federation-and-lockerless.md` documenting `wellmanifest/nl-*` contracts, A2A, MCP, GBNF, System One `/v1/decide`, Policy-DSL gates, 5-mode UriBus, Lockerless secret-plane boundaries, multi-host CDP probing, and the `Ctrl+K` palette.
2. Update `docs/api/reference.md` and `docs/guides/cli-and-auth.md` to v0.7.0 parity.

## Acceptance criteria

- [x] AC-01: `./project/governance-check.sh --actor agent` (`GOV-PASS`), `wellman check --root .`, and `P-CORE-015` diff hygiene pass.
