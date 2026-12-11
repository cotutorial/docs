# Ticket 013: Record the manual deployment of docs.cotutorial.com and fill the deployment descriptor

- **ID**: ticket-013
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: PUBLICATION
- **Created**: 2026-12-11

## Goal and scope

Record the manual deployment of docs.cotutorial.com of 2026-12-11 and make `deployment.json`
name what is live instead of placeholders.

Scope (workstream `integration`): `operations/**`, `deployment.json`.

- `operations/OPERATIONS-2026-12-11.md` (new): the live revision, the four changed files, the
  verification, rollback and the descriptor fields. It is kept out of `docs/`, because every file
  under `docs/` is published on the documentation site.
- `deployment.json`: `source.revision` is the deployed revision, `version` equals the repository
  version carrier (`VERSION`, 0.9.0), and `artifactDigest` is the sha256 of the 12 deployed files.

`target.bindingDigest` stays the placeholder: the standard defines it as the digest of a binding
record in a registry that the executor loads itself, and no executor or registry exists for this
site. A guessed value would only silence the check.

## Acceptance criteria

- [ ] AC-01: Scope is approved by a human owner.
- [x] AC-02: `source.revision` is a commit of this repository and `version` equals `VERSION`.
- [x] AC-03: `artifactDigest` is reproducible from the deployed files and equals the server.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.

<!-- ticket-radar:start -->
## Ticket Radar

Initial planned-scope estimate; advisory only, not execution or merge approval.

| Measure | Initial assessment |
| --- | --- |
| Impact score | 56/100 |
| Complexity | M |
| Estimated effort | 55 min |
| Planning budget | 30 min |
| Split recommended | yes |

Diagnostics: RADAR-ACCEPTANCE-MISSING, RADAR-BUDGET-EXCEEDED.
<!-- ticket-radar:end -->
