# docs.cotutorial.com — Technical Documentation

**cotutorial** turns operational blockers between human-owned authority boundaries (GitHub App installs, PEM minting, registrar DNS, OAuth browser consent) and automated tooling into resumable, verifiable **Human + AI Hybrid Tutorials** (`cotutorial.tutorial/v1`).

## Contents

- [Architecture: OQLLM Operational Tasks & Co-Tutorial Extensions](architecture/oqllm-operational-tasks.md)
- [Architecture: Hybrid VM Browser Clone, Lockerless Secret Relay & TellMesh Service Sharing](architecture/hybrid-vm-lockerless-tellmesh-architecture.md)
- [Architecture: wellmanifest/sorust Python + Rust Kernel](architecture/sorust-binary-architecture.md)
- [Guide: CLI Installation, PersonAuth Authentication & Registry Scenario Run](guides/cli-and-auth.md)
- [Guide: Twinerd VM noVNC Embedded Browser & AI KVM Demo](guides/twinerd-novnc-kvm-demo.md)
- [Guide: Split-Screen DAG (`-g`), Color Themes & Interactive ASCII Browser (`twinerd-tui`)](guides/twinerd-tui-ascii-showcase.md)
- [Guide: Adaptive Task Router (`cotutorial route`, `--executor auto`) & Ecosystem Benchmark](guides/adaptive-task-router.md)
- [Guide: Scope-Ecosystem r5.2 Delivery & Operational Ledger](guides/scope-ecosystem-r5-2-delivery-report.md)
- [Guide: Exchange-Bridge Read-Only CoTutorial Scenario (Synthetic)](guides/exchange-bridge-read-only-scenario.md)
- [Guide: Wellman–Reactor Read-Only Acceptance Gate (Atlas r6.55)](guides/wellman-reactor-read-only-gate.md)
- [Guide: CoTutorial Read-Only Bottleneck & Throughput Report (Atlas r6.56)](guides/cotutorial-bottleneck-report.md)
- [Guide: Session Continuity & InterSystem Shared Artifact Registry (Atlas r6.57)](guides/session-continuity-and-artifact-registry.md)
- [Guide: Markdown Artifact Hierarchy & Same-Cohort Lead-Time Readback (Atlas r6.57)](guides/markdown-artifacts-and-lead-time-cohort.md)
- [Runbook: Installing willman-integration GitHub App & Lockerless Storage](runbooks/github-app-willman-integration.md)
- [Runbook: Plesk (prototypowanie.pl) DNS & Let's Encrypt Cutover](runbooks/plesk-dns-tls-cutover.md)
- [API Reference (api.cotutorial.com)](api/reference.md)

## Quickstart

```bash
curl -fsSL https://get.cotutorial.com/install.sh | bash
cotutorial login
cotutorial doctor
cotutorial plan github-app-install-lockerless
```
