# Loom

**A self-hosted chatbot you install on any website with a single line.**

Loom answers from the documents you give it, runs on whichever model you
choose — a local one through Ollama or any OpenAI-compatible API — and
serves several sites from a single deployment.

> [!WARNING]
> **Early development. Not usable yet.**
> Targeting a first working version in the first half of 2027. Watch the repo
> if you want to know when it lands.

---

## Why

Website chatbots come in two flavours today, and neither fits well:

- **Hosted products** (Intercom, Tidio, Crisp) install in minutes, but cost a
  monthly fee per site, keep your visitors' conversations on someone else's
  servers, and stop being customizable where their dashboard stops.
- **Frameworks** (LangChain, LlamaIndex) are free and powerful, but they are
  not a product. They hand you the parts to build a chatbot, not a chatbot.

Loom aims at the gap between them: **something that works the moment you
deploy it, while the code and the data stay yours.**

## How it will work

Deploy once:

```bash
git clone https://github.com/MMarquezRoldan/Loom.git && cd Loom
cp .env.example .env     # set admin credentials and model provider
docker compose up -d
```

Then add a bot to any site:

```html
<script
  src="https://chat.yourdomain.com/widget.js"
  data-loom-key="pk_live_..."
  async></script>
```

That is the whole integration. No npm, no build step, no changes to the host
site's bundler.

## What it does

- **Answers from your documents.** Upload PDFs, Word files, Markdown or plain
  text, or point it at a sitemap. Replies cite the sources they came from.
- **Serves many sites from one deployment.** Each bot has its own key,
  configuration, documents and appearance, isolated from the others.
- **Runs on any model.** A provider abstraction keeps the core independent of
  the backend. Switching between a local Ollama instance and a hosted API is
  three environment variables, not a rewrite.
- **Stays out of the host page's way.** The widget renders inside a Shadow DOM,
  so styles do not leak in either direction. Target size is under 35 KB gzipped,
  with no runtime dependencies.
- **Keeps your data where you put it.** No telemetry leaves your instance.
  IP addresses are stored hashed; conversation retention is configurable.

## Design decisions

| Decision | Reasoning |
|---|---|
| Self-hosted, not SaaS | No billing, no support burden, no paying for someone else's inference |
| Many bots per instance | Adding a site costs one database row, not another container |
| Provider-agnostic core | Local-vs-hosted becomes a config choice, decided with real usage data |
| PostgreSQL + pgvector | One store for relational and vector data; one backup, one connection |
| Vanilla TS widget | A framework would triple the bundle for a page that is not ours |

## Stack

Python 3.12 · FastAPI · SQLAlchemy 2 (async) · PostgreSQL 17 + pgvector ·
TypeScript · Vite · Docker

## Status

| Phase | Scope | State |
|---|---|---|
| 0 | Foundations: repo, Docker, database, CI | Not started |
| 1 | Chat core: streaming API, provider layer, limits | Not started |
| 2 | Embeddable widget | Not started |
| 3 | RAG engine: ingestion, hybrid retrieval, citations | Not started |
| 4–7 | Admin panel, theming, analytics, public release | Planned |

Phases 0–3 make up the first usable version.

## Contributing

Not open to contributions yet — the architecture is still settling and the
API contract changes weekly. Issues and ideas are welcome; pull requests will
be once there is something stable to build on.

## License

Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
