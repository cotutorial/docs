# API Reference (`https://api.cotutorial.com`)

OpenAPI 3.1 schema: `GET https://api.cotutorial.com/openapi.json`
Heyasa/POA registry: `GET https://api.cotutorial.com/v1/registry`

## Core Endpoints

- `GET /health` — runtime health and PersonAuth/OQLLM readiness.
- `GET /v1/templates` — built-in hybrid operational templates.
- `POST /v1/tutorials/plan` — compile template or query into ordered `machine`/`human` DAG + `!` actions.
- `POST /v1/tutorials/generate` — secret-redacted OQLLM generation (with deterministic template fallback).
- `POST /v1/tutorials/verify` — evaluate prerequisites and pending human boundaries.
- `POST /v1/tutorials/analyze` — secret-redacted OQLLM root-cause analysis.
- `GET /v1/auth/personauth-start` · `GET /v1/auth/personauth-callback` · `GET /v1/auth/me` · `POST /v1/auth/logout` — PersonAuth OAuth 2.1 + PKCE S256 web session flow.
- `POST /v1/auth/device` · `POST /v1/auth/device/poll` — RFC 8628 CLI device flow proxy.
- `POST /mcp` — Streamable HTTP MCP JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`).
