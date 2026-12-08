# Runbook: DNS & Let's Encrypt Cutover on Plesk (`prototypowanie.pl`)

All 5 `cotutorial.com` virtual hosts run on `prototypowanie.pl` (`217.160.250.222`):

- `cotutorial.com` (`www.cotutorial.com`)
- `docs.cotutorial.com`
- `api.cotutorial.com` (Plesk PHP 8.3 FastCGI)
- `user.cotutorial.com`
- `get.cotutorial.com`

## DNS Cutover Boundary

Point the apex `@`, `www`, `docs`, `api`, `user`, and `get` A records at `217.160.250.222`:

```bash
!https://ap.www.namecheap.com/domains/domaincontrolpanel/cotutorial.com/advancedns
!dig +short cotutorial.com www.cotutorial.com docs.cotutorial.com api.cotutorial.com user.cotutorial.com get.cotutorial.com A
```

Once public `dig +short` returns `217.160.250.222`, issue Let's Encrypt TLS certificates via Plesk:

```bash
!cotutorial verify plesk-domain-dns-tls
```
