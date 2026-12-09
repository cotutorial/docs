# Federated `wellmanifest/nl-*`, System One `/v1/decide`, CDP Record->Replay, Proactive Watch & Lockerless (`v0.9.0`)

`cotutorial` integrates operational tutorials across CLI, Web Portal (`user.cotutorial.com`), HTTP API (`api.cotutorial.com`), Twinerd noVNC/KVM VMs, OQLLM, and Lockerless using `wellmanifest/nl-*` contracts.

## 1. Single-Source-of-Truth Federation (`wellmanifest/nl-api-llm` & `nl-dsl-llm`)

- `src/cotutorial/contracts.py` and `cotutorial.api-registry.json` publish one machine-readable operation surface (`wellmanifest.api-registry/v1`, `wellmanifest.nl-api-llm/api-manifest/v1`).
- From that registry, both CLI (`cotutorial catalog`) and API (`GET /v1/catalog`) dynamically emit:
  - **A2A Agent Card (`protocolVersion: 0.3.0`)**: `GET /.well-known/agent.json` & `GET /.well-known/agent-card.json`, plus JSON-RPC 2.0 `POST /a2a` (`message/send`, `tasks/send`).
  - **Streamable HTTP & stdio MCP**: `POST /mcp` (`12` tools including `cotutorial.decide`, `cotutorial.record`, `cotutorial.watch`) and `cotutorial mcp`.
  - **GGML BNF Grammar (GBNF)** & **Strict JSON Schema**: `GET /v1/catalog?format=gbnf` (`root ::= cli-cmd | action-uri | dsl-call | resource-urn`) and `cotutorial catalog --format json-schema` (`cotutorial.tutorial/v1`) for constrained OQLLM generation.

## 2. Algorithmic Kernel + System One `POST /v1/decide`

The `crates/cotutorial-kernel` native library (`libcotutorial_kernel.so` via `wellmanifest/sorust`) pairs zero-LLM hot paths with typed single-pass OQLLM routing:

1. **Bounded Levenshtein (`d <= 2`) & PL/EN Stemming**: matches intent phrases with diacritic folding (`ą/ć/ę/ł/ń/ó/ś/ź/ż`) while ignoring short Polish/English connector words.
2. **Negation Guard (`CONF-05` / `POLICY-NOUL-NEGATION-BLOCKS-EXECUTION`)**: detects `nie`, `bez`, `anuluj`, `zatrzymaj`, `pomin`, `zakaz`, `not`, `no`, `dont`, `never`, `cancel`, `stop`, `skip`, `without`, `forbid` and blocks autonomous execution (`exit 2`, `execution_allowed: false`).
3. **Deterministic Slot Extraction**: safely extracts `origin`, `org`, `repo`, `vm`, `browser`, `entry`, and `field` metadata after secret redaction.
4. **System One `POST /v1/decide`**: single-pass `choice` (`action_uri`), `score` (`risk_score` 1..3), and `noul` (`execution_allowed` with `["true", "false"]` options) governed by Policy-DSL gates (`POLICY-AUTONOMY-SUGGEST-GATE`, `POLICY-AUTONOMY-CONFIRM-GATE`). For local `oqllm-proxy` (`http://127.0.0.1:11437/v1/decide` -> `subllm-proxy` -> Ollama `d1:3b` `/v1/systemone`), clients pass SUB-03 `timeout >= 15` (`30`) and `keep_alive: 300` along with `X-Subactor-Application` / `X-Subactor-Function` headers.

## 3. Lockerless Secret Plane, `stale.list`, and `!` Human Boundaries (`CONF-11`)

- Operations carrying sensitive values (`secret.put`, `share.open`) carry `secret_plane.bus_policy: "refuse_ephemeral_guard"` and never enter UriBus logs or OQLLM prompts.
- `cotutorial watch` integrates `proc://lockerless/stale/list` (`lockerless stale --json`) alongside TLS expiry (`tls`), HTTP health (`http`), and Twinerd VM readiness (`twinerd`).
- Static boundary analysis (`enforce_secret_boundaries`) and `cotutorial record` / `POST /v1/tutorials/record` promote secret-touching steps and OTP/credential DOM events to `actor="human"` with `!`-prefixed CLI commands and links.

## 4. 5-Mode UriBus, Full CDP `Record -> Replay`, & Twinerd Multi-Host CDP

- Streams cleanly separate reusable blueprints (`template`), reactive triggers (`trigger`), proactive health monitors (`sensor`), scheduled timelines (`intent`), and audit evidence (`log`) accepted through `urirun.decision-loop.v1`.
- `cotutorial record` / `POST /v1/tutorials/record` compiles Chrome CDP sessions into local JSON/UriBus tutorials (`steps` using `browser://cdp/page/{navigate,click,input,submit,eval,wait}` with secret-input refusal) and replays them via `cotutorial run <file.json> --executor uribus`.
- `cotutorial watch` / `POST /v1/watch/tick` evaluates `SENSOR -> TRIGGER -> PLAN` with public IPv4/IPv6/DNS anti-SSRF validation.
- `cotutorial twinerd launch-browser` probes `--cdp-host`, `--cdp-proxy-url`, VM `cdp_url`, and `DevToolsActivePort` files, returning actionable tunnel commands when CDP sits inside an isolated container namespace.

## 5. `Ctrl+K` Command Palette & Tab 3 Record/Watch UI (`user.cotutorial.com`)

- Press `Ctrl+K` (or open `?palette=1`) on `https://user.cotutorial.com` to search tabs, templates, API operations, Lockerless recipes, and A2A skills, or trigger live **System One `/v1/decide`**.
- Open **Tab 3 (`?tab=generate`)** to compile Chrome CDP traces (`#compile-trace-btn` -> Tab 1 without extra server 404 fetches) or run live **Proactive Watch Probes** (`#run-watch-btn`).
