# Agent-Handoff: Credentials & Access (Inventory)

**Zweck:** Ein neuer Agent weiß, **welche** Zugänge nötig sind, **wo** sie liegen und **wie** Claus sie anbindet — **ohne Secret-Werte**.

**Regel:** Nie Passwörter, Tokens, PATs, Shopify-Secrets, Proxmox-Token oder `.env`-Inhalte in Store-Docs oder Chat schreiben. Nur Namen, Pfade und Beschaffungsweg.

**Halter aller Secrets:** Claus (soweit nicht anders vermerkt).

**Repo-Referenz (Muster, keine Live-Secrets):**
- `DEPLOYMENT.md` Abschnitte C6 / C6b / C7 (Auth, Shopify, Gemini, IMAP, Caddy)
- `docker-compose.yml` → `environment:` (ENV-Key-Namen + Defaults)
- Kein `.env.example` im Repo-Root; Compose liest Host-`.env` / Shell-ENV für `${VAR}`-Substitution

---

## 1. GitHub-Repository

| | |
|--|--|
| **Zweck** | Code, PRs, CI, Tags (`ui-v1.x`), Clone auf CT |
| **Was** | Repo-Zugang zu `clauspanitz-hub/Holzline-App-V3` |
| **Wo konfiguriert** | GitHub-Account Claus; Cursor Dashboard **Integrations** / GitHub-Verbindung für Cloud-Agents; lokal `gh auth` oder SSH-Deploy-Keys auf CT |
| **Wie anbinden** | Cloud: Cursor → Integrations → GitHub verbinden. CT: privater Clone braucht Leserecht (HTTPS-Token oder Deploy-Key) — Token nie in Docs. |
| **Hinweise** | Öffentliche URLs/PRs sind ok. Keine GitHub PATs in Store/Chat. |

---

## 2. CT 131 Deploy (SSH / root)

| | |
|--|--|
| **Zweck** | Prod-Deploy: `git pull` + `docker compose build/up` |
| **Was** | SSH (typisch root) auf LXC **CT 131**; App-Pfad `/opt/holzlinge-inventar` |
| **Netz** | LAN-IP **`192.168.178.20`** Port **8000**; öffentlicher Reverse-Proxy siehe unten |
| **Wo konfiguriert** | SSH-Keys / Root-Passwort auf Proxmox-Host bzw. CT — **nur bei Claus**; optional Host-SSH für Proxmox-MCP `pct`-Exec (siehe `DEPLOYMENT.md` B / SETUP des MCP) |
| **Wie anbinden** | Self-hosted Worker im LAN **oder** Proxmox-MCP mit SSH; aus Cloud-VM ohne LAN → **Blocker** (Befehle an Claus geben, nicht so tun als sei deployed) |
| **Update-Muster** | `cd /opt/holzlinge-inventar && git pull && docker compose up -d --build` (Details/`ui-v*`-Tags: `DEPLOYMENT.md` C5) |

---

## 3. App-Login (Admin / Benutzer)

| | |
|--|--|
| **Zweck** | Pflicht-Login zur laufenden App (Session-Cookie, Idle ~12 h) |
| **Was (Namen, keine Passwörter)** | Seed-Admin-Benutzername aus ENV **`ADMIN_USER`** (Compose-Default-Name: `admin`) — nur solange die User-Tabelle leer ist. Weitere Benutzer legt Admin in der UI an. Produktakteure: **Claus**, **Simona** (Rollen Admin/Mitarbeiter möglich). Team-Pinnwand-Absender `claus` \| `simona` sind **keine** Login-Credentials. |
| **Wo konfiguriert** | Seed: Compose-ENV auf CT (`ADMIN_USER` / `ADMIN_PASSWORD`). Laufende Passwörter: SQLite-User-Tabelle im Volume `holzlinge_data` — nur Claus kennt Live-Logins. |
| **Wie anbinden** | Claus liefert Test-Login mündlich/über sicheren Kanal; Agent speichert Passwörter **nicht**. Nach erstem Seed: `ADMIN_PASSWORD` aus Compose entfernen oder belassen (wird ignoriert, sobald User existieren) — `DEPLOYMENT.md` C6. |
| **Öffentliche URL** | `https://2hbv2m9qsbil1c81.myfritz.net:9443` (Caddy auf Proxmox-Host → CT 131); LAN: `http://192.168.178.20:8000`. Auth nur App-Login (kein Caddy Basic-Auth). |

---

## 4. Shopify (Read / Bestelleingang)

| | |
|--|--|
| **Zweck** | Knopf **Shopify abrufen** — bezahlte, nicht voll erfüllte Orders (Client Credentials, Scope `read_orders`) |
| **ENV-Keys (Namen)** | `SHOPIFY_STORE`, `SHOPIFY_CLIENT_ID`, `SHOPIFY_CLIENT_SECRET`; Legacy/optional: `SHOPIFY_ADMIN_TOKEN`; `SHOPIFY_API_VERSION` |
| **Wo konfiguriert** | Compose-`.env` auf CT 131 neben dem Deploy; Credentials aus Shopify **Dev Dashboard** (Client-ID/Secret, App im Shop installiert) |
| **Wer hält** | Claus (Shop + Dev-Dashboard) |
| **Hinweise** | Nur Lesen/Import; kein Shop-Write von Bestell-Edits. Ohne Client-ID/Secret meldet der Knopf fehlende Konfiguration. Keine `shpat_`-/Secret-Werte dokumentieren. |

---

## 5. Etsy-Mail (IMAP)

| | |
|--|--|
| **Zweck** | IMAP-Warteschlange → Parse (Gemini) → Bestellung **zur Prüfung** (ADR `0018`) |
| **ENV-Keys (Namen)** | `IMAP_HOST`, `IMAP_PORT`, `IMAP_USER`, `IMAP_PASSWORD`, `IMAP_FOLDER`, `IMAP_PROCESSED_FOLDER`, `IMAP_POLL_HOURS` |
| **Wo konfiguriert** | Compose-`.env` auf CT 131; Mailbox-Zugangsdaten beim Mail-Provider |
| **Wer hält** | Claus |
| **Hinweise** | Optional; ohne IMAP bleibt Shopify/Schnellerfassung. Mail-Passwort nie in App-UI oder Docs. |

---

## 6. Gemini (optional, Vorschläge / Etsy-Parse / Tageslage)

| | |
|--|--|
| **Zweck** | Zuordnungsvorschläge, Etsy-Parse, Tageslage-Text |
| **ENV-Keys (Namen)** | `GEMINI_API_KEY`, `GEMINI_MODEL` (API-ID, Default-Muster `gemini-3.1-flash-lite`) |
| **Wo konfiguriert** | Compose-`.env` auf CT; Key aus Google AI Studio / Cloud |
| **Wer hält** | Claus |
| **Hinweise** | Free-Tier-Entscheidung: ADR `0017`. Ohne Key: manuelle Zuordnung + gemerkte Shop-Zuordnung. |

---

## 7. Proxmox API / MCP

| | |
|--|--|
| **Zweck** | LXC steuern, ggf. Deploy-Exec; Agent kann Provisioning übernehmen |
| **Was** | Proxmox API-Token (User + Token-ID + Secret); optional Host-SSH |
| **Wo konfiguriert** | Lokal bei Claus, z. B. `PROXMOX_MCP_CONFIG` → JSON-Pfad (Muster in `DEPLOYMENT.md` B3/B4); Cursor MCP-Eintrag `proxmox` / `uvx cursor-proxmox-mcp` |
| **Wer hält** | Claus (Token-Secret nur einmal sichtbar bei Erstellung) |
| **Hinweise** | Skill `proxmox-mcp-tools` ist Doku — **kein** API-Zugriff ohne MCP+Token. Secret nie committen. |

---

## 8. Cursor Self-Hosted Worker („My Machines“)

| | |
|--|--|
| **Zweck** | Agent-Tools (Shell, Browser/MCP stdio, LAN→CT) auf Claus’ PC statt nur Cloud-VM |
| **Was** | Cursor-Account-Login für CLI `agent` (`agent login`, `agent worker start`) |
| **Wo konfiguriert** | PC Claus; Docs: [My Machines](https://cursor.com/docs/cloud-agent/self-hosted/my-machines); Project-Setup: Store-Doc `cursor-cloud-tools-setup.md` |
| **Wer hält** | Claus (Cursor-Account) |
| **Hinweise** | CLI heißt **`agent`**, nicht `cursor worker`. Dashboard **Plugins & MCPs** für Browser-Plugins (nicht Tab Integrations). |

---

## 9. Cursor Cloud / Dashboard-Verbindungen

| | |
|--|--|
| **Zweck** | Cloud-Agents, GitHub-Integration, optionale MCP-Plugins |
| **Was** | Cursor-Account; Project Environment (Holzline); GitHub-Link; ggf. Browser-use OAuth |
| **Wo** | [cursor.com/dashboard](https://cursor.com/dashboard) — Environments / Integrations / **Plugins & MCPs** |
| **Wer hält** | Claus |
| **Hinweise** | Desktop-`~/.cursor/mcp.json` gilt **nicht** automatisch für Cloud-VMs. Siehe `cursor-cloud-tools-setup.md`. |

---

## 10. Docker Compose `.env` — Key-Namen only

Quelle: `docker-compose.yml` (+ Beschreibung in `DEPLOYMENT.md`). Live-Werte nur auf CT / lokal bei Claus.

| Key | Rolle |
|-----|--------|
| `DATABASE_URL` | SQLite-Pfad im Container (Compose setzt typisch `sqlite:////data/holzlinge.db`) |
| `ADMIN_USER` | Seed-Admin-Benutzername (Default-Name `admin`) |
| `ADMIN_PASSWORD` | Seed-Admin-Passwort (nur wenn keine User existieren) |
| `SESSION_IDLE_HOURS` | Session-Idle (Default `12`) |
| `SHOPIFY_STORE` | Shop-Domain |
| `SHOPIFY_CLIENT_ID` | Dev-Dashboard Client-ID |
| `SHOPIFY_CLIENT_SECRET` | Dev-Dashboard Client-Secret |
| `SHOPIFY_ADMIN_TOKEN` | Legacy/optional Admin-Token |
| `SHOPIFY_API_VERSION` | API-Version (Default-Muster in Compose) |
| `GEMINI_API_KEY` | Optional Gemini |
| `GEMINI_MODEL` | Optional Modell-API-ID |
| `IMAP_HOST` / `IMAP_PORT` | Etsy-Mailbox |
| `IMAP_USER` / `IMAP_PASSWORD` | IMAP-Login |
| `IMAP_FOLDER` / `IMAP_PROCESSED_FOLDER` | Ordner |
| `IMAP_POLL_HOURS` | Poll-Intervall |

**Nicht** in Docs: Inhalt einer Host-`.env`, `docker compose config`-Dumps mit Secrets, SSH-Private-Keys.

---

## 11. Datenvolumen (kein Secret, aber Zugang)

| | |
|--|--|
| **Was** | Docker-Volume `holzlinge_data` → `/data/holzlinge.db` im Container |
| **Zugang** | Nur mit CT-/Docker-Zugang (Claus / SSH / Worker im LAN) |
| **Hinweis** | Enthält User-Hashes und Betriebsdaten — nicht exportieren in Store-Docs. |

---

## Checkliste für den neuen Agenten

1. Repo-Zugang (GitHub) bestätigt?
2. Weiß Claus, ob UI-Verify per Self-hosted Worker + IronBee oder nur manuell auf CT läuft?
3. CT-Deploy nur anstoßen, wenn LAN/Worker/Proxmox-MCP erreichbar — sonst Befehle liefern.
4. App-Login und Shop/IMAP/Gemini-ENV **bei Claus anfragen**, nie raten oder aus alten Internal-Notes kopieren.
5. Keine Secret-Werte in PRs, Store-Docs, Screenshots mit sichtbaren `.env`-Zeilen.
