# Architektura hybrydowej współegzekucji w Twinerd VM: Klonowanie przeglądarki, Przekazywanie sekretów przez Lockerless i Udostępnianie usług AI przez TellMesh

Ten dokument przedstawia zbadaną, optymalną i wdrożoną architekturę dla równoczesnej pracy **człowieka i AI** w izolowanej maszynie wirtualnej **Twinerd (`noVNC`)** z ścisłym rozdziałem ról:

- **Lockerless (`https://lockerless.com`, v0.16.0)** = wyłączny kanał **danych sensytywnych** (hasła z przeglądarki, kody 2FA/OTP z telefonu, klucze API, klucze PEM, jednorazowe przekazywanie sekretów i czasowe dzierżawy `lease`).
- **TellMesh (`https://tellmesh.com`) + Twinerd + OQLLM** = wyłączny kanał **infrastruktury i usług** (tunele do VM noVNC, połączenia `group=twinerd` / `group=oqllm`, przekazywanie usług `oqllm` do `codex` / innych agentów, podpisane paragony uprawnień `tmrcpt1.`).
- **Co-Tutorial (`user.cotutorial.com` + `api.cotutorial.com` + `cotutorial` CLI)** = **warstwa sterowania, czatu i koordynacji** widząca wyłącznie **zredagowane logi oraz nieprzezroczyste referencje** (`relay_id`, `vault_name`, `field`), **nigdy** surowe hasła ani kody OTP.

---

## 1. Architektura 3 płaszczyzn (Control vs Secret vs Infrastructure)

```mermaid
flowchart TB
  subgraph Host["PC Operatora (Host Shell + Przegladarka)"]
    Shell["Shell CLI: cotutorial / twinerd-browser-vault / lockerless"]
    ChatUI["user.cotutorial.com: Okno Czatu OQLLM (zredagowane)"]
    SecDrawer["user.cotutorial.com: Okno Security Data (pod monitorem VM)"]
    HostBrowser["Chrome / Firefox (sesje, zakladki, ciasteczka, hasla)"]
  end

  subgraph SecretPlane["Plaszczyzna Sekretow: Lockerless"]
    Vault["Lockerless Vault (api/v1/secrets, leases)"]
    OneTimeShare["Single-Use Share (api/v1/shares, views=1, ttl=90)"]
  end

  subgraph ControlPlane["Plaszczyzna Sterowania: Co-Tutorial + OQLLM"]
    API["api.cotutorial.com (odrzuca surowe sekrety HTTP 400)"]
    OQLLM["OQLLM Engine + Vision/POA (tylko zredagowany kontekst)"]
  end

  subgraph InfraPlane["Plaszczyzna Infrastruktury: TellMesh + Twinerd VM (noVNC)"]
    TellMesh["TellMesh Broker (group=twinerd, group=oqllm, tmrcpt1.)"]
    VMMonitor["Twinerd VM Desktop noVNC (:101 + virtio-9p twinhome)"]
    VMBrowser["Przegladarka VM (sklonowane karty + cookies, CDP 127.0.0.1:9222)"]
    VMLockerless["VM Consumer (lk_svc_ token): lockerless open/put/lease"]
    Codex["Agent AI (np. codex) zasilany przez OQLLM"]
  end

  HostBrowser -->|"twinerd-browser-vault snapshot (zakladki + SQLite cookies)"| VMMonitor
  HostBrowser -->|"lockerless import --from browser (deszyfracja na hoscie)"| Vault
  Shell --> ChatUI
  ChatUI -->|"Komunikaty bez sekretow"| API
  API --> OQLLM
  OQLLM -->|"Plan krok po kroku + trigger security_input"| ChatUI
  SecDrawer -->|"AES-GCM #fragment lub stdin -> POST /api/v1/shares (nigdy do API/LLM)"| OneTimeShare
  OneTimeShare -->|"POST /api/v1/shares/open (spalone po 1 odczycie)"| VMLockerless
  VMLockerless -->|"1. Origin-checked CDP Input.insertText / 2. X11 Clipboard + 20s wipe"| VMBrowser
  VMBrowser -->|"Operator generuje klucz API i kopiuje do schowka VM"| VMLockerless
  VMLockerless -->|"Seal Clipboard: xclip -o | lockerless put --value-stdin + wipe"| Vault
  Vault -->|"proc://lockerless/leases/issue (15-300s)"| OQLLM
  TellMesh -->|"tunel noVNC i bootstrap-llm / oqllm share"| Codex
  OQLLM -->|"Wystawiona usluga AI bez klucza zrodlowego"| Codex
```

---

## 2. Analiza wariantów i wybór rozwiązań optymalnych

### 2.1 Klonowanie przeglądarki (karty, cookies, hasła) z PC do Twinerd VM

| Wariant | Mechanizm | Zalety | Krytyczne wady / ryzyka | Rekomendacja |
| --- | --- | --- | --- | --- |
| **A. Surowe `rsync` całego profilu `~/.config/google-chrome`** | Kopiowanie plików bez konwersji | Proste polecenie | **Chrome/Chromium szyfruje `Cookies` i `Login Data` kluczem `v11` z GNOME Keyring / `libsecret` hosta** — wewnątrz VM hasła i część ciasteczek są nieczytelne; żywy SQLite bez `.backup()` ulega uszkodzeniu (WAL) | **NIEZALECANE** |
| **B. `twinerd-browser-vault` + `lockerless import --from browser` + `twinerd wizard`** | 1) Transakcyjny `sqlite3.backup()` sesji/kart (`Default/Sessions/`, Firefox `recovery.jsonlz4`) + migracja `cookies.sqlite` -> Chromium `Cookies` (epoka 1601)<br>2) Deszyfracja haseł Chrome `v11` oraz Snap Firefox `libnss3` **na hoście** przez `lockerless import --from browser` | Zero kopiowania klucznika systemowego hosta; karty i sesje otwierają się w VM; hasła trafiają bezpiecznie do Lockerless i mogą być dzierżawione krótkim `lease` lub wprowadzane na żądanie | Wymaga zalogowanego `lockerless` na hoście | **OPTYMALNE (ZALECANE)** |

Zweryfikowane narzędzia w repozytorium ekosystemu:
- `lockerless/twinerd-browser-vault` (`twinerd_browser_vault.profiles.create_profile_snapshot` z `make_sqlite_copies_consistent()` oraz `cookies.sync_firefox_cookies_to_chromium()`).
- `lockerless/lockerless-com` (`lockerless import --from browser|chrome|firefox --only <domeny>`).
- `twinerd/twinerd` (`wizard/runtime.py` montujący `home` VM przez `-virtfs local,path=home,mount_tag=twinhome,security_model=mapped-xattr` oraz opcjonalny `twinerd wizard --sync`).

---

### 2.2 Wprowadzanie dodatkowych danych sensytywnych (kod 2FA/SMS z telefonu, hasło) w trakcie pracy

| Kanał przekazania sekretu z UI pod monitorem do VM | Czy sekret dotyka czatu / LLM? | Czy sekret trafia do logów MCP / bazy API? | Bezpieczeństwo wewnątrz VM | Ocena |
| --- | --- | --- | --- | --- |
| **1. Wpisanie w oknie Czatu i `twinerd-mcp` `text_insert`** | **TAK** | **TAK** (transkrypcja AI + stdout/audit MCP) | Wpisuje surowe znaki przez VNC | **ZABRONIONE** |
| **2. Wywołanie `twinerd-mcp` `clipboard_set` przez API/agenta** | Częściowo / argumenty MCP | **TAK** (argument `text` w historii wywołań narzędzi MCP) | Schowek bez automatycznego czyszczenia | **ODRADZANE DLA SEKRETÓW** |
| **3. Okienko Security Data -> Lockerless `POST /api/v1/shares` (`views=1, ttl=90`) -> VM `lockerless share.open` -> Schowek VM + Auto-Wipe 20s** | **NIE** | **NIE** (`api.cotutorial.com` dostaje tylko `{relay_status:"ready"}` lub blokuje HTTP 400 `secret_plane_violation`) | Działa w każdej aplikacji (Firefox, terminal, GUI); skrypt po 20s zeruje schowek `xclip` | **OPTYMALNE (UNIWERSALNE)** |
| **4. Jak wyżej + Wstrzyknięcie przez lokalny CDP `Input.insertText` (`127.0.0.1:9222`) po weryfikacji `origin` aktywnej karty** | **NIE** | **NIE** | Sekret **w ogóle nie dotyka schowka X11** (ochrona przed podglądem przez inne aplikacje VM) | **NAJWYŻSZE BEZPIECZEŃSTWO (PRZEGLĄDARKA VM)** |

Dla maksymalnej ergonomii `cotutorial` implementuje strategię **`cdp_then_clipboard`**:
1. Agent VM sprawdza lokalne CDP `http://127.0.0.1:9222/json/list` i porównuje `origin` aktywnej karty z `expected_origin`. Jeśli pasuje — wywołuje `Input.insertText`.
2. W przeciwnym razie (lub dla Firefoksa/terminala) ładuje sekret do schowka VM (`DISPLAY=:101 xclip -selection clipboard`) i uruchamia w tle licznik czyszczący schowek po **20 s**.
3. Przeglądarkowy UI (`user.cotutorial.com`) dodatkowo szyfruje sekret po stronie klienta algorytmem **WebCrypto AES-256-GCM**, wysyłając do Lockerless wyłącznie `ciphertext` (klucz jednorazowy pozostaje w `#fragment` linku lub pamięci roboczej operatora).

---

### 2.3 Zapis wygenerowanego klucza API i udostępnienie usługi AI (`oqllm` przez `TellMesh`) dla `codex`

1. **Przechwycenie nowego klucza API z VM bez dotykania czatu (`Seal VM Clipboard -> Lockerless`)**:
   Wewnątrz VM po kliknięciu "Copy API Key":
   ```bash
   DISPLAY=:101 xclip -o -selection clipboard \
     | lockerless put --name openrouter --origin https://openrouter.ai --field api_key --value-stdin \
     && printf '' | DISPLAY=:101 xclip -i -selection clipboard
   ```
   Surowy klucz **nigdy** nie pojawia się w argumentach CLI, plikach tymczasowych ani czacie AI.

2. **Udostępnienie usługi `oqllm` przez `TellMesh` zamiast rozdawania surowego klucza**:
   - Jeśli model działa na maszynie w VM/LAN: `lockerless ssh bootstrap-llm <nazwa>` uruchamia `TELLMESH_EXPOSE_LLM=1` z dzierżawą `lockerless_env` i rejestruje zasób w `user.oqllm.com` przez TellMesh.
   - Z zasobów chmurowych/proxy: `oqllm` dzierżawi klucz na 15–300 s (`proc://lockerless/leases/issue`, np. `POST /v1/delegated/chat`), a użytkownik tworzy limitowany udział:
     ```bash
     oqllm shares create --name codex-team --models openrouter/auto --audience codex
     ```
   - Połączenie po stronie **`codex`**:
     - `oqllm setup codex` / `oqllm run codex` automatycznie konfiguruje `-c mcp_servers.oqllm...` (narzędzia `oqllm_chat`, `oqllm_models`, `oqllm_shares`).
     - *Uwaga techniczna zweryfikowana w `oqllm/oqllm/README.md`*: sam `codex` dla własnych modeli wymaga OpenAI **Responses API**, podczas gdy `oqllm` serwuje standard **Chat Completions + MCP tools** (stąd `oqllm setup codex` integruje go przez MCP). Narzędzia oparte o Chat Completions (`opencode`, `aider`, `llm`, skrypty `shell`) używają bezpośrednio `OPENAI_BASE_URL` + tymczasowego tokenu OQLLM z `oqllm run <tool>`.

---

## 3. Interfejs Split-Screen (`user.cotutorial.com`)

```text
+-----------------------------------------------------------------------------+
| [GORA] Monitor Twinerd VM (noVNC live + Connect TellMesh + Browser Clone)   |
|  - Widok pulpitu VM, podglad krokow AI KVM i przejmowanie kontroli (human)   |
+--------------------------------------+--------------------------------------+
| [DOL LEWY] Okno Czatu (Control Plane)| [DOL PRAWY] Security Data Drawer     |
|  - Zredagowany czat OQLLM / kroki    |  - DIRECT TO LOCKERLESS ONLY         |
|  - Gdy potrzebny 2FA/haslo: podswietla|  - WebCrypto AES-256-GCM / stdin    |
|    prawy panel zamiast czytac sekret!|  - TTL=90s, views=1 -> VM Clipboard  |
|                                      |  - Seal Clipboard & Share OQLLM->Codex|
+--------------------------------------+--------------------------------------+
```

---

## 4. Najprostsza procedura wdrożenia (End-to-End Playbook)

```bash
# 1. Na PC: przygotuj klon przegladarki + zaimportuj hasla do Lockerless (bez klucznika v11)
cotutorial twinerd clone-browser --browser auto --vm dev-onboarding --domains openrouter.ai,github.com --execute

# 2. Podlacz VM przez TellMesh i uruchom tryb Split-Screen w portalu:
# !https://tellmesh.com/login/connect.html?portal=user-cotutorial-com&scope=resources&ttl=7d&group=twinerd
# !https://user.cotutorial.com/#twinerd

# 3. Gdy podczas logowania potrzebny jest kod 2FA z telefonu lub dodatkowe haslo:
#    Wpisz go WYLACZNIE w okienku Security Data pod monitorem (albo z stdin przez CLI):
cotutorial twinerd secret-relay --vm dev-onboarding --kind otp --origin https://openrouter.ai --ttl 90

# 4. Po wygenerowaniu klucza API w przegladarce VM zamknij go w Lockerless (w VM):
cotutorial twinerd seal-clipboard --vm dev-onboarding --name openrouter --origin https://openrouter.ai

# 5. Udostepnij usluge OQLLM przez TellMesh dla agenta Codex (bez ujawniania klucza zrodlowego):
cotutorial twinerd share-service --service oqllm --target codex --secret-name openrouter --vm dev-onboarding
```
