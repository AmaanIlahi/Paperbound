# Operations

Privacy, limits, health checks and deploying. Setup is in the [README](../README.md).

## Who can see my upload

Only the browser that uploaded it. The first page load sets a signed, `HttpOnly`, `SameSite=Lax` session cookie; the
database stores only a hash of its token. Every run, field, brief, action, page image and stored file, and
approve/reject, answers 404 to any other session (tests cover every endpoint with another session, no cookie and a
forged cookie). Rows saved before this existed belong to nobody. Files and everything derived from them are deleted
**24 hours after upload**, and the page says: *Files are deleted after 24 hours. Don't upload sensitive documents.*
Documents are sent to OpenAI for extraction.

## Limits

Per upload: 10 MB and 20 pages. Per address: 5 uploads an hour. Per day: a shared LLM budget (`DAILY_LLM_BUDGET_USD`,
default 1.00, tracked in Postgres, resets at midnight UTC, with a small allowance for runs still in progress); when it is used up the page says *Daily limit reached,
try a sample* and `GET /config` reports it. Uploads are available only when `DATABASE_URL` and `OPENAI_API_KEY` are
both set; otherwise the page offers samples only, with a note. If the database is configured but unreachable (for
example a paused free-tier project), `GET /config` says so and the page shows *Uploads are temporarily unavailable, try a
sample* instead of an error; samples never need the database. Expired uploads are deleted on every upload and by a
background task every `CLEANUP_INTERVAL_MINUTES` (default 60). All limits are environment variables (see
`.env.example`).

## Health checks and keep-alive

`GET /healthz` is for the platform and never touches the database. `GET /healthz/db` runs `SELECT 1` and answers 200, or
503 if the database is unreachable. `.github/workflows/keepalive.yml` calls it every day at 14:00 UTC (and on demand from
the Actions tab) using the app name in `fly.toml`; the query keeps a free-tier Supabase project from pausing, and the
run fails if the app or database is down. GitHub turns scheduled workflows off after 60 days without repository
activity; re-enable it in the Actions tab if that happens.

## Deploying

A `Dockerfile`, `.dockerignore` and `fly.toml` are included (one machine, a volume for files,
`alembic upgrade head` as the release command, secrets `DATABASE_URL`, `OPENAI_API_KEY`, `SESSION_SECRET`). The app
runs at https://paperbound.fly.dev; deploy an update with `fly deploy`. There is no automatic deploy. First deploy: `fly launch --no-deploy --copy-config`, `fly volumes create paperbound_data --size 1 --region ewr`, `fly secrets import` for the three secrets, then `fly deploy`.

Re-record the samples after changing the pipeline (about 4 OpenAI calls; an existing `narration.json` is kept unless
`--redraft`):

```powershell
.\.venv\Scripts\python.exe scripts\record_demo.py                 # both samples, as of 2026-10-22
.\.venv\Scripts\python.exe scripts\record_demo.py --only lease --redraft
```
