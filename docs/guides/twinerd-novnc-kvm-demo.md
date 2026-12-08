# Przewodnik: Co-Tutorial w Twinerd VM (noVNC) + TellMesh + OQLLM + Konektory KVM

`cotutorial` integruje wirtualne pulpity **Twinerd** (VM noVNC + Kasm + `twinerd-mcp`) z ekosystemem **TellMesh**, **OQLLM Vision/POA** i **urirun-connector-kvm (`kvm://`)**.

## Dwa tryby pracy w VM

1. **`cotutorial twinerd guide <template>` (wskazówki krok po kroku w przeglądarce VM)**
   - Generuje interaktywną stronę HTML5 kroków i uruchamia ją we wbudowanej przeglądarce VM (`app_launch` / opcjonalnie `kasm_workspace_create` + `kasm_stage_file`).
   - Wysyła powiadomienia OSD (`desktop_notify`) na pulpit noVNC, aby operator wiedział dokładnie, co wykonać w kolejnym kroku.

2. **`cotutorial twinerd demo <template>` (pokaz AI przez konektory KVM i OQLLM Vision/POA)**
   - Odczytuje aktualny ekran VM (`desktop_observe`).
   - Mapuje kroki na ograniczone akcje **KVM** (`kvm://host/cdp/page/command/navigate`, `kvm://host/input/command/click`, `kvm://host/input/command/type`, `kvm://host/screen/query/capture`) oraz `twinerd-mcp` (`desktop_guarded_action`) przez OQLLM `/v1/vision/analyze` lub POA.
   - Z `--yes` (+ opcjonalny paragon TellMesh `tmrcpt1.` dla `proc://device/<id>/twinerd/*`) przejmuje kontrolę (`control_acquire`) **zawsze ustępując człowiekowi (human preemption)** i **zawsze zwalniając blokadę (`control_release`)** przed krokami wymagającymi hasła, 2FA, CAPTCHA lub zatwierdzenia właściciela.

## Szybkie komendy

```bash
cotutorial twinerd status
cotutorial twinerd guide github-app-install-lockerless
cotutorial twinerd demo github-app-install-lockerless --dry-run
```

Link połączenia Twinerd VM przez TellMesh:
`!https://tellmesh.com/login/connect.html?portal=user-cotutorial-com&scope=resources&ttl=7d&group=twinerd`
