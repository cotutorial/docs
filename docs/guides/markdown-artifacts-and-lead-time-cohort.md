# Guide: Markdown Artifact Hierarchy & Same-Cohort Lead-Time Readback (Atlas r6.57)

> **Advisory only.** Every contract documented below is pure/read-only (`authority: "advisory_only"`, `grants_execution_authority: false`, `auto_import: false`, `acceptance_granted: false`, `production_gate: "HOLD"`). None of these operations execute embedded Markdown scripts, modify repositories, release leases, or grant formal acceptance.

## Registered DockURI Contracts (Atlas r6.57)

All five contracts are published as closed `wellmanifest.dockuri/manifest/v1` entries (`effects: ["pure"]`) and verified for cross-repo parity via `wellmanifest/registry` and `wellmanifest/uriprocess`:

| Capability | DockURI | Implementation | Key Invariant |
| --- | --- | --- | --- |
| Signed session metadata continuity | `proc://wellmanifest-scope/evaluate-session-continuity/v1` | `wellmanifest/scope`: `standard/session_continuity.py:evaluate_session_continuity` | Overlapping UTC frames (`PT3M`/`PT6M`), opaque refs only, no auto-takeover or lease release |
| Same-cohort before/after lead time | `proc://wellmanifest-opportunity-lifecycle/evaluate-lead-time-cohort/v1` | `wellmanifest/opportunity-lifecycle`: `standard/lead_time_cohort.py:evaluate_lead_time_cohort` | Zero timestamp imputation; `n == 0` yields `UNKNOWN` / `null` median & p90; `has_independent_acceptance=true` required for `ACCEPTED` |
| Markdown artifact hierarchy indexer | `proc://wellmanifest-conversation-protocol/index-markdown-artifacts/v1` | `wellmanifest/conversation-protocol`: `standard/markdown_artifacts.py:index_markdown_artifacts` | Exact UTF-8 byte spans, `raw_sha256` & `semantic_sha256`, `executed: false`, fail-closed on duplicate/anonymous headings and `markpact:exec`/`include` |
| Bottleneck atlas projection | `proc://wellmanifest-conversation-atlas/project-bottleneck-atlas/v1` | `wellmanifest/conversation-atlas`: `src/bottleneck_projection.py:project_bottleneck_atlas` | Separates confirmed symptoms, causal hypotheses, and `UNKNOWN`/`HOLD` with redacted derivative SHA-256 lineage |
| Independent Markdown receipt validator | `proc://wellmanifest-report/validate-markdown-artifact-receipt/v1` | `wellmanifest/report`: `operations/markdown_artifact_receipt.py:validate_markdown_artifact_receipt` | Recomputes canonical `index_digest`, enforces `HOLD` constants, `executed: false`, byte-span bounds, unique IDs, and ref allowlists |

## Fail-Closed Safety Rules

1. **Zero timestamp imputation (`evaluate_lead_time_cohort`)**: Missing `claimed_at`, `merged_at`, or `accepted_at` values are never synthesized. When a window has `n == 0` accepted observations, `merged_to_accepted.status` stays `"UNKNOWN"`, `median_seconds` and `p90_seconds` stay `null`, and `lead_time_measurement_valid` is `false`.
2. **Independent acceptance enforcement**: Items marked `stage == "ACCEPTED"` without `has_independent_acceptance: true` trigger `unverified_acceptance_claim` and remain counted in WIP.
3. **Zero embedded code execution (`index_markdown_artifacts`)**: Fenced code blocks are hashed by exact raw UTF-8 slice and stripped inner body, always carrying `executed: false`. Directives `markpact:exec`, `markpact:run`, `auto_exec=true`, `<!-- include: ... -->`, and `<!-- exec: ... -->` fail closed with `inline_execution_or_include_forbidden`.
4. **Independent receipt verification (`validate_markdown_artifact_receipt`)**: Recomputes `sha256:` canonical digest over all 13 receipt body fields, rejects authority escalation (`grants_execution_authority: true` or `production_gate != "HOLD"`), rejects `executed: true`, enforces byte-span bounds and ID uniqueness, and checks optional `expected_doc_id`, `expected_doc_raw_sha256`, `expected_revision`, and `allowed_registry_refs`.
5. **Leakage hygiene**: Secret token patterns, host path prefixes, and payment card PAN patterns fail closed across all five evaluators.

## CoTutorial Decision & Operational Workflow

Use `cotutorial` for both routing decisions and governed repository lifecycle operations:

```bash
# 1. Decision & plan (read-only, proposed only)
cotutorial decide --offline --json "<task scope summary>"
cotutorial ask --plan --json "<task execution plan summary>"

# 2. Pre-flight and post-merge fleet checks
PYTHONDONTWRITEBYTECODE=1 wellman cotutorial run fleet-check --root <repo> --json

# 3. Terminal lease settlement and merged worktree retirement (exact --cmd strings)
S_CMD="python3 <repo>/.governance/terminal_lease_release.py --root <repo> --settle-verified --ticket <ticket-NNN> --apply"
P_CMD="python3 <repo>/.governance/prune_merged_worktrees.py --repo <repo> --target-branch main --json"
PYTHONDONTWRITEBYTECODE=1 wellman cotutorial run worktree-retire \
  --root <repo> --ticket <ticket-NNN> --apply --yes \
  --cmd "settle-lease=$S_CMD" --cmd "prune-worktree=$P_CMD" --json
```

All PR approvals and merges remain exclusively owned by the independent protected Validator App (`ifuri-validator-agent[bot]`) via `run-local-direct-pr.sh --merge` at the exact head SHA.
