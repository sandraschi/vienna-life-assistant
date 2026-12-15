# vienna-life-assistant — Agent Guide

## Overview

> 📖 **[Installation Guide](INSTALL.md)** — quick start, manual setup, and troubleshooting  
> 📋 **[PRD](docs/PRD.md)** — `web_sota` 0.2.0 requirements

ViLife human carrier — life admin **web_sota** + `vienna_life` MCP at `http://127.0.0.1:10922/mcp`.

**Do not use** `vienna-live-mcp` (deprecated; redirects here).

## Quick start

```powershell
Set-Location web_sota
.\start.ps1
```

| Surface | Port |
|---------|------|
| Frontend (Vite) | 10931 |
| Backend + MCP | 10922 |

## Key files

- `web_sota/start.ps1` — port cleanup, strict Vite, backend uvicorn
- `web_sota/vienna_life_assistant/server.py` — FastAPI app, `/mcp` mount, settings API
- `web_sota/vienna_life_assistant/control_tower.py` — Fleet Control Tower (services sc+NSSM, Goliath CPU/GPU/RAM, aggregate) — standalone, migratable to meta_mcp
- `web_sota/src/pages/ControlTower.tsx` / `Services.tsx` / `Goliath.tsx` — Control Tower, Windows services, Goliath PC pages
- `web_sota/vienna_life_assistant/db.py` — SQLite engine/session/init
- `web_sota/vienna_life_assistant/models.py` — life-domain tables (calendar, health, travel, contacts, household)
- `web_sota/vienna_life_assistant/life_db.py` — CRUD + seed + aggregations
- `web_sota/vienna_life_assistant/life_db_routes.py` — generic CRUD REST routers
- `web_sota/vienna_life_assistant/vienna_life_mcp.py` — portmanteau MCP tools
- `web_sota/vienna_life_assistant/llm_routes.py` — Ollama / LM Studio / OpenAI
- `web_sota/vienna_life_assistant/skills/` — Vienna SKILL.md bundles
- `web_sota/src/pages/` — React pages (Health, Contacts, Household, Travel, Calendar, Chat, Settings, ...)
- `web_sota/src/lib/api.ts` — API paths + fetch helpers
- `web_sota/tests/` — pytest suite (27 tests, coverage gate)

## Life data (SQLite)

All life domains persist in `web_sota/data/vilife.db` (gitignored; first run seeds
demo content). New domain pattern: model in `models.py` → helpers in `life_db.py`
→ CRUD router in `life_db_routes.py` → ops in the matching portmanteau in
`vienna_life_mcp.py`. REST mirrors MCP: `/api/life/<domain>`.

## MCP tools

Portmanteaus (see `vienna_life_mcp.py`):

- `vienna_life(operation=...)` — calendar/todos/expenses CRUD, life_brief, health, help
- `vienna_health(operation=...)` — visits, meds, vitals, conditions
- `vienna_travel(operation=...)` — trips, packing, documents, expiring
- `vienna_contacts(operation=...)` — list/add/update/delete, birthdays
- `vienna_household(operation=...)` — subscriptions, tasks, pet
- `vienna_log(operation=...)` — journal entries, streak, on_this_day, search
- `vienna_news(operation=...)` — aiwatcher-fed top/trends/search/morning
- `vienna_notes(operation=...)` — OneNote via onenote-mcp gateway (:10907), journal export
- `vienna_email(operation=...)` — email via email-mcp gateway (:10813): inbox/search/send
- `vienna_life_agentic(goal, ctx)` — sampling-based planning
- `vienna_tips(category)` — culture tips

Capabilities: `GET /api/capabilities` (sampling, prompts, resources, skills).

## Fleet docs

Install reference: `mcp-central-docs/standards/AGENT_INSTALL_REFERENCE.md`  
Ports: `mcp-central-docs/operations/WEBAPP_PORTS.md`  
P3 spec: `mcp-central-docs/operations/planning/specs/P3-vienna-life-mcp.md`


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
