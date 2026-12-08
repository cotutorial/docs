# Runbook: Installing `willman-integration` GitHub App & Lockerless Storage

This runbook captures the exact hybrid blocker that inspired **cotutorial**: when a repository (`dockuri/dockuri` under org `heyasa`) needs `WILLMAN_APP_ID` + `WILLMAN_APP_PRIVATE_KEY` configured, neither a standard PAT (`repo`, `workflow`, `read:org`) nor a TellMesh merge grant can create/install a GitHub App or mint a PEM private key.

## Execute via `cotutorial`

```bash
cotutorial plan github-app-install-lockerless
cotutorial verify github-app-install-lockerless
```

## Owner Boundary Actions (`!`)

1. Open GitHub Organization App installations and ensure `willman-integration` is installed on the target repo:
   `!https://github.com/organizations/heyasa/settings/installations`
2. Store App ID and PEM private key cleanly in Lockerless (never paste secrets in chat):
   `!lockerless put --name willman-integration --origin https://github.com --field app_id --value <APP_ID>`
   `!lockerless put --name willman-integration --origin https://github.com --field private_key --value-stdin < /path/to/willman-integration.private-key.pem`
3. Re-verify via read-only probe and apply repo variables/secrets with explicit grant:
   `cotutorial verify github-app-install-lockerless`
