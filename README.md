# Paperbound

**Drop in any PDF. Paperbound tells you what it says, what you owe, and by when.**

[Live app](https://paperbound.fly.dev) · [Eval results](https://paperbound.fly.dev/evals) · [Architecture](docs/architecture.md)

Deadlines hide in PDFs. A lease asks for 90 days' written notice on page 3, under "Renewal"; miss it and you have renewed,
or lost, a lease by accident. Paperbound:

1. **Reads** the PDF and pulls out the fields that matter, each with its exact quote, page and a box around it.
2. **Works out** the deadlines and what missing them would cost. Code does this, not the model.
3. **Proposes** follow-ups: staged reminders, draft emails and a tracker entry.
4. **Waits** for a person to approve. Approved actions run in a sandbox; no email or calendar is touched.

It handles **commercial leases** and **certificates of liability insurance**. Any other PDF with a text layer takes a generic
route with capped confidence and fewer possible actions. Scanned PDFs are not supported yet.

To try it without uploading anything, open the app and pick **Try a sample**: it replays a recorded real run.

## How it works

```mermaid
flowchart LR
  UI[Web UI] -->|upload PDF| API[FastAPI]
  API -->|queue a job| Q[(jobs table<br/>SKIP LOCKED)]
  Q --> W[In-process worker]
  W -->|run_events| API
  API -.->|SSE| UI
  W --> P[Parse<br/>PyMuPDF text layer]
  P --> C[Classify<br/>heuristics first, LLM only if unsure]
  C -->|lease or certificate| X[Extract<br/>LLM, structured output]
  C -->|other| GX[Generic fallback<br/>generic schema, confidence capped,<br/>reminders and review flag only]
  GX -.-> X
  X --> V[Validate + ground<br/>deterministic]
  V --> O[Obligations<br/>deterministic]
  O --> I[Decision brief<br/>deterministic]
  I --> PL[Action planner<br/>LLM writes prose only]
  PL --> G{Approval gate<br/>deterministic}
  G -->|human approves| AD[Sandbox adapters]
  API --> DB[(Postgres<br/>Supabase)]
  API --> S[(File storage)]
```
The main design choice is where the model stops. It reads free-form text and writes prose; code or a person decides the rest.

| Decision | Made by |
|---|---|
| Reading clauses into fields; the wording of reminders and emails | **LLM** (gpt-4o-mini) |
| What kind of document it is | Code; the LLM only when the heuristics are unsure |
| Is the quote on the page, does it state the value, is it about this field | Code |
| Confidence, deadlines, and every number, date and name in an action | Code |
| Whether an action runs | **A person** |

A field that fails a blocking check is shown with its flag but never reaches a deadline or an action.

## Results

Synthetic suite: 40 generated documents, gpt-4o-mini, median of three full runs.

| | Fields right | Deadlines right | Actions right | Cost per document |
|---|---|---|---|---|
| Certificates (20) | 98.7% | 100% | 100% | about $0.0014 |
| Leases (20) | 97.1% | 100% | 75% | about $0.0017 |

- **Real contracts:** on 50 contracts from CUAD, 94% of quotes were found on the page and token F1 was 51%. That score is
  strict: it compares a short quote with a whole labeled clause.
- **Prompt injection:** in the first live run the model resisted all 6 injected documents. Tests also simulate a fooled model
  and check that the validators block the planted value. This does not stop someone who controls the whole document.
- **Known weakness:** the current rent is often wrong when a lease writes its rent schedule as sentences instead of a table,
  and some of those errors are not flagged. This is what holds the lease actions at 75%.

These are regular, generated documents, so expect lower scores on real ones. Methods, failures and fixes: [docs/evals.md](docs/evals.md).

## Run it locally

You need Python 3.11, a Supabase project (**session pooler**, port 5432) and an OpenAI API key.

```powershell
git clone https://github.com/AmaanIlahi/Paperbound.git
cd Paperbound
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

copy .env.example .env      # then fill in DATABASE_URL, OPENAI_API_KEY and SESSION_SECRET
.\.venv\Scripts\alembic.exe upgrade head

.\.venv\Scripts\python.exe -m uvicorn paperbound.api.main:app --reload
```

Open http://127.0.0.1:8000/ and upload `fixtures/demo/lease.pdf`. The worker runs in the same process. With no database or
API key set, the samples still work.

```powershell
.\.venv\Scripts\python.exe -m pytest -q                                      # tests, no network (the UI tests need node)
.\.venv\Scripts\python.exe -m paperbound.evals.run --suite synthetic         # evals, about 90 OpenAI calls
```

## Use it from Claude Code

A local MCP server lets Claude Code upload a PDF and read its fields, deadlines and proposed actions. It cannot approve or
run an action. Setup: [docs/mcp.md](docs/mcp.md).

## Privacy and limits

Only the browser that uploaded a document can see it, and it is deleted after 24 hours. Text is sent to OpenAI for
extraction, so do not upload sensitive documents. Limits: 10 MB, 20 pages, 5 uploads an hour, and a shared daily budget.
Details and deploying: [docs/operations.md](docs/operations.md).

## Roadmap

- OCR and vision for scanned pages
- More document types: contracts, invoices, permits
- Evals on hand-labeled real documents
- Live Google Calendar and Gmail drafts (sandbox only today)

## Stack

FastAPI, Postgres (Supabase), SQLAlchemy, PyMuPDF, rapidfuzz, OpenAI, Fly.io, and plain HTML, CSS and JavaScript.
