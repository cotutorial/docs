# CLI Installation, System One Routing & PersonAuth

## Install or Upgrade

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash
```

The installer verifies `SHA256SUMS`, creates `~/.local/share/cotutorial/venv`, installs `sorust` and `cotutorial` native cp313 wheels, and links `~/.local/bin/cotutorial`.

## CLI Authentication (RFC 8628 Device Grant)

```bash
cotutorial login
```

- Starts a Device Authorization request against `https://personauth.com/oauth/device` (`client_id=cotutorial-cli`).
- Prompts you with `!https://personauth.com/device` and a short user code.
- Caches tokens under `~/.config/cotutorial/auth.json` (`0600`) after `email_verified === true`.

## System One Routing, Catalog & MCP

```bash
cotutorial --version
cotutorial decide "pokaz wpisy w lockerless" --offline --json
cotutorial decide "nie uruchamiaj wdrozenia" --offline --json   # exits 2 on negation gate
cotutorial catalog --format a2a
cotutorial catalog --format gbnf
cotutorial mcp
```

- Override remote `/v1/decide` target with `OQLLM_DECIDE_URL` when pointing at a dedicated tunnel/proxy gate.
- Use `cotutorial twinerd launch-browser --vm default --cdp-port 9222 --cdp-proxy-url <url> --execute` for multi-host CDP probing.

## Web Authentication & Palette (`user.cotutorial.com`)

- Uses OAuth 2.1 + PKCE S256 via `https://api.cotutorial.com/v1/auth/personauth-start` with HTTP-only cookies on `.cotutorial.com`.
- Press `Ctrl+K` (or open `?palette=1`) for the Command Palette with federated search and live `System One /v1/decide` routing (`Shift+Enter`).
