# Exchange-Bridge Read-Only CoTutorial Scenario (Synthetic)

Native read-only `cotutorial.tutorial/v1` scenario on synthetic data covering Scope Ecosystem Atlas r6.50 proposal `cotutorial/docs/atlas-exchange-exchange-scenario`.

This guide binds only verified, merged repository callables and DockURI URIs and records explicit `UNKNOWN`, stale-wheel, and `HOLD` gaps. It grants no execution, import, review, merge, or deployment authority.

## Authority and Safety Invariants

Every step and artifact referenced by this scenario MUST enforce:

- `authority: "advisory_only"` (catalog manifests declare `"catalog_only_no_execution_grant"`)
- `grants_execution_authority: false`
- `auto_import: false`
- `acceptance_granted: false`
- `production_gate: "HOLD"`
- No public endpoint (`public_endpoint: null`, `listener_bound: false`)
- No automatic ticket import and no mutation of `.planfile/` or repository history
- Synthetic fixtures only (no secrets, no raw transcripts, no local host home paths)

## Bound Existing Functions and DockURI URIs

| Repository | Source / Proof | Merged SHA | Bound Callables / DockURI URIs |
| --- | --- | --- | --- |
| `wellmanifest/scope` | `operations/dockuri.json` (PR #21, extended on `main`) | `fb09525` | `proc://wellmanifest-scope/read-project-scope-revision/v1`, `proc://wellmanifest-scope/export-return-receipt/v1`, `proc://wellmanifest-scope/verify-return-receipt/v1`, `proc://wellmanifest-scope/source-diff/v1`, `proc://wellmanifest-scope/verify-source-diff/v1` |
| `semcod/planfile` | `operations/dockuri.json` (PR #679) | `eb22100` | `proc://semcod-planfile/read-ticket-proposals/v1`, `proc://semcod-planfile/build-proposal-snapshot/v1`, `proc://semcod-planfile/compare-three-snapshots/v1`, `proc://semcod-planfile/build-change-materials/v1`, `proc://semcod-planfile/create-return-package/v1` |
| `wellmanifest/urg` | `operations/dockuri.json` (PR #10, PR #12) | `148a8b7` | `read_evidence_gaps` 4-source bounded aggregator |
| `wellmanifest/report` | `operations/dockuri.json` (PR #17, PR #18) | `35a3838` | `proc://wellmanifest-report/validate-report-v2/v1`, `proc://wellmanifest-report/build-return-bundle-manifest/v1`, `proc://wellmanifest-report/verify-return-bundle-zip/v1`, `proc://wellmanifest-report/validate-return-package/v1` |
| `wellmanifest/conversation-protocol` | `operations/dockuri.json` (PR #16, PR #17, PR #18) | `31fa0f9` | `artifact-exchange` profile |
| `anonflow-com/anonflow-handoff` | `src/anonflow_handoff/artifact_exchange.py` (PR #15) | `771a780` | Controlled non-authoritative artifact handoff and receipt verification |
| `tellmesh/tellmesh` | `tests/exchange/test_exchange_twin.py` (PR #9) | `25457ef` | `SyntheticExchangeTwin` isolated lab roundtrip and idempotent retry tests (zero public endpoints) |

## Synthetic Read-Only Scenario (`cotutorial.tutorial/v1`)

```yaml
schema: cotutorial.tutorial/v1
id: exchange-bridge-read-only-synthetic
title: Exchange-Bridge Read-Only Synthetic Roundtrip Scenario
mode: read_only
synthetic_only: true
authority: advisory_only
grants_execution_authority: false
auto_import: false
acceptance_granted: false
production_gate: HOLD
public_endpoint: null
listener_bound: false

inputs:
  scope: scope://example/exchange/synthetic-lab
  audience: owner
  max_zip_bytes: 33554432
  max_uncompressed_bytes: 67108864

steps:
  - id: step-01-scope-visibility
    title: Read Scope visibility and audience rules
    effect: read
    uri: proc://wellmanifest-scope/read-project-scope-revision/v1
    expect:
      valid: true
      audience: owner
      grants_execution_authority: false

  - id: step-02-planfile-proposal-reconcile
    title: Read local and incoming repo-scoped Planfile proposals (no CAS write)
    effect: read
    uri: proc://semcod-planfile/read-ticket-proposals/v1
    then:
      effect: pure
      uri: proc://semcod-planfile/compare-three-snapshots/v1
    expect:
      store_mutated: false
      auto_import: false
      production_gate: HOLD

  - id: step-03-urg-evidence-gaps
    title: Aggregate bounded 4-source URG evidence gaps
    effect: read
    source_repo: wellmanifest/urg
    callable: read_evidence_gaps
    expect:
      unknowns_preserved: true
      grants_execution_authority: false

  - id: step-04-scope-source-diff-and-receipt
    title: Build Scope-gated 3-version synthetic source diff and return receipt
    effect: pure
    uri: proc://wellmanifest-scope/source-diff/v1
    then:
      effect: pure
      uri: proc://wellmanifest-scope/export-return-receipt/v1
    expect:
      authority: false
      auto_import: false
      execution_allowed: false
      production_gate: HOLD

  - id: step-05-report-bundle-and-validate
    title: Build return bundle manifest and validate fail-closed
    effect: pure
    uri: proc://wellmanifest-report/build-return-bundle-manifest/v1
    then:
      effect: read
      uri: proc://wellmanifest-report/validate-return-package/v1
    expect:
      status: PASS
      authority: advisory_only
      execution_allowed: false
      auto_import: false
      acceptance_granted: false
      production_gate: HOLD

  - id: step-06-tellmesh-synthetic-twin
    title: Verify isolated synthetic lab roundtrip and idempotent retry
    effect: pure
    source_repo: tellmesh/tellmesh
    callable: tests/exchange/test_exchange_twin.py:SyntheticExchangeTwin
    expect:
      roundtrips: 2
      stored_count_after_retry: 1
      duplicate_deliveries: 0
      public_endpoint: null
      listener_bound: false
      grants_execution_authority: false
      production_gate: HOLD
```

## Explicit `UNKNOWN`, Stale-Wheel, and `HOLD` Gaps

| Component | Status | Observed Gap | Required Action / Gate |
| --- | --- | --- | --- |
| `tellmesh/uriexchange` | `UNKNOWN` | Repository does not exist yet | Explicit owner decision required before repository creation |
| `tellmesh/uritransport` | `HOLD` | `http` / `mqtt` / `ssh` implemented; `websocket` / `nats` / `serial` / `usb` are `PlannedTransportAdapter` stubs; `sse` / `grpc` unknown | Do not claim adapter readiness or duplicate existing adapters |
| `urirun-connectors/urirun-connector-planfile` | `UNKNOWN` | Released tag `v0.1.1` / wheel lags source `HEAD` (`proposal_reconcile` absent in wheel) | Publish/verify pinned release matching source and rerun read-only conformance |
| `cotutorial/cotutorial` | `UNKNOWN` | Installed wheel lags source `HEAD` for `catalog --format help-json` outside source checkout (`GAP-REG-RESOLVE-001`) | Align installed wheel with pinned source revision before claiming native CLI parity |
| `semcod/planfile` OneDev local-verify | `UNKNOWN` | Pre-existing `PLANFILE_DEPENDENCY_PIN_MISMATCH` (`procache 0.2.0` vs `0.2.1`) | Reconcile pinned runtime dependency independently |
| Live cloud-local transport, public endpoint, auto-import, execution authority | `HOLD` | Not authorized or verified end-to-end | Keep strictly `HOLD` until two approved synthetic roundtrips and explicit owner sign-off |

## Notes on Docs Placement

This repository does not currently pin `.governance/docs.json` and hosts operational guides under `docs/guides/` (matching `cli-and-auth.md` and `scope-ecosystem-r5-2-delivery-report.md`). This document is linked from [docs/README.md](../README.md).
