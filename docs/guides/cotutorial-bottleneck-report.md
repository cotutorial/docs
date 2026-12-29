# CoTutorial Read-Only Bottleneck & Throughput Report (Atlas r6.56)

Declarative read-only `cotutorial.tutorial/v1` scenario guide for Scope Ecosystem Atlas **r6.56** (`COTUTORIAL-BOTTLENECK-REPORT.md` and `THROUGHPUT.md`).

Measures elapsed time from assignment to independent acceptance rather than raw PR count, binds only verified merged callables and DockURI URIs, separates confirmed symptoms from causal hypotheses, and keeps every `UNKNOWN` and `HOLD` boundary explicit. It creates no scheduler and grants no execution, import, review, merge, acceptance, or production authority.

## Authority and Safety Invariants

Every step and artifact referenced by this scenario MUST enforce:

- `authority: "advisory_only"` (`catalog_only_no_execution_grant` in DockURI manifests)
- `grants_execution_authority: false`
- `auto_import: false`
- `acceptance_granted: false`
- `production_gate: "HOLD"`
- `read_only: true` and `mutations_executed: 0`
- No new scheduler, no autonomous repository edits, no external contacts, and no payment or billing actions
- No secrets, no private raw transcripts, and no local host home paths

## Verified Merged Bindings (Atlas r6.56)

| Repository | Source / PR | Merged SHA | Bound Callables / DockURI URIs |
| --- | --- | --- | --- |
| `wellmanifest/report` | `operations/dockuri.json` (PR #24) | `34d6b8e` | `proc://wellmanifest-report/build-bottleneck-report/v1` (`operations/bottleneck_report.py:build_bottleneck_report`, schema `wellmanifest.report/bottleneck-report/v1`) |
| `wellmanifest/conversation-atlas` | `src/bottleneck_projection.py` (PR #15) | `2a781f6` | `project_bottleneck_atlas`, `render_bottleneck_markdown` (schema `wellmanifest.conversation-atlas/bottleneck-view/v1`) |
| `wellmanifest/validation-attestation` | `src/wellman_gate_verifier.py` (PR #25) | `d8c787c` | `verify_wellman_gate_audit`, `evaluate_synthetic_fixture_dir` |
| `wellmanifest/urg` | `operations/dockuri.json` (PR #13, PR #14, PR #16) | `120e080` / `5f9501d` / `881b280` | `proc://wellmanifest-urg/extract-criterion-evidence-gaps/v1`, `audit_criterion_evidence_files` |
| `cotutorial/cotutorial` | Scoped domain catalogs (PR #368) | `a2c9f4b` | 3 scoped catalogs (`49` / `55` / `37` within `MAX_OPERATIONS=64`) |
| `wellmanifest/wellman` | `v0.29.1` (PR #256) | `dc019c5` | `wellman cotutorial run fleet-check` |

## Pipeline Stages (A–D)

1. **A — Snapshot & Provenance**: Verify release, revision, and delta SHA across owner-authorized selected repositories (Planfile, URI Bus, URTLog, URG, Report receipts). Keep distinct `task`, `criterion`, `repo`, `attempt`, version, actor, `observedAt`, and source hash; mark incomplete records `UNKNOWN`.
2. **B — Stage Separation**: Track `CREATED -> CLAIMED -> MERGED -> TESTED -> EVIDENCE_BOUND -> ACCEPTED` separately from `UNKNOWN`/`HOLD`. Never equate task `DONE` or PR `MERGED` with `ACCEPTED`. Track active time separately from queue/grant/test/missing-text/missing-evidence/hash-mismatch/missing-verifier waits.
3. **C — Metrics & Comparable Windows**: Compute per-repo/per-stage counts, `p50`/`p90` elapsed time, WIP, `accepted/hour` (deduplicated by exact criterion ID + version), rework/repeat rate, oldest blocked age, and data coverage (`n`). Never impute missing timestamps from merge time. Compare two windows only when `expected_repos` match without resetting denominators.
4. **D — Read-Only Projection**: Emit `wellmanifest.report/bottleneck-report/v1` JSON and project via `wellmanifest.conversation-atlas/bottleneck-view/v1` into a secret-free Markdown table separating `CONFIRMED_SYMPTOM` from `HYPOTHESIS` and preserving redacted derivative SHA-256 lineage separately from originals.

## Declarative Read-Only Scenario (`cotutorial.tutorial/v1`)

```yaml
schema: cotutorial.tutorial/v1
id: cotutorial-bottleneck-report-r656-synthetic
title: CoTutorial Read-Only Bottleneck & Throughput Report (Atlas r6.56)
mode: read_only
synthetic_only: true
authority: advisory_only
grants_execution_authority: false
auto_import: false
acceptance_granted: false
production_gate: HOLD
read_only: true
mutations_executed: 0
steps:
  - id: verify-fleet-readiness
    kind: execute_read_only
    command: wellman cotutorial run fleet-check --root <authorized-repo> --json
    outputs:
      - run_id
      - receipt_verified
  - id: build-bottleneck-report
    kind: call_read_only
    uri: proc://wellmanifest-report/build-bottleneck-report/v1
    invariants:
      - missing timestamps are never imputed from merge time
      - MERGED or DONE never counts as ACCEPTED without independent verifier and digest
      - two-window comparison requires identical expected_repos without denominator reset
    outputs:
      - report_digest
      - window_comparison
  - id: project-conversation-atlas
    kind: call_read_only
    callable: src/bottleneck_projection.py:project_bottleneck_atlas
    invariants:
      - CONFIRMED_SYMPTOM requires non-empty evidence_refs with valid SHA-256
      - causal hypotheses remain separated and marked HYPOTHESIS
      - redacted derivative SHA-256 checksums preserved separately from originals
      - production_gate remains HOLD
    outputs:
      - view_digest
      - markdown_view
```

## Explicit `UNKNOWN` and `HOLD` Boundaries

| Boundary | Current Status | Notes |
| --- | --- | --- |
| 564 canonical criteria (including 89 priority criteria across P01–P05) | `UNKNOWN` | No blanket closure; each criterion requires versioned evidence, digest match, and independent verifier. |
| 89 priority `GAP-CRIT-MISSING-EVIDENCE-REF` rows | `UNKNOWN` | Evaluate per-row gaps rather than relying on top-level `gap_count=0`. |
| Scoped catalog counts (`49/55/37` vs `117`/`146`) | `DISTINCT_SCOPES` | Different discovery scopes are not parity failures; keep `MAX_OPERATIONS=64`. |
| Auto-remediation / live repo edits / external actions | `HOLD` | Bottleneck output is strictly advisory; human owner approves any repository, client, or payment action. |
