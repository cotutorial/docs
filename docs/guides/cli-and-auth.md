# CLI Installation, System One Routing & PersonAuth

## Install or Upgrade

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash
```

The installer verifies `SHA256SUMS`, creates `~/.local/share/cotutorial/venv`, installs `sorust` and `cotutorial` native wheels, and links `~/.local/bin/cotutorial`.

Artifact names, versions and digests are resolved from `https://get.cotutorial.com/releases/manifest.json` for the
running interpreter (`cp313` on Python 3.13) and architecture (`linux_x86_64`, `linux_aarch64`), so a missing release or
a foreign platform fails closed instead of installing an incompatible wheel.

## Install and Run a Registry Scenario

The installer can hand the freshly installed CLI straight into a scenario stored in your PersonAuth registry:

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash -s -- --run <scenario-id>
```

Preflight the same scenario without installing or executing anything:

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash -s -- --check --run <scenario-id> --dry-run
```

`--check` reports the resolved release, the target venv/binary, the HTTP status of every artifact and the credential
state, then prints the exact `cotutorial registry run …` command it would execute.

Flags after the scenario id are forwarded verbatim to `cotutorial registry run`:

| Flag | Effect |
| --- | --- |
| `--yes` | Authorize mutating machine steps |
| `--dry-run` | Preflight the scenario steps without executing them |
| `--human-step STEP_ID` | Acknowledge one named human boundary step (repeatable) |
| `--receipt-out PATH` | Write a `cotutorial.run-receipt/v1` evidence file |
| `--allow-shell-probes` | Permit `PROBE` shell steps (default: fail closed) |
| `--api-base URL` | Override the registry API base (`COTUTORIAL_API_BASE`) |
| `--` | Forward everything after it verbatim |

Other installer options: `--scenario <id>` (alias), a positional `<scenario-id>`, `--no-run`, `--help`,
`COTUTORIAL_AUTO_LOGIN=1` (continue into the device flow when credentials are missing), and the environment
overrides `COTUTORIAL_GET_URL`, `COTUTORIAL_HOME`, `COTUTORIAL_BIN_DIR`, `COTUTORIAL_CREDENTIALS_PATH`,
`COTUTORIAL_WHEEL_TAG`, `COTUTORIAL_WHEEL_PLATFORM`.

Exit codes: `0` success, `1` install/precondition failure, `2` usage, `3` unsupported platform, `4` authentication
required. Registry runs need PersonAuth credentials in `~/.config/cotutorial/credentials.json`; without them the
installer stops with `AUTH-REQUIRED` and the `cotutorial login` instruction.

After installation the same operations are available directly: `cotutorial registry list` shows the scenarios you can
run and `cotutorial registry run <scenario-id>` executes one.

A real end-to-end run, using a scenario that ships in the default registry:

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash -s -- --run ops-cotutorial-delivery-verify --dry-run
```

The dry run prints the scenario plan with its steps, Run ID and plan SHA-256, and pauses at any mutating step until
you add `--yes`. Steps that read `PR`/`TICKET` environment variables expect them to be set; without them the scenario
fails closed, which is the intended behaviour rather than an installer problem.

## CLI Authentication (RFC 8628 Device Grant)

```bash
cotutorial login
```

- Starts a Device Authorization request against `https://personauth.com/oauth/device` (`client_id=cotutorial-cli`).
- Prompts you with `!https://personauth.com/device` and a short user code.
- Caches tokens under `~/.config/cotutorial/credentials.json` (`0600`) after `email_verified === true`.
- That file is also what `cotutorial registry run` reads; override the location with `COTUTORIAL_CREDENTIALS_PATH`.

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
