# Manuscript Service

Async manuscript processing pipeline. Authors upload `.txt` files via a REST API and receive immediate acknowledgement. A background worker runs a 5-stage pipeline — validation, text extraction, similarity check, preview generation, email notification — with retry logic, rate limiting, and idempotent delivery. Editors review submissions and set decisions. Everything starts with a single `docker-compose up --build`.

---

## Quick start

```bash
docker-compose up --build
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000 |
| API docs | http://localhost:8000/docs |
| Mock services | http://localhost:9000 |

Seed credentials (created automatically on first boot):

| Role | Email | Password |
|------|-------|----------|
| Author | author@example.com | password123 |
| Editor | editor@example.com | password123 |

---

## Architecture

### Services (docker-compose)

| Service | Image | Purpose |
|---------|-------|---------|
| `db` | postgres:16 | Primary datastore |
| `redis` | redis:7 | ARQ job queue and result backend |
| `mock` | python:3.11-slim | Simulates flaky similarity + notify APIs |
| `api` | ./backend | FastAPI web server |
| `worker` | ./backend | ARQ worker — same image, different CMD |
| `frontend` | ./frontend | Next.js 14 UI |

The `api` and `worker` share the same Docker image and codebase. The only difference is the entrypoint: the API runs `uvicorn`, the worker runs `arq app.workers.main.WorkerSettings`. This keeps the two in sync automatically on every build.

### Request flow

```
Author POST /manuscripts
  → API validates file (size, encoding, not empty)
  → Saves file to uploads/ volume
  → Creates manuscript row (status: received) + 5 pending stage rows
  → Calls arq.enqueue_job("process_manuscript", manuscript_id)
  → Returns 202 {id, status: "received"}

Worker picks up job
  → validated         : re-checks file is valid UTF-8 and non-empty
  → text_extracted    : counts words, stores word_count
  → similarity_checked: calls mock similarity service (rate-limited, retried)
  → preview_built     : extracts first 200 words, stores preview
  → author_notified   : calls mock notify service (idempotent)
  → Manuscript status → done

Frontend polls GET /manuscripts every 5 seconds
  → Stage dots update in real time without websockets
```

### Pipeline stages

Each stage is a row in `manuscript_stages`. Before doing work, the worker marks the stage `running`. On success it marks it `done` with `finished_at`. On failure it increments `attempts`, stores `last_error`, and either retries or marks `error` if max attempts reached.

```
received → validated → text_extracted → similarity_checked → preview_built → author_notified → done
                                                                                              ↘ error (after 4 failed attempts on any stage)
```

---

## Database schema

### `users`
| Column | Type | Notes |
|--------|------|-------|
| id | string (UUID) | Primary key |
| email | string | Unique, indexed |
| password_hash | string | bcrypt via passlib |
| role | enum | `author` \| `editor` |
| created_at | timestamptz | |

### `manuscripts`
| Column | Type | Notes |
|--------|------|-------|
| id | string | `m_<8-char uuid fragment>` |
| owner_id | string | FK → users.id, indexed |
| title | string | |
| author_email | string | RFC-5322 validated at submit time |
| file_path | string | Relative path under uploads/ |
| file_name | string | Sanitised original filename |
| status | enum | `received` → `processing` → `done` / `error` |
| editor_status | enum | `pending` / `accepted` / `rejected` / `revision_requested` |
| priority | enum | `normal` \| `high` (stored; separate queue not yet wired) |
| word_count | int | Null until text_extracted completes |
| preview | text | First 200 words, null until preview_built |
| similarity_score | float | 0-1, null until similarity_checked |
| needs_attention | bool | True if score >= 0.7 |
| created_at | timestamptz | |
| updated_at | timestamptz | Auto-updated via SQLAlchemy `onupdate` |

### `manuscript_stages`
One row per stage per manuscript. Five rows created atomically when a manuscript is submitted.

| Column | Type | Notes |
|--------|------|-------|
| id | string (UUID) | Primary key |
| manuscript_id | string | FK → manuscripts.id, indexed |
| name | string | One of the 5 stage names |
| status | enum | `pending` / `running` / `done` / `retrying` / `error` |
| started_at | timestamptz | Set when stage begins |
| finished_at | timestamptz | Set on completion |
| attempts | int | Incremented on each retry |
| last_error | text | Last exception message, visible in the UI |

### `notification_keys`
Deduplication table. Prevents the same email being sent twice even if a job retries after a partial failure.

| Column | Type | Notes |
|--------|------|-------|
| id | string (UUID) | Primary key |
| key | string | Unique — `{manuscript_id}:{event_type}` |
| created_at | timestamptz | |

Before calling `/notify`, the worker inserts this key inside a try/except on `IntegrityError`. If the insert fails (key exists), the email was already sent — skip the call. If it succeeds, call notify. This guarantees exactly-once delivery even when the worker crashes between the notify call and the key write.

---

## Key correctness decisions

### Why ARQ over Celery
ARQ is natively async. Celery requires a sync bridge when used with asyncpg, which either blocks the event loop or spawns threads. ARQ tasks are plain `async def` functions — no wrapping needed. For a codebase that is async throughout, this is a significantly simpler model.

### Why not direct HTTP for similarity/notify
The similarity service is slow (up to 15s), rate-limited (4 concurrent), and flaky. Calling it inside the POST request would make the author wait 15s for an acknowledgement and would permanently fail their submission on any transient error. The queue lets the API return a job ID in <100ms and delegates all retry logic to the worker.

### Authorization model
`get_manuscript` in the service layer always filters by both `manuscript_id` AND `owner_id`. A user requesting another user's manuscript ID gets a 404 — identical to a non-existent ID — so no information is leaked about whether the manuscript exists. Editors use a separate `get_all_manuscripts` path that skips the owner filter.

### Semaphore placement
The `asyncio.Semaphore(4)` is module-level in `tasks.py`. It is shared across all concurrent `process_manuscript` jobs running in the same worker process. This correctly limits total concurrent similarity calls to 4 regardless of how many jobs are in flight. At scale this should move to a Redis-backed distributed lock so the limit holds across multiple worker replicas.

### Idempotent pipeline resume
If the worker restarts mid-pipeline, each stage checks its current status before doing work. A stage already in `done` status is skipped. This means restarting a worker never duplicates work or sends duplicate emails.

---

## Code structure

```
backend/
  app/
    api/
      deps.py              # get_current_user, require_editor, get_db
      routes/
        auth.py            # POST /token, GET /me
        manuscripts.py     # CRUD + status patch
    core/
      config.py            # pydantic-settings, reads .env
      database.py          # async engine, session factory
      security.py          # hash_password, verify_password, JWT encode/decode
    models/
      user.py              # User SQLAlchemy model
      manuscript.py        # Manuscript, ManuscriptStage, NotificationKey
    services/
      manuscript_service.py  # owner-scoped queries, create, update
    workers/
      main.py              # WorkerSettings, function list
      tasks.py             # process_manuscript, notify_editor_decision
  alembic/
    versions/              # one migration: initial schema
    env.py                 # async Alembic config
  seed.py                  # idempotent — skips existing users
  Dockerfile               # CMD runs: alembic upgrade head && python seed.py && uvicorn

frontend/
  app/
    page.tsx               # entire UI in one component, 5s polling
  Dockerfile

mock_services.py           # stdlib only — similarity + notify with configurable flakiness
docker-compose.yml
.env                       # used by docker-compose
.env.example               # reference — committed
```

---

## Environment variables

| Variable | Example | Notes |
|----------|---------|-------|
| `DATABASE_URL` | `postgresql+asyncpg://manuscript:manuscript@db:5432/manuscript` | asyncpg driver required |
| `REDIS_URL` | `redis://redis:6379` | |
| `SIMILARITY_SERVICE_URL` | `http://mock:9000/similarity` | |
| `NOTIFY_SERVICE_URL` | `http://mock:9000/notify` | |
| `SECRET_KEY` | `changeme` | Use a 32-byte random string in production |
| `UPLOAD_SIZE_LIMIT_MB` | `50` | Enforced at API layer before writing to disk |

---

## Running tests

```bash
# Start dependencies first
docker-compose up -d db redis mock

# Install and run
cd backend
pip install -r requirements.txt
pytest tests/ -v
```

Three correctness tests:
1. **Idempotency** — calls `process_manuscript` twice with the same ID, asserts exactly one `notification_keys` row and one notify call
2. **Retry / dead-letter** — mocks similarity to always 500, asserts stage reaches `error` after 4 attempts with `last_error` populated
3. **Authorization isolation** — user A submits, user B requests same ID, asserts 404

---

## Bulk submit

```bash
pip install httpx
python submit_all.py                                      # defaults
python submit_all.py --api http://localhost:8000 --concurrency 5
```

Reads `manifest.csv`, logs in as the author, submits all manuscripts concurrently with a configurable semaphore. Skips files that don't exist (e.g. `ms_020.txt`). Useful for load testing and reproducing sample data quality issues.

---

## Coding conventions

### Async
- Every DB call uses `await`. No `run_sync` in application code (only in Alembic's `env.py` where the migration runner requires it).
- Each worker task opens its own `AsyncSession` and disposes it before returning. Sessions are never shared between tasks.

### Error handling
- Let exceptions propagate to ARQ — the worker retries automatically. Do not swallow exceptions inside task stages.
- Use `try/except IntegrityError` only for idempotency checks (notification key insert). Everywhere else, raise.
- HTTP routes return structured error responses (`{"detail": "..."}`) using FastAPI's `HTTPException`. Never return raw exception messages to clients.

### Security
- Passwords hashed with bcrypt (passlib). `bcrypt` pinned to `4.0.1` — version 5.x removed the `__about__` attribute that passlib reads and changed the API.
- JWTs signed with HS256, 24-hour expiry. The secret key is read from env — never hardcoded.
- File uploads: filename sanitised with `secure_filename()` before writing to disk. File size checked against `UPLOAD_SIZE_LIMIT_MB` before reading content.
- Owner filter applied at the service layer, not just the route layer. Routes should not be the last line of defence.

### Database
- Use `select()` statements with explicit columns or model classes. No raw SQL strings.
- Always `await db.commit()` after writes. Never commit inside a loop — batch writes, then commit once.
- Migrations in `alembic/versions/`. Never modify an existing migration — always add a new one.

### Logging
- Every log line in the worker prefixes `[manuscript_id]` for traceability through `docker-compose logs`.
- Use `logging.getLogger(__name__)` — no `print()` statements in application code.

### Code style
- No comments that explain what code does — well-named identifiers do that.
- Comments only for non-obvious constraints, workarounds, or invariants.
- No abstractions beyond what the current task requires. Three similar lines beats a premature helper.
- Match the existing style before adding anything new.

---

## Claude behaviour in this project

- Read `CLAUDE.md` and existing code before making changes. Match patterns already in use.
- Make decisions using existing patterns — do not ask clarifying questions.
- Do not add attribution lines or AI-generated notices to commit messages or code files.
- Do not introduce new dependencies without checking `requirements.txt` first.
- Do not add error handling for scenarios that cannot happen — trust framework guarantees.
- When fixing a bug, fix the root cause. Do not add guards that hide the symptom.
- Run the relevant test after any change to backend logic.
