# CLI Installation & PersonAuth Authentication

## Install

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash
```

The installer verifies `SHA256SUMS`, creates `~/.local/share/cotutorial/venv`, installs `sorust` and `cotutorial` wheels, and links `~/.local/bin/cotutorial`.

## CLI Authentication (RFC 8628 Device Grant)

```bash
cotutorial login
```

- Starts a Device Authorization request against `https://personauth.com/oauth/device` (`client_id=cotutorial-cli`).
- Prompts you with a URL (`!https://personauth.com/device`) and short user code.
- Stores only a minimal token cache under `~/.config/cotutorial/auth.json` (`0600`) after PersonAuth confirms `email_verified === true`.

## Web Authentication (`user.cotutorial.com`)

Uses OAuth 2.1 Authorization Code + PKCE S256 via `https://api.cotutorial.com/v1/auth/personauth-start` with HTTP-only `cotutorial_session` cookies scoped cleanly to `.cotutorial.com`.
