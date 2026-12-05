# AI Database Agent

> Ask your PostgreSQL database questions in plain English. The AI converts your
> question into safe, read-only SQL, runs it, returns the results, auto-generates
> a chart, and explains the insight — no SQL knowledge required.

---

## Problem

Most business data lives in SQL databases, but getting answers out of it requires
two things most people don't have: knowledge of **SQL** and knowledge of the
**schema**. So non-technical users — founders, managers, analysts — end up
waiting on developers to pull even simple numbers. That's slow, it doesn't scale,
and it turns every "quick question" into a ticket.

Letting people run raw SQL isn't a safe answer either: a wrong query can be slow,
expensive, or destructive, and handing out database credentials is a security risk.

## Solution

**AI Database Agent** puts a natural-language layer in front of any PostgreSQL
database. A user connects their database once (credentials encrypted at rest),
then simply asks questions like *"which actors appear in the most films?"*. Behind
the scenes a **LangGraph agent pipeline**:

1. reads the live database **schema**,
2. uses an LLM to **generate SQL**,
3. **validates** it — only a single read-only `SELECT` is ever allowed, with an
   enforced row limit (parsed and rewritten with `sqlglot`, not regex),
4. **executes** it behind guardrails (statement timeout, row cap, short-lived
   connection),
5. writes a plain-English **insight**, and
6. auto-selects the best **chart** for the result shape.

Every query is saved to history and re-exportable to CSV / Excel / PDF. Because
only `SELECT`/`WITH` statements can ever run, it's safe to point at real data.

---

## Features

| Capability | Description |
|---|---|
| **Natural language → SQL** | LangGraph pipeline: generate → validate → execute → insight |
| **Safe by design** | Read-only guardrails — only `SELECT`/`WITH`, single statement, row limits & timeouts (enforced with `sqlglot`) |
| **Multi-turn chat** | Follow-up questions keep context (e.g. "now only the active ones") |
| **Auto charts** | Picks bar / line / pie / area / scatter from the result shape |
| **AI insights** | Plain-English summary of what the data shows |
| **Exports** | CSV, Excel, PDF |
| **History** | Every question, SQL, timing and result is saved and re-exportable |
| **Auth & RBAC** | JWT access + refresh tokens, bcrypt hashing, user/admin roles |
| **Encrypted connections** | Connect your own databases; credentials encrypted at rest (Fernet) |
| **Multi-provider AI** | Groq (Llama 3.3 70B), Google Gemini, OpenAI — swappable via env |

---

## Screenshot

*Chat — a plain-English question turned into SQL, results, an auto-generated chart, and an insight.*

![Chat](chat.png)

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite, TypeScript, TailwindCSS, shadcn/ui, React Query, Recharts, Axios |
| **Backend** | FastAPI, SQLAlchemy 2 (async), Pydantic v2, Alembic, asyncpg, Gunicorn/Uvicorn |
| **AI** | LangChain, LangGraph, Groq / Gemini / OpenAI |
| **Safety & Security** | `sqlglot` (SQL validation), `python-jose` (JWT), `bcrypt`, `cryptography`/Fernet |
| **Infra** | PostgreSQL, Redis, Docker, Docker Compose, Nginx |

---

## Architecture

```
                    ┌───────────────────────────────┐
                    │         Nginx gateway         │
                    │  /  → frontend   /api → backend │
                    └───────────────┬───────────────┘
              ┌─────────────────────┴─────────────────────┐
              ▼                                             ▼
   ┌───────────────────────┐               ┌──────────────────────────────┐
   │ Frontend (React+Vite) │               │       Backend (FastAPI)      │
   │ Tailwind · React Query│               │  api → services → repositories│
   │ Recharts              │               │  ┌──────────────────────────┐ │
   └───────────────────────┘               │  │  LangGraph agent graph   │ │
                                           │  │  generate → validate →   │ │
                                           │  │  execute → insight       │ │
                                           │  └──────────────────────────┘ │
                                           └───────┬───────────────┬───────┘
                                                   ▼               ▼
                                        ┌────────────────┐  ┌────────────┐
                                        │  PostgreSQL    │  │   Redis    │
                                        │  (app data)    │  │  (cache)   │
                                        └────────────────┘  └────────────┘
                                                   ▲
                                    ┌──────────────┴───────────────┐
                                    │  User-connected DB(s)         │
                                    │  (read-only, encrypted creds) │
                                    └───────────────────────────────┘
```

The backend follows a clean layering — **api → services → repositories** — with
the LangGraph agent isolated in `app/agents/`, so the SQL-generation, validation,
and execution steps are independently testable.

---

## Project Structure

```
SQL-AI-Agent/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app factory + middleware
│   │   ├── core/             # config, logging, security, encryption
│   │   ├── api/v1/           # routers & endpoints (auth, connections, chat, history)
│   │   ├── services/         # business logic (auth, connection, schema, agent, chart, export)
│   │   ├── repositories/     # data access layer
│   │   ├── models/           # SQLAlchemy ORM models
│   │   ├── schemas/          # Pydantic request/response models
│   │   ├── agents/           # LangGraph graph, SQL validator, executor, LLM factory
│   │   ├── prompts/          # prompt templates
│   │   └── db/               # engine, session, base
│   ├── alembic/              # database migrations
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/       # UI primitives, layout, charts, table, SQL highlighter
│   │   ├── pages/            # Login, Register, Dashboard, Chat, Connections, History
│   │   ├── hooks/ · context/ · lib/
│   └── Dockerfile
├── nginx/nginx.conf          # gateway reverse proxy
├── docker-compose.yml
├── docker-compose.prod.yml   # single-host production overrides
└── DEPLOYMENT.md
```

---

## Quick Start

### Option A — Docker (whole stack, one command)

```bash
cp .env.example .env
cp backend/.env.example backend/.env    # set SECRET_KEY, ENCRYPTION_KEY, an LLM key
docker compose up --build -d
docker compose exec backend alembic upgrade head
# open http://localhost
```

### Option B — Local development

**Backend**
```bash
cd backend
python -m venv .venv && source .venv/Scripts/activate   # Windows Git Bash
pip install -r requirements.txt
cp .env.example .env                                    # fill in values
alembic upgrade head
uvicorn app.main:app --reload                           # http://localhost:8000/docs
```

**Frontend**
```bash
cd frontend
npm install
npm run dev                                             # http://localhost:5173
```

> If port `5432` is already used by another local Postgres, the Docker Postgres is
> mapped to a configurable host port via `POSTGRES_HOST_PORT` in `.env`.

---

## Environment Variables

Key settings (see `backend/.env.example` for the full annotated list):

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` | `groq` \| `gemini` \| `openai` |
| `GROQ_API_KEY` / `GOOGLE_API_KEY` / `OPENAI_API_KEY` | Key for the chosen provider |
| `SECRET_KEY` | JWT signing secret (`openssl rand -hex 32`) |
| `ENCRYPTION_KEY` | Fernet key to encrypt connected-DB credentials |
| `POSTGRES_*` | App metadata database connection |
| `CORS_ORIGINS` | Comma-separated allowed frontend origins |

Generate secrets:
```bash
openssl rand -hex 32                                                                        # SECRET_KEY
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"   # ENCRYPTION_KEY
```

---

## API Overview

Interactive docs at `http://localhost:8000/docs`.

| Group | Endpoints |
|---|---|
| Auth | `POST /auth/register` · `POST /auth/login` · `POST /auth/refresh` · `GET /auth/me` |
| Connections | `GET/POST /connections` · `GET/DELETE /connections/{id}` · `POST /connections/{id}/test` · `GET /connections/{id}/schema` |
| Chat | `POST /chat/{id}/query` · `POST /chat/{id}/stream` (SSE) |
| History | `GET /history` · `GET /history/{id}` · `GET /history/{id}/export?format=csv\|excel\|pdf` |

---

## Deployment

Runs as a single stack behind Nginx via Docker Compose. For a production single-host
deploy (e.g. one EC2 instance), layer the production overrides:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build -d
```

See [DEPLOYMENT.md](DEPLOYMENT.md) for the full guide (self-hosted and split-cloud).

---

## License

MIT
