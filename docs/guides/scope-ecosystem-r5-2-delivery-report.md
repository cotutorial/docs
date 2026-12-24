# Scope-Ecosystem r5.2 Delivery & Operational Ledger (2026-12-24)

Durable summary of the `Scope-Ecosystem-2026-12-24-r5.2` execution across `~/github/**`, including CoTutorial operational checks, publication provenance, lease settlement status, and explicit `NOT_RUN` gaps.

## Summary Counts

- **Total tickets delivered in session:** **54** (`54 MERGED`, `0 PR OPEN`)
- **`autonomous-validator-proof` (`app/ifuri-validator-agent`, exact-head `APPROVED` + merge):** **12** PRs
- **`manual-owner-override` (`tom-sapletta-com`):** **42** PRs
- **Terminal leases settled (`status: "released"`):** **16**
- **Terminal leases kept fail-closed (`matching_merged_receipt_required`):** **5**
- **Missing `r5.2` repos inaccessible on GitHub (`Could not resolve to a Repository`):** **22**
- **Additional `r5.2` repos cloned and delivered:** **2** (`oqlos/pilcd`, `tom-sapletta-com/onlyDSL`)

## Autonomous Validator Merges (`autonomous-validator-proof`, 12)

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

## Human Owner Merges (`manual-owner-override`, 42)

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
- `oqlos/dsllm-browser#1` (`ef744f71`)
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

## Known Blockers & `NOT_RUN` Gaps

- **Fail-closed leases (5):** `oqlos/ticket-026`, `oqlos/ticket-027`, `oqlos/ticket-028`, `oqlos/oql-scenario/ticket-046`, `semcod/planfile/ticket-437` (`matching_merged_receipt_required`).
- **Locally blocked repos (5):** `oqllm/oqllm` (`ticket-006..010` leases without `new-ticket.sh`), `wellmanifest/lifecycle` (`ticket-015/`), `digitaltwin-run/twin` (`ticket-017/`), `digitaltwin-run/twinstudio` (dirty tracked files), `moditok/moditok` (untracked drafts).
- **Inaccessible on GitHub (22):** `heyasa/{ecosystem-hi,pagevm-wasm}`, `onitok/onitok`, `onmykey/{atlas-audio-bridge,atlas-pi-audio,hid}`, `oqlos/org-metadata`, `prototypowanie/{artifact-resolver,atlas,atlas-agent,interaction-form,offer-studio,paxlet,szybkawycena,uripot}`, `uritime/{uribus-mqtt,urireactor}`, `wellmanifest/{atlas-agent,conversation-atlas,conversation-protocol,gesture-control,project-evidence}`.
- **External CI issue:** `uritime/urtlog` `Cross-repo E2E (urt + urtlog + uribus)` (`repository 'https://github.com/uritime/urt/' not found`).
- **`NOT_RUN`:** live LLM ablation (`GV-03`, `DS-01`), physical 2-browser cache measurements (`DB-02`), TypeScript OQL parser (`OQ-02`), physical hardware (Waveshare/USB/ADC/MQTT/serial/desktop/voice/OCR), live PSP/PersonAuth/Docker Compose, and production deployments.
