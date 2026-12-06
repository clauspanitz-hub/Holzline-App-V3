# Cursor Cloud: Warum Tools fehlen & wie einrichten

Stand: 2026-10-08 · Quelle: [My Machines](https://cursor.com/docs/cloud-agent/self-hosted/my-machines), Cursor Forum (MCP nur Dashboard)

## Drei getrennte Welten

| Wo | Was du siehst | Was Cloud-Agents sehen |
|----|----------------|-------------------------|
| **Desktop-Cursor** Settings → MCP (`~/.cursor/mcp.json`, „Local Connected“) | IronBee, Browser-use, … | **Nicht automatisch.** Repo-/User-`mcp.json` liest die Cloud-Runtime **nicht**. |
| **Cloud-Agent-VM** (dieser Project-Chat / Worker auf Cursor-Infra) | Eigene Tools: Shell, GitHub, … | Nur MCPs aus [Dashboard → Integrations](https://cursor.com/dashboard/integrations) (+ was die Session mitbringt). Browser-use hier: oft Auth/Fehler. |
| **Dein PC als „My Machines“-Worker** | `agent worker start` läuft | Tool-Calls (Terminal, Dateien, Browser/Computer-Use, lokale stdio-MCPs) laufen **auf dem PC**. |

Deshalb: IronBee „Allow“ in der Desktop-UI ≠ dieser Cloud-Chat kann IronBee.

## Warum `cursor worker start` nichts tat

Die App-CLI `cursor` (bei dir 3.24.9) ist der **Editor-Starter**. Subcommands: `tunnel`, `agent` — **kein** `worker`.

Self-Hosted / My Machines nutzt die separate CLI **`agent`**:

```text
agent worker start
```

Docs: https://cursor.com/docs/cloud-agent/self-hosted/my-machines

## Einrichtung My Machines (Windows) — für lokale Tools / Browser

Ein Befehl nach dem anderen in **Windows PowerShell** (nicht cmd). Prompt typisch `PS C:\Users\…>` — nicht `C:\Windows\System32>`.

**1) Agent-CLI installieren**

```powershell
irm 'https://cursor.com/install?win32=true' | iex
```

Falls `irm` fehlt:

```powershell
Invoke-RestMethod 'https://cursor.com/install?win32=true' | Invoke-Expression
```

**2) Prüfen**

```powershell
agent --version
```

**3) Einloggen** (gleicher Account wie Cursor Desktop)

```powershell
agent login
```

**4) Worker starten** (Fenster offen lassen)

```powershell
agent worker start
```

Optional mit Namen + Computer-Use (Klicken/Screenshot auf dem PC):

```powershell
agent worker --computer-use --name "claus-pc" start
```

**5) Repo-Ordner** (damit der Worker zu Holzline matched) — im geklonten Repo starten oder:

```powershell
agent worker start --worker-dir "C:\pfad\zu\holzline-app-v3"
```

**6) In cursor.com/agents** beim Start „My Machines“ / deine Maschine wählen — oder Project-Agent darf auf `list-self-hosted-workers` den Worker sehen.

Debug:

```powershell
agent worker debug
```

## MCP für Cloud / Worker

1. **Plugins & MCPs** (Browser Use etc.): Dashboard → Sidebar **Plugins & MCPs**  
   (nicht der Tab **Integrations** — der ist Slack/GitHub/Linear).  
   Direktversuch: `https://cursor.com/dashboard?tab=plugins`
2. Pro Run/Session ggf. Toggles bei Agents.
3. Transport:
   - **Command/stdio** → läuft auf Worker/PC (gut für privates Netz / lokales IronBee)
   - **HTTP/SSE** → läuft über Cursor-Backend (OAuth ok, **kein** Zugriff auf dein LAN)

IronBee „Local“ in Desktop hilft Cloud nur, wenn der Agent **auf deinem Worker** läuft und IronBee dort als stdio/local erreichbar ist — oder IronBee explizit als Cloud/Dashboard-MCP angebunden ist (falls angeboten).

## Browser-use in diesem Project-Chat

Namespace `Browser-use` war hier: Discovery-Fehler / Auth-URL unavailable. Das ist ein **Cloud-MCP-Auth-/Verbindungsproblem**, kein „Toggle aus“ auf dem Desktop. Beheben: Dashboard Integrations → Browser-use Authenticate; oder auf My-Machines-Worker mit lokalem Browser-MCP arbeiten.

## Environment dieses Projects

- Dashboard: https://cursor.com/dashboard/cloud-agents/environments/e/cf2438a9-aea0-11f1-bf4b-42ffb4d10ea7  
- Personal Environment, Repo `holzline-app-v3`  
- CT 131 (`192.168…`) ist aus der Cloud-VM **nicht** erreichbar ohne Worker in deinem Netz oder öffentlicher URL.

## Was gestern „ging“

Workflow war oft: Cloud baut → Merge → **du** testest auf CT. Desktop-MCPs wirkten „aktiv“, wurden von Cloud-Agents aber nicht genutzt. Heute: harte UI-Verify-Regel → die Lücke wird sichtbar.
