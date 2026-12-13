# Job Apply

A multi-agent pipeline that finds jobs, tailors a LaTeX resume per posting, writes a cover letter, and tracks the whole thing in Postgres and a Google Sheet. Built so I don't have to run that loop by hand fifteen times a day.

## The problem

Job hunting is the same five steps on repeat: find a posting, read the JD, tweak the resume so the keywords line up, write a cover letter that doesn't read like a template, guess whether the company actually sponsors a visa, and keep track of where you've already applied so you don't double up. Doing that by hand past the first few jobs a day gets miserable fast, and the "mass apply" tools that exist produce resumes no ATS or human takes seriously. I wanted the boring matching/tailoring/tracking parts automated, but with me still deciding what actually gets sent.

## My approach

The pipeline is split into two halves: an automatic half (scrape, rank, sync to a sheet) that runs on everything it finds, and an on-demand half (tailor resume, write cover letter) that only runs for a job I've actually decided to apply to. Resume tailoring used to run on every scraped job and burned through LLM calls on postings I was never going to touch, so it moved behind a manual "Generate" button in the dashboard instead.

A few decisions worth calling out:

- Only the resume **body** goes to the LLM for tailoring, not the LaTeX preamble. The preamble is a few thousand characters of boilerplate the model has no reason to touch, and letting it regenerate that every call wasted tokens and occasionally mangled the document class line. It gets spliced back in afterward, deterministically, in `agents/resume_tailor.py`.
- Match score is 30% cosine similarity (local embeddings, no API call) blended with 70% LLM judgment. Pure embedding similarity is easy to game with keyword stuffing; pure LLM scoring drifts between calls. Blending the two gives something steadier than either alone.
- LLMs like to delete whole sections, usually EDUCATION, when they're trying to force a resume onto one page. The tailoring step checks that every section header from the master resume survived the edit and retries once with a pointed correction if one went missing.
- The Jobright scraper doesn't stop at Jobright's own job detail page. It also follows the "original posting" link out to the real ATS (Greenhouse, Lever, Workday, etc.), because Jobright's own description text is often truncated or reformatted and the real JD is one hop further out.

Tradeoff I'm not thrilled with: there's no public Jobright API, so the scraper rides on a logged-in browser session via cookies pasted in through DevTools, and that session expires and has to be refreshed by hand. Indeed scraping has the same fragility from a different angle: it's CSS-selector scraping against markup I don't control, so it breaks whenever Indeed changes their HTML.

## How it works

1. **Radar** (the automated pipeline) scrapes Jobright's recommended feed, or Indeed if configured, for three role categories: backend, full stack, AI/ML.
2. Each job gets embedded locally (fastembed, no GPU needed) and compared against the matching master resume for cosine similarity, plus one LLM call that scores fit 0-100 and infers H1B sponsorship likelihood from the JD language (or Jobright's own badge, when present).
3. Scored jobs land in Postgres and get synced to a Google Sheet.
4. I review the dashboard, sorted by match score, filterable by category, status, and H1B likelihood.
5. For a job I want to apply to, "Generate Resume" tailors the LaTeX body to that JD, retries if a section got dropped, and compiles it to a PDF via a dedicated LaTeX Docker worker.
6. Cover letter and a short outreach email get generated the same way, with the company address and hiring manager name pulled from the JD via a separate extraction call.
7. The editor page (Monaco) lets me hand-edit the generated LaTeX and recompile before I actually use it.
8. **Scout** is the side door: paste any job URL, or just paste the JD text, and skip straight to tailoring for postings Radar never found.
9. Status updates (applied / interview / offer / rejected) get written back to Postgres and the Sheet.

## Tech stack

- **Backend:** FastAPI, SQLAlchemy (async) + PostgreSQL, Server-Sent Events for live pipeline logs
- **Agents:** LangGraph for the pipeline graph, LiteLLM for model routing (OpenRouter / Gemini / local Ollama)
- **Scraping:** Playwright + BeautifulSoup4
- **Ranking:** ChromaDB + fastembed (`BAAI/bge-small-en-v1.5`, local)
- **Documents:** LaTeX to PDF via a dedicated pdfworker Docker service (xelatex), AWS S3 for storage
- **Tracking:** Google Sheets API
- **Frontend:** Next.js 14, React 18, Tailwind, Radix UI, Monaco Editor, TanStack Table
- **Infra:** docker-compose (postgres, chromadb, pdfworker, backend, frontend)

## Clone and setup

Prerequisites:
- Docker + Docker Compose
- Python 3.12 (only if running the backend outside Docker)
- Node 20 (only if running the frontend outside Docker)

```bash
git clone https://github.com/ShauryaMathur/job-apply.git
cd job-apply
cp .env.example .env
```

Fill in `.env`:

| Variable | What it's for |
|---|---|
| `OPENROUTER_API_KEY` | LLM calls for resume tailoring, ranking, and cover letters are routed through OpenRouter |
| `GEMINI_API_KEY` | Only needed if a task in `config.yaml` is pointed at a `gemini/...` model |
| `OLLAMA_BASE_URL` | Local Ollama endpoint, if a task is routed there |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `S3_BUCKET_NAME` | S3 upload of generated PDFs (optional — without it, PDFs just stay on local disk) |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL` | Postgres connection |
| `GOOGLE_SHEETS_CREDENTIALS_JSON`, `GOOGLE_SPREADSHEET_ID` | Service account JSON (path or inline) and target spreadsheet (optional — sync is skipped if unset) |
| `JOBRIGHT_EMAIL`, `JOBRIGHT_PASSWORD` | Leftover from an abandoned auto-login attempt — Google blocks headless login, so these are unused. Use the cookie steps below instead |
| `LINKEDIN_EMAIL`, `LINKEDIN_PASSWORD` | Not wired up to anything yet |

Drop your own master resumes into `resumes/` — the directory is gitignored, so it's empty after a fresh clone:

```
resumes/backend_master.tex
resumes/fullstack_master.tex
resumes/aiml_master.tex
```

These need `\begin{document}` / `\end{document}` and `\section{...}` headers, since that's what the tailoring code splits on and validates against — see `agents/resume_tailor.py` if you're not starting from the same template.

Also edit `agents/constants.py`: `CANDIDATE_NAME` and `CANDIDATE_INFO` are hardcoded to me and feed the cover letter header and outreach emails.

If you want Jobright as a source (the default, `source: jobright` in `config.yaml`):
1. Log into jobright.ai in Chrome.
2. Open DevTools → Console and run the one-liner documented at the top of `agents/jobright_scraper.py` (copies your session cookies to the clipboard).
3. Run `python scripts/save_cookies.py` and paste when prompted.
4. `docker-compose restart backend`.

Then:

```bash
docker-compose up --build
```

- Frontend: http://localhost:3000
- Backend + API docs: http://localhost:8080/docs
- ChromaDB: http://localhost:8000
- Postgres: localhost:5432

The DB schema is created from `docker/init.sql` on first Postgres startup, plus a couple of `ALTER TABLE IF NOT EXISTS` statements FastAPI runs on its own startup (`backend/main.py`). Alembic is in `requirements.txt` but isn't actually wired up — TODO if the schema keeps growing.

## Folder structure

```
agents/              Pipeline agents: scraper (Jobright + Indeed), ranker, resume tailor, cover letter, orchestrator (LangGraph)
backend/              FastAPI app: config, DB models/schemas, S3 + pdfworker clients
backend/routers/      jobs, applications, pipeline (SSE trigger/logs), tools (manual URL ingest + LaTeX compile)
frontend/app/         Next.js pages: dashboard, Radar (pipeline), Scout (manual ingest), LaTeX editor
frontend/components/  Dashboard tables/stats, LaTeX editor pane, UI primitives
docker/               init.sql (Postgres schema) and the pdfworker Dockerfile (texlive-full + xelatex)
resumes/              Your master LaTeX resumes (gitignored, bring your own)
generated/            Per-job output: tailored .tex/.pdf, cover letter, outreach email (gitignored)
scripts/              save_cookies.py for Jobright session auth
config.yaml           Model routing, search categories/keywords, S3/sheets config
docker-compose.yml    postgres, chromadb, pdfworker, backend, frontend
```

## Example

Trigger a Radar run for just the backend category, 5 jobs:

```bash
curl -X POST http://localhost:8080/api/pipeline/trigger \
  -H "Content-Type: application/json" \
  -d '{"roles": {"backend": {"enabled": true, "count": 5}, "fullstack": {"enabled": false}, "aiml": {"enabled": false}}}'
```

Stream its logs:

```bash
curl http://localhost:8080/api/pipeline/{run_id}/logs
```

Generate a tailored resume for a job already sitting in the DB:

```bash
curl -X POST http://localhost:8080/api/jobs/{job_id}/generate/resume
```

## Limitations and what I would do next

- Jobright and Indeed scraping both depend on page markup I don't control — a layout change on either site breaks the scraper silently until I notice jobs stopped coming in.
- Jobright auth is a pasted cookie, not a real session refresh — it expires and I have to redo the DevTools step.
- No automated tests. Everything's been verified by running the pipeline against real postings, not by a test suite.
- Alembic is listed as a dependency but schema changes are just `ALTER TABLE IF NOT EXISTS` statements run at FastAPI startup — fine for personal use, wouldn't scale to a team.
- `CANDIDATE_NAME` / `CANDIDATE_INFO` in `agents/constants.py` are hardcoded, not pulled from config or a profile table.
- The H1B sponsorship signal is inferred from JD language (and Jobright's own badge, when present) — it's a heuristic, not verified against USCIS data, and I treat it as a hint, not a fact.
- No auth on the API at all. It only ever runs on localhost for me, so that's been fine, but this would need real auth before it touches the open internet.
