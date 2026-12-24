# Runbook: OQL → `cotutorial.tutorial/v1` → Human Gate → URI Bus (`CT-01`)

This runbook documents the verified, effect-free path connecting an OQL/governance
request to a `cotutorial.tutorial/v1` plan, explicit human/authority gates, and
URI Bus receipt verification without logging secrets.

## Status

- **Local contract & CLI probe status:** verified on 2026-12-24 (`cotutorial 0.12.0`, `sorust-wheel abi=v1 rust=49240031db71`).
- **Live mutating runtime E2E:** `NOT_RUN` (no secret writes, no delegated production mutations, no live VM cutover executed).

## Architecture path

```text
OQL / governance request
  -> cotutorial.tutorial/v1 plan (effect-free, SHA-256 bound)
  -> deterministic machine read probes (exit code + redacted stdout)
  -> explicit gate: PersonAuth / TellMesh / Lockerless (for authority boundaries)
  -> mutating apply ONLY with --yes and per-step --cmd STEP_ID=COMMAND allowlist
  -> verifiable run receipt (cotutorial.run-receipt/v1) / URI Bus event record
```

## Authority and secret-handling invariants

1. **No side effects in planning:** `wellman cotutorial plan` and default `wellman cotutorial run` (without `--apply`) execute only read-only preview probes and return `grantsAuthority: false`.
2. **Explicit mutation gate:** passing `--apply` without `--yes` and an explicit per-step allowlist (`--cmd STEP_ID=COMMAND`) fails closed.
3. **Authority boundaries:** identity, single-use grants, and credentials stay behind `PersonAuth`, `TellMesh`, and `Lockerless` — never in plan JSON, logs, or receipts.
4. **Redacted evidence:** step output in receipts strips known token patterns and records the exact `plan_sha256` and `receiptVerified` boolean.

## Verified local probe evidence (2026-12-24, read-only)

1. Host readiness (`cotutorial doctor`):
   - `cotutorial 0.12.0 (sorust:sorust-wheel abi=v1 rust=49240031db71)`
   - `PersonAuth`: `logged_in=True`
   - `OQLLM`: `token_configured=True` (value never printed)
   - `Lockerless`: `available=True`, `entries=261`
   - `Twinerd`: `available=True`, `targets=2`, `kvm_connector=True`
2. Ecosystem binding (`cotutorial ecosystem status`):
   - `dockuri`: `manifest=True`, `procs=16`, `workspace=True`
   - `taskand`: `workspace=True`, `schema=cotutorial.taskand-dag/v1`
   - `paxlet`: `workspace=True`, `entrypoint=cotutorial.models:get_registry_spec`
   - `subactor`: `workspace=True`, `validator=True`
3. Sample verified governance preview (`wellman cotutorial run worktree-retire --root .../wellmanifest/uriprocess --ticket ticket-010`):
   - `Plan SHA-256`: `e587e8c3e1f654bf9acb8add904f1d89f99f53b59c447ea8f7de10be43e2da92`
   - `receiptVerified=True`, `status=completed`, `grantsAuthority: false`
   - `terminalReceiptRef`: `receipt:github-pr:wellmanifest/uriprocess:12`
   - Foreign dirty checkout `ticket-009` and squash-merged worktree `ticket-010` were both preserved (`skipped`).

## Operator commands (preview first)

```bash
cotutorial doctor
cotutorial ecosystem status
wellman cotutorial list
wellman cotutorial plan worktree-retire --root /path/to/repo --ticket ticket-NNN
wellman cotutorial run worktree-retire --root /path/to/repo --ticket ticket-NNN
```

For mutating steps (after human/owner decision), generate the apply plan first and
pass explicit `--yes` and `--cmd STEP_ID=COMMAND` entries matching the exact reviewed commands.
