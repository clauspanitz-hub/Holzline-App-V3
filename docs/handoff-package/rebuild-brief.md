# Rebuild-Brief (Kurzverweis)

**Dies ist der Rebuild-Brief** für die Holzlinge Inventar-App: Zweck, Akteure, Glossar, Use Cases und Regeln — ohne Architektur und UI.

**Kanonisch für Claus:** Repo-Pfad `docs/handoff-package/` in `clauspanitz-hub/holzline-app-v3` (dieses Verzeichnis im GitHub-Repo). Store-Kopien unter dem Project-Agent-Store sind Spiegel; bei Abweichung gilt das Repo.

**Paket:** Dieses File liegt im Handoff-Package (`docs/handoff-package/`). Sibling-Dateien in **diesem** Ordner.

## Kern-Dokument (Produkt)

**Vollständiges Purpose-/Use-Case-Dokument:** [app-purpose-and-usecases.md](./app-purpose-and-usecases.md)

## Agent-Handoff (Zugang & Tooling)

Damit ein **neuer AI-Agent** denselben Kontext wiederaufbauen und die App erreichen/verifizieren kann:

1. **Credentials & Access (nur Namen/Orte, keine Secret-Werte):** [agent-handoff-credentials.md](./agent-handoff-credentials.md)
2. **Tools, Skills, MCP, Setup-Blocker:** [agent-handoff-tools.md](./agent-handoff-tools.md)

Ergänzend: [cursor-cloud-tools-setup.md](./cursor-cloud-tools-setup.md) (Cloud vs Desktop vs My Machines).

## ENV (Template, keine Live-Secrets)

Variable-Namen und Platzhalter: [env.template](./env.template) — Werte selbst bei Claus / CT `.env` befüllen. Siehe [README.md](./README.md).

## Quellen

Aufgabe: HA-6 / HA-7 / HA-8 · Stand aus Repo (`PROJECT.md`, `CONTEXT.md`, `ROADMAP.md`, `DEPLOYMENT.md`, `docker-compose.yml`, ADRs) und Store-Docs (Grill/MVP/Glossare Production, Team, Sales u. a.; Preferences).
