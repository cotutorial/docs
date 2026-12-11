# Operations 2026-12-11 — deployment of docs.cotutorial.com

**Scope:** `cotutorial/docs` (the documentation site `docs.cotutorial.com`).
**Status:** deployed and verified. It was a manual route taken on the explicit instruction of the
owner and recorded as `manual-owner-override`; this site has no deployment executor yet.

## 1. What is live

| Item | Value |
|---|---|
| Source revision | `3af26f6442adbaa08191c26b24b260c7b91a5bc6` (`origin/main`) |
| Changed in this deployment | `index.html` (one line: the label of a link) and three guides: `README.md`, `api/reference.md`, `guides/cli-and-auth.md` |
| Binding | `plesk:prototypowanie.pl:docs.cotutorial.com` (Plesk subscription `cotutorial.com`) |
| Backup | a root-only release directory on the same server, next to the subscription |

`site/…` of the repository is deployed to the root of the document root and `docs/…` to `docs/…`.
After the deployment the whole document root equals `main`: 2 site files and 10 guides.

## 2. Verification

All four changed files were served over HTTPS with the digest of `main`, immediately and again
11 s later, and the new link label was visible on the index page.

## 3. Deployment descriptor

`deployment.json` names the revision above. `version` equals the repository version carrier
(`VERSION`, 0.9.0); the previous 0.2.0 named no released version. `artifactDigest` is
`sha256:56c9adab735034dfe6a5fb017bde2c2c447f831456475bf882bd8af3cd41db42`, the sha256 over the
UTF-8 lines `<sha256>  <path>` (sorted by path, one per line) of the 12 deployed files.

`target.bindingDigest` is still the placeholder on purpose. The standard defines it as the
digest of a binding record held in a registry that the executor loads itself, and no such
registry or executor exists for this site. A guessed value would silence the check without
making the target verifiable, so the warning stays until an executor is adopted.

## 4. Rollback

Restore the four changed files from the backup directory, keeping the ownership and the mode
of the document root.
