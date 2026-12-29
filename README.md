# TrustFill

Enterprise AI Security Questionnaire Auto-Responder. Ingests SOC 2 / ISO
27001 / security policy PDFs, indexes them with hybrid (vector + BM25)
retrieval, and answers uploaded security questionnaires with evidence-backed,
human-reviewable, traceable answers. See `docs/architecture.md` and
`docs/rag-pipeline.md` for the full design.

> **Local port note**: this repo's default local config runs the backend on
> **8001** and the frontend on **3001** (not the usual 8000/3000) because
> those ports were occupied by unrelated processes on the machine this was
> built on. See `docs/deployment.md` to switch back to 8000/3000 on a clean
> machine.

## Requirements

- Python 3.11+
- Node.js 20+
- Docker Desktop (PostgreSQL + pgvector, Redis)
- Ollama (optional but recommended local LLM fallback)
- A Groq API key (optional — primary LLM provider if set)

## 1. Start infrastructure

```bash
docker compose up -d
```

This starts Postgres+pgvector (host port 5433) and Redis (6379). Storage
directories (`backend/storage/{documents,questionnaires,exports,temp}`) are
created automatically on backend startup.

## 2. Backend

```bash
cd backend
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and adjust if needed (a working local `.env` is
already included with this machine's port overrides — see the note above).

Run migrations:

```bash
alembic upgrade head
```

Start the API:

```bash
uvicorn app.main:app --reload --port 8001
```

Start the Celery worker (separate terminal, same venv):

```bash
celery -A app.workers.celery_app worker --loglevel=info --pool=solo
```

(`--pool=solo` is required on Windows; omit it on Linux/macOS.)

API docs: http://localhost:8001/api/docs

## 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Opens on http://localhost:3001 (configured via `-p 3001` in `package.json`).

## 4. Ollama (local LLM fallback)

Install from https://ollama.com, then pull a model:

```bash
ollama pull llama3.2:1b
```

Set `OLLAMA_MODEL` in `backend/.env` to match. Ollama is used automatically
whenever `GROQ_API_KEY` is unset or Groq is unreachable.

## 5. Groq (optional primary LLM provider)

Get a key at https://console.groq.com, then in `backend/.env`:

```env
GROQ_API_KEY=your_key_here
GROQ_MODEL=llama-3.1-8b-instant
```

Never commit this file — `.env` is gitignored.

## 6. Generate sample data (optional)

```bash
python sample_data/generate_sample_data.py
```

Produces `sample_data/sample_security_policy.pdf`,
`sample_data/sample_questionnaire.xlsx`, and `sample_data/eval_dataset.json`
for exercising the full pipeline without needing real documents.

## Tests

```bash
cd backend
pytest                    # everything
pytest -m "not slow"      # skip real-ML-model tests (fast)
pytest -m "not integration"  # skip tests needing live Postgres
```

## Project status

See the final implementation report delivered at the end of the build
session for exactly what was implemented vs. verified in this environment,
and `docs/deployment.md` for the one known environment blocker (Docker
Desktop failed to start on this machine due to a stale internal file
unrelated to this project).
