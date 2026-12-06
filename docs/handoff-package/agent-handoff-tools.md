# Agent-Handoff: Tools, Skills & MCP (Setup vor Start)

**Zweck:** Was ein neuer Agent **vor** sinnvoller Arbeit an der Holzlinge-App haben bzw. kennen sollte — aus der realen Project-Praxis (nicht Wunschkatalog).

**Ergänzend:** Credentials → [agent-handoff-credentials.md](./agent-handoff-credentials.md) · Tool-Setup Cloud/Worker → [cursor-cloud-tools-setup.md](./cursor-cloud-tools-setup.md) · Preferences im Project-Store.

---

## 1. Browser / UI-Verify (hart)

### IronBee DevTools Browser (bevorzugt)

| | |
|--|--|
| **Namespace** | `ironbee-dt-browser` (wenn Platform browser enabled) |
| **Rolle** | **Pflichtweg** für Navigation, Screenshots, Klicks, a11y — laut Workspace-Regel `.cursor/rules/ironbee-devtools-use.mdc` |
| **Cloud vs lokal** | Desktop-„Allow“ ≠ Cloud-Agent. Cloud-VMs hatten oft **keinen** IronBee-Namespace → UI-Verify blockiert. Lokal/stdio auf **Self-hosted Worker** im LAN ist der praktikable Weg. |
| **Verify-Flow** | Seite öffnen → Flow klicken/füllen → Screenshot und/oder ARIA → Console-Errors; Mehrschritt → `execute` bevorzugen. |

### Browser-use / Chrome-devtools

| | |
|--|--|
| **Namespaces** | `Browser-use`, ggf. `Chrome-devtools` |
| **Status in diesem Project** | Oft Auth/loading; Workspace-Regel: **kein Ersatz** für IronBee bei Browser-Arbeit. |
| **Wann erwähnen** | Fehlende IronBee → Claus sofort Setup anstoßen (Worker + IronBee/Plugins), nicht still mit API-only „fertig“ melden. |

### Preference (Claus)

Merge-Freigabe („jupp“/„ja“) erst nach **Tool-Verifikation** (IronBee oder gleichwertiger UI-Smoke auf laufender App); pytest allein reicht nicht.

---

## 2. GitHub

| Tool | Nutzung |
|------|---------|
| **cursor-github** MCP | Issues, PRs, Diffs, Checks, Code-Suche (`repo:clauspanitz-hub/Holzline-App-V3`) |
| **`gh` CLI** | Lokal/Worker wenn auth; Cloud oft über MCP |
| **ManagePullRequest** (Cloud-Agent) | PR create/update — Forge-CLI nicht als Ersatz für PR-Erstellung, wo Project-Instruktionen `ManagePullRequest` verlangen |

CI: `.github/workflows/ci.yml` (pytest + Frontend-Build) bei PR/`main`.

---

## 3. Proxmox MCP

| | |
|--|--|
| **Wann** | CT anlegen/steuern, Deploy-Exec wenn Claus Deploy auf CT 131 verlangt |
| **MCP** | `cursor-proxmox-mcp` / Config via `PROXMOX_MCP_CONFIG` (`DEPLOYMENT.md` B) |
| **Skill** | Repo `.agents/skills/proxmox-mcp-tools/` — Referenz/Workflows, **kein** Ersatz für Token+MCP |
| **Cloud** | Nur nutzbar wenn MCP für die Runtime angebunden **und** Netz zum Proxmox-Host; sonst Self-hosted Worker im LAN |

---

## 4. cursor-cloud & Subscriptions

| Namespace / Tool | Zweck |
|------------------|--------|
| **cursor-cloud** | Run-Info, Environments, Self-hosted Workers listen, Environment-Builds, Netzwerk/Egress, Publish-App (falls relevant) |
| **cursor-subscriptions** | CI/PR/Slack/Linear/Timer abonnieren statt pollen (Skill `subscribe`) |
| **cursor-origin** | Nur wenn Origin-Repos; Holzlinge ist primär GitHub |

Environment-Hinweis: Personal Environment mit Repo `holzline-app-v3`; Dashboard-Link in `cursor-cloud-tools-setup.md`.

---

## 5. Grill / Domain-Docs

| Skill / Flow | Pfad / Hinweis |
|--------------|----------------|
| **grill-with-docs** | `.agents/skills/grill-with-docs/SKILL.md` — ruft Skills **grilling** + **domain-modeling** (müssen im Agent verfügbar sein) |
| **Regel** | Eine Frage pro Nachricht; Optionen A/B/C; Favorit markieren (Preferences) |
| **Outputs** | ADRs unter `docs/adr/`, Glossare/`CONTEXT.md`, Store-Docs `grill-*`, `*-mvp.md` |

Ohne grilling/domain-modeling: Skill nur dokumentieren und Claus/Setup fragen — nicht „halb grillen“.

---

## 6. Weitere Repo-Skills (`.agents/skills/`)

| Skill | Wofür |
|-------|--------|
| **code-review** | Zwei-Achsen-Review (Standards + Spec) seit Fixpunkt |
| **proxmox-mcp-tools** | Proxmox-Tool-Referenz (92 Tools, Domains) |
| **teach** | Lern-/Glossar-/Mission-Formate (selten für App-Features) |
| **grill-with-docs** | siehe oben |

Workspace-Root-Rules: `.cursorrules` (Phasen, Anti-Scope-Creep, Mobile-First, Docker minimal).

---

## 7. Self-hosted Worker (LAN / CT / IronBee)

**Warum nötig**

1. Cloud-VM hat **kein** Routing zu `192.168.178.20` (CT 131).
2. IronBee/local stdio-MCPs laufen zuverlässig auf dem PC-Worker.
3. Claus will Browser-Tools für Verify vor Merge.

**CLI (Windows PowerShell):** `agent login` → `agent worker start` (optional `--computer-use`, `--worker-dir` auf Repo-Klon). Details: `cursor-cloud-tools-setup.md`, Preferences.

**Plugins:** Dashboard → **Plugins & MCPs** (nicht Integrations-Tab).

---

## 8. Bekannte Setup-Blocker

| Blocker | Wirkung | Mitigation |
|---------|---------|------------|
| **Cloud ohne LAN zu `192.168.178.20`** | Kein Direkt-Deploy/HTTP gegen Prod-CT; kein „Deploy erledigt“ behaupten | Self-hosted Worker im LAN **oder** Befehle an Claus; öffentliche MyFRITZ-URL nur mit App-Login (kein Ersatz für SSH/Compose) |
| **IronBee fehlt in Cloud-Session** | Kein regelkonformer UI-Smoke | Worker + IronBee aktivieren; Claus melden; API/pytest als Zwischenstand kennzeichnen |
| **Browser-use Auth/unavailable** | Namespace da, aber unbrauchbar | Dashboard auth; nicht als IronBee-Ersatz missbrauchen |
| **better-sqlite3 / native Addon auf Windows Agent-Worker** | Bekanntes Risiko: Node-native Module (`better-sqlite3` u. ä.) brechen Worker-Nebenpfade oder lokale Node-Tools unter Windows ohne Build-Toolchain | Worker-Debug (`agent worker debug`); Build Tools/VS Build Tools falls nötig; App-Prod nutzt **Python/SQLite im Docker auf CT** — nicht mit Worker-Node-Deps verwechseln |
| **cmd vs PowerShell bei Claus** | Falsche Shell-Syntax | Preferences: `C:\…>` = cmd → `.bat`-Einzeiler; `PS …>` = PowerShell |
| **Desktop-MCP ≠ Cloud-MCP** | „Bei mir aktiv“ täuscht | Drei Welten in `cursor-cloud-tools-setup.md` |

---

## 9. Minimal-Checkliste „Agent darf starten“

1. Repo geklont / GitHub-MCP lesend.
2. Project-Store gelesen: Purpose-Brief, Credentials-Handoff, Preferences.
3. Klarheit: Cloud-only vs Self-hosted Worker für LAN/UI.
4. IronBee (oder expliziter Blocker + Claus-Auftrag) für UI-Änderungen.
5. Grill-Skills nur wenn Feature-Design; sonst Implementierung an ADRs/`CONTEXT.md` halten.
6. Secrets nur referenzieren — nie auslesen/einbetten.

---

## 10. Was absichtlich *nicht* nötig ist für den ersten Kontext-Rebuild

- Live-Shopify/IMAP-Keys (nur wissen, dass sie auf CT-`.env` liegen).
- Proxmox-Token (nur wenn Deploy/Infra-Auftrag).
- Node-Backend-Debug-MCP (Platform node/backend in IronBee war/oft OFF — Backend-Verify über pytest/HTTP lokal oder CT).
