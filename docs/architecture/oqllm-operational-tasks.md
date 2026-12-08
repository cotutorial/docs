# OQLLM Operational Tasks Architecture & Co-Tutorial Integration

## Today's 5 Operational Task Lanes in `oqllm.com`

1. **Local OQL Engine (`oqllm/oqllm`, `:11437`)** — generates structured operational proposals (`"executed": false`) with `subllm.complete()`.
2. **POA Intent Router (`api.oqllm.com`)** — `POST /v1/poa/route`, `GET /v1/poa/registry`, `POST /v1/decide` (<50ms PL/EN 5-char stem matcher + `subllm:decisions:d1`).
3. **TellMesh Receipt Execution Boundary (`oqllm/proxy`)** — `OQLLM_URIBUS_DISPATCH=1` gates mutating actions behind HMAC-signed `tmrcpt1.<b64url>` receipts (`tellmesh.grant-receipt/v1`).
4. **Mesh Resource Discovery** — `oqllm api mesh.resources.list` / `mesh.tellmesh.sync` combined with LLM diagnostics.
5. **Delegated Single-Use Execution (`POST /v1/delegated/chat`)** — TellMesh 30s single-use permit -> Lockerless `/internal/operation-lease`.

## Improvements Introduced by `cotutorial`

| Capability | OQLLM Baseline | Co-Tutorial (`cotutorial/v1`) |
| --- | --- | --- |
| Actor Split | Single-shot proposal or automated execution | Resumable DAG (`machine` read/write vs `human` manual boundary) |
| Secret Redaction | Caller responsibility | Mandatory Rust `libcotutorial_kernel.so` redaction pre-LLM |
| Pre/Post Probes | Manual verification | Deterministic host/API/DNS/Lockerless read probes |
| Human Boundary UX | Free-form prose | Exact `!`-prefixed clickable links and copyable shell commands |
| Registry Integration | Custom scripts | `heyasa.registry_kinds` plugin + stdio `cotutorial mcp` + HTTP `/mcp` |
