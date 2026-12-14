# Guide: Split-Screen DAG (`-g`), Color Themes & Interactive ASCII Browser (`twinerd-tui`)

`cotutorial` delegates split-screen DAG + GUI monitoring (`-g` / `--graph`) to the standalone [`twinerd-tui`](https://github.com/twinerd/twinerd-tui) renderer, adding terminal color themes, draggable 3-pane split ratios (`◉`), interactive HTML/CSS ASCII web browser previews, arbitrary VM desktop rendering, and Heyasa TUI (`shellmux`) presets.

- Live Video & Interactive Showcases: [`cotutorial.com/app/showcase/`](https://cotutorial.com/app/showcase/) · [`twinerd.com/showcase/`](https://twinerd.com/showcase/)

## CLI Flags (`plan`, `verify`, `run`, `registry run`)

```bash
# Plan with 3-pane handle (◉) and WCAG AAA high-contrast theme
cotutorial plan github-app-install-lockerless -g --theme high-contrast --x-split 0.58 --y-split 0.45

# Run a Twinerd browser/KVM tutorial with interactive HTML ASCII browser preview
cotutorial registry run digitname-jdg-public-fields-20261213 \
  --executor twinerd --tab-url https://digitname.com/ \
  -g --theme full-color --gui-mode html --x-split 0.60 --yes

# Monitor arbitrary VM desktop apps in grayscale or monochrome terminals
cotutorial run my-vm-task --executor twinerd -g --theme bw --gui-mode desktop --yes
```

## Theme (`--theme`) & GUI Mode (`--gui-mode`) Matrix

| Flag | Values | Purpose |
| :--- | :--- | :--- |
| `--theme` | `auto`, `full-color`, `256-color`, `ansi16`, `high-contrast`, `bw` | Samples exact foreground/background RGB from PNG/DOM or enforces WCAG AAA (`>= 7:1`) contrast |
| `--gui-mode` | `auto`, `semantic`, `ocr`, `pixels`, `wireframe`, `html`, `desktop` | Chooses DOM+OCR composition, scan-simplifying `ASCII_PREVIEW_CSS` browser, VM window chrome, or mosaic |
| `--x-split` / `--y-split` | `0.15` .. `0.85` | Activates the resizable 3-pane frame with center intersection handle `◉` |

## Heyasa TUI (`shellmux`) & Docker Showcase Variants

Heyasa TUI integrates directly via `willcore.ui-contract/v1` presets:

```bash
# 3-pane Twinerd layout (Logs | Workflow DAG + VM Screen)
shellmux --preset twinerd

# 4-pane 2x2 Heyasa + Twinerd grid (Chat + Logs + DAG + VM Screen)
shellmux --preset twinerd-heyasa

# Record .mp4 / .webm showcase videos in pinned Docker containers
docker compose -f compose.examples.yml up ascii-browser-live
docker compose -f compose.examples.yml run --rm record-all
```
