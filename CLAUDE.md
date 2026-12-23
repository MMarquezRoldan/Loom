# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

**Pre-code.** The repository currently contains only `README.md`, `LICENSE`, `NOTICE`, and a planning dossier under `docs/`. No application source, no build system, no tests exist yet. Phase 0 (`LOOM-10`) scaffolding — Python/FastAPI skeleton, Docker compose, PostgreSQL+pgvector, Alembic, CI — has not been started. Target: first working MVP in H1 2027, v1.0 by October 2027.

Do not invent build/test/lint commands. When scaffolding Phase 0, the dossier fixes the tool choices (see §6 of the dossier): `ruff`, `mypy`, `pytest + pytest-asyncio`, `testcontainers`, `Playwright`, Alembic, Vite. Install those exact tools rather than substituting equivalents.

## The dossier is the source of truth

`docs/Loom - Dossier de Proyecto.md` (Spanish, ~1180 lines) is the complete project plan: ADRs, data model, security model, RAG design, API surface, 62 user stories across 8 phases, and the env-var contract. **Read the relevant section before making design decisions** — the dossier records *why* choices were made, not just what. Common sections to consult:

- §4 ADRs — architectural decisions and their accepted tradeoffs
- §7 data model + §8 security — the `bot_id` filtering invariant
- §10 RAG — chunking, hybrid retrieval, prompt construction
- Anexo A — planned repo layout (`apps/api/` + `apps/widget/`)
- Anexo B — API surface (`/v1/*` public, `/admin/*` session-auth, `/health` + `/metrics`)
- Anexo C — the `LOOM_*` environment variable contract

`docs/` is listed in `.gitignore` — the dossier is intentionally private to the project, not published. Do not commit it or paste its contents into public artifacts (PR bodies, issue comments, external docs). `CLAUDE.local.md` is also gitignored for personal, uncommitted notes.

## Architectural invariants

These are non-negotiable per the dossier and will constrain almost every PR:

- **Multi-tenant isolation via `bot_id`.** One deployment serves N bots. Every data-access path must filter by `bot_id` in the repository layer (not the service layer). `chunks.bot_id` is deliberately denormalized so the HNSW index can be used with the filter in a single query. The definition-of-done requires verifying this filter still holds on any data-layer change.
- **Provider-agnostic LLM layer.** All model calls go through a `LLMProvider` protocol (`apps/api/loom/providers/base.py` in the planned layout), with Ollama and OpenAI-compatible adapters. Never import a provider SDK from a service — go through the protocol. Switching providers must remain a `.env` change.
- **One datastore.** PostgreSQL 17 + pgvector handles both relational and vector data. Do not add Redis, Celery, a dedicated vector DB, Nginx-in-compose, or object storage. Background jobs use FastAPI `BackgroundTasks` + a status column; rate limiting uses a counter row. The dossier explicitly rejects these services at this scale (§6).
- **Streaming is SSE, not WebSockets.** Via FastAPI `StreamingResponse`. Persist messages *after* emitting the first token, not before — first-token latency target is <1.5s p95.
- **Widget bundle ≤ 35 KB gzipped, zero runtime deps, Shadow DOM.** Vanilla TypeScript compiled by Vite to a single IIFE. Never introduce React/Preact or a framework. Never `innerHTML` model output — build nodes by hand with `textContent`. A CI check must fail the build if the budget is exceeded.
- **Secure by default.** A bot with no allowed domains answers nobody. `Origin` is checked against the bot's whitelist, with per-IP-hash rate limits and a per-bot daily token ceiling. IPs are stored hashed, never raw.

## Planned repo layout

When Phase 0 lands, the monorepo will be:

```
apps/
  api/         # Python 3.12, FastAPI, SQLAlchemy 2 async, Alembic
    loom/
      api/public.py      # /v1 — widget-facing
      api/admin.py       # /admin — session-auth panel
      services/{chat,rag,ingest,limits}.py
      providers/{base,ollama,openai_compat}.py
      db/{models,repositories,migrations/}
      admin_ui/          # Jinja2 + htmx + Alpine (no SPA)
  widget/      # TypeScript, Vite → single IIFE
docker-compose.yml
docker-compose.gpu.yml
.env.example
```

Treat this layout as authoritative when creating new files — don't restructure it without updating the dossier's Anexo A first.

## Commits and language

Project-facing docs (README, NOTICE, this file, code identifiers, commit messages) are **English**. The internal planning dossier is **Spanish** — keep it that way; don't translate it.

## Phase gating

The dossier's phases are a strict dependency chain for the MVP: Phase 0 → 1 → 2 → 3. Don't pull work from Phase 4+ (admin panel, theming, analytics, hardening) into MVP scope. New ideas go to the v1.1 backlog, not into an in-flight sprint. §3 ("Qué no es") and R5 in §15 exist to enforce this.
