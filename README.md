# KnowledgeBot

[![CI](https://github.com/VenkateshDas/knowledgebot/actions/workflows/ci.yml/badge.svg)](https://github.com/VenkateshDas/knowledgebot/actions/workflows/ci.yml)

A multi-agent Telegram bot for curating, indexing, and searching a personal knowledge base. Messages posted into Telegram topics are routed to specialized [Agno](https://docs.agno.com) agents, scraped and summarized when links are present, persisted to SQLite, and indexed for retrieval.

## Architecture

```mermaid
flowchart LR
    TG["Telegram Message<br/>(Forum Topic)"] --> Bot["telegram_bot.py"]
    Bot --> DB["SQLite Store<br/>(Messages & Metadata)"]
    Bot --> Router["agent_router.py<br/>(Topic Router)"]
    Router --> Agents["Specialized Agents<br/>(AI Engineering, Career, Ideas,<br/>Journal, Health, Wealth, Rants, General)"]
    Agents --> Tools["Web Search & Scrape<br/>(Firecrawl / Jina fallback)"]
    Bot --> Worker["indexing_worker.py<br/>(Hybrid Indexing & Deduplication)"]
    Worker --> DB
    Agents --> Reply["Formatted Reply"]
    Reply --> TG
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the schema and agent responsibilities, and [DEPLOYMENT.md](DEPLOYMENT.md) for Fly.io volume and secret setup.

## Quick Start

Requires Python 3.12+ and [uv](https://github.com/astral-sh/uv).

```bash
git clone https://github.com/VenkateshDas/knowledgebot.git
cd knowledgebot
uv sync
cp .env.example .env   # set TELEGRAM_BOT_TOKEN, OPENROUTER_API_KEY, and optional search/scrape keys
uv run python telegram_bot.py
```

## Deployment (Fly.io + Docker)

```bash
fly launch
fly volumes create bot_data --region sin --size 1
fly secrets set OPENROUTER_API_KEY=... FIRECRAWL_API_KEY=... PARALLEL_API_KEY=... DB_PATH=/data/bot.db
fly deploy
```

Full step-by-step instructions are in [DEPLOYMENT.md](DEPLOYMENT.md).

## Tests

```bash
uv run pytest
```

## Project Layout

```text
telegram_bot.py      Bot entrypoint and Telegram handlers
agent_router.py      Topic-to-agent routing and response formatting
agent_utils.py       Shared agent helpers
indexing_worker.py   Background indexing and URL deduplication worker
agents/              BaseAgent and domain-specific agent implementations
core/                Database, retrieval, and core utilities
tools/               Web search and scraping tools (Firecrawl / Jina Reader)
scripts/             Operational and maintenance scripts
fly.toml             Fly.io deployment configuration
Dockerfile           Container build
```

## License

MIT — see [LICENSE](LICENSE).
