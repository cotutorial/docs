# API Reference (`https://api.cotutorial.com`, v0.9.0)

- OpenAPI 3.1 schema: `GET https://api.cotutorial.com/openapi.json`
- Heyasa / `nl-api-llm` registry: `GET https://api.cotutorial.com/v1/registry`
- Federated catalog (`nl-api`, `a2a`, `mcp`, `gbnf`, `federated`): `GET https://api.cotutorial.com/v1/catalog?format=federated`
- A2A Agent Card (`protocolVersion: 0.3.0`): `GET https://api.cotutorial.com/.well-known/agent.json`

## Core Endpoints

- `GET /health` — runtime health (`version: "0.9.0"`) and PersonAuth/OQLLM readiness.
- `POST /v1/decide` — System One single-pass typed URI decision (`selected_uri`, `risk_score`, `execution_allowed`, `blocked_by_constraint`, `slots`) over federated cotutorial + Lockerless operations.
- `POST /a2a` — A2A JSON-RPC 2.0 (`message/send`, `tasks/send`) with `tutorials.record`, `watch.tick`, `decide.route`, DSL, PL/EN natural language, and secret-plane enforcement.
- `POST /mcp` — Streamable HTTP MCP JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`) exposing `12` tools including `cotutorial.decide`, `cotutorial.record`, `cotutorial.watch`, and `cotutorial.catalog`.
- `POST /v1/tutorials/record` — Compile Chrome CDP trace arrays into secret-stripped `cotutorial.tutorial/v1` DAGs (`secret_plane_human_boundary`) + UriBus JSONL.
- `POST /v1/watch/tick` — Evaluate public TLS/HTTP/custom sensors (`SENSOR -> TRIGGER -> PLAN`) with IPv4/IPv6/DNS anti-SSRF blocking for private/loopback targets.
- `GET /v1/agent-context` — live architecture, 5-mode UriBus taxonomy, build rules, CLI shell help, API registry, and templates.
- `GET /v1/templates` — built-in hybrid operational templates.
- `GET /v1/plans/{id}` — addressable plan in `json`, `markdown`, `shell`, or `uribus_jsonl` (`uritime.urtlog.record/v2`, `?mode=template|plan`).
- `GET/POST /v1/runs` · `GET/PATCH /v1/runs/{id}` — executed scenario persistence and portal reuse (`user.cotutorial.com/?tab=runs`).
- `GET/POST /v1/user/tutorials` · `GET/DELETE /v1/user/tutorials/{id}` — PersonAuth-scoped private & shared (`[domain]/[org]/[project]`) user tutorials.
- `GET /v1/user/tutorials/{id}` is the document behind `cotutorial registry run <id>` and therefore behind
  `curl -fsSL https://get.cotutorial.com/install.sh | bash -s -- --run <id>`. The id or slug is URL-encoded; an unknown
  id returns `404`, a missing or expired bearer token returns `401`. `cotutorial registry list` uses `GET /v1/user/tutorials`
  to discover runnable ids.
- `POST /v1/tutorials/plan` · `/v1/tutorials/generate` · `/v1/tutorials/verify` · `/v1/tutorials/analyze` — DAG planning, OQLLM generation, probing, and analysis.
- `GET /v1/twinerd/connect` · `POST /v1/twinerd/guide-plan` · `/v1/twinerd/clone-plan` · `/v1/twinerd/secret-relay/plan` · `/v1/twinerd/service-share/plan` · `/v1/twinerd/chat` — Twinerd VM noVNC/KVM & Lockerless relay helpers.
- `GET /v1/auth/personauth-start` · `/v1/auth/personauth-callback` · `/v1/auth/me` · `POST /v1/auth/logout` · `POST /v1/auth/device` · `/v1/auth/device/poll` — PersonAuth OAuth 2.1 + PKCE S256 & RFC 8628 flows.
