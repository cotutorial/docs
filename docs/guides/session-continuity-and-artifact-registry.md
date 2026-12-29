# Session Continuity & InterSystem Shared Artifact Registry (Atlas r6.57)

Declarative read-only `cotutorial.tutorial/v1` guide for Scope Ecosystem Atlas **r6.57** Priorities 5 and 6 (`SESSION-CONTINUITY-PLAN.md`, `INTERSYSTEM-DOCS.md`, and `ARTIFACT-REGISTRY.md`).

Covers signed opaque session metadata continuity (`PT3M` cadence / `PT6M` overlapping lookback) and deterministic InterSystem README rendering with shared static artifact projections. It installs no daemon or scheduler and grants no execution, takeover, lease-release, import, acceptance, or production authority.

## Authority and Safety Invariants

- `authority: "advisory_only"`
- `grants_execution_authority: false`
- `auto_takeover: false`
- `auto_lease_release: false`
- `auto_import: false`
- `acceptance_granted: false`
- `production_gate: "HOLD"`
- No raw messages, prompts, command lines, file contents, environment variables, customer records, keystrokes, secrets, or local host home paths.

## Part 1 — Signed Metadata Session Continuity (`PT3M` / `PT6M`)

Receiving a newer Atlas release is a proposal to reconcile, never a command to interrupt active work.

| Component | Role / Constraint |
| --- | --- |
| `wellmanifest/scope` `standard/session_continuity.py:evaluate_session_continuity` | Read-only reconciliation of opaque snapshots over half-open UTC `[window_start, window_end)` frames (`cadence_seconds: 180`, `lookback_seconds: 360`, 3m overlap). |
| `wellmanifest/logs` (`agent.snapshot_recorded`) | Typed causal envelope referencing bounded metadata by digest rather than stuffing raw payloads. |
| `uritime/uribus` | Bounded idempotency (last 500 events per instance); producer/store deduplicates `event_id` and rejects conflicting digests. |
| `semcod/uncrash` | Local recovery store only — never scraped as an all-session event bus or raw chat collector. |

Advisory recommendations produced per incoming proposal:

- `CONTINUE_EXISTING`: active/waiting snapshot matches unchanged plan on `(repo, ticket_ref)`.
- `DEFER_CONFLICT`: changed incoming plan collides with an active/waiting worktree.
- `REVIEW_UNKNOWN`: missing coverage, stale snapshot (beyond freshness window without releasing the lease), or `FINISHED` without independent terminal release verification.
- `NEW_CANDIDATE`: disjoint ticket in a covered repo, or `FINISHED` with verified terminal release.

## Part 2 — InterSystem Shared Artifact Projections & Deterministic README

- **One source, multiple projections**: `README.template.md` + `README.dsl` + canonical `docs/` render deterministically into `README.md` (`GENERATED — edit sources, not output`).
- **Stable provenance**: register artifact URI/URN, source commit, relative path, SHA-256, version, license, dependencies, and visibility using existing `wellmanifest/docs`, `wellmanifest/registry`, `Markpact`, and `CoTutorial` contracts (no new DSL or duplicate registry).
- **Safe static visual assets**: SVG icons/diagrams require `viewBox`, contrast, light/dark support, and alt text; diagrams derive strictly from proven dependencies.
- **No inline execution**: Markdown never executes embedded scripts or fetches arbitrary external URLs.
- **Governance section**: generated solely from proven facts with explicit status `USED` / `DECLARED` / `PLANNED` / `UNKNOWN`.

## Declarative Read-Only Scenario (`cotutorial.tutorial/v1`)

```yaml
schema: cotutorial.tutorial/v1
id: session-continuity-and-artifact-audit-r657
title: Session Continuity and Shared Artifact Registry Audit (Atlas r6.57)
mode: read_only
synthetic_only: true
authority: advisory_only
grants_execution_authority: false
auto_takeover: false
auto_lease_release: false
auto_import: false
acceptance_granted: false
production_gate: HOLD
steps:
  - id: check-fleet-metadata
    kind: execute_read_only
    command: wellman cotutorial run fleet-check --root <authorized-repo> --json
    outputs:
      - run_id
      - receipt_verified
  - id: evaluate-session-continuity
    kind: call_read_only
    callable: standard/session_continuity.py:evaluate_session_continuity
    invariants:
      - PT3M cadence (180s) and PT6M lookback (360s) half-open UTC frames
      - missing snapshot coverage maps to REVIEW_UNKNOWN (never free capacity)
      - stale snapshot maps to UNKNOWN without releasing lease
      - raw session keys, secrets, PAN, and host paths rejected fail-closed
    outputs:
      - readback_digest
      - recommendations
  - id: verify-artifact-projection-read-only
    kind: observe
    invariants:
      - deterministic rebuild produces identical bytes
      - missing sources, cycles, duplicate IDs, and path escapes fail closed
      - governance dependencies reflect proven facts only
```

## Explicit `UNKNOWN` and `HOLD` Boundaries

| Boundary | Current Status | Notes |
| --- | --- | --- |
| Planfile priority text gaps (after `PLF-008` `mfg-08` and `tc-12`) | `43 MISSING` | Live reread shows 46/89 exact; 564 canonical criteria remain `UNKNOWN`. |
| Automatic session takeover / lease release | `HOLD` | Requires verified terminal state and controller-owned release receipt. |
| Real AnonFlow exchange bridge | `HOLD` | Requires explicit owner-authorized private channel. |
| InterSystem parallel persistent agent work | `RECONCILE_ONLY` | Preserve active worktrees and existing standards; no duplicate generators or auto-publish. |
