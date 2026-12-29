# Wellman–Reactor Read-Only Acceptance Gate (Atlas r6.55)

Declarative read-only `cotutorial.tutorial/v1` scenario guide for Scope Ecosystem Atlas **r6.55** (`WELLMAN-GATE.md` and `COTUTORIAL-PUBLIC-AUDIT.md`).

This guide binds verified merged revisions and DockURI URIs, documents the Report #20 vs Validation Attestation #24 contract disambiguation drift, and keeps all `UNKNOWN` and `HOLD` boundaries explicit. It grants no execution, import, review, merge, acceptance, or deployment authority.

## Authority and Safety Invariants

Every step and artifact referenced by this scenario MUST enforce:

- `authority: "advisory_only"` (`catalog_only_no_execution_grant` in DockURI manifests)
- `grants_execution_authority: false`
- `auto_import: false`
- `acceptance_granted: false`
- `production_gate: "HOLD"`
- `read_only: true` and `mutations_executed: 0`
- Synthetic isolated fixtures only (no live repository edits, no auto-remediation, no secrets, no local host home paths)

## Verified Merged Bindings (Atlas r6.55)

| Repository | Source / PR | Merged SHA | Bound Callables / DockURI URIs |
| --- | --- | --- | --- |
| `wellmanifest/wellman` | `v0.29.1` (PR #256) | `dc019c5` | `wellman cotutorial list/plan/run fleet-check` |
| `wellmanifest/validation-attestation` | `profiles/dockuri.json` (PR #24) | `0d26f41` | `validate_attestation_return_package` -> `proc://wellmanifest-validation-attestation/validate-return-package/v1` |
| `wellmanifest/validation-attestation` | `src/wellman_gate_verifier.py` (PR #25) | `d8c787c` | `verify_wellman_gate_audit`, `evaluate_synthetic_fixture_dir` |
| `wellmanifest/report` | `operations/dockuri.json` (PR #20, PR #22) | `de248b9` / `c9ed4ed` | `validate_report_return_package` -> `proc://wellmanifest-report/validate-report-return-package/v1` |
| `wellmanifest/urg` | `operations/dockuri.json` (PR #13, PR #14, PR #16) | `120e080` / `5f9501d` / `881b280` | `proc://wellmanifest-urg/extract-criterion-evidence-gaps/v1`, `audit_criterion_evidence_files` |
| `wellmanifest/oql` | `operations/dockuri.json` (PR #7) | `d300595` | `proc://wellmanifest-oql/compare-providers/v1` |
| `prototypowanie/fabless` | `app/directory/kitchen_rfq_pilot.py` (PR #55), `app/directory/provider_integration_contract.py` (PR #56) | `e64c0dc` / `eaa54f7` | Synthetic kitchen RFQ pilot and canonical provider integration roundtrip (`HOLD`) |

## Contract Drift Note (`COTUTORIAL-PUBLIC-AUDIT.md`)

Do not confuse or silently alias the two return-package validation roles:

- **Retired Report URI**: `proc://wellmanifest-report/validate-return-package/v1` — no longer registered after `wellmanifest/report` PR #20 (`de248b9`).
- **Current Report URI**: `proc://wellmanifest-report/validate-report-return-package/v1` (`id: validate_report_return_package`).
- **Preserved Attestation URI**: `proc://wellmanifest-validation-attestation/validate-return-package/v1` (`id: validate_attestation_return_package`, `runtimeRef: src/return_package_validator.py:validate_return_package`).

Consumer test fixtures referencing the retired Report URI MUST be qualified explicitly against the pinned Report #20 and Validation Attestation #24 contracts without adding a third resolver or silent bare-name aliases.

## Declarative Read-Only Scenario (`cotutorial.tutorial/v1`)

```yaml
schema: cotutorial.tutorial/v1
id: wellman-reactor-read-only-gate-synthetic
title: Wellman-Reactor Read-Only Acceptance Gate Scenario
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
  - id: pin-inventory
    kind: observe
    description: Record exact wellman_version, standard_sha256, fixture_id, fixture_sha256, checker_version, and isolated scope.
    outputs:
      - inventory_json
  - id: run-fleet-check-valid-fixture
    kind: execute_read_only
    command: wellman cotutorial run fleet-check --root <isolated-valid-fixture> --json
    expected_outcome: COMPLIANT
    outputs:
      - run_id
      - receipt_verified
      - artifact_digest
  - id: run-fleet-check-invalid-fixture
    kind: execute_read_only
    command: wellman cotutorial run fleet-check --root <isolated-invalid-fixture> --json
    expected_outcome: NONCOMPLIANT
    outputs:
      - run_id
      - receipt_verified
      - artifact_digest
  - id: verify-independently
    kind: verify
    callable: src/wellman_gate_verifier.py:verify_wellman_gate_audit
    invariants:
      - producer_actor != verifier_actor
      - NOT_RUN never passes as COMPLIANT
      - duplicate event_id with identical digest is idempotent; mismatch is REJECTED
      - criterion_status remains UNKNOWN unless exact versioned criterion_binding matches artifact_digest
      - production_gate remains HOLD
```

## Explicit `UNKNOWN` and `HOLD` Boundaries

| Boundary | Current Status | Notes |
| --- | --- | --- |
| 564 canonical criteria (including 89 priority criteria across P01–P05) | `UNKNOWN` | No blanket closure; each criterion requires versioned evidence, digest match, and independent verifier. |
| `GOV-SECRET-PATTERN-003` warning | `WARNING` | Missing external Validator App scanner parity is never treated as secret-free proof. |
| Live repository mutation / auto-remediation | `HOLD` | Only isolated synthetic fixtures are evaluated in this scenario. |
| Live external exchange, RFQ supplier outreach, and payments | `HOLD` | Requires explicit human owner consent and separate authority boundary. |
| Production promotion | `HOLD` | Observability receipts and smoke checks never grant acceptance or production authority. |
