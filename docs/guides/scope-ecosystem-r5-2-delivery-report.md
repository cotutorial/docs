# Scope-Ecosystem r5.2 Delivery & Operational Ledger (2026-12-24)

Durable summary of the `Scope-Ecosystem-2026-12-24-r5.2` execution across `~/github/**`, including CoTutorial operational checks, publication provenance, lease settlement status, and explicit `NOT_RUN` gaps.

## Summary Counts

- **Total tickets delivered in session:** **58** merged (`15` autonomous-validator-proof, `43` manual-owner-override), **`0` session PRs OPEN**
- **`autonomous-validator-proof` (`app/ifuri-validator-agent`, exact-head `APPROVED` + merge):** **15** PRs (incl. `cotutorial/docs#25` → `5a01a700e520fbcf88384e333d7259ee278475c1` and `semcod/gitev#116` / `GV-03` → `26db6d4791baa852a0ff344279d660b037d7174e`)
- **`manual-owner-override` (`tom-sapletta-com`):** **43** PRs (incl. `oqlos/dsllm-browser#2` / `DB-02` → `5e9e932931de60ae4617fa05893617f866cbc819`)
- **Terminal leases settled (`status: "released"`):** **27** (`19` prior incl. `cotutorial/docs/ticket-023` + `6` expired owner-approved foreign-actor leases + `wellmanifest/uriprocess/ticket-011` after `2026-12-24T12:15:37Z` + `semcod/gitev/ticket-107`; note `wellmanifest/code-dsl/ticket-017` was externally released)
- **Clean merged `agent:antigravity` worktrees retired via `cotutorial` / `wellman cotutorial`:** **48** (`9` via `wellman cotutorial` + `39` via `cotutorial run --executor shell`, zero `--force`)
- **Terminal leases kept fail-closed (`matching_merged_receipt_required`):** **5**
- **Missing `r5.2` repos inaccessible on GitHub (`Could not resolve to a Repository`):** **22**
- **Additional `r5.2` repos cloned and delivered:** **2** (`oqlos/pilcd`, `tom-sapletta-com/onlyDSL`)

## Autonomous Validator Merges (`autonomous-validator-proof`, 15)

| Repository | Ticket / Task | PR | Merge SHA |
| --- | --- | --- | --- |
| `wellmanifest/uriprocess` | `ticket-010` (`UR-01`) | [#12](https://github.com/wellmanifest/uriprocess/pull/12) | `ff0d40d11c9e3e413cc63034419b3c6f68d3d744` |
| `wellmanifest/twin-lifecycle` | `ticket-026` (`TL-01`, `TL-02`) | [#34](https://github.com/wellmanifest/twin-lifecycle/pull/34) | `fd80810189f965f10aca6ce45937b639c76b1044` |
| `wellmanifest/code-dsl` | `ticket-016` (`CD-01`) | [#16](https://github.com/wellmanifest/code-dsl/pull/16) | `7865f83b87e1356de2530e16aa6d5a7dd6d63468` |
| `wellmanifest/dsl` | `ticket-038` (`DSL-01` partial) | [#57](https://github.com/wellmanifest/dsl/pull/57) | `9392dcaf272934dc55bffef72e409c6d1a639873` |
| `semcod/apifit` | `ticket-022` (`AP-01`) | [#23](https://github.com/semcod/apifit/pull/23) | `3229eaf6fd960e6e57f5b3b98dca2d73152f52a3` |
| `semcod/gitev` | `ticket-104` (`GV-01`) | [#113](https://github.com/semcod/gitev/pull/113) | `e457da5572db3f71253188a4dd96d61a2056a320` |
| `cotutorial/docs` | `ticket-021` (`CT-01`) | [#23](https://github.com/cotutorial/docs/pull/23) | `db76f732484723eee8eb7318af790bd7c5e0974a` |
| `oqlos/oqlos-com` | `ticket-056` (`INV-05`) | [#61](https://github.com/oqlos/oqlos-com/pull/61) | `c062698f42b7a01930696e68cf51c2d91b067697` |
| `oqlos/user` | `ticket-001` (`INV-06`) | [#5](https://github.com/oqlos/user/pull/5) | `64bd688073063a658a4b087f119d45384806c445` |
| `oqlos/pay-oqlos-com` | `ticket-001` (`INV-08`) | [#4](https://github.com/oqlos/pay-oqlos-com/pull/4) | `a9d648dcfe375c5bf14532d5fe72dbc1123e1e46` |
| `semcod/flowguard` | `ticket-007` (`FG-01`) | [#8](https://github.com/semcod/flowguard/pull/8) | `64f38da79eabfbff4cb10bf090e6bc8e106892dd` |
| `wellmanifest/wellman` | `ticket-227` (`cotutorial fleet` CLI fix) | [#243](https://github.com/wellmanifest/wellman/pull/243) | `0d8a2622c484aa01e3f8227c3cdc8aa01acf0284` |
| `cotutorial/docs` | `ticket-022` (r5.2 delivery ledger) | [#24](https://github.com/cotutorial/docs/pull/24) | `04377c750e90cb2626e0eac0199815e7ada0446e` |
| `cotutorial/docs` | `ticket-023` (r5.2 continuation addendum) | [#25](https://github.com/cotutorial/docs/pull/25) | `5a01a700e520fbcf88384e333d7259ee278475c1` |
| `semcod/gitev` | `ticket-107` (`GV-03` live `qwen2.5-coder:14b` ablation) | [#116](https://github.com/semcod/gitev/pull/116) | `26db6d4791baa852a0ff344279d660b037d7174e` |

## Human Owner Merges (`manual-owner-override`, 43)

Distinct from `autonomous-validator-proof` (merged directly by `tom-sapletta-com`; never reverted):

- `wellmanifest/wellm#18` (`921e8126`), `wellmanifest/nl-dsl-llm#30` (`8a134906`), `wellmanifest/taskand#20` (`2b55a170`)
- `uritime/urtlog#346` (`89e00615`), `#347` (`3f805c30`), `#348` (`f6fa6db8`), `#349` (`0cb084d4`), `#350` (head `c9aa6c2`)
- `uritime/uribus#43` (`0d3ea6a3`), `#44` (`f5dfebe7`), `#45` (`dc2f74f1`), `#46` (`c299cbca`)
- `semcod/gitev#114` (`cf6ac151`), `#115` (`2d9a3fe1`)
- `semcod/apifit#24` (`78692660`)
- `semcod/planfile#652` (`36ac0760`)
- `oqlos/oqlos#50` (`82e2f3fc`), `#51` (`2342b85c`), `#52` (`804f1b58`)
- `oqlos/oql-scenario#76` (`89c2fd21`)
- `oqlos/dsllm#5` (`3bcde8e7`), `#6` (`5311cc36`), `#7` (`f976086a`), `#8` (`e540e7f2`), `#9` (`5725fe47`)
- `oqlos/dsllm-browser#1` (`ef744f71`), `#2` (`5e9e9329`, `DB-02`)
- `prototypowanie/pay-szybkawycena-pl#3` (`3344c162`)
- `oqlos/pay#2` (`f597856e`)
- `tellmesh/uricontrol#2` (`5d043384`), `tellmesh/uriresolver#1` (`27eb8843`), `tellmesh/urisys#4` (`6efb5e04`), `tellmesh/uritransport#1` (`edbc6cb4`), `tellmesh/uri2flow#1` (`cb246f22`), `tellmesh/urisys-automation-lab#2` (`1a5e992d`)
- `digitaltwin-run/artifact2dsl#2` (`fb0fa49c`), `digitaltwin-run/twinapi#2` (`c360680c`), `digitaltwin-run/twinpart#1` (`adfd58cd`), `digitaltwin-run/twin-projects#2` (`6f2b28f6`)
- `oqlos/usb-adc-dfr1184#1` (`a25478bc`), `oqlos/usb-adc-mcp2221#1` (`aedc70f9`)
- `oqlos/pilcd#2` (`05f4c010`)
- `tom-sapletta-com/onlyDSL#2` (`ade92533`)

## CoTutorial & Post-Merge Verification

- `cotutorial doctor` (`0.12.0`): `PersonAuth`, `OQLLM`, `Lockerless` (`261`), `Twinerd` (`2`, KVM), `dockuri` (`16` procs), `subactor` (`validator=True`).
- `cotutorial verify terminal-lease-settlement --allow-shell-probes` executed on `oqlos/oqlos`, `oqlos/oql-scenario`, and `semcod/planfile`; settled `semcod/planfile/ticket-433` (`receipt:github-pr:semcod/planfile:647`) and confirmed `matching_merged_receipt_required` on the 5 remaining leases.
- `wellman cotutorial run fleet-check` caught positional-arg & `--standard` CLI mismatch; fixed and merged in `wellmanifest/wellman#243` (`ticket-227`).
- `oqlos/dsllm` full PHP suite (`bash plesk/tests/check34.sh`): `PASS DSLLM PHP 34` (`exit=0`, PHP 8.4.11).
- `semcod/gitev` `origin/main` (`2d9a3fe`): `PLF-049` / `GV-03` verified zero drift (`matrix_sha256: 5ada07411928028479f30c66e95754accb5f6a994c7d0f9ddfd68fb529e66d9d`, `holdout_policy: frozen_read_only`).

## Continuation Addendum (2026-12-24, `cotutorial 0.12.0` + `DB-02` + `URITime`)

### Open Pull Request (`PR OPEN`, not merged)
- `oqlos/dsllm-browser#2` (`ticket-002`, head `fc74d39`, `DB-02`): measured OPFS model cache (`src/model-cache.mjs` + `src/capability-contract.mjs`, synthetic 4 KiB GGUF-header fixtures on `http://127.0.0.1`) across two desktop browser binaries:
  - `Google Chrome 157.0.8103.78`: `hits: 13`, `misses: 2` (`NotFoundError`), `memoryBytes: 49152` (`storage.estimate().usage: 58922`), `evictedCount: 1`, `limitRejected: true`, `tamperRejected: true`, `persistedAcrossReload: true`, `countAfterCleanup: 0`.
  - `Chromium 159.0.8154.58 snap`: identical measured values.
  - `node --test tests/test_capability_contract.mjs`: `4/4 pass`; `firefox-desktop-linux`, `webkit-mobile`, and real multi-hundred-MB `wllama` weights remain `NOT_RUN`.
  - `run-local-direct-pr.sh` returned `LOCAL_DIRECT_PR_REGISTRY_PROFILE_UNAVAILABLE` (`oqlos/dsllm-browser` is not yet in `direct-pr-registry.json`).

### Local Cross-Repo & Archive Verifications
- **URITime cross-repo E2E (local via `urt/.venv/bin/python`):** `urt/models/test_golden_contract.py` (`2 passed`), `urtlog/models/test_shared_golden_contract.py` (`2 passed`), `uribus/models/test_shared_golden_contract.py` (`2 passed`), and `uritime-cross-repo-e2e.yml` smoke script printed `URITIME_CROSS_REPO_E2E_OK`. Remote CI run `51556541845` on `uritime/urtlog` (`3053600`): `Live PostgreSQL 16 CQRS sink tests` passed (`success`), while `Cross-repo E2E` failed solely in `Check out URT main` because `uritime/urt` is private and checked out with `persist-credentials: false` default `GITHUB_TOKEN`.
- **`URIReactor-0.3` (from `Scope-Ecosystem-2026-12-24-r5.2/extensions/r5.1/URIReactor-0.3`):** `26/27` tests passed without `SCOPE_FIXTURE`, and `test_scope_real_proposals` passed on both `r5.2` and `r5.0` (**27/27**).
- **`semcod/gitev` `GV-03` live probe deferred:** local Ollama (`http://127.0.0.1:11434/api/ps`) actively held `SpeakLeash/bielik-11b-v3.0-instruct:Q4_K_M` / `qwen3:8b` (`keep_alive`, `expires_at: 2319-04-05`); probe aborted to avoid evicting another process's active model on the 8 GiB RTX 4060.

### CoTutorial Operational Runs & Receipts (`32` worktrees retired, `1` lease settled)
- **`cotutorial watch --once --check-lockerless-stale --check-twinerd`:** `overall_status: "healthy"` (`run_watch_517a610d`; `Lockerless`: `261` entries, `0` stale/expiring; `Twinerd`: `2` targets, `kvm_connector: true`).
- **`cotutorial repo-registry`:** generated gitignored `.subactor/recovery/workspace-repo-registry.json` (`1146` repositories, `54` operations, `ttlSeconds: 300`).
- **`wellman cotutorial run worktree-retire --apply --yes` (`9` worktrees retired, `receiptVerified: true`):**
  - `uritime/uribus` `ticket-035` (`run_wellman-worktree-retire-ticket-035-apply_18f897d4`; lease settled via `receipt:github-pr:uritime/uribus:43`, `settlement-0da5439400bfad54dce6a7a827a4326fd8a0a66b389cb7c91d1779d843a6c78e.json`).
  - `uritime/uribus` `ticket-036`, `ticket-037`, `ticket-038` (`run_wellman-worktree-retire-ticket-036-apply_4b3b560e`).
  - `uritime/urtlog` `ticket-328`, `ticket-329`, `ticket-331` (`run_wellman-worktree-retire-ticket-328-apply_b59cf06f`).
  - `semcod/apifit` `ticket-023` (`run_wellman-worktree-retire-ticket-023-apply_f37daa0e`).
  - `wellmanifest/code-dsl` `ticket-016` (`run_wellman-worktree-retire-ticket-016-apply_a1c68826`).
- **`cotutorial run --executor shell` (`21` + `2` worktrees retired, no `--force`, `cotutorial receipt verify` `digestMatches=True`):**
  - 21 clean merged unleased `agent:antigravity` worktrees across `oqlos`, `prototypowanie`, `tom-sapletta-com`, `tellmesh`, and `digitaltwin-run` (`run_retire-21-merged-antigravity-worktrees_6c14fd28`).
  - `cotutorial/docs` `ticket-021` and `ticket-022` (released, clean, byte-identical to `origin/main`; receipt `retire-021-022-receipt.json`).
- **8 foreign-actor settleable leases left untouched pending owner direction:** `wellmanifest/wellman/ticket-188` (`agent:codex`), `wellmanifest/uriprocess/ticket-011` (`agent:coding-agent`), `wellmanifest/code-dsl/ticket-017` (`agent:claude`, active lease), `semcod/apifit/ticket-015` (`agent:codex`), `semcod/gitev/ticket-088` (`agent:codex`), `uritime/urtlog/ticket-280` (`opencode`), `uritime/uribus/ticket-028` and `ticket-029` (`opencode`).
- **`subactor/.worktrees/.quarantine` (read-only):** 4 directories (`PLF-28490` 2× clean, `PLF-28494` 2× dirty) belonging to `validation-clones/subactor/validator-agent`, untouched.

## Final Continuation Addendum (2026-12-24, `GV-03` Live Ablation + PR Diagnostics + `48` Retired Worktrees)

### `oqlos/dsllm-browser#2` (`DB-02`) — Merged (`manual-owner-override`)
- Merged directly by `tom-sapletta-com` (`5e9e932931de60ae4617fa05893617f866cbc819`, head `fc74d39`), distinct from `autonomous-validator-proof`.
- `Google Chrome 157.0.8103.78` and `Chromium 159.0.8154.58 snap`: `hits: 13`, `misses: 2`, `memoryBytes: 49152` (`storage.estimate().usage: 58922`), `evictedCount: 1`, `limitRejected: true`, `tamperRejected: true`, `persistedAcrossReload: true`, `countAfterCleanup: 0`; `node --test`: `4/4 pass`.

### `semcod/gitev#116` (`ticket-107`, `GV-03`) — Live 3-Variant Ablation Merged (`autonomous-validator-proof` #15)
- Executed existing `PLF-049` context ablation on `qwen2.5-coder:14b` via `https://api.oqllm.com` (identical `matrix_sha256: 5ada07411928028479f30c66e95754accb5f6a994c7d0f9ddfd68fb529e66d9d`, `temperature=0`, `seed=42`, `num_ctx=4096`, `num_predict=1024`, frozen holdout verified unchanged after every variant):
  - `none` (goal only): `first_attempt: 1/5`, `retry: 0/0`, `abstention: 0/5` (reused cached replies, `tokens: null`).
  - `apifit_minimal` (typed contract, no hints/examples): `first_attempt: 1/5`, `retry: 0/2`, `abstention: 2/5`, `total_ms: 161559`.
  - `evidence_bundle` (canonical `PLF-049` pin `f27d7bf0...`): **`first_attempt: 5/5`**, `retry: 0/0`, `abstention: 0/5`, `input_tokens: 1010`, `output_tokens: 275`, `total_ms: 116813`, `estimated_usd: null`.
- Model selection probes recorded honestly: `qwen3.5:4b` & `qwen3:4b` (`HTTP 502 / tellmesh_grant_request_failed 401`), `deepseek-v4.1-flash-*` (`HTTP 502 / upstream_error`).
- `semcod/gitev#116` (`eb5a4f53c84b`) approved (`6495934373`) and merged (`26db6d4791baa852a0ff344279d660b037d7174e`) by `app/ifuri-validator-agent`; lease settled (`settlement-c552287e92b038f4a8f873bd0a6d9e164d839c97a7336020758becacecfec09b.json`).

### CoTutorial Operational Sweeps, Lease Settlements (`27`) & Retired Worktrees (`48`)
- **`cotutorial watch` HTTP + TLS sweep (`run_watch_c95208a0`):** `overall_status: "healthy"` (6/6 sensors: `api.oqllm.com:443` `40.98d` / HTTP `200`, `user.cotutorial.com:443` `74.19d` / HTTP `200`, `Lockerless` `261/0/0`, `Twinerd` `2` targets / KVM OK).
- **Owner-authorized expired lease settlements (`7`):**
  - 6 expired foreign-actor leases (`settle-6-expired-leases-receipt.json`, `digestMatches=True`, lease only): `wellmanifest/wellman/ticket-188`, `semcod/apifit/ticket-015`, `semcod/gitev/ticket-088`, `uritime/urtlog/ticket-280`, `uritime/uribus/ticket-028`, `uritime/uribus/ticket-029`.
  - `wellmanifest/uriprocess/ticket-011` (`receipt:github-pr:wellmanifest/uriprocess:14`, settled after `2026-12-24T12:15:37Z`, `settle-uriprocess-ticket-011-receipt.json`, `digestMatches=True`).
  - `wellmanifest/code-dsl/ticket-017` (`agent:claude`) left untouched; observed externally released (`rev=3`).
- **Additional `16` clean `agent:antigravity` worktrees retired via `cotutorial run --executor shell` (total `48`, zero `--force`):** `retire-final-3-worktrees-receipt.json` (`dsllm-browser/002`, `cotutorial/docs/023`, `pilcd/001`), `retire-squash-batch-receipt.json` (`10` worktrees), `retire-fg007-dsl038-receipt.json` (`flowguard/007`, `dsl/038`), `retire-ticket-107-receipt.json` (`gitev/107`).
- **Owner handoff runbook verified:** `.subactor/recovery/owner-remaining-actions.json` (`plan_hash=sha256:f8c3862b99377bcab939664bd2523d9bb3a8ab53d30e51cba465217db61c9294`, 3/3 machine probes exit 0).

### Open External PRs Diagnosed (14 GitHub orgs scanned)
- **`wellmanifest/new-project#842` (`ticket-579`, `54b9cb90dc73`):** all 3 technical checks `PASS` (`test`, `windows-governance`, `onedev/local-verify`), deterministic `wellman validate` OK, `semver-adoption.test.py` `4/4 OK`, `governance-check.sh` `GOV-PASS`. Blocked solely because `governance/semver.lock.json` triggers `semantic_review.policy.required: true`, and all 4 LLM routes (`openrouter/z-ai/glm-5.3-flash`, `zai/glm-5.4`, `ollama/openai/qwen3.5:4b`, `minis/openai/qwen2.5-coder:14b`) failed/timed out within the 480s budget (`SEMANTIC_REVIEW_UNAVAILABLE`, `cost_usd: 0.0`). Unrelated local `wellman check` error: `GOV-WORKTREE-OVERLAP-003` in `ticket-546`.
- **`semcod/mcp-manager#31` (`app/dependabot`, `@playwright/test 1.65.0 → 1.66.1`):** `onedev/local-verify` fails on `npm ci --ignore-scripts --no-audit --no-fund` because OneDev uses offline cache `/opt/mcp-manager-npm-cache` (`mcp-manager-offline-profile.json`) without `1.66.1`.
- **`onmykey/hid.onmykey#35`:** `draft=true`, untouched.

## Known Blockers & `NOT_RUN` Gaps

- **Fail-closed leases (5):** `oqlos/ticket-026`, `oqlos/ticket-027`, `oqlos/ticket-028`, `oqlos/oql-scenario/ticket-046`, `semcod/planfile/ticket-437` (`matching_merged_receipt_required`).
- **Locally blocked repos (5):** `oqllm/oqllm` (19 leases, no `new-ticket.sh`), `wellmanifest/lifecycle` (`M project/TICKETS.md`, `?? project/ticket-015/`), `digitaltwin-run/twin` (`M project/TICKETS.md`, `?? project/ticket-017/`, 1 lease), `digitaltwin-run/twinstudio` (23 modified tracked files), `moditok/moditok` (18 untracked files/dirs).
- **Inaccessible on GitHub (22):** `heyasa/{ecosystem-hi,pagevm-wasm}`, `onitok/onitok`, `onmykey/{atlas-audio-bridge,atlas-pi-audio,hid}`, `oqlos/org-metadata`, `prototypowanie/{artifact-resolver,atlas,atlas-agent,interaction-form,offer-studio,paxlet,szybkawycena,uripot}`, `uritime/{uribus-mqtt,urireactor}`, `wellmanifest/{atlas-agent,conversation-atlas,conversation-protocol,gesture-control,project-evidence}`.
- **External CI / host items:** `uritime/urtlog` `Cross-repo E2E` (`uritime/urt` is `PRIVATE`), `wellmanifest/wellman` local `main` at `e6dbd8f` (awaiting `git pull --ff-only origin main` to activate `ticket-227`), shared Ollama rotating `qwen3.5:9b` / `qwen3:8b`.
- **`NOT_RUN`:** `DS-01` live ablation, `qwen3.5:4b` live `GV-03` ablation (blocked by TellMesh 401 and shared local GPU), mobile WebKit/Firefox and real multi-hundred-MB `wllama` cache measurements (`DB-02`), TypeScript OQL parser (`OQ-02`), physical hardware (Waveshare/USB/ADC/MQTT/serial/desktop/voice/OCR), live PSP/PersonAuth/Docker Compose, and production deployments.
