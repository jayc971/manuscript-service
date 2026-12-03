# Manuscript Service

FastAPI + ARQ + PostgreSQL + Next.js manuscript processing service. Authors upload `.txt` files, a 5-stage async pipeline runs similarity checks and sends notifications, editors review and update status.

## Running the project

```bash
docker-compose up --build
```

Starts all 6 services. Migrations and seed run automatically on API startup.

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000 |
| API docs | http://localhost:8000/docs |

Seed credentials: `author@example.com` / `editor@example.com` — password `password123`.

## Stack

- **Backend**: FastAPI, SQLAlchemy async, Alembic, ARQ (async Redis queue)
- **Database**: PostgreSQL 16
- **Queue**: Redis 7
- **Frontend**: Next.js 14 App Router, single page, 5-second polling
- **Auth**: JWT (python-jose), bcrypt (passlib, pinned to bcrypt==4.0.1)
- **Config**: pydantic-settings from `.env`

## Project structure

```
backend/
  app/
    api/routes/      # FastAPI routers
    core/            # security, config, database
    models/          # SQLAlchemy models (user, manuscript, stage, notification_key)
    services/        # business logic
    workers/         # ARQ worker tasks
  alembic/           # migrations
  seed.py            # idempotent seed
  Dockerfile
frontend/
  app/page.tsx       # single-page component
  Dockerfile
mock_services.py     # similarity + notify mock (standard library only)
docker-compose.yml
```

## Pipeline stages

`received` → `validated` → `text_extracted` → `similarity_checked` → `preview_built` → `author_notified`

Each stage has its own row in `manuscript_stages` with status, timestamps, attempt count, and last error.

## Key implementation details

- **Idempotency**: `notification_keys` table stores `{manuscript_id}:{event_type}` — prevents duplicate emails on retry
- **Rate limiting**: `asyncio.Semaphore(4)` caps concurrent similarity calls; respects `Retry-After` header on 429
- **Dead-letter**: after 4 failed attempts, stage status → `error`, manuscript status → `error`
- **Auth**: owner-scoped queries — `GET /manuscripts/{id}` returns 404 for wrong owner, not 403
- **Seed**: idempotent — safe to run on container restart

## Running tests

```bash
docker-compose up -d db redis mock
cd backend
pip install -r requirements.txt
pytest tests/
```

Three correctness tests: idempotency, retry/dead-letter, authorization isolation.

## Bulk submit

```bash
pip install httpx
python submit_all.py
# or
python submit_all.py --api http://localhost:8000 --concurrency 5
```

## Environment variables

| Variable | Default | Notes |
|----------|---------|-------|
| `DATABASE_URL` | postgres connection string | asyncpg driver |
| `REDIS_URL` | redis connection string | |
| `SIMILARITY_SERVICE_URL` | http://mock:9000/similarity | |
| `NOTIFY_SERVICE_URL` | http://mock:9000/notify | |
| `SECRET_KEY` | changeme | change in production |
| `UPLOAD_SIZE_LIMIT_MB` | 50 | |

## Coding conventions

- Async throughout — no sync DB calls, no `run_sync` except in Alembic env
- Each worker task opens its own DB session and closes it before returning
- No inline error swallowing — let exceptions propagate to ARQ for retry
- No comments explaining what code does — only why, when non-obvious
- No print statements in application code — use structured logging with `[manuscript_id]` prefix
- Keep route handlers thin — business logic belongs in services

## Claude behaviour in this project

- Make decisions without asking clarifying questions — use existing patterns in the codebase
- Do not add attribution lines to git commit messages
- Do not add AI-generated comments or disclosures to code files
- Do not introduce abstractions beyond what the task requires
- Match the existing code style exactly before adding anything new
