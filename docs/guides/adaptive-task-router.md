# Guide: Adaptive Task Router (`cotutorial route`, `--executor auto`) & Ecosystem Benchmark

`cotutorial` integrates the multi-environment, privilege-aware task and step router from [`twinerd-tui`](https://github.com/twinerd/twinerd-tui), scoring **14 execution adapters** across **autogrammar**, **wronai**, **twinerd**, **cotutorial**, **lockerless**, **tellmesh**, **if-uri**, and **veridock** before dispatching a run.

- Related Ecosystem Reference: [`docs.twinerd.com — Router zadań i benchmark`](https://docs.twinerd.com/INFORMATION/TASK_ROUTER_AND_BENCHMARK/) · [`twinerd-tui` CLI Showcase Guide](twinerd-tui-ascii-showcase.md)

## CLI Commands (`cotutorial route` & `--executor auto`)

```bash
# Inspect the per-step routing plan for a specific environment preset
cotutorial route github-app-install-lockerless --env headless-ci

# Emit structured JSON decisions (selected adapter, score breakdown, rejections)
cotutorial route github-app-install-lockerless --env logged-in-cdp-tab --json

# Run a scenario with adaptive executor selection (delegated via twinerd-tui bridge)
cotutorial run github-app-install-lockerless --executor auto --dry-run --json

# Route a single ad-hoc step directly through twinerd CLI
twinerd tui --route "Fill company NIP and legal name" --env logged-in-cdp-tab --json
```

## Supported Environment Profiles (6 Presets)

| Preset | Display | Granted Privileges | Typical Selected Adapters |
| :--- | :--- | :--- | :--- |
| `headless-ci` | `headless` | `unprivileged` | `shell_api_direct`, `nlp2cmd_forms`, `twinerd_tui_html_ascii` |
| `local-x11-user` | `local-x11` | `unprivileged`, `scoped-tab`, `lockerless-lease` | `nlp2cmd_forms`, `vdisplay_control`, `vql_vector_scene` |
| `local-wayland-uinput` | `local-wayland` | `unprivileged`, `scoped-tab`, `lockerless-lease`, `uinput-desktop` | `nlp2cmd_desktop`, `gillm_gui` |
| `docker-novnc` | `novnc` | `unprivileged`, `scoped-tab`, `lockerless-lease`, `docker-group` | `twinerd_mcp_novnc`, `img2nl_ocr_vision` |
| `logged-in-cdp-tab` | `cdp-tab` | `unprivileged`, `scoped-tab`, `lockerless-lease` | `cotutorial_scoped_tab`, `twinerd_cdp_direct`, `curllm_forms` |
| `remote-ssh-sudo` | `ssh` | `unprivileged`, `lockerless-lease`, `sudo-root` | `shell_api_direct` |

## Fail-Closed Safety Boundaries (`human_gate`)

- **CAPTCHA, anti-bot challenges, 2FA, and OTP**: any detected gate stops automated routing and selects `human_gate` (`poa://cotutorial/human-gate/approve/v1`). No CAPTCHA solvers or bypasses exist.
- **Ungranted privilege elevation**: steps requiring `sudo-root` in non-root environments (such as `headless-ci`) resolve fail-closed to `human_gate` (`--executor shell` / human prompt) instead of attempting silent privilege escalation.
- **Form honeypots and secret fields**: `twinerd-tui fill-form` filters hidden anti-bot fields (`aria-hidden`, `display:none`) and redacts password/token values from planned actions.

## Ecosystem Catalog (14 Adapters Across 20 Probed Tools)

- **Web forms & authenticated tabs**: `cotutorial_scoped_tab`, `nlp2cmd_forms` (`autogrammar/nlp2cmd`), `curllm_forms` (`autogrammar/curllm`, SPA-only due to heavy LLM cold start), `formap_detector` (`wronai/formap`), `twinerd_cdp_direct` (`twinerd/twinerd-cdp`).
- **Desktop GUI & vision**: `twinerd_mcp_novnc` (`twinerd/twinerd`), `vdisplay_control` (`wronai/vdisplay`), `nlp2cmd_desktop`, `gillm_gui` (`autogrammar/gillm`), `img2nl_ocr_vision` (`wronai/img2nl` + `twinerd-vision`), `vql_vector_scene` (`autogrammar/vql` + `veridock/svgg`).
- **CLI, API & terminal preview**: `shell_api_direct`, `twinerd_tui_html_ascii`, and mandatory fail-closed `human_gate`.

## Measured Benchmark Summary (`twinerd.task-router-benchmark/v1`)

Measured across 20 probed ecosystem tools and 18 multi-environment scenarios:

- **Tools detected**: `20 / 20`
- **Routing matrix accuracy**: `100.0%` (`18 / 18`), **Safety compliance**: `100.0%`, **Privilege compliance**: `100.0%`, **Mean routing latency**: `0.0807 ms`
- **Live adapter medians**: `twinerd_tui_html_ascii` (`0.579 ms`), `shell_api_direct` (`0.709 ms`), `twinerd_tui_screen_ocr` (`0.896 ms`), `twinerd_tui_form_plan` (`1.189 ms`), `nlp2cmd_forms` (`411.805 ms`, `DesktopBackend.YDOTOOL`), `vdisplay_img2nl_vision` (`1467.755 ms`), `curllm_forms` (`~5.82 s` cold import, kept scoped to dynamic SPAs).
