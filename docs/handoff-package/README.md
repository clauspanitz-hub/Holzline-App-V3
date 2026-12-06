# Handoff-Package (neuer Agent)

Selbstständiges Paket unter `docs/handoff-package/` für einen **neuen AI-Agenten**, der Zweck, Zugang (nur Namen/Orte) und Tooling der Holzlinge-App wiederaufbauen soll.

## Inhalt

| Datei | Rolle |
|-------|--------|
| [rebuild-brief.md](./rebuild-brief.md) | Kurzverweis / Index (Links auf Siblings) |
| [app-purpose-and-usecases.md](./app-purpose-and-usecases.md) | Kanonischer Rebuild-Brief (Zweck & Use Cases) |
| [agent-handoff-credentials.md](./agent-handoff-credentials.md) | Credentials-Inventory — **keine Secret-Werte** |
| [agent-handoff-tools.md](./agent-handoff-tools.md) | Tools, Skills, MCP, Setup-Blocker |
| [cursor-cloud-tools-setup.md](./cursor-cloud-tools-setup.md) | Cloud vs Desktop vs My Machines |
| [env.template](./env.template) | ENV-Key-Namen + Platzhalter (`CHANGE_ME` / leer) |

## ENV — kritisch

- **`env.template` selbst befüllen** (bei Claus / auf CT 131 Compose-`.env`). Hier stehen nur Namen und Platzhalter.
- **Niemals** echte Secrets aus CT, Host-`.env`, Memory, Chat oder Screenshots in dieses Package kopieren.
- **Kanonisch:** Dieses Verzeichnis im GitHub-Repo (`docs/handoff-package/`). Keine Live-Secrets committen.

## Start-Reihenfolge

1. `rebuild-brief.md` → Purpose lesen  
2. Credentials + Tools lesen  
3. `env.template` lokal/CT ausfüllen (nicht committen mit Live-Werten)  
4. Setup-Blocker (LAN/IronBee/Worker) klären — siehe Tools-Doc  
