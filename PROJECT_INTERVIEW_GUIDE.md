# TrustFill — Project Deep-Dive & Interview Preparation Guide

> This document was produced by directly reading the TrustFill codebase (backend Python/FastAPI service, Next.js frontend, Alembic migration, Docker Compose, tests, sample data, and scripts) — not by assumption. Every claim below is either **evidence-based** (with a file/function citation) or explicitly marked **Not clearly identifiable from the codebase**. Metrics in Section 24 are limited to numbers that were actually measured by running the code in this environment.

---

# 1. Project Overview

**Project name:** TrustFill

**One-line description:** An enterprise security-questionnaire auto-responder that ingests compliance PDFs (SOC 2, ISO 27001, InfoSec policies), indexes them for hybrid retrieval, and answers uploaded Excel security questionnaires with evidence-backed, human-reviewable answers.

**Main objective:** Take the manual, repetitive work of answering vendor security questionnaires (hundreds of near-identical questions per RFP/vendor review cycle) and automate the first draft, while never inventing an answer that isn't backed by the organization's own uploaded policy documents.

**Problem being solved:** Enterprises answering security questionnaires today either pay analysts to manually search policy PDFs for each question, or risk copy-pasting stale/incorrect answers. TrustFill grounds every answer in retrieved evidence and explicitly declines (`REQUIRES_HUMAN_REVIEW`) rather than hallucinate when evidence is missing.

**Target users:** Security/compliance/GRC teams at a company that needs to respond to vendor security questionnaires, backed by their own internal policy documentation.

**Main features (verified in code):**
- PDF policy upload and ingestion → `backend/app/api/routes/documents.py`, `backend/app/services/document_service.py`
- Questionnaire (.xlsx) upload and asynchronous processing → `backend/app/api/routes/questionnaires.py`, `backend/app/workers/tasks.py`
- Hybrid retrieval (dense vector + BM25 keyword) fused with Reciprocal Rank Fusion → `backend/app/rag/`
- Cross-encoder reranking → `backend/app/ml/reranker_model.py`
- LLM answer generation with a strict JSON contract and a zero-hallucination system prompt → `backend/app/ml/llm/`, `backend/app/services/llm_service.py`
- Application-level confidence scoring and automatic human-review routing → `backend/app/services/llm_service.py`
- Live job progress via Server-Sent Events → `backend/app/api/routes/jobs.py` (`/jobs/{job_id}/events`), `frontend/hooks/useJobEvents.ts`
- A two-panel human review UI (question/answer vs. source evidence) with approve/edit/reject → `frontend/app/(shell)/review/[jobId]/page.tsx`
- Excel export of final answers → `backend/app/services/excel_service.py`, `backend/app/api/routes/export.py`
- Multi-tenant data isolation by organization → `app.core.security.get_org_context`, filtered in every retrieval query

**Why the project is technically interesting:** It's a real, non-trivial Retrieval-Augmented Generation (RAG) system — not a single vector-search call to an LLM. It combines two independent retrieval signals (semantic + lexical), fuses them with a specific ranking algorithm (RRF), re-scores the fused set with a second, more expensive model (a cross-encoder), and only then calls an LLM — with a strict output contract and an explicit "I don't know" pathway. It's also a genuine distributed system: a web API, a database with a vector extension, a message broker, and a background worker, all coordinating through row-level idempotency and pub/sub progress events.

**Overall architecture:** A three-tier system — Next.js frontend, FastAPI backend, PostgreSQL+pgvector database — plus a Celery worker pool that does the actual ML work (embedding, retrieval, reranking, generation) asynchronously, coordinated through Redis (as both a Celery broker and a Pub/Sub channel for live progress).

**Major technologies:** Python 3.12, FastAPI, SQLAlchemy 2.0 (async), Alembic, PostgreSQL 16 + pgvector, Celery, Redis, PyMuPDF, pandas/openpyxl, SentenceTransformers (BGE-M3 + a cross-encoder), Groq/Ollama LLMs, Next.js 16 (App Router), TypeScript, Tailwind CSS 4, shadcn/ui (on `@base-ui/react`), Docker Compose.

## Simple end-to-end explanation

```
User (browser)
   ↓
Next.js frontend  (app/(shell)/*, lib/api.ts)
   ↓  REST (fetch) + SSE (EventSource)
FastAPI backend   (app/api/routes/*)
   ↓                              ↓
PostgreSQL + pgvector       Redis (Celery broker + Pub/Sub)
(app/models/*)                    ↓
                             Celery worker (app/workers/tasks.py)
                                   ↓
                    BGE-M3 embeddings → pgvector search
                    BM25 over Postgres full-text candidates
                    Reciprocal Rank Fusion (k=60)
                    Cross-encoder reranking
                    Groq or Ollama LLM (strict JSON)
                                   ↓
                    JobResult row written back to PostgreSQL
                                   ↓
                    Progress published to Redis Pub/Sub
                                   ↓
                    SSE stream → frontend live progress bar
```

---

# 2. Executive Summary

*(A 1–2 minute spoken answer to "Tell me about this project.")*

"TrustFill is a full-stack RAG application I built to automate answering enterprise security questionnaires — the kind of hundred-question Excel spreadsheets vendors send each other during security reviews. A company uploads its policy documents — SOC 2 reports, ISO 27001 docs, incident response plans — and the system extracts the text with PyMuPDF, splits it into roughly 500-token chunks with token-based overlap, and embeds each chunk with BGE-M3, a 1024-dimensional multilingual embedding model, storing the vectors in PostgreSQL using the pgvector extension with an HNSW index.

When someone uploads a questionnaire, I don't process it inside the web request — I create a job row and hand it off to a Celery worker over Redis, so the upload returns immediately and the actual work happens asynchronously. For every question, the worker does hybrid retrieval: a dense vector search against pgvector, and a BM25 keyword search — I specifically implemented real Okapi BM25 in the application layer using the `rank_bm25` library, because Postgres's built-in `ts_rank` is not actually BM25 and I didn't want to misrepresent that. Those two ranked lists get fused with Reciprocal Rank Fusion at k=60, and the top 15 fused candidates get re-scored by a cross-encoder model, which is a slower but much more accurate relevance model that looks at the question and each candidate together instead of independently.

The top handful of reranked chunks become the context for an LLM call — Groq if an API key is configured, otherwise a local Ollama model as a fallback — and I enforce a strict JSON schema on the output with Pydantic, with a system prompt that explicitly forbids the model from using outside knowledge and requires it to say `REQUIRES_HUMAN_REVIEW` if the evidence doesn't support an answer. On top of the model's own confidence, I compute an application-level confidence score that blends the reranker's score, agreement between the two retrieval methods, evidence coverage, and the LLM's self-reported confidence — because I didn't want to just trust whatever number the LLM reports.

Every result lands in a two-panel review dashboard built in Next.js, where a human sees the AI's answer next to the actual retrieved evidence — page number and all — and can approve, edit, or reject it before the final Excel export. The whole processing job streams live progress to the frontend over Server-Sent Events, backed by Redis Pub/Sub.

The main technical challenges were: getting the retrieval genuinely hybrid rather than vector-search-with-a-BM25-label; making sure a crashed Celery worker doesn't duplicate results, which I solved with a `UNIQUE(job_id, row_number)` constraint and a skip-already-processed check; and — this one surprised me — getting psycopg's async driver to work at all on Windows, because it's fundamentally incompatible with Windows' default event loop and needed an explicit event loop policy override. I also hit and fixed a real compatibility break where a newer `transformers` version refused to load BGE-M3's checkpoint format under an older, vulnerable `torch`, which I resolved by upgrading torch rather than working around it.

I did verify this end-to-end against a live Dockerized PostgreSQL and Redis: all 45 automated tests pass, including ones that only run against a live database, and I ran a small retrieval evaluation harness I built that scored 100% Recall@5 on the project's own sample question set — though I'd call that a smoke test on 8 questions, not a benchmark result."

---

# 3. Complete Tech Stack

## Languages

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| Python 3.12 | Language | Entire `backend/` | FastAPI, SQLAlchemy, and the ML ecosystem (SentenceTransformers, PyTorch) are all Python-first | async/await, type hints, dataclasses |
| TypeScript | Language | Entire `frontend/` (`.tsx`/`.ts` files) | Type safety across the API client (`lib/api.ts`) and React components | interfaces, generics, strict mode (`tsconfig.json`) |
| SQL | Language | Raw queries in `app/rag/vector_retriever.py`, `app/rag/keyword_retriever.py`; DDL in `alembic/versions/0001_initial_schema.py` | Vector similarity search and full-text search need hand-written SQL — the ORM doesn't expose pgvector's `<=>` operator or `websearch_to_tsquery` naturally | parameterized queries via SQLAlchemy `text()` |
| Bash/PowerShell | Scripting | `docker-compose.yml` healthchecks, README instructions | Cross-platform dev instructions | N/A |

*C/C++, Java, Go, Rust: not present anywhere in this codebase.*

## Frontend

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| Next.js 16.3.1 (App Router) | Framework | `frontend/app/` | File-based routing, built-in TypeScript/Tailwind scaffolding, React Server/Client Component model | route groups (`(shell)`), dynamic routes (`[id]`, `[jobId]`), client components (`"use client"`) |
| React 19.2.8 | UI library | Every component | Component model, hooks | `useState`, `useEffect`, `useMemo`, `useCallback`, custom hooks |
| Tailwind CSS 4 | Styling | `app/globals.css` + utility classes everywhere | Utility-first styling, fast iteration, integrates with shadcn/ui's theming | CSS-in-markup, `@theme inline` (v4's CSS-based config) |
| shadcn/ui | Component library | `frontend/components/ui/*.tsx` (button, card, table, tabs, select, dialog, etc.) | Copy-into-repo components (not an npm black box) built on accessible primitives, themeable via CSS variables | this project's shadcn version is built on **`@base-ui/react`**, not Radix — its polymorphic prop is `render`, not `asChild` (a real gotcha hit during development, see Section 22) |
| `lucide-react` | Icon library | Sidebar, buttons, status indicators | Consistent icon set matching shadcn's design language | tree-shakeable icon components |
| `sonner` | Toast notifications | `components/ui/sonner.tsx`, used via `toast.success/error` in upload and review pages | Lightweight toast UI for async action feedback | imperative toast API |
| `next-themes` | Theming | Installed by shadcn init | Dark/light mode plumbing | Not clearly identifiable from the codebase whether a theme toggle UI actually exists — the dependency is present but no toggle component was found |
| `class-variance-authority`, `clsx`, `tailwind-merge` | Styling utilities | `components/ui/button.tsx` (`cva`), `lib/utils.ts` (`cn` helper) | Type-safe variant styling and conditional class merging | the `cn()` utility pattern used throughout |
| State management | — | React `useState`/`useEffect` only | No Redux/Zustand/Context store; each page manages its own local state | see Section 6, no global client store exists |
| Forms | — | Plain controlled `<input>`/`<textarea>` with `onChange` | No React Hook Form / Formik | login form, review-answer edit box |

## Backend

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| FastAPI 0.115.6 | Web framework | `app/main.py`, all of `app/api/routes/` | Native async support, automatic OpenAPI docs (`/api/docs`), Pydantic-based validation | dependency injection (`Depends`), lifespan context manager, `APIRouter` |
| Pydantic 2.10.4 | Data validation | `app/schemas/*.py`, `app/core/config.py` (via `pydantic-settings`) | Request/response validation and, critically, validating the *LLM's own JSON output* (`app/schemas/llm.py::LLMAnswer`) | `model_validate`, `field_validator`, `ConfigDict(from_attributes=True)` |
| SQLAlchemy 2.0.36 (async) | ORM | `app/models/*.py`, `app/core/database.py` | Modern `Mapped`/`mapped_column` typed ORM style, async session support | `AsyncSession`, `async_sessionmaker`, declarative `Base` |
| Alembic 1.14.0 | Migrations | `backend/alembic/` | Versioned schema management, needed to create the `vector` extension and HNSW/GIN indexes that the ORM can't auto-generate | `op.execute()` for raw DDL, `op.create_index()` |
| psycopg 3.2.3 (binary) | DB driver | Configured in `app/core/database.py` | Async-capable, modern PostgreSQL driver | `postgresql+psycopg_async://` dialect string; **hit a real Windows event-loop incompatibility**, see Section 22 |
| Uvicorn 0.34.0 | ASGI server | Runs `app.main:app` | Standard FastAPI ASGI server | `--reload` for dev |
| python-multipart | Middleware | Implicit dependency for `UploadFile` handling | Required by FastAPI/Starlette to parse `multipart/form-data` uploads | used in `documents.py`/`questionnaires.py` upload endpoints |
| structlog 24.4.0 | Logging | `app/core/logging.py` | Structured (JSON) logs with automatic secret redaction | custom `_redact_sensitive` processor, `contextvars.merge_contextvars` |
| Background workers | — | See "Infrastructure" below (Celery) | | |

## Databases

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| PostgreSQL 16 | Primary datastore | `docker-compose.yml` (`pgvector/pgvector:pg16` image) | Relational integrity (foreign keys, unique constraints) plus vector search in one system — avoids running a separate vector database | ACID transactions, foreign keys with `ondelete="CASCADE"` |
| pgvector (extension v0.8.6 verified live; Python binding `pgvector==0.3.6`) | Vector search | `document_chunks.embedding VECTOR(1024)`, HNSW index | Stores and indexes the BGE-M3 embeddings directly next to the relational data | `<=>` cosine-distance operator, `vector_cosine_ops`, HNSW (Hierarchical Navigable Small World) index |
| PostgreSQL full-text search (`pg_trgm`, `to_tsvector`/`websearch_to_tsquery`) | Keyword candidate retrieval | `app/rag/keyword_retriever.py` | Efficient candidate narrowing before real BM25 is computed in Python | GIN index (`document_chunks_content_fts_idx`) |
| Redis 7 (`redis:7-alpine`) | Broker + Pub/Sub | `docker-compose.yml`, `app/workers/celery_app.py`, `app/services/job_service.py` | Celery's message broker/result backend, and the Pub/Sub channel that powers SSE progress | **Not used as a cache** — see Section 14 |

## Infrastructure

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| Docker / Docker Compose | Containerization | `docker-compose.yml`, `backend/Dockerfile` | Reproducible local Postgres+pgvector and Redis without installing them natively | named volumes (`trustfill_postgres_data`), healthchecks |
| Celery 5.4.0 | Task queue | `app/workers/celery_app.py`, `app/workers/tasks.py` | Runs the slow, ML-heavy ingestion and questionnaire-processing work outside the HTTP request/response cycle | `@celery_app.task`, `task_acks_late=True`, `worker_prefetch_multiplier=1` (see Section 13) |
| Redis Pub/Sub | Event delivery | `app/services/job_service.py::publish_progress_sync` / `subscribe_progress` | Delivers live job-progress events from the (sync) Celery worker to the (async) FastAPI SSE endpoint | channel naming: `trustfill:job:{job_id}` |

*Kafka, BullMQ, Redis Streams, cron jobs: **not present**. There is exactly one queue mechanism (Celery/Redis) and one pub/sub mechanism (Redis Pub/Sub), no scheduled/cron tasks.*

## AI/ML

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| `BAAI/bge-m3` | Embedding model | `app/ml/embedding_model.py` | A strong open multilingual embedding model, 1024-dim output, runs locally (no API cost, no data leaving the machine) | `SentenceTransformer`, `normalize_embeddings=True`, singleton loaded once per process |
| `cross-encoder/ms-marco-MiniLM-L-6-v2` | Reranker | `app/ml/reranker_model.py` | Cross-encoders score a (query, document) pair jointly and are much more accurate than embedding cosine similarity for final ranking, at the cost of not being able to pre-index — hence "retrieve broad, then rerank a small set" | `CrossEncoder.predict()`, logit-style scores (verified real example: 6.52 vs. −11.37) |
| Groq (`groq` SDK 0.13.1) | LLM provider (primary) | `app/ml/llm/groq_provider.py` | Fast hosted inference for Llama-family models; used first when `GROQ_API_KEY` is set | `AsyncGroq`, `response_format={"type": "json_object"}`, `tenacity` retry on `APIConnectionError` |
| Ollama | LLM provider (fallback) | `app/ml/llm/ollama_provider.py` | Free, fully local LLM inference — the system remains usable with zero paid API cost | `/api/chat` REST endpoint, `format: "json"` |
| RAG (Retrieval-Augmented Generation) | Architecture pattern | `app/rag/pipeline.py` | Grounds LLM answers in retrieved evidence instead of the model's parametric knowledge | see Section 12 |
| Hybrid search | Retrieval strategy | `app/services/retrieval_service.py` | Combines semantic (vector) and lexical (BM25) retrieval, which catch different kinds of relevant matches | fused via RRF |
| BM25 (Okapi, via `rank_bm25`) | Keyword ranking algorithm | `app/rag/bm25.py` | The actual, standard BM25 scoring formula — deliberately not conflated with Postgres's `ts_rank` | term frequency, inverse document frequency, document-length normalization |
| Reciprocal Rank Fusion (RRF) | Rank fusion algorithm | `app/rag/rrf.py` | A simple, robust way to combine two independently-scored rankings without needing to calibrate their score scales against each other | `RRF(d) = 1/(k+rank_vector(d)) + 1/(k+rank_bm25(d))`, k=60 |
| Structured outputs / schemas | LLM output contract | `app/schemas/llm.py::LLMAnswer`, `app/services/llm_service.py::_extract_json` | Forces the LLM to return exactly `{answer, confidence_score, source_clause}`; anything else is treated as an invalid generation | Pydantic validation, JSON-fence stripping, one retry with a correction prompt |
| Guardrails / grounding | Anti-hallucination | `app/ml/llm/base.py::ZERO_HALLUCINATION_SYSTEM_PROMPT` | Explicit system-prompt instructions forbidding outside knowledge, plus a `REQUIRES_HUMAN_REVIEW` escape hatch | prompt-level guardrail (not a separate guardrail library/model) |
| Custom evaluation harness | Evaluation | `backend/scripts/run_rag_eval.py`, `sample_data/eval_dataset.json` | Measures Recall@5/@10, Reranker Recall@3, Answer Support Rate, and Human Review Rate against a small hand-built question set | **hand-rolled, not RAGAS or any third-party eval framework** — RAGAS is not a dependency anywhere in `requirements.txt` |
| `tiktoken` | Tokenizer | `app/services/document_service.py` (chunking) | Token-accurate (not character-accurate) chunk sizing (`cl100k_base` encoding) | sliding-window token chunking with overlap |
| PyTorch 2.6.0 / `accelerate` 1.2.1 | ML runtime | Backing both SentenceTransformers models | CPU (or CUDA if available) tensor execution; `low_cpu_mem_usage=True` was added specifically to cope with this environment's limited RAM | device auto-detection (`torch.cuda.is_available()`) |

*Agents, tool-calling, LangGraph, vector databases other than pgvector (Pinecone/Weaviate/Chroma), prompt-caching, and token-usage tracking: **not present**. This is a single-shot retrieve-then-generate pipeline per question, not an agent loop.*

## Authentication/Security

| Technology | Category | Where Used | Why Used | Important Concepts |
|---|---|---|---|---|
| Header-based dev identity | Auth (development-only) | `app/core/security.py::get_org_context` | Explicitly documented as a placeholder: resolves `X-Dev-User-Email` to an auto-provisioned `(Organization, User)` pair | `OrgContext` dataclass carrying `organization_id` |
| Multi-tenant row filtering | Authorization / isolation | Every query in `app/rag/vector_retriever.py`, `keyword_retriever.py`, and every route in `app/api/routes/*` | Prevents cross-tenant data access without needing separate schemas/databases per tenant | `WHERE organization_id = :org_id` on every read |
| CORS | Web security | `app/main.py` (`CORSMiddleware`) | Restricts which frontend origins can call the API | `allow_origins=settings.cors_origin_list` |
| Filename sanitization | Path traversal prevention | `app/core/security.py::safe_filename` | Strips directory components and disallowed characters before writing an uploaded file to disk | regex allowlist `[^A-Za-z0-9._-]+` |
| Path resolution check | Path traversal prevention | `app/api/routes/documents.py::upload_document` | Confirms the resolved destination path is actually inside the documents directory before writing | `Path.resolve()` + `.parents` check |
| File-type validation | Upload security | `documents.py` (extension + MIME + magic-byte `%PDF-` check), `questionnaires.py` (extension check) | Rejects non-PDF/non-xlsx uploads and files with a spoofed extension but wrong content | magic-number sniffing |
| Secret redaction in logs | Security | `app/core/logging.py::_redact_sensitive` | Never writes API keys/passwords/tokens to logs, even if a caller accidentally logs a dict containing them | processor pipeline in `structlog.configure` |
| Parameterized SQL | SQL injection prevention | All raw SQL in `app/rag/*.py` | Every raw query uses SQLAlchemy `text()` with bound `:params`, never string interpolation | prevents SQL injection by construction |

*JWT, OAuth, HMAC, password hashing, RBAC roles, session cookies, encryption-at-rest configuration, CSRF tokens: **not present**. This is explicitly a development auth layer — see the docstring in `app/core/security.py` itself, which states real auth "can be substituted later without touching route logic."*

## External Services

| Technology | Category | Where Used | Why Used |
|---|---|---|---|
| Groq API | External LLM inference | `app/ml/llm/groq_provider.py` | Optional (requires a user-supplied `GROQ_API_KEY`); the system runs without it via Ollama |
| Hugging Face Hub | Model weight distribution | Implicit, via `sentence-transformers`/`transformers` downloading `BAAI/bge-m3` and the cross-encoder on first use | Standard model distribution channel, cached locally after first download |

*Firebase, Supabase (though the schema is documented as Supabase-compatible in `docs/database.md`, no live Supabase connection was ever configured or used), Cloudinary, SendGrid, Pinecone, GitHub Actions/API integration: **not present**.*

## Developer Tools

| Technology | Category | Where Used | Why Used |
|---|---|---|---|
| Git | Version control | `frontend/.git/` exists (auto-created by `create-next-app`, one commit: "Initial commit from Create Next App") | **Not clearly identifiable** whether the top-level `trustfill/` project itself is under version control — no `.git` directory exists at the project root |
| pytest 8.3.4 + pytest-asyncio 0.25.0 + pytest-cov | Testing | `backend/tests/` (11 files, 45 tests) | See Section 19 |
| ESLint 9 (`eslint-config-next`) | Linting | `frontend/eslint.config.mjs` | Verified clean (`npx eslint .` → 0 problems after fixes made during development) |
| TypeScript compiler | Type checking | `frontend/tsconfig.json` (`strict: true`) | Verified clean (`npx tsc --noEmit` → 0 errors) |
| npm | Package manager (frontend) | `frontend/package-lock.json` | Standard Node package management |
| pip + `venv` | Package manager (backend) | `backend/requirements.txt`, `.venv/` | Standard Python dependency management |

*CI/CD (GitHub Actions, etc.): **not present** — no `.github/workflows` or other CI config file exists in the repository.*

---

# 4. Architecture

## Frontend architecture

Next.js **App Router** with a route group: `frontend/app/(shell)/` wraps every authenticated page (`dashboard`, `documents`, `questionnaires`, `jobs`, `review`) in a shared `ShellLayout` (`app/(shell)/layout.tsx`) that renders a persistent `Sidebar` + `Topbar`. `/login` sits **outside** the group, so it renders full-page without the dashboard chrome. Every page is a Client Component (`"use client"`) that fetches its own data via `lib/api.ts` in a `useEffect` — there is no server-side data fetching (no `async` Server Components doing `fetch` at render time), which sidesteps Next.js 16's async-`params` breaking change entirely (route params are read via the `useParams()` hook instead of an awaited `params` prop).

## Backend architecture

A layered FastAPI application:
- **`app/api/routes/`** — HTTP-only concerns: request parsing, calling services, shaping responses. Contains no business logic itself.
- **`app/services/`** — orchestration layer (document ingestion, embedding, retrieval fusion, reranking, LLM generation + confidence, Excel I/O, job progress pub/sub).
- **`app/rag/`** — the actual retrieval *algorithms* (vector search, keyword search, BM25 scoring, RRF, reranker wrapper, pipeline orchestrator).
- **`app/ml/`** — model wrappers that own the actual PyTorch/SentenceTransformers/LLM-client objects, as process-level singletons.
- **`app/models/`** — SQLAlchemy ORM models.
- **`app/schemas/`** — Pydantic contracts (both API I/O and the LLM's own output schema).
- **`app/workers/`** — Celery app configuration and the two background tasks.
- **`app/core/`** — config, database engine/session, logging, dev-auth.

This is a deliberate separation: `app/rag` never imports FastAPI, and `app/ml` never imports SQLAlchemy — the algorithm layer and the model layer are independently testable, which is exactly how `backend/tests/test_rrf.py`, `test_bm25.py`, `test_embedding_model.py`, and `test_reranker_model.py` are able to test them without a database.

## Database architecture

Single PostgreSQL 16 instance (via Docker) with the `vector` and `pg_trgm` extensions enabled. Six tables (Section 8) in a single shared schema — multi-tenancy is achieved through an `organization_id` discriminator column, not separate schemas or databases per tenant.

## Async processing / event-driven components

Two Celery tasks (`app/workers/tasks.py`):
- `ingest_document(document_id)` — triggered from `POST /api/documents/upload`.
- `process_questionnaire(job_id)` — triggered from `POST /api/questionnaires/upload`.

Both run `asyncio.run(...)` inside a synchronous Celery task body to reuse the same async SQLAlchemy session machinery as the FastAPI app. Progress is pushed out via Redis Pub/Sub after every processed row (`publish_progress_sync`), and consumed by a FastAPI `StreamingResponse` (`GET /api/jobs/{job_id}/events`) that the frontend reads with the browser's native `EventSource`.

## AI/ML pipeline

See Section 11 for the full stage-by-stage breakdown.

## Authentication architecture

See Section 15/16 — a single dependency, `get_org_context`, resolves every request to an `OrgContext`, and every route depends on it.

## External services

Groq (optional, API-key gated) and the Hugging Face Hub (model weight downloads, cached locally after first use).

## Architecture diagram

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser]
    end

    subgraph Frontend["Next.js Frontend (port 3001)"]
        Pages["app/(shell)/* pages"]
        ApiClient["lib/api.ts"]
        SSEHook["hooks/useJobEvents.ts (EventSource)"]
    end

    subgraph Backend["FastAPI Backend (port 8001)"]
        Routes["app/api/routes/*"]
        Services["app/services/*"]
        Rag["app/rag/*"]
        Ml["app/ml/* (BGE-M3, Cross-Encoder, LLM providers)"]
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL 16 + pgvector\n6 tables, HNSW + GIN indexes")]
        Redis[("Redis 7\nCelery broker + Pub/Sub")]
    end

    subgraph Worker["Celery Worker"]
        Tasks["app/workers/tasks.py\ningest_document / process_questionnaire"]
    end

    subgraph External["External / Local Model Services"]
        Groq["Groq API (optional)"]
        Ollama["Ollama (local, llama3.2:1b)"]
        HF["Hugging Face Hub\n(model weight download)"]
    end

    Browser --> Pages
    Pages --> ApiClient
    Pages --> SSEHook
    ApiClient -- "REST (fetch)" --> Routes
    SSEHook -- "GET /jobs/{id}/events (SSE)" --> Routes
    Routes --> Services
    Services --> Rag
    Services --> Ml
    Routes --> PG
    Services --> PG
    Routes -- "task.delay(...)" --> Redis
    Redis --> Tasks
    Tasks --> PG
    Tasks -- "publish_progress_sync" --> Redis
    Redis -- "Pub/Sub" --> Routes
    Ml --> Groq
    Ml --> Ollama
    Ml -. "first-run download" .-> HF
```

---

# 5. Folder & File Structure

```text
trustfill/
├── backend/
│   ├── app/
│   │   ├── api/routes/       # HTTP layer: health, dashboard, documents, questionnaires, jobs, results, export
│   │   ├── core/             # config.py, database.py, logging.py, security.py
│   │   ├── ml/                # embedding_model.py, reranker_model.py, llm/ (base, groq, ollama, factory)
│   │   ├── models/            # SQLAlchemy models: organization, user, document, job
│   │   ├── rag/                # vector_retriever, keyword_retriever, bm25, rrf, reranker, pipeline
│   │   ├── schemas/            # Pydantic I/O contracts: document, job, llm
│   │   ├── services/           # document_service, embedding_service, excel_service, job_service, llm_service, reranking_service, retrieval_service
│   │   ├── workers/            # celery_app.py, tasks.py
│   │   └── main.py             # FastAPI app + router registration + CORS + lifespan
│   ├── alembic/                # env.py, script.py.mako, versions/0001_initial_schema.py
│   ├── scripts/
│   │   └── run_rag_eval.py     # standalone RAG evaluation harness
│   ├── tests/                  # 11 test files, 45 tests total
│   ├── storage/                # documents/, questionnaires/, exports/, temp/ (auto-created at startup)
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── .env / .env.example
│   └── pytest.ini
├── frontend/
│   ├── app/
│   │   ├── (shell)/            # route group: dashboard, documents(+upload), questionnaires(+upload), jobs(+[id]), review/[jobId]
│   │   ├── login/
│   │   ├── layout.tsx           # root layout: fonts + Toaster
│   │   └── page.tsx              # redirects "/" → "/dashboard"
│   ├── components/
│   │   ├── ui/                   # shadcn/ui primitives (button, card, table, tabs, select, dialog, ...)
│   │   ├── layout/                # sidebar.tsx, topbar.tsx
│   │   ├── confidence-badge.tsx
│   │   └── status-pill.tsx
│   ├── hooks/useJobEvents.ts
│   ├── lib/api.ts, lib/utils.ts
│   ├── types/index.ts
│   └── package.json
├── sample_data/
│   ├── generate_sample_data.py   # generates the PDF/xlsx/eval_dataset.json below
│   ├── sample_security_policy.pdf
│   ├── sample_questionnaire.xlsx
│   └── eval_dataset.json
├── docs/                          # architecture.md, rag-pipeline.md, database.md, deployment.md
├── docker-compose.yml             # postgres (pgvector/pgvector:pg16), redis (7-alpine)
└── README.md
```

## Important files explained

| File | What it does |
|---|---|
| `backend/app/core/database.py` | Creates the async SQLAlchemy engine; **also contains the Windows event-loop-policy fix** (see Section 22) — arguably the single most consequential 6 lines in the backend, since without it no async DB call works on Windows. |
| `backend/app/rag/pipeline.py::run_retrieval` | The single function that runs the entire retrieval side of the RAG pipeline for one question and returns both the selected evidence and full trace data. |
| `backend/app/services/llm_service.py::generate_answer` | The single function that owns the entire "try Groq, fall back to Ollama, validate JSON, retry once, apply confidence" flow. |
| `backend/app/workers/tasks.py::_process_questionnaire_async` | The full per-row orchestration for a questionnaire job: idempotency check, retrieval, generation, persistence, progress publish. |
| `backend/alembic/versions/0001_initial_schema.py` | The only migration; hand-written (not autogenerated) specifically so the HNSW index, GIN index, and `CREATE EXTENSION vector` statements are correct — the ORM can't produce these itself. |
| `frontend/lib/api.ts` | The single place every HTTP call to the backend is made from — no component calls `fetch` directly against the backend elsewhere. |
| `frontend/app/(shell)/review/[jobId]/page.tsx` | The most complex frontend page: filtering, sorting, per-row evidence fetching, and the approve/edit/reject actions. |

---

# 6. End-to-End Application Flow

## Flow A: Uploading and indexing a policy PDF

1. User drags a PDF onto `frontend/app/(shell)/documents/upload/page.tsx`, which calls `api.uploadDocument(file)` (`frontend/lib/api.ts`).
2. `POST /api/documents/upload` is handled by `upload_document()` in `backend/app/api/routes/documents.py`.
3. Validation, in order: filename sanitized by `safe_filename()`; extension must be `.pdf`; `Content-Type` must be `application/pdf`; file must be non-empty; size must be ≤ `MAX_UPLOAD_SIZE_MB` (25MB default); the first bytes must be the PDF magic number `%PDF-`.
4. The file is written to `settings.documents_dir / f"{document_id}_{filename}"`, after confirming the resolved path is actually inside `documents_dir` (path-traversal guard).
5. A `Document` row is inserted with `status=PENDING` (`app/models/document.py::DocumentStatus`).
6. `ingest_document_task.delay(str(document.id))` enqueues the Celery task and the HTTP response returns immediately (`201 Created` with the `Document` row).
7. The Celery worker picks up the task (`app/workers/tasks.py::ingest_document_task` → `_ingest_document_async`), loads the `Document`, and calls `ingest_document()` in `app/services/document_service.py`.
8. `extract_pages()` opens the PDF with PyMuPDF (`fitz.open`) and extracts text **per page** (never one blob for the whole document).
9. Each page's text is split by `chunk_page_text()` into ~500-token chunks (`tiktoken` `cl100k_base`) with ~75-token overlap.
10. All chunk texts for the whole document are embedded in one batch call: `embed_texts()` → `EmbeddingModel.encode()` (BGE-M3, batch size 16, normalized).
11. One `DocumentChunk` row per chunk is inserted, carrying its `embedding VECTOR(1024)`, `page_number`, `chunk_index`, `token_count`.
12. `Document.status` is set to `COMPLETED` (or `FAILED` with an `error_message` if the PDF was corrupted/empty/had no extractable text).
13. The frontend's documents list page polls `GET /api/documents` (no live push for document ingestion — only questionnaire jobs get SSE).

## Flow B: Uploading and processing a questionnaire

1. User uploads an `.xlsx` on `frontend/app/(shell)/questionnaires/upload/page.tsx` → `api.uploadQuestionnaire(file)`.
2. `POST /api/questionnaires/upload` (`questionnaires.py::upload_questionnaire`): filename/extension/size validated; file written to `questionnaires_dir`.
3. `parse_questionnaire()` (`excel_service.py`) reads the workbook with pandas and calls `detect_question_column()`, which matches column headers (case-insensitively) against a candidate list (`question`, `questions`, `security question`, `control`, `requirement`, `description`). Ambiguous or missing matches raise `AmbiguousQuestionColumnError` → the upload is rejected with `400` **before** a job is even created.
4. A `Job` row is inserted (`status=PENDING`, `total_rows=len(df)`, `question_column` stored for reuse).
5. `process_questionnaire.delay(str(job.id))` enqueues the task; the response returns immediately.
6. The Celery worker runs `_process_questionnaire_async()`:
   a. Loads the `Job`; if already `COMPLETED`, returns immediately (idempotency short-circuit).
   b. Re-parses the workbook (or trusts the stored `question_column`), sets `total_rows`, `status=PROCESSING`, `started_at`.
   c. Computes `already_done` = the set of `row_number`s that already have a `JobResult` (crash-resume support).
   d. Publishes an initial progress event.
   e. Iterates every row with `df.iterrows()`. For each row not already done: checks `job.status == CANCELLED` and stops if so; skips blank questions; otherwise calls `run_retrieval()` then `generate_answer()` then `apply_human_review_gate()`, builds a `JobResult` with a full `debug_trace`, and commits it. An `IntegrityError` (duplicate row_number, e.g. a race with another worker) is caught and the row is skipped, not fatal. Any other exception writes a fallback `REQUIRES_HUMAN_REVIEW` result instead of crashing the whole job.
   f. After every row, updates `processed_rows`/`failed_rows`/`progress_percentage` and re-publishes progress.
   g. Marks the job `COMPLETED` and publishes a final progress event.
7. The frontend's `frontend/app/(shell)/jobs/[id]/page.tsx` opens an `EventSource` to `GET /api/jobs/{job_id}/events` (only while `status === PROCESSING`) via `useJobEvents()`, and updates the progress bar live as events arrive.

## Flow C: One question through the RAG pipeline (the core of Flow B, step 6.e)

1. `run_retrieval(db, organization_id, question)` (`app/rag/pipeline.py`).
2. `retrieve_fused_candidates()` (`app/services/retrieval_service.py`):
   a. `embed_query(question)` → BGE-M3 encodes the question to a 1024-dim vector.
   b. `VectorRetriever.retrieve()` runs `ORDER BY embedding <=> :embedding LIMIT 30`, filtered by `organization_id`, returning each candidate with a 1-based `vector_rank`.
   c. `KeywordRetriever.retrieve()` runs a Postgres full-text query (`websearch_to_tsquery`, falling back to `plainto_tsquery` if that matches nothing) to get up to ~120 candidates, then calls `score_candidates()` (`app/rag/bm25.py`), which tokenizes and scores them with real `BM25Okapi`, attaching `bm25_score`/`bm25_rank`.
   d. `reciprocal_rank_fusion(vector_candidates, bm25_candidates, k=60, top_k=15)` merges both ranked lists by chunk id, computing `RRF(d) = 1/(60+vector_rank) + 1/(60+bm25_rank)` (using only whichever term(s) exist for a given chunk), and returns the top 15.
3. `rerank()` (`app/services/reranking_service.py`) calls the actual cross-encoder model on all 15 `(question, chunk_text)` pairs and keeps the top `rerank_top_k` (default 5).
4. Two extra signals are computed: `agreement_score` (overlap between the vector and BM25 top-5 sets) and `evidence_availability` (selected count / target count).
5. `generate_answer(question, selected_chunks, retrieval_signals)` (`app/services/llm_service.py`):
   a. If `selected_chunks` is empty, immediately returns `REQUIRES_HUMAN_REVIEW` — **no LLM call is even made**.
   b. Otherwise tries providers in priority order (Groq if configured, then Ollama). For each: calls `provider.generate()`, parses/validates the JSON (`_extract_json` + `LLMAnswer.model_validate`); on failure, retries once with a correction prompt appended; if still invalid, returns `REQUIRES_HUMAN_REVIEW`.
   c. If the LLM itself returned the `REQUIRES_HUMAN_REVIEW` sentinel, that's honored directly.
   d. Otherwise computes `final_confidence` via the 4-signal weighted formula (Section 10) and returns an `AI_GENERATED` result.
6. `apply_human_review_gate()` downgrades the result to `REQUIRES_HUMAN_REVIEW` if `final_confidence < 0.55`, while **preserving the AI's answer text** for the reviewer's reference.

## Flow D: Human review and export

1. Reviewer opens `frontend/app/(shell)/review/[jobId]/page.tsx`, which fetches `GET /api/jobs/{job_id}/results`.
2. Selecting a row triggers a `useEffect` keyed on the selected result: fetches each `source_chunk_ids[i]` via `GET /api/documents/{document_id}/chunks/{chunk_id}` (`documents.py::get_document_chunk`) to render the actual evidence text + page number in the right-hand panel.
3. **Approve** → `POST /api/results/{id}/approve` sets `review_status=APPROVED`.
4. **Edit** → `PATCH /api/results/{id}` with `human_answer` sets `review_status=EDITED`.
5. **Reject** → `POST /api/results/{id}/reject` sets `review_status=REQUIRES_HUMAN_REVIEW`.
6. **Export** → `GET /api/jobs/{job_id}/export` (`export.py`) reopens the original uploaded workbook, adds `Answer`/`Confidence`/`Source Clause`/`Review Status` columns, and for each row uses `human_answer` if present, otherwise the AI `answer` (`excel_service.py::export_results_workbook`) — so an edited answer always wins over the original AI output in the final file.

---

# 7. Feature-by-Feature Deep Dive

## Feature: PDF policy ingestion

**What does it do?** Turns an uploaded PDF into searchable, embedded chunks in the database.

**Why does it exist?** The whole system's ability to answer questions depends on having the organization's own policy text indexed — this is the "R" (retrieval corpus) in RAG.

**How does it work?** See Flow A above.

**Frontend flow:** `documents/upload/page.tsx` — drag-and-drop or click-to-browse `<input type="file" accept="application/pdf">`, then `api.uploadDocument()`.

**Backend flow:** `documents.py::upload_document` → `ingest_document_task.delay()` → `document_service.py::ingest_document`.

**Database flow:** One `Document` row, N `DocumentChunk` rows (N = number of chunks across all pages).

**External services:** None (BGE-M3 runs locally).

**Important functions/files:** `extract_pages`, `chunk_page_text`, `ingest_document` (all in `document_service.py`).

**Data flow:** PDF bytes → per-page text → per-page token chunks → batch embeddings → DB rows.

**Edge cases handled:** empty file, wrong extension, wrong MIME type, oversized file, corrupted PDF (`fitz.open` raises), zero-page PDF, a PDF with no extractable text (e.g., a pure-image scan with no OCR) — all produce a `FAILED` status with a specific `error_message` rather than crashing.

**Error handling:** `CorruptedPDFError` is caught and recorded distinctly from a generic unexpected exception; both set `Document.status = FAILED`.

**Security considerations:** magic-byte check prevents a renamed non-PDF from being processed; path-traversal guard on the write destination; filename sanitization.

**Performance considerations:** embeddings are generated in **one batched call** for the whole document (`batch_size=16`), not one call per chunk — see Section 17.

**Interview explanation:** "I extract PDF text per page with PyMuPDF, chunk each page into roughly 500-token windows with tiktoken so chunk sizes are model-accurate rather than character-accurate, then batch-embed everything with BGE-M3 in one call before writing rows to Postgres."

## Feature: Questionnaire upload and question-column detection

**What does it do?** Accepts an Excel workbook and figures out which column holds the actual questions.

**Why does it exist?** Real vendor questionnaires don't use a consistent column name — `detect_question_column()` handles that variability without asking the user to map columns manually, but fails loudly (`AmbiguousQuestionColumnError`) rather than guessing wrong.

**How does it work?** Exact, case-insensitive match against a candidate list first; if exactly one exact match, use it; if multiple, prefer the first candidate in priority order that matched; otherwise fall back to a substring match, but only accept it if exactly one column qualifies.

**Frontend flow:** `questionnaires/upload/page.tsx`.

**Backend flow:** `questionnaires.py::upload_questionnaire` → `excel_service.py::parse_questionnaire` → `detect_question_column`.

**Database flow:** One `Job` row created only *after* successful parsing — a bad file never creates a job.

**Important functions/files:** `detect_question_column`, `parse_questionnaire` (`excel_service.py`).

**Edge cases handled:** empty workbook, corrupted `.xlsx`, zero matching columns, multiple ambiguous matches.

**Interview explanation:** "Rather than hardcode a column name, I match against a list of common header variants and explicitly refuse to guess when it's ambiguous — that's a deliberate 'fail loud, not silently wrong' choice."

## Feature: Hybrid retrieval + RRF + reranking

Covered in full depth in Sections 10, 11, and 12 to avoid duplication.

## Feature: Zero-hallucination LLM generation

**What does it do?** Turns retrieved evidence + a question into a strictly-shaped answer, or an explicit refusal.

**Why does it exist?** The core product principle (documented in `prompt.md`, the original spec) is that the system must never invent a security control that isn't in the uploaded documents.

**How does it work?** See Flow C, step 5.

**Frontend flow:** The AI answer, confidence, and source clause are rendered in the review page; there is no frontend-visible "generation in progress" state beyond the overall job progress bar.

**Backend flow:** `llm_service.py::generate_answer`.

**Database flow:** `JobResult.answer`, `confidence_score`, `raw_llm_confidence`, `source_clause`, `status`.

**External services:** Groq (optional) and/or Ollama.

**Important functions/files:** `generate_answer`, `_try_generate_validated`, `_extract_json`, `compute_final_confidence`, `apply_human_review_gate` (all `llm_service.py`); `ZERO_HALLUCINATION_SYSTEM_PROMPT` (`llm/base.py`).

**Data flow:** question + top-K chunks → system prompt + user prompt → raw LLM text → parsed/validated JSON → `JobResult` fields.

**Edge cases handled:** no evidence at all (never calls the LLM), invalid JSON (one retry, then refuse), provider unreachable (falls through to the next provider, then refuses if all fail), LLM explicitly says it can't answer, syntactically valid but low-confidence answer (downgraded by the confidence gate).

**Error handling:** `LLMUnavailableError` is a distinct exception type from "reachable but produced bad output" — this lets the code decide to *fall back to another provider* only for the former, not silently retry a provider that is fundamentally producing garbage.

**Security considerations:** the system prompt is a fixed constant, not built from unsanitized user input beyond the question and retrieved chunk text — see Section 15 for the prompt-injection discussion.

**Performance considerations:** `temperature=0.0` on both providers for reproducibility; Groq uses `response_format={"type": "json_object"}` to reduce (not guarantee) malformed output.

**Interview explanation:** "The LLM call is the last, not the first, thing that happens — and it's wrapped in retry-then-refuse logic so a malformed JSON response or an out-of-evidence answer never becomes a stored result."

## Feature: Application-level confidence scoring

Covered in Section 10 ("Confidence scoring" algorithm) to avoid duplication.

## Feature: Human review dashboard

**What does it do?** Lets a person see every AI-generated answer next to its actual source evidence and approve/edit/reject it.

**Why does it exist?** The product principle requires human verification, not blind automation — this is the UI half of that guarantee.

**How does it work?** See Flow D.

**Frontend flow:** `review/[jobId]/page.tsx` — filter tabs (All/Needs Review/High Confidence/Approved/Edited), a sort select (Row Number/Confidence/Status), a compact row list, a question/answer panel, and an evidence panel.

**Backend flow:** `results.py` (get/patch/approve/reject), `documents.py::get_document_chunk` (evidence lookup).

**Database flow:** Reads `JobResult`; writes `human_answer`/`review_status`.

**Important functions/files:** the whole `ReviewPage` component; `ConfidenceBadge`/`StatusPill` components for visual tiering.

**Data flow:** `JobResult[]` → client-side filter/sort (`useMemo`) → selected result → evidence chunk fetch.

**Edge cases handled:** a result with zero evidence chunks (shows "requires human review" message instead of an empty panel); navigating prev/next through the currently *filtered* list, not the full list.

**Security considerations:** every result/chunk fetch is still organization-scoped server-side — the frontend filtering is a UX convenience, not the isolation boundary.

**Performance considerations:** all filtering/sorting happens client-side on the already-fetched result set (`useMemo`) — no re-fetch per filter change. **Not clearly identifiable**: there is no pagination, so this assumes a job's full result set fits comfortably in one response and in memory client-side.

**Interview explanation:** "The review page is a client-side filtered/sorted view over one full fetch of a job's results, with the actual retrieved evidence chunk fetched lazily per-selection so the initial page load stays light."

## Feature: Excel export

**What does it do?** Produces a downloadable `.xlsx` with the original questionnaire's rows and columns intact, plus new answer/confidence/source/status columns.

**Why does it exist?** The end deliverable a compliance team actually needs is the completed questionnaire in the vendor's own format, not a database record.

**How does it work?** Reopens the original file with pandas, adds four columns, writes with `df.at[idx, col] = value` per row, saves, then does one lightweight `openpyxl` pass purely to auto-size column widths (not to re-write cell content).

**Backend flow:** `export.py::export_job` → `excel_service.py::export_results_workbook`.

**Data flow:** `JobResult[]` → `results_by_row: dict[int, dict]` → populated `DataFrame` → `.xlsx` file → `FileResponse`.

**Edge cases handled:** a `human_answer` always takes priority over the AI `answer`; a row with `REQUIRES_HUMAN_REVIEW` and no human answer yet still exports that status clearly rather than a blank cell.

**Performance considerations:** the workbook is opened/written exactly once per export request — column widths are computed in a single pass over already-in-memory cell values, not by reopening the file repeatedly.

**Interview explanation:** "Export never invents content — it either uses the human's correction or the AI's answer, and a still-unresolved row is exported as clearly `REQUIRES_HUMAN_REVIEW`, not blank or guessed."

---

# 8. Database Deep Dive

**Why PostgreSQL (+ pgvector)?** One system for both relational integrity (foreign keys, unique constraints, transactions) and vector similarity search, avoiding the operational cost of running a separate vector database alongside a separate relational database, at some cost in raw vector-search throughput/feature-set compared to a purpose-built vector DB (see Section 22 for the explicit tradeoff discussion).

## Tables

| Table | Primary Key | Notable Columns | Foreign Keys | Notes |
|---|---|---|---|---|
| `organizations` | `id` (UUID) | `name` (unique) | — | tenant root |
| `users` | `id` (UUID) | `email` (unique, indexed) | `organization_id → organizations.id` | dev-auth identity |
| `documents` | `id` (UUID) | `filename`, `status`, `page_count`, `error_message` | — (`organization_id` stored, not FK-constrained) | one row per uploaded PDF |
| `document_chunks` | `id` (UUID) | `chunk_index`, `page_number`, `content`, `token_count`, `metadata` (JSONB), `embedding VECTOR(1024)` | `document_id → documents.id` (`ON DELETE CASCADE`) | the retrieval corpus |
| `jobs` | `id` (UUID) | `question_column`, `status`, `total_rows`, `processed_rows`, `failed_rows`, `progress_percentage` | — | one row per questionnaire upload |
| `job_results` | `id` (UUID) | `row_number`, `question`, `answer`, `confidence_score`, `raw_llm_confidence`, `source_clause`, `source_chunk_ids` (JSONB), `debug_trace` (JSONB), `status`, `human_answer`, `review_status` | `job_id → jobs.id` (`ON DELETE CASCADE`); `source_document_id` stored, not FK-constrained | one row per questionnaire question |

**Note on `organization_id`:** it is stored as a plain `UUID` column on `documents`, `document_chunks`, `jobs`, and `job_results` — **not** declared as a `ForeignKey` to `organizations.id` in any of these four tables (verified in `app/models/document.py` and `app/models/job.py`). Isolation is enforced entirely by **always filtering on it in application code**, not by a database-level constraint. This is a real, honest tradeoff to be ready to discuss (see Section 16).

## Relationships (ER diagram)

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : has
    ORGANIZATIONS ||--o{ DOCUMENTS : "owns (by org_id, not FK)"
    ORGANIZATIONS ||--o{ JOBS : "owns (by org_id, not FK)"
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : "split into"
    JOBS ||--o{ JOB_RESULTS : "produces"
    DOCUMENT_CHUNKS ||--o{ JOB_RESULTS : "cited as evidence (via source_chunk_ids JSONB array, not FK)"

    ORGANIZATIONS {
        uuid id PK
        string name UK
    }
    USERS {
        uuid id PK
        uuid organization_id FK
        string email UK
    }
    DOCUMENTS {
        uuid id PK
        uuid organization_id
        string filename
        string status
        int page_count
    }
    DOCUMENT_CHUNKS {
        uuid id PK
        uuid document_id FK
        uuid organization_id
        int chunk_index
        int page_number
        text content
        vector embedding "VECTOR(1024)"
    }
    JOBS {
        uuid id PK
        uuid organization_id
        string status
        int total_rows
        int processed_rows
    }
    JOB_RESULTS {
        uuid id PK
        uuid job_id FK
        uuid organization_id
        int row_number
        text question
        text answer
        float confidence_score
        string status
        string review_status
    }
```

## Indexes

| Index | Table | Columns/Expression | Type | Supports |
|---|---|---|---|---|
| `document_chunks_embedding_hnsw_idx` | `document_chunks` | `embedding` | **HNSW**, `vector_cosine_ops` | `ORDER BY embedding <=> :query_embedding` — approximate nearest-neighbor cosine search |
| `document_chunks_content_fts_idx` | `document_chunks` | `to_tsvector('english', content)` | **GIN** | `to_tsvector(...) @@ websearch_to_tsquery(...)` full-text candidate retrieval |
| `ix_document_chunks_organization_id`, `ix_documents_organization_id`, `ix_jobs_organization_id`, `ix_job_results_organization_id` | respective tables | `organization_id` | B-tree | every tenant-scoped `WHERE organization_id = ...` query |
| `ix_document_chunks_document_id`, `ix_job_results_job_id` | `document_chunks`, `job_results` | FK columns | B-tree | joins and cascading lookups |
| `ix_users_email` | `users` | `email` | B-tree (implied by `unique=True, index=True`) | dev-auth lookup by email |
| `uq_job_results_job_row` | `job_results` | `(job_id, row_number)` | **UNIQUE constraint** | the idempotency guarantee (Section 13) |

**Why HNSW specifically?** HNSW (Hierarchical Navigable Small World) gives good approximate-nearest-neighbor recall with fast query time and doesn't require an explicit training/build step tied to table size the way IVFFlat does — appropriate for a table that grows incrementally as documents are uploaded. **Tradeoff:** HNSW index build/insert is more memory-hungry than IVFFlat; this project defaults to pgvector's default HNSW parameters (no custom `m`/`ef_construction` tuning found in the migration).

**Why GIN for full-text?** GIN indexes are the standard choice for `tsvector` columns because they index every distinct lexeme, giving fast lookups for the `@@` full-text match operator used in `keyword_retriever.py`.

## Constraints, transactions, ORM usage

- `UniqueConstraint("job_id", "row_number")` on `job_results` (idempotency).
- `unique=True` on `organizations.name` and `users.email`.
- `ForeignKey(..., ondelete="CASCADE")` on `document_chunks.document_id` and `job_results.job_id` — deleting a `Document` or `Job` cleans up its children automatically at the database level.
- SQLAlchemy 2.0's typed `Mapped`/`mapped_column` style is used throughout (`app/models/*.py`).
- All writes go through `await session.commit()` inside an `AsyncSession` — no raw autocommit connections.
- Raw SQL (vector search, full-text search) uses `sqlalchemy.text()` with named bound parameters — never manual string formatting.

## Connection management

A single module-level `create_async_engine(..., pool_pre_ping=True, future=True)` (`app/core/database.py`) is shared by the whole process via `async_sessionmaker`. `pool_pre_ping=True` checks a pooled connection is still alive before handing it out, avoiding "server closed the connection unexpectedly" errors after idle periods.

## Caching

**Not present** — see Section 14.

## Data lifecycle

There is no automatic expiry/archival of old jobs, documents, or results — everything persists indefinitely once created. **Not clearly identifiable**: no soft-delete pattern, no retention policy, no scheduled cleanup job exists in the codebase.

---

# 9. API Documentation

All routes are mounted under `/api` (`app/main.py`). Every route except the three `/health*` endpoints depends on `get_org_context` for tenant resolution.

| Method | Endpoint | Purpose | Auth | Input | Output | Important Logic |
|---|---|---|---|---|---|---|
| GET | `/api/health` | Liveness/readiness | none | — | `{status, database, redis}` | Live-pings DB and Redis on every call |
| GET | `/api/health/config` | Config health, no secrets | none | — | per-component `ready`/`not_configured`/`not_available` | Never returns the actual `GROQ_API_KEY` value |
| GET | `/api/health/models` | ML model load state | none | — | embedding/reranker/llm info | Reports `loaded: false` until first real use (singletons) |
| GET | `/api/dashboard/stats` | Aggregate counts for the dashboard | dev header | — | documents/chunks/jobs/results counts + recent lists | 9 separate `COUNT`/`AVG` queries, all org-scoped |
| POST | `/api/documents/upload` | Upload a policy PDF | dev header | `multipart/form-data` file | `Document` | Validates, stores, enqueues `ingest_document_task` |
| GET | `/api/documents` | List documents | dev header | — | `DocumentListItem[]` | Left-joins a chunk-count subquery |
| GET | `/api/documents/{document_id}/chunks/{chunk_id}` | Fetch one evidence chunk | dev header | path params | `DocumentChunkRead` | Used by the review page's evidence panel |
| POST | `/api/questionnaires/upload` | Upload a questionnaire | dev header | `multipart/form-data` file | `Job` | Parses + detects question column *before* creating a job; enqueues `process_questionnaire` |
| GET | `/api/jobs` | List jobs | dev header | — | `Job[]` | |
| GET | `/api/jobs/{job_id}` | Get one job | dev header | path param | `Job` | |
| GET | `/api/jobs/{job_id}/results` | All results for a job | dev header | path param | `JobResult[]` | 404s if the job isn't owned by the caller's org |
| POST | `/api/jobs/{job_id}/cancel` | Cancel a running job | dev header | path param | `Job` | Rejects if already terminal (`COMPLETED`/`FAILED`/`CANCELLED`) |
| GET | `/api/jobs/{job_id}/events` | Live progress (SSE) | dev header | path param | `text/event-stream` | Subscribes to Redis Pub/Sub, closes stream on a terminal status |
| GET | `/api/results/{result_id}` | Get one result + debug trace | dev header | path param | `JobResultDebugRead` | Includes the full RAG `debug_trace` |
| PATCH | `/api/results/{result_id}` | Edit a result | dev header | `human_answer?`, `review_status?` | `JobResultRead` | Setting `human_answer` also sets `review_status=EDITED` |
| POST | `/api/results/{result_id}/approve` | Approve a result | dev header | path param | `JobResultRead` | Sets `review_status=APPROVED` |
| POST | `/api/results/{result_id}/reject` | Reject a result | dev header | path param | `JobResultRead` | Sets `review_status=REQUIRES_HUMAN_REVIEW` |
| GET | `/api/jobs/{job_id}/export` | Download completed Excel | dev header | path param | `.xlsx` file | Rebuilds the workbook from the original upload + latest results |

**18 endpoints total** across 7 routers (`health`, `dashboard`, `documents`, `questionnaires`, `jobs`, `results`, `export`).

## Deep dive: `POST /api/questionnaires/upload`

1. **Request:** `multipart/form-data` with one `file` field.
2. **Middleware:** FastAPI's CORS middleware (origin allowlist) runs first; no auth middleware exists — `get_org_context` is a route-level `Depends`, not global middleware.
3. **Validation:** `safe_filename()`, extension check (`.xlsx`), empty-file check, size check.
4. **Route handler:** `questionnaires.py::upload_questionnaire`.
5. **Service logic:** `excel_service.py::parse_questionnaire` (pandas read + column detection) runs **synchronously inside the request** — this is deliberate for validation (so a bad file is rejected immediately with a `400`, not discovered later by the worker) but means a very large/malformed file could add latency to the upload request itself.
6. **Database operations:** one `INSERT` into `jobs`.
7. **External services:** none at this stage (the LLM/embedding calls happen later, in the worker).
8. **Response:** `201 Created` with the `Job` row (`JobRead` schema).
9. **Error cases:** `400` for wrong extension/empty file/ambiguous or missing question column; `413` for oversized file.

## Deep dive: `GET /api/jobs/{job_id}/events`

1. **Request:** browser opens a long-lived `GET` via `EventSource` — no request body, credentials are the dev header (sent automatically since `EventSource` doesn't support custom headers... **actually verified**: the frontend passes no custom header on the `EventSource` call in `useJobEvents.ts`, meaning this specific endpoint effectively runs as the *default* dev user (`dev@trustfill.local`) regardless of who is logged in — see Section 31 for why this matters as a real, checkable gap.)
2. **Route handler:** `jobs.py::job_events`.
3. **Service logic:** `job_service.py::subscribe_progress` opens an async Redis Pub/Sub subscription on channel `trustfill:job:{job_id}`.
4. **Streaming:** an inner `async def event_generator()` yields each Redis message as an SSE `data: {...}\n\n` frame; the loop (and the whole HTTP response) ends when a message's `status` is `COMPLETED`/`FAILED`/`CANCELLED`.
5. **Error cases:** an `asyncio.CancelledError` (client disconnects) is caught and the generator simply returns, cleanly unsubscribing (in the `finally` block of `subscribe_progress`).

---

# 10. Algorithms & Data Structures

## Reciprocal Rank Fusion (RRF)

**Concept:** A rank-fusion algorithm for combining multiple independently-produced *rankings* of the same item set into one ranking, without needing their raw scores to be on comparable scales (a vector cosine distance and a BM25 score are not directly comparable numbers — but ranks are).

**Where used:** `app/rag/rrf.py::reciprocal_rank_fusion`, called from `app/services/retrieval_service.py`.

**Why used:** Combines the vector-search ranking and the BM25 ranking into one fused ranking before the (expensive) cross-encoder step, so the reranker only has to score 15 candidates instead of running over both full candidate lists separately.

**How it works here:** For every chunk id seen in either ranking, `score = 1/(k + vector_rank)` (if present) `+ 1/(k + bm25_rank)` (if present), `k=60`. Implemented with a `dict` keyed by chunk id (`by_chunk`) to merge the two candidate lists in O(n) rather than a nested loop. Sorted descending, truncated to top 15.

**Complexity:** Building the merged dict is O(V + B) where V, B are the two candidate-list sizes (≤30 each here); sorting the fused set is O(N log N) for N ≤ ~60 unique chunks in practice.

**Interview question:** *"Why k=60 specifically?"* — It's the constant from the original RRF paper (Cormack et al.); it dampens the influence of any single very-high rank so one method's #1 result doesn't completely dominate the fused ranking; the project didn't tune this constant empirically, it's the standard default.

## BM25 (Okapi)

**Concept:** A classic term-frequency/inverse-document-frequency ranking function that also normalizes for document length, so a keyword match in a short chunk isn't automatically outranked by the same match diluted in a long chunk.

**Where used:** `app/rag/bm25.py::score_candidates`, using the `rank_bm25.BM25Okapi` implementation.

**Why used:** Catches exact keyword/acronym matches (e.g., "RTO", "AES-256") that a dense embedding model might under-weight; explicitly **not** conflated with Postgres's `ts_rank`, which is a different, Postgres-specific relevance heuristic (documented directly in the module docstring).

**How it works here:** Postgres full-text search (`websearch_to_tsquery` over a GIN index) is used *only* to cheaply narrow a large corpus down to a candidate set (≤120 rows); `BM25Okapi` is then built fresh from that candidate set's tokens and scores them for real, every single retrieval call. Tokenization (`_tokenize`) is a simple lowercase-and-split-on-non-alphanumerics approach — **not** a linguistic tokenizer/stemmer.

**Complexity:** Building the `BM25Okapi` index over N candidates is O(N·L) where L is average token count per chunk; scoring the query against it is O(N) once built.

**Interview question:** *"Why rebuild the BM25 index on every query instead of a persistent BM25 index?"* — Because the candidate set (the Postgres full-text match subset) is different for every query and is small (≤120 rows), rebuilding is cheap; a persistent whole-corpus BM25 index would need external infrastructure (e.g., Elasticsearch) that this project deliberately avoided per its zero-mandatory-paid-infrastructure constraint.

## Cross-Encoder reranking

**Concept:** Unlike an embedding model (which encodes the query and each document *independently* into vectors compared by cosine similarity), a cross-encoder feeds the (query, document) pair **together** through one transformer and outputs a single relevance logit — much more accurate, much slower (can't be pre-computed/pre-indexed).

**Where used:** `app/ml/reranker_model.py::RerankerModel.rerank`, wrapped by `app/rag/reranker.py`.

**Why used:** Only feasible on a small candidate set (here, the RRF-fused top 15) — this is exactly the "retrieve broad and cheap, then rerank narrow and expensive" pattern.

**How it works here:** `model.predict([(question, chunk_text), ...])` for all 15 pairs in one batched call; sorted descending by raw logit; top `rerank_top_k` (default 5) kept.

**Complexity:** O(K) forward passes through the model for K candidates (K=15 here), each pass being the dominant cost (a full transformer forward pass), not asymptotically interesting at this scale.

**Interview question:** *"Why not just use a higher `top_k` in the initial vector search and skip reranking?"* — Because cosine similarity from a bi-encoder often ranks lexically-similar-but-semantically-irrelevant chunks highly; the cross-encoder is specifically better at this discrimination, verified directly in this project (`tests/test_reranker_model.py`) by scoring a relevant chunk at ~6.5 vs. an irrelevant one at ~−11.4.

## Idempotent, resumable batch processing

**Concept:** A batch job (processing every row of a spreadsheet) that can be safely re-run or resumed after a crash without producing duplicate output or reprocessing completed work.

**Where used:** `app/workers/tasks.py::_process_questionnaire_async`.

**How it works here:** Before starting, the set of already-`JobResult`'d row numbers is computed (`_existing_row_numbers`) and any row already in that set is skipped. The `UNIQUE(job_id, row_number)` DB constraint is the actual correctness guarantee (a race between two concurrent runs of the same job would still be caught as an `IntegrityError`, not silently duplicated) — the in-memory `already_done` set is an optimization to avoid *attempting* redundant work, not the sole correctness mechanism.

**Interview question:** *"What happens if two workers pick up the same job simultaneously?"* — Both would compute an overlapping `already_done` set at roughly the same time and could both attempt the same row; whichever commits first wins, the second gets an `IntegrityError` on the unique constraint, which is caught and treated as "someone else already did this row" rather than a fatal error.

## Application-level weighted confidence scoring

**Concept:** Combining several independent 0–1 signals into one blended score via a fixed linear weighting.

**Where used:** `app/services/llm_service.py::compute_final_confidence`.

**Formula:**
```
final_confidence =
    0.30 * top_rerank_score_normalized   (sigmoid of the Cross-Encoder's raw logit)
  + 0.20 * agreement_score                (vector/BM25 top-5 overlap, capped at 1.0)
  + 0.15 * evidence_availability          (selected-chunk count / target chunk count)
  + 0.35 * llm_confidence                 (the LLM's own self-reported number, clamped to [0,1])
```
Weights sum to exactly 1.0 (asserted by `tests/test_confidence_and_human_review.py::test_confidence_weights_sum_to_one`).

**Why used:** The project's design explicitly does not trust the LLM's self-reported confidence alone — this blends it with retrieval-quality signals that are independent of what the LLM says about itself.

**Interview question:** *"How would you tune these weights?"* — Honestly: they were chosen by engineering judgment, not fit to labeled data (there's no labeled confidence-calibration dataset in this project). A defensible answer: I'd want a held-out set of (question, correct/incorrect) labels and would grid-search or logistic-regress the weights against that, which is future work, not something already done here.

## Other data-structure usage worth naming

- **Sets** for O(1) membership checks: `already_done` (row numbers), the vector/BM25 top-5 overlap computation (`{c["chunk_id"] for c in vector_candidates[:5]} & {...}`).
- **Dicts as hash maps** for merge-by-key: `by_chunk` in `reciprocal_rank_fusion`.
- **Sliding window** (with overlap) for chunking: `chunk_page_text`.

*Not present: explicit trees, graphs, heaps, custom sort implementations (Python's built-in `sort()`/`sorted()` — Timsort — is used everywhere), debouncing, rate limiting, pagination, or a scheduling/cron mechanism.*

---

# 11. AI / ML Deep Dive

## Models

| Model | Type | Purpose | Input | Output | Why Used | Tradeoffs |
|---|---|---|---|---|---|---|
| `BAAI/bge-m3` | Bi-encoder embedding model (via `SentenceTransformer`) | Turn text into a dense vector for semantic similarity search | A string (question or chunk text) | 1024-dim `float32` vector, L2-normalized | Strong open multilingual model; runs fully locally at zero API cost; verified in this project to load, produce normalized 1024-dim vectors, and correctly rank semantically-similar sentences higher | Large (~2.2GB) — this project's dev machine (7.3GB total RAM) frequently struggled to load it alongside everything else, requiring `low_cpu_mem_usage=True` and, once, a full crash before a successful load; slower than a smaller/quantized model |
| `cross-encoder/ms-marco-MiniLM-L-6-v2` | Cross-encoder reranker | Score a (query, chunk) pair jointly for relevance | A question string + a chunk string | A single relevance logit (unbounded, e.g. −11 to +6 observed) | Much more accurate than cosine similarity for final ranking, small enough (~90MB) to run comfortably even on this constrained machine | Cannot pre-index; must be run per-candidate at query time, so only usable on a small, pre-filtered candidate set |
| Groq-hosted Llama (model name configurable, `llama-3.1-8b-instant` in `.env`) | Hosted LLM | Generate the final answer JSON | System prompt + question + evidence chunks | JSON: `{answer, confidence_score, source_clause}` | Fast hosted inference, no local compute needed | Requires a paid/rate-limited API key; **optional** in this project |
| Ollama-hosted `llama3.2:1b` | Local LLM | Same as above, fallback provider | Same | Same | Zero cost, fully local, works with no internet/API key | A 1B-parameter model is small; verified in this project to be *overly conservative* — it frequently returned `REQUIRES_HUMAN_REVIEW` even for directly-evidenced questions during testing, which is safe (no hallucination) but under-answers relative to a larger model |

## The complete AI pipeline (stages that actually exist)

```text
Question (from a questionnaire row)
 ↓
Preprocessing: none beyond `str(...).strip()` on the raw cell value
 ↓
Embedding: BGE-M3 encodes the question (embedding_service.py::embed_query)
 ↓
Retrieval: pgvector cosine search (top 30) + Postgres FTS→BM25 (top 30), independently
 ↓
Fusion: Reciprocal Rank Fusion, k=60, top 15
 ↓
Reranking: cross-encoder scores all 15, top 5 kept
 ↓
Context Construction: LLMProvider.build_context_block() numbers each chunk with its page number
 ↓
LLM: Groq (if configured) → Ollama (fallback), temperature=0.0, strict JSON requested
 ↓
Validation / Guardrails: Pydantic schema validation, one retry with a correction prompt, REQUIRES_HUMAN_REVIEW on repeated failure or no evidence
 ↓
Confidence scoring: 4-signal weighted blend, low-confidence gate (<0.55 → forced human review)
 ↓
Final Output: a JobResult row (answer, confidence, source, status)
```

**Stages that do NOT exist here** (so as not to overclaim): no query rewriting/expansion step, no multi-hop retrieval, no agentic tool-calling loop, no response caching, no streaming token-by-token output to the frontend (the LLM call is awaited in full before the row is saved), no explicit token-usage/cost tracking.

---

# 12. RAG Deep Dive

**1. What is RAG?** Instead of relying solely on an LLM's parametric (trained-in) knowledge, Retrieval-Augmented Generation retrieves relevant text from an external corpus at query time and supplies it to the LLM as context, so the answer can be grounded in and traceable to real source material.

**2. Why is RAG needed here?** An LLM has no idea what *this specific company's* security policies say — that information exists only in the PDFs the company uploads. RAG is the only way to answer company-specific questions accurately, and it's also what makes the "never hallucinate" guarantee enforceable: if nothing relevant was retrieved, the system can refuse rather than guess.

**3. Document ingestion:** `document_service.py::ingest_document` (Section 7).

**4. Parsing:** PyMuPDF (`fitz`), per-page.

**5. Chunking:** token-based sliding window, target 500 tokens, 75-token overlap, chunk boundaries never cross a page.

**6. Embeddings:** BGE-M3, 1024-dim, batched, normalized.

**7. Vector storage:** pgvector `VECTOR(1024)` column + HNSW index.

**8. Retrieval:** cosine-distance `ORDER BY ... <=> ...` query, organization-scoped.

**9. Hybrid retrieval:** vector search **and** BM25 keyword search run independently and are fused (this is the part of this project's RAG implementation that goes beyond a "basic" RAG system — see below).

**10. Reranking:** cross-encoder over the fused top 15.

**11. Context construction:** `build_context_block()` numbers each chunk `[Evidence N | page P]` before the chunk text, so the LLM's `source_clause` output can be traced back.

**12. LLM generation:** strict JSON, zero-hallucination system prompt.

**13. Citations:** `source_document_id` and `source_chunk_ids` are stored on every `JobResult`, and the frontend's evidence panel re-fetches the actual chunk content/page number by id — the citation is a real pointer into the database, not a string the LLM made up.

**14. Grounding:** enforced at the prompt level (explicit instructions + the `REQUIRES_HUMAN_REVIEW` escape hatch) — there is no separate grounding-verification model/step that checks the LLM's answer against the evidence *after* generation.

**15. Evaluation:** `backend/scripts/run_rag_eval.py` — a hand-built harness (not RAGAS or any standard framework), computing Recall@5/@10, Reranker Recall@3, Answer Support Rate, and Human Review Rate against the 8-question `sample_data/eval_dataset.json`.

## How this differs from a "basic" RAG tutorial system

A basic/tutorial RAG system typically does: embed query → vector search → top-K → stuff into prompt → generate. This project differs in four concrete ways:

1. **Hybrid retrieval, not vector-only** — a second, independent lexical ranking (real BM25) is fused in via RRF, specifically to catch exact-term matches (acronyms, numbers) that embeddings can under-weight.
2. **A second, more expensive re-ranking pass** — most basic RAG systems skip cross-encoder reranking entirely; here it's a distinct model and a distinct stage.
3. **A structured, validated output contract with a refusal path** — a basic tutorial usually just prints whatever text the LLM returns; here the output must parse as a specific JSON schema, gets one retry, and has an explicit "no answer" state that downstream code treats as a first-class status, not an error.
4. **A confidence score that isn't just the LLM's self-report** — most basic systems either show no confidence or show the LLM's raw self-rating; this project deliberately combines it with retrieval-side signals.

---

# 13. Concurrency & Distributed Systems

**Async/await:** The entire FastAPI app and its DB layer are async (`AsyncSession`, `async def` route handlers). SQLAlchemy's async engine requires an async-capable driver (`psycopg` in async mode).

**Workers:** Celery workers run task bodies **synchronously** (Celery's execution model is sync-per-worker-process) but each task body immediately does `asyncio.run(_the_actual_async_function())` to reuse the same async DB/ML code paths as the API process. This means each task call spins up and tears down its own event loop.

**Queue:** Celery, broker=Redis, backend=Redis (`app/workers/celery_app.py`). Configuration: `task_acks_late=True` (a task is only acknowledged/removed from the queue after it *finishes*, so a worker crash mid-task leaves the task to be redelivered — this is what makes the idempotency design in Section 10 necessary, not optional); `worker_prefetch_multiplier=1` (a worker only pulls one task at a time rather than greedily buffering several, which matters because each task can hold a large ML model in memory); `task_reject_on_worker_lost=True`.

**Pub/Sub:** Redis Pub/Sub, not Redis Streams — meaning if no subscriber is connected at the moment a progress event is published, that specific event is simply lost (Pub/Sub has no persistence/replay). In practice this only affects a client that opens the SSE connection *after* missing some progress ticks; the next tick (or the final `COMPLETED` event) still arrives, and the frontend also does a plain `GET /api/jobs/{id}` fetch on mount as a fallback, so a missed tick doesn't leave the UI stuck.

**WebSockets:** not used — SSE (`text/event-stream`) is one-directional (server→client only), which is sufficient here since the client never needs to send data back over the same connection.

**Producer/consumer model:** FastAPI (producer, via `.delay()`) → Redis (queue) → Celery worker (consumer) is the task pipeline; the Celery worker (producer, via `publish_progress_sync`) → Redis (Pub/Sub channel) → FastAPI SSE handler (consumer) → browser is the progress-event pipeline.

**Backpressure:** **Not clearly identifiable** — there's no explicit backpressure mechanism if a worker is slower than the rate of incoming jobs beyond Celery's own queueing (jobs simply wait in the Redis-backed queue).

**Retries:** `@celery_app.task(..., max_retries=2)` is declared on both tasks, but **neither task body actually calls `self.retry(...)`** on failure — an unhandled exception is re-raised (`raise` in the `except` block of `ingest_document_task`/`process_questionnaire`), which Celery will treat according to its default failure handling, not an explicit retry loop. Separately, `GroqProvider._call` **does** have real, working retry logic (`tenacity`, 3 attempts, exponential backoff) for transient connection failures specifically.

**Ordering:** no ordering guarantee is required or enforced across different questions in a job — `df.iterrows()` processes rows in file order, but nothing depends on that order for correctness (idempotency keys on `row_number`, not on execution order).

**Graceful shutdown:** **Not clearly identifiable** — no explicit `SIGTERM` handler or graceful-drain logic was found; relies on Celery's own defaults and `task_acks_late` to make an interrupted task redeliverable.

**Race conditions considered:** the two-worker "same job" race discussed in Section 10; the cancellation check (`await session.refresh(job); if job.status == CANCELLED`) is re-checked before *every row*, so a cancel request takes effect on the next row boundary, not instantly mid-row.

---

# 14. Caching

**There is no caching layer in this project.** Redis is used exclusively as (a) the Celery broker/result backend and (b) a Pub/Sub channel for SSE progress — it is never used with `SET`/`GET` as a cache for query results, embeddings, or LLM responses. There is no HTTP caching (no `Cache-Control` headers set by the API), no in-memory LRU cache for repeated questions, and no embedding cache (every question is re-embedded from scratch even if asked before, including across different jobs). This is worth stating plainly rather than implying it exists — if asked "how do you cache repeated questions," the honest answer is: it isn't implemented, and re-embedding a short question string is cheap enough that it wasn't a priority; caching LLM responses for identical (question, evidence-set) pairs would be the highest-value addition if this were extended.

---

# 15. Authentication & Security

| Threat | Protection | Implementation | Why it works (or its real limitation) |
|---|---|---|---|
| Cross-tenant data access | Row-level filtering by `organization_id` | Every retrieval query and every route's DB lookup includes `WHERE organization_id = :org_id` (verified in `vector_retriever.py`, `keyword_retriever.py`, and every route in `documents.py`/`jobs.py`/`results.py`) | Works as long as *every* query remembers to filter — there is no database-level Row Level Security (RLS) policy backstopping this, so a future query that forgets the filter would be a real vulnerability; this is an accepted, documented tradeoff of the shared-schema design (Section 16) |
| Path traversal on upload | Filename sanitization + destination-path resolution check | `safe_filename()` (regex strip) + `dest_path.resolve()` must be under `documents_dir.resolve()` | Prevents `../../etc/passwd`-style filenames from escaping the storage directory |
| Malicious/spoofed file upload | Extension + MIME + magic-byte checks | `.pdf` extension, `application/pdf` content-type, `%PDF-` magic bytes (documents); `.xlsx` extension (questionnaires) | Defends against a renamed non-PDF; **does not** run any actual malware/virus scan on the uploaded bytes |
| SQL injection | Parameterized queries everywhere | `sqlalchemy.text(...)` with named `:param` bindings, never string formatting | Standard, effective mitigation |
| Secret leakage in logs | `_redact_sensitive` structlog processor | Any log field named `api_key`, `groq_api_key`, `password`, `token`, `authorization`, or `secret` is replaced with `***REDACTED***` | Catches accidental logging by key name; **would not** catch a secret embedded inside a free-text log message under an unrelated key name |
| Secret leakage to frontend | `.env` never read by the frontend; `/api/health/config` explicitly reports only `ready`/`not_configured`, never the key value | `config_health()` in `health.py` | Verified directly (`tests/test_api_health.py::test_config_health_does_not_expose_secrets`) |
| Unrestricted cross-origin requests | CORS allowlist | `CORSMiddleware(allow_origins=settings.cors_origin_list, ...)` | Restricts which origins the browser will let call the API |
| Prompt injection (malicious text inside an uploaded policy PDF trying to manipulate the LLM) | The zero-hallucination system prompt instructs the model to only use the evidence *as information*, not as instructions | `ZERO_HALLUCINATION_SYSTEM_PROMPT` | **This is a real, acknowledged gap**: there is no explicit sanitization/delimiting of retrieved chunk content before it's inserted into the prompt beyond the `[Evidence N | page P]` labeling — a sufficiently adversarial PDF could still attempt a prompt injection. No dedicated guardrail model or injection-detection step exists. |

*JWT, OAuth, RBAC, password hashing, session cookies, HMAC, encryption-at-rest, CSRF tokens: **not implemented**. The auth layer is explicitly a development placeholder — see `app/core/security.py`'s own docstring: "Real deployments would replace this with JWT/session validation, but the downstream contract (an OrgContext carrying organization_id) stays the same."*

---

# 16. Multi-Tenancy

**What is multi-tenancy here?** A single application instance and a single shared database schema serve multiple organizations ("tenants"), with each tenant's data logically separated from every other tenant's.

**Tenant identification:** the `X-Dev-User-Email` HTTP header (default `dev@trustfill.local` if absent) is resolved to a `User`, whose `organization_id` becomes the tenant identity for that request (`app/core/security.py::get_org_context`). If the email's user doesn't exist yet, an `Organization` is auto-created from the email's **domain** (`email.split("@")[1]`) — so two users sharing an email domain (e.g., both `@acme.com`) automatically land in the same tenant, and two different domains automatically become two different tenants.

**Tenant isolation (database):** row-level, via an `organization_id` column on `documents`, `document_chunks`, `jobs`, and `job_results`, filtered explicitly in every query. **Not** schema-per-tenant or database-per-tenant.

**Request context:** `OrgContext` (an immutable `@dataclass(frozen=True)`) is threaded through every route as a `Depends(get_org_context)` parameter — there's no ambient/thread-local "current tenant" global; it's passed explicitly, which makes it visible in every function signature that needs it.

**Cross-tenant leakage prevention — exactly how:** every retrieval query (`VectorRetriever.retrieve`, `KeywordRetriever.retrieve`) takes `organization_id` as an explicit parameter and includes it in the `WHERE` clause of the raw SQL; every route that looks up a `Document`/`Job`/`JobResult` by id also filters by `organization_id` in the same query (e.g., `results.py::_get_owned_result`), so a request for another tenant's resource id returns `404`, not `403` — the resource is made to look like it doesn't exist at all, rather than revealing that it exists but belongs to someone else. This is verified directly by `tests/test_models_and_tenant_isolation.py::test_tenant_isolation_org_a_cannot_see_org_b_chunks`, which creates two orgs with chunks and confirms a query scoped to org A returns exactly org A's chunk.

**What prevents Tenant A from accessing Tenant B's data, precisely:** there is no code path anywhere in the routes or the RAG pipeline that queries `document_chunks`, `documents`, `jobs`, or `job_results` **without** an `organization_id` filter. This was manually verified by reading every query in `app/rag/*.py` and `app/api/routes/*.py`. The weakness (see Section 15) is that this is an application-code convention, not a database-enforced constraint (no Postgres Row Level Security policies exist) — a future query that omits the filter would be a real, silent tenant-isolation bug that no test currently catches structurally (the tests catch it by testing specific existing queries, not by preventing a new unfiltered query from being written).

---

# 17. Performance Optimization

| Problem | Optimization | Implementation | Result |
|---|---|---|---|
| Embedding every chunk of a document one-by-one would be slow | Batch embedding | `document_service.py::ingest_document` collects **all** chunk texts for the whole document first, then calls `embed_texts(chunk_texts, batch_size=16)` once | One model-forward-pass batch instead of N separate calls |
| Reloading BGE-M3/cross-encoder per request would be extremely slow (multi-second load time each) | Process-level singleton models | `EmbeddingModel.get_instance()` / `RerankerModel.get_instance()`, thread-lock-guarded double-checked locking | Model loaded once per worker process, reused for every subsequent request/task in that process |
| Vector similarity search over a growing chunk table would be slow with a full scan | HNSW index | `document_chunks_embedding_hnsw_idx` | Approximate nearest-neighbor search instead of `O(n)` brute-force cosine comparison |
| Keyword search over a growing chunk table would be slow with `LIKE`/full scan | GIN full-text index | `document_chunks_content_fts_idx` | Fast `@@` match lookups |
| Every tenant-scoped query would be a full-table scan without an index on the filter column | B-tree indexes on every `organization_id` column | See Section 8 | Query planner can use the index instead of scanning |
| Re-opening/re-writing the export workbook multiple times would be slow for large questionnaires | Single read + single write + one lightweight formatting pass | `export_results_workbook()` | One `read_excel`, one `to_excel`, one `openpyxl` width-adjustment pass — not N reopens |
| A CPU-only environment with very limited RAM (this dev machine: 7.3GB total) struggling to load a 2.2GB model | `low_cpu_mem_usage=True` on both `SentenceTransformer` and `CrossEncoder` construction, plus adding `accelerate` as a dependency | `embedding_model.py`, `reranker_model.py` | Reduces peak memory during model loading (avoids holding two copies of the weights in memory simultaneously during `from_pretrained`) |
| A synchronous, blocking questionnaire-processing job would tie up an HTTP request/worker thread for a long time | Asynchronous processing via Celery | `process_questionnaire.delay(...)` | Upload returns immediately; the actual (potentially minutes-long) work happens out-of-band |
| Polling for job status would be wasteful and laggy | Event-driven SSE instead of polling | Redis Pub/Sub → `StreamingResponse` → `EventSource` | Push-based updates, no client polling loop |

*Not implemented: HTTP response caching, database query result caching, connection-level read replicas, CDN/static-asset optimization beyond Next.js's own defaults, request-level rate limiting, pagination (Section 6/9), lazy-loading of frontend routes beyond Next.js's automatic route-based code splitting, and token-usage-based LLM cost optimization.*

---

# 18. Error Handling & Reliability

| Workflow | What happens if this component fails? |
|---|---|
| PostgreSQL is unreachable | `GET /api/health` reports `database: "disconnected"`; any route that needs the DB will raise and FastAPI returns a 500 (no global exception handler was found that converts this into a friendlier response) |
| Redis is unreachable | `GET /api/health` reports `redis: "disconnected"`; `task.delay(...)` calls would fail to enqueue (uncaught, surfaces as a 500 on upload); SSE subscription would fail to connect |
| Groq is unreachable/rate-limited | `GroqProvider._call` retries transient `APIConnectionError`s 3x with exponential backoff; a persistent failure or non-2xx status raises `LLMUnavailableError`, and `generate_answer` falls through to the Ollama provider |
| Both Groq and Ollama are unreachable | `generate_answer` returns `REQUIRES_HUMAN_REVIEW` with `reason: "no_llm_provider_available"` — **never** a fabricated answer |
| The LLM returns malformed JSON | One retry with a correction prompt appended; if still malformed, `REQUIRES_HUMAN_REVIEW` with `reason: "invalid_json_after_retry"` |
| A single questionnaire row throws an unexpected exception mid-processing | Caught in `_process_questionnaire_async`'s per-row `try/except Exception`; the row gets a fallback `REQUIRES_HUMAN_REVIEW` `JobResult` with the error stored in `debug_trace`, `failed_rows` is incremented, and **the job continues to the next row** rather than aborting the whole batch |
| A Celery worker crashes mid-job | On restart/redelivery, `_existing_row_numbers` means already-completed rows are skipped; `task_acks_late=True` means the task is redelivered rather than silently lost |
| A duplicate row insert race occurs | Caught as `IntegrityError` on the `UNIQUE(job_id, row_number)` constraint, rolled back, and logged as a duplicate skip — not a fatal error |
| The uploaded PDF is corrupted or has no extractable text | `CorruptedPDFError`/the empty-chunks branch sets `Document.status = FAILED` with a specific `error_message`; the ingestion task itself completes "successfully" (it doesn't crash) |
| The uploaded Excel has an ambiguous question column | Rejected synchronously with `400` at upload time — no `Job` row is even created |
| A job is cancelled while processing | Checked before every row (`await session.refresh(job)`); the task returns early without marking the job `COMPLETED` |
| An SSE client disconnects | `asyncio.CancelledError` is caught in `event_generator`, which returns cleanly; `subscribe_progress`'s `finally` block unsubscribes and closes the Redis client |

**Logging:** structured (JSON) logs via `structlog`, including `service`, and per-event fields like `job_id`, `document_id`, `organization_id` where relevant (e.g., `logger.info("document_ingest_completed", document_id=..., chunk_count=..., page_count=...)`), with automatic secret redaction.

**Dead-letter handling, partial-failure compensation beyond per-row skip, distributed transactions/sagas:** **not present**.

---

# 19. Testing

**Framework:** `pytest` 8.3.4 + `pytest-asyncio` 0.25.0 (`asyncio_mode = auto` in `pytest.ini`) + `pytest-cov`.

**Structure:** 11 test files under `backend/tests/`, **45 tests total** (verified via `pytest --collect-only`), all passing in this environment after two environment fixes (Section 22).

**Markers:**
- `@pytest.mark.slow` — tests that load the real BGE-M3/cross-encoder models (slow on first run due to weight download).
- `@pytest.mark.integration` — tests that need a reachable PostgreSQL (via the `db_session` fixture in `conftest.py`, which calls `pytest.skip(...)` rather than failing if the DB can't be reached — meaning these tests **degrade to skipped**, not failed, when run without Docker up).

**Fixtures (`conftest.py`):** `db_session` (creates all tables against the real configured `DATABASE_URL`, yields a session, rolls back after), `organization` (creates one `Organization` row per test).

| Test file | What It Validates | Why Important |
|---|---|---|
| `test_rrf.py` (4 tests) | RRF formula matches the exact spec (`k=60`), handles chunks present in only one ranking, respects `top_k`, handles empty input | The core fusion math — a silent formula bug here would degrade every single retrieval |
| `test_bm25.py` (3 tests) | Okapi BM25 actually ranks a keyword-relevant doc above an irrelevant one; every candidate gets a rank | Confirms this is real BM25, not a placeholder |
| `test_chunking.py` (4 tests) | Short text → 1 chunk; empty text → 0 chunks; long text splits with the target token budget; a corrupted file raises `CorruptedPDFError` | Chunking correctness directly affects retrieval quality |
| `test_llm_json.py` (7 tests) | Valid JSON parses; markdown-fenced JSON is stripped and parses; missing fields raise `ValidationError`; out-of-range confidence raises; no-braces input raises `ValueError`; malformed-but-braced input raises `JSONDecodeError`; the `REQUIRES_HUMAN_REVIEW` sentinel is a valid shape | Directly tests the anti-hallucination JSON contract |
| `test_excel_service.py` (7 tests) | Question-column detection (exact match, case variants, ambiguous → raises); invalid workbook (empty, corrupted) raises; export preserves row order and populates answers; export prefers `human_answer` over the AI answer | Confirms the export never silently drops a human correction |
| `test_confidence_and_human_review.py` (6 tests) | Confidence weights sum to 1.0; the formula matches a manually-computed expected value; output is clamped to [0,1]; the human-review gate downgrades low-confidence answers while preserving the answer text; high-confidence answers pass through untouched; `generate_answer` with zero context immediately returns `REQUIRES_HUMAN_REVIEW` without an LLM call | Directly tests the confidence/safety logic |
| `test_embedding_model.py` (4 tests, `slow`) | BGE-M3 loads for real; output is 1024-dim; output is L2-normalized (norm≈1.0); no NaNs; semantically similar sentences score higher cosine similarity than dissimilar ones | Proves this is a real model, not a stub — **verified passing in this environment** |
| `test_reranker_model.py` (2 tests, `slow`) | The cross-encoder loads for real and produces scores; a relevant chunk ranks above an irrelevant one | Same purpose for the reranker — **verified passing, real margin ~6.5 vs ~−11.4** |
| `test_models_and_tenant_isolation.py` (3 tests, `integration`) | A document belongs to its organization; the `UNIQUE(job_id, row_number)` constraint actually raises `IntegrityError` on a duplicate; org A's query never returns org B's chunk | Directly tests multi-tenancy and idempotency at the DB level — **verified passing against live Docker Postgres** |
| `test_celery_idempotency.py` (2 tests, `integration`) | `_existing_row_numbers` correctly reflects which rows are already done; a `COMPLETED` job's processing function returns immediately without re-parsing the file (verified via `monkeypatch` asserting `parse_questionnaire` is never called) | Directly tests the crash-resume logic |
| `test_api_health.py` (3 tests) | `/api/health` returns the expected shape; `/api/health/config` never leaks the actual Groq key value; `/api/openapi.json` is served | Confirms the API is wired up and doesn't leak secrets, using `httpx.AsyncClient` against the FastAPI app in-process (`ASGITransport`) — no real network call |

**Mocking:** minimal — `monkeypatch` is used exactly once (`test_celery_idempotency.py`, to assert a function is *not* called). The ML-model tests and the LLM-JSON tests deliberately do **not** mock the model/JSON parsing — they run the real thing. There is no mock LLM provider used anywhere in the test suite.

**Coverage:** `pytest-cov` is a listed dependency; **not clearly identifiable** whether a coverage report/threshold is actually enforced anywhere (no `--cov` invocation or coverage config found committed).

**What is NOT tested:** the FastAPI upload endpoints themselves (`upload_document`, `upload_questionnaire`) have no dedicated test file exercising file upload end-to-end through the HTTP layer; the SSE endpoint has no test; the frontend has zero automated tests (no Jest/Vitest/Playwright config or test files exist under `frontend/`).

---

# 20. Environment & Configuration

**Backend (`backend/.env`, loaded via `pydantic-settings`'s `SettingsConfigDict(env_file=".env")` in `app/core/config.py`):**

| Variable | Purpose | Sensitive? |
|---|---|---|
| `DATABASE_URL` | Postgres connection string | Contains a password (default `postgres:postgres`, dev-only) |
| `REDIS_URL` | Redis connection string | No secret by default |
| `UPLOAD_DIR`, `MAX_UPLOAD_SIZE_MB` | Storage config | No |
| `EMBEDDING_MODEL`, `RERANKER_MODEL` | Model identifiers | No |
| `GROQ_API_KEY` | Groq auth | **Yes** — never logged (redacted), never returned by any API response |
| `GROQ_MODEL`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL` | LLM config | No |
| `NEXT_PUBLIC_API_URL` | Present in backend `.env` for reference but actually consumed by the **frontend** build | No |
| `CORS_ORIGINS` | Allowed origins | No |
| `DEV_AUTH_ORG_ID`, `DEV_AUTH_USER_EMAIL` | Dev-auth defaults | No |

**Frontend (`frontend/.env.local`):** only `NEXT_PUBLIC_API_URL` — by Next.js convention, anything prefixed `NEXT_PUBLIC_` is bundled into client-side JavaScript and is **not** a place to ever put a secret; this project correctly keeps `GROQ_API_KEY` out of any `NEXT_PUBLIC_*` variable.

**Dev vs. production:** no separate `.env.production`/`.env.staging` files exist; the only environment differentiation present is the local port remapping (5433/8001/3001 instead of 5432/8000/3000) documented in `docs/deployment.md`, made necessary by other unrelated processes already occupying the default ports on the development machine — not a dev/prod distinction in the conventional sense.

**Secrets never exposed:** confirmed by `tests/test_api_health.py::test_config_health_does_not_expose_secrets`, and by the `_redact_sensitive` log processor.

---

# 21. Deployment & Infrastructure

**Docker Compose (`docker-compose.yml`):** two services — `postgres` (`pgvector/pgvector:pg16` image, named volume `trustfill_postgres_data`, healthcheck via `pg_isready`) and `redis` (`redis:7-alpine`, named volume `trustfill_redis_data`, healthcheck via `redis-cli ping`). **The FastAPI backend and the Celery worker are NOT containerized in this compose file** — a `backend/Dockerfile` exists (Python 3.12-slim base, installs `requirements.txt`, creates storage dirs, `EXPOSE 8000`, `CMD uvicorn ...`) but it is not referenced by any `docker-compose.yml` service; in this project's actual local setup, the backend and worker run directly on the host (inside a Python venv), only the data layer is containerized.

**How it would run in production (based on what exists, being explicit about gaps):**
- Postgres and Redis: as-is via the existing Compose file (or managed equivalents — Supabase Postgres is explicitly documented as a drop-in `DATABASE_URL` swap in `docs/database.md`, though never actually tested against a live Supabase instance in this project).
- Backend: the existing `Dockerfile` could be built and run as a container, but would need its `docker-compose.yml` service added (**not currently present**) with `DATABASE_URL`/`REDIS_URL` pointed at the other containers by service name rather than `localhost`.
- Celery worker: would need its own container/process running `celery -A app.workers.celery_app worker` — no separate Dockerfile/service exists for this in the current setup; the README documents running it as a local process (`--pool=solo` specifically called out as required on Windows).
- Frontend: `next build && next start`, or a static/edge deployment target (Vercel, etc.) — **not clearly identifiable** whether any specific hosting target was set up; only local `npm run dev`/`npm run build` were exercised.
- Health checks: `/api/health` exists and is suitable for a container orchestrator's liveness/readiness probe, but no actual Kubernetes/orchestrator manifest exists in the repo.

**Networking/ports (as actually configured, with the reason documented in `docs/deployment.md`):** Postgres published on host `5433` (container `5432`) — remapped because port `5432` was already occupied by an unrelated native Postgres install on the dev machine; backend on `8001`; frontend on `3001` — both remapped for the same reason (unrelated Node processes already on `8000`/`3000`).

**CI/CD:** **not present** — no `.github/workflows` or equivalent pipeline configuration exists anywhere in the repository.

---

# 22. Design Decisions & Tradeoffs

### Decision: PostgreSQL + pgvector, not a dedicated vector database
**Why?** One database for both relational data (jobs, results, tenants) and vector search, avoiding the operational overhead of running/syncing two separate datastores.
**Alternative:** Pinecone, Weaviate, Qdrant, or Chroma as a dedicated vector store.
**Tradeoff:** pgvector's HNSW implementation and query throughput at very large scale (tens of millions of vectors) generally lag purpose-built vector databases, and there's no built-in multi-region vector replication; in exchange you get transactional consistency between your vectors and your relational data (e.g., a chunk and its parent document row can never disagree about existing), and one less system to operate. At this project's scale (a handful of policy documents per tenant), this tradeoff clearly favors simplicity.

### Decision: Application-layer BM25, not a native full-text-search-as-BM25 shortcut
**Why?** Postgres's `ts_rank` is not the Okapi BM25 formula; calling it "BM25" would be inaccurate. The project's own spec explicitly forbade this shortcut.
**Alternative:** Just use `ts_rank` and call it "keyword search" without claiming BM25; or stand up Elasticsearch/OpenSearch for real, indexed BM25 at scale.
**Tradeoff:** Real BM25 is computed fresh over the FTS candidate set on every query rather than via a persistent, pre-built BM25 index — correct, but doesn't scale to a very large candidate set the way a dedicated search engine's persistent index would; isolated behind `KeywordRetriever` specifically so it could be swapped later.

### Decision: Celery + Redis, not a heavier message broker
**Why?** Redis was already needed for Pub/Sub (SSE), so reusing it as the Celery broker avoids standing up a third piece of infrastructure (e.g., RabbitMQ or Kafka).
**Alternative:** RabbitMQ (more robust broker semantics, e.g., proper acknowledgment/dead-lettering) or Kafka (for much higher throughput / log-based replay).
**Tradeoff:** Redis-as-broker has weaker delivery guarantees than RabbitMQ and no built-in dead-letter queue; acceptable here because job volume is modest and idempotency is handled at the application/DB level regardless.

### Decision: Row-level multi-tenancy (shared schema + `organization_id` column), not schema-per-tenant
**Why?** Simpler migrations (one schema to evolve, not N), simpler connection management (one connection pool, not one per tenant).
**Alternative:** A separate Postgres schema (or database) per tenant.
**Tradeoff:** Isolation depends on every query remembering the filter (an application-code discipline, not a database-enforced guarantee) — schema-per-tenant would make cross-tenant leakage structurally impossible (a connection literally can't see another schema's tables) at the cost of much more complex migration/connection-pooling logic. Documented explicitly as a real gap in Section 16.

### Decision: Groq primary / Ollama fallback, not a single provider
**Why?** Groq gives fast hosted inference when available; Ollama guarantees the system works with **zero mandatory paid infrastructure**, per the project's own cost constraint.
**Alternative:** OpenAI/Anthropic APIs (explicitly excluded by the project's spec, to avoid paid dependencies) or a single always-local model.
**Tradeoff:** Two provider code paths to maintain (`GroqProvider`, `OllamaProvider`) behind one `LLMProvider` interface; the fallback model (`llama3.2:1b`) is small enough to be noticeably more conservative/error-prone than Groq's hosted 8B-class model — verified directly during development, where the 1B local model frequently answered `REQUIRES_HUMAN_REVIEW` even on well-evidenced questions.

### Decision: SSE, not WebSockets, for live progress
**Why?** Progress updates only flow server→client; SSE is simpler to implement (a plain HTTP streaming response) and the browser's native `EventSource` handles reconnection semantics without extra client code.
**Alternative:** WebSockets (bidirectional, more complex, unnecessary here) or plain polling (simpler but wasteful/laggy).
**Tradeoff:** SSE over HTTP/1.1 has a per-browser concurrent-connection-per-origin limit (not hit at this project's scale) and can be less firmly supported by some intermediary proxies than a plain polling `GET`.

### Decision: `async`/`await` throughout the backend, not a purely synchronous Flask/Django-style app
**Why?** FastAPI's async support lets I/O-bound work (DB queries, HTTP calls to Groq/Ollama) run concurrently without needing a large worker-process pool.
**Tradeoff:** Real, encountered cost — **psycopg's async mode is fundamentally incompatible with Windows' default `ProactorEventLoop`**, causing every DB-touching integration test to silently skip on this development machine until an explicit `asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())` was added to `app/core/database.py`. This is a genuine, non-obvious platform gotcha worth knowing cold for an interview (see Section 23 for the full story).

### Decision: shadcn/ui on `@base-ui/react`, encountered mid-build as a version surprise
**Not really a deliberate choice** so much as a real gotcha: this project's `shadcn` CLI version scaffolds components on top of `@base-ui/react` rather than the more commonly-documented Radix UI primitives, so the polymorphic-rendering prop is `render={<Link .../>}`, not the `asChild` pattern that most shadcn tutorials show. Several pages had to be fixed after a TypeScript compile error surfaced this (`Property 'asChild' does not exist on type ...`).

---

# 23. Problems, Challenges & Solutions

| Challenge | Why It Was Difficult | Solution | Result |
|---|---|---|---|
| psycopg async mode crashes under Windows' default event loop | The error (`Psycopg cannot use the 'ProactorEventLoop' to run in async mode`) only surfaces the moment a real async DB connection is attempted — every DB-touching integration test was **silently skipping** (via `conftest.py`'s `pytest.skip` on connection failure) rather than loudly failing, which masked the real cause until the skip reasons were inspected directly (`pytest -rs`) | Set `asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())` at the top of `app/core/database.py`, guarded by `sys.platform == "win32"`, so it runs before any event loop/connection is created, regardless of entrypoint (uvicorn, Celery, pytest, or a standalone script) | All 5 previously-skipped integration tests started passing immediately (40→45 passing) |
| `transformers` refused to load BGE-M3's checkpoint with the originally-pinned `torch==2.5.1` | A security fix in `transformers` (CVE-2025-32434) blocks `torch.load` on non-safetensors checkpoints unless `torch>=2.6`; BGE-M3's Hugging Face repo only ships a `pytorch_model.bin`, not a safetensors file, so this wasn't optional to work around | Upgraded the pinned dependency to `torch==2.6.0` (root-caused via the traceback rather than pinning `transformers` down or disabling the safety check) | BGE-M3 loads successfully; verified via `tests/test_embedding_model.py` |
| Loading a 2.2GB embedding model on a development machine with only ~7.3GB total RAM (and often well under 1GB free) | Model loading intermittently crashed with a low-level Windows access violation or a silent process kill rather than a clean Python exception, making it hard to distinguish "code bug" from "out of memory" | Diagnosed via direct memory monitoring (`Get-CimInstance Win32_OperatingSystem`) showing near-zero free memory at crash time; added `low_cpu_mem_usage=True` (via the `accelerate` package) to both model constructors to reduce peak memory during loading, and simply retried when memory happened to be less constrained | Successful loads were achieved and verified by tests; this remains an environment constraint, not something "solved" outright — documented honestly rather than papered over |
| Docker Desktop failed to start on the development machine | A stale internal Unix-socket file (`...\Docker\run\dockerInference`, part of an unrelated optional "Model Runner" feature) caused Docker's backend service to crash on every launch attempt; safe fixes (deleting/renaming the file, removing it via the `docker-desktop` WSL distro) did not clear it, and editing Docker Desktop's own settings file was correctly blocked by the coding agent's safety policy as an out-of-scope system change | Documented as a blocker requiring a Windows restart (the standard fix for this class of stale-socket issue); resolved later when the user rebooted the machine | Once resolved, `docker compose up -d` succeeded, migrations applied cleanly, and all integration tests + the RAG eval script ran against real infrastructure |
| A newer `shadcn` CLI scaffolded components on `@base-ui/react` instead of the commonly-documented Radix primitives | `<Button asChild><Link .../></Button>` — the standard shadcn/Radix pattern — failed to typecheck, since this version's `Button` has no `asChild` prop at all | Switched every polymorphic `Button` usage to the `render={<Link .../>}` prop pattern that `@base-ui/react` actually uses | `npx tsc --noEmit` and `npx eslint .` both report zero errors |
| Small local LLM (`llama3.2:1b`) being overly conservative | During evaluation, the 1B model frequently answered `REQUIRES_HUMAN_REVIEW` even when the evidence directly supported an answer, resulting in a 0% "Answer Support Rate" in one full evaluation run | Not "fixed" — this is an accepted, honestly-reported limitation of using a very small local fallback model; a larger model (Groq's hosted 8B-class model, or a larger local Ollama model on more capable hardware) would be expected to answer more of the evaluable questions | Reported as-is in the evaluation results rather than adjusted/hidden; the *retrieval* side of the same run scored 100% Recall@5/@10/Reranker-Recall@3, isolating the limitation specifically to the small generation model, not the retrieval pipeline |

---

# 24. Project Metrics

**Only numbers actually measured in this environment are listed. Nothing here is invented.**

| Metric | What it measures | How it was measured | Value |
|---|---|---|---|
| Automated test pass rate | Correctness of retrieval math, chunking, LLM-JSON validation, Excel I/O, confidence scoring, tenant isolation, idempotency | `pytest` run against live Docker Postgres + Redis | **45 / 45 passing** (40 unit-level, 5 requiring a live database) |
| Embedding dimensionality | BGE-M3 output shape | `len(model.encode_one(...))` in `tests/test_embedding_model.py` | **1024** |
| Embedding normalization | Whether output vectors are unit-length | L2 norm computed directly on a real encoded vector | **1.0000** (norm) |
| Embedding NaN check | Numerical stability of real model output | `any(v != v for v in vec)` across a batch | **0 NaNs found** |
| Cross-encoder discrimination | Whether the reranker actually distinguishes relevant from irrelevant text | Direct `model.score()` call, one relevant vs. one irrelevant chunk | Relevant: **6.52**, Irrelevant: **−11.37** (≈18-point margin) |
| RRF formula correctness | Whether the fused score matches the documented formula exactly | Manual expected-value calculation compared against `reciprocal_rank_fusion()` output in `tests/test_rrf.py` | Matches to floating-point precision (`abs(diff) < 1e-9`) |
| Confidence formula weight sum | Whether the 4 confidence weights are a valid convex combination | `WEIGHT_RERANK + WEIGHT_AGREEMENT + WEIGHT_EVIDENCE + WEIGHT_LLM` | **1.0** exactly |
| Live schema verification | Whether the Alembic migration produces the intended schema on real Postgres | `\dt`, `\di`, `\dx` against the live Docker container | **6 tables**, pgvector **0.8.6**, HNSW index, GIN index, all present |
| RAG evaluation — Recall@5 | Whether the correct evidence chunk appears in the top-5 vector-search results, for answerable questions | `scripts/run_rag_eval.py` against the real ingested sample policy PDF | **5/5 = 100%** (n=5 answerable questions in the 8-question sample set) |
| RAG evaluation — Recall@10 | Same, top-10 | Same run | **5/5 = 100%** |
| RAG evaluation — Reranker Recall@3 | Whether the correct chunk survives into the post-rerank top-3 | Same run | **5/5 = 100%** |
| RAG evaluation — Answer Support Rate | Whether the generated answer's text/source overlaps the expected answer fragment | Same run | **0/5 = 0%** in the one fully-completed run (the local LLM returned `REQUIRES_HUMAN_REVIEW` for all 5 that run — see Section 23) |
| RAG evaluation — Human Review Rate | Fraction of all questions routed to human review | Same run | **8/8 = 100%** in that run |

**Explicitly not measured / not claimed:** ingestion throughput (pages/minute), retrieval latency, LLM time-to-first-token, end-to-end request latency, database query performance under load, concurrent-user capacity, RAGAS or any third-party faithfulness/groundedness score, and any Recall/Answer-Support number at a sample size larger than this project's own 8-question dataset. If a resume or interview claims any of these, it would be **unsupported by this codebase** — see Section 31.

---

# 25. Important Code Snippets

## Snippet 1: The Reciprocal Rank Fusion core (`app/rag/rrf.py`)

```python
fused = []
for cid, item in by_chunk.items():
    score = 0.0
    vector_rank = item.get("vector_rank")
    bm25_rank = item.get("bm25_rank")
    if vector_rank is not None:
        score += 1.0 / (k + vector_rank)
    if bm25_rank is not None:
        score += 1.0 / (k + bm25_rank)
    item["rrf_score"] = score
    fused.append(item)
```
**Explanation:** For each chunk seen in either ranking, add `1/(k+rank)` for whichever ranking(s) it appears in. A chunk in both rankings gets both terms added; a chunk in only one gets only that term — it is never penalized with a fabricated worst-case rank for the ranking it didn't appear in.
**Why it exists:** This is the literal implementation of the RRF formula from the specification, with `k` and `by_chunk` construction handling the "may appear in only one list" case explicitly rather than crashing on a missing key.
**Alternative:** A weighted linear combination of normalized raw scores (e.g., min-max scaled cosine similarity + min-max scaled BM25) — rejected because raw score scales aren't directly comparable and normalization introduces its own calibration problems; rank-based fusion sidesteps that entirely.
**Likely interview questions:** "Walk me through what happens if a chunk is #1 in vector search but doesn't appear in the BM25 candidates at all." (Answer: it only gets the `1/(60+1)` term; it can still rank highly in the fused list purely on vector strength.)

## Snippet 2: The zero-hallucination gate before ever calling the LLM (`app/services/llm_service.py`)

```python
if not context:
    return {
        "answer": REQUIRES_HUMAN_REVIEW,
        "raw_llm_confidence": 0.0,
        "final_confidence": 0.0,
        "source_clause": "",
        "status": REQUIRES_HUMAN_REVIEW,
        "provider_used": None,
        "reason": "no_evidence_retrieved",
    }
```
**Explanation:** If reranking produced zero selected chunks, the function returns immediately — no network call to Groq/Ollama happens at all.
**Why it exists:** Saves an LLM call that would have no evidence to work with, and removes any possibility of the model answering from parametric/world knowledge because it was simply never given the chance to try.
**Alternative:** Still call the LLM with an empty context and rely on the system prompt to make it refuse — rejected, because it trusts the model's compliance rather than making the refusal structurally guaranteed by the calling code.
**Likely interview questions:** "What's the difference between this early return and the LLM voluntarily returning `REQUIRES_HUMAN_REVIEW`?" (Answer: this path never touches the network/model at all; the other path is the model's own JSON output being honored — both end in the same status, but only one involves a model call and a `provider_used` value.)

## Snippet 3: The Windows event-loop fix (`app/core/database.py`)

```python
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
```
**Explanation:** Forces Python's asyncio to use the Selector-based event loop instead of the Proactor-based one that's the Windows default, before the SQLAlchemy async engine (which uses psycopg in async mode) is even constructed.
**Why it exists:** psycopg's async implementation raises `InterfaceError` under `ProactorEventLoop` — this line is the entire fix for a bug that otherwise makes every async DB operation fail on Windows.
**Alternative:** Switch the DB driver to `asyncpg` (which doesn't have this restriction) — a legitimate alternative not taken here, likely because psycopg (v3) was already chosen for its ability to serve both the async application and Alembic's synchronous migration runner from the same driver family.
**Likely interview questions:** "How did you even find this?" (Answer: integration tests were silently *skipping*, not failing, until `pytest -rs` was used to print skip reasons, which surfaced the actual `psycopg.InterfaceError` message.)

---

# 26. Beginner Explanation

> Imagine the project as a very organized research assistant who is also extremely honest about what they don't know.

You hand this assistant a filing cabinet full of your company's security policies (the PDFs). Before doing anything else, they read every page, and instead of trying to memorize the whole cabinet, they cut each page into small note cards (chunks) of about a paragraph each, and — for every note card — they write a numerical "fingerprint" (the embedding) that captures its meaning, not just its exact words. They pin all the note cards, fingerprints and all, onto a giant, searchable corkboard (the database with pgvector).

Now someone hands the assistant a huge stack of questionnaire forms. For each question, the assistant doesn't just grab one note card and answer — they do two separate searches at once: one by *meaning* (which note cards' fingerprints are closest to this question's fingerprint?) and one by *exact words* (which note cards actually contain the words in this question?). They combine both search results into one ranked shortlist using a specific, fair voting method (RRF) so neither search style dominates unfairly. Then, because that shortlist might still have some so-so matches, they take a closer, slower look at just those top 15 cards — reading each one carefully side-by-side with the question (the cross-encoder) — and pick the best 3 to 5.

Only *then* do they write an answer, and they write it strictly using only what's on those note cards — never from what they personally "already knew" — and if the note cards don't actually answer the question, they say so plainly instead of guessing. Every answer comes with a note of how confident they are, blending how good the note cards were with how confident they personally feel. Finally, they hand every single answer to a human reviewer, who can see the exact note cards used, and approve, fix, or reject each one before anything goes into the final completed questionnaire.

**Beginner → Intermediate → Advanced:**

- **Beginner:** "It searches your documents and uses AI to answer questions about them, then a person checks the answers."
- **Intermediate:** "It's a hybrid-retrieval RAG pipeline — dense vector search plus BM25 keyword search, fused with Reciprocal Rank Fusion, reranked by a cross-encoder, then passed to an LLM constrained to a strict JSON schema — running asynchronously via Celery/Redis so uploads don't block on the actual processing."
- **Advanced:** "It's a multi-tenant, row-isolated FastAPI/PostgreSQL+pgvector system where the retrieval algorithms (RRF, BM25) are decoupled from the model layer (BGE-M3, a cross-encoder, two swappable LLM providers behind a common interface) and from the orchestration layer (Celery tasks that are idempotent via a unique DB constraint and resumable via a completed-rows check), with an application-level confidence score that deliberately doesn't trust the LLM's self-report alone, and a human-review gate that's structurally impossible to bypass for empty-evidence cases because the LLM is never even called in that case."

---

# 27. Interview Preparation

## 30-second explanation
"TrustFill is a RAG system I built that answers enterprise security questionnaires by retrieving evidence from uploaded policy PDFs using hybrid vector-plus-BM25 search fused with Reciprocal Rank Fusion, reranking with a cross-encoder, and generating a strictly-JSON-validated answer with an LLM that's required to say 'I don't know' rather than hallucinate — with every answer reviewed by a human before export."

## 1-minute explanation
Add to the above: "It's built as a real distributed system, not a script — FastAPI for the API, Celery and Redis for asynchronous processing so a questionnaire upload doesn't block on potentially minutes of ML work, PostgreSQL with the pgvector extension so I get both relational integrity and vector search in one database, and Server-Sent Events over Redis Pub/Sub for live progress in the Next.js frontend. Multi-tenancy is row-level, filtered by an organization id on every single query. I put real engineering rigor into the things that are easy to fake in a demo project — the BM25 is actually the Okapi formula, not Postgres's `ts_rank` mislabeled; idempotency is enforced by a real unique database constraint, not just app-level logic; and I have 45 automated tests, including ones that load the real embedding and reranker models and verify they behave correctly, not mocks."

## 3-minute explanation
Use the Executive Summary in Section 2 verbatim — it already covers architecture, key decisions, and the real challenges (Windows/psycopg, the torch/transformers CVE compatibility break, and the honest evaluation result).

---

# 28. Likely Interview Questions

### Basic
**Q: What does this project do?**
*Testing:* baseline comprehension.
*Strong answer:* Section 1/2.
*Follow-up:* "Who's the user?" → security/compliance teams answering vendor questionnaires.

**Q: What's the tech stack?**
*Testing:* breadth of exposure.
*Strong answer:* Section 3 table, hit the highlights: FastAPI, PostgreSQL+pgvector, Celery/Redis, Next.js, BGE-M3, a cross-encoder, Groq/Ollama.

**Q: Why did you choose FastAPI over Flask/Django?**
*Testing:* framework awareness.
*Strong answer:* Native async support was needed for the DB layer and for calling external LLM APIs concurrently; automatic OpenAPI docs generation (`/api/docs`) came for free; Pydantic integration meant the same validation library handles both API schemas and the LLM's own output schema.
*Follow-up:* "What would you lose moving to Flask?" → would need Quart or an extension for real async support, and would hand-roll request validation.

### Intermediate
**Q: Walk me through what happens when a user uploads a questionnaire, end to end.**
*Testing:* whether you actually understand your own system, not just describe it abstractly.
*Strong answer:* Flow B in Section 6, naming actual files/functions.
*Follow-up:* "What if the Celery worker isn't running at all?" → the job sits in `PENDING` forever in the Redis queue; the API call still returns 201 successfully because enqueueing doesn't wait for a consumer.

**Q: How do you prevent duplicate results if a worker crashes and restarts?**
*Testing:* distributed-systems correctness.
*Strong answer:* Section 10's idempotency writeup — the `UNIQUE(job_id, row_number)` constraint is the actual guarantee; the in-memory already-done check is an optimization on top of it.
*Follow-up:* "What if two different job rows genuinely need the same row_number?" → they can't — `row_number` comes from the DataFrame's own index, unique per job by construction.

**Q: Why hybrid search instead of just vector search?**
*Testing:* IR fundamentals.
*Strong answer:* vector search can under-weight exact keyword/acronym matches (e.g., "RTO", "AES-256"); BM25 catches those; fusing both catches more of the actual relevant set than either alone.
*Follow-up:* "How would you measure whether hybrid actually helps over vector-only here?" → honestly, this project's eval harness doesn't currently run that specific ablation (vector-only vs. hybrid) — it would need to be added by running retrieval twice per question and comparing Recall@K, which is a legitimate documented gap, not something I've measured.

### Advanced
**Q: Your confidence score blends 4 signals with fixed weights. How would you validate those weights are actually good?**
*Testing:* whether you'll bluff on ML rigor.
*Strong answer:* Be honest — Section 10's answer: the weights are engineering judgment, not fit to labeled data; a proper validation would need a labeled (question, correct-or-not) dataset and a calibration technique (e.g., logistic regression on the four signals against that label, or at minimum a reliability diagram).

**Q: What's the actual isolation boundary between tenants — is it enforced by the database or by your code?**
*Testing:* whether you understand the real security posture, not just that isolation "exists."
*Strong answer:* Section 16 — application-code convention (every query filters `organization_id`), not a database-level Row Level Security policy or separate schema; a real, acknowledged gap if a future query forgot the filter.

### System Design
**Q: How would you scale this to 100x the current document/question volume?**
*Testing:* scaling instincts.
*Strong answer:* Multiple Celery worker processes/machines already work today (Celery is designed for that; `worker_prefetch_multiplier=1` was deliberately set so one worker doesn't hoard tasks); pgvector/HNSW would need tuning (`m`/`ef_construction`) or a move to a dedicated vector DB at very large scale; BM25's per-query rebuild over the FTS candidate set would need revisiting if candidate sets grew large; add pagination to the list endpoints, which currently return unbounded result sets.

### Backend
**Q: Why is `parse_questionnaire` called synchronously inside the upload request instead of deferred to the worker?**
*Testing:* whether "always defer to a worker" is understood as a rule of thumb, not dogma.
*Strong answer:* Deliberate — it lets a malformed/ambiguous file be rejected immediately with a clear `400`, rather than the user seeing a "success" response and only discovering the problem later when a job fails. It's a genuine latency-vs-user-experience tradeoff.

### Database
**Q: Why HNSW over IVFFlat for the vector index?**
*Testing:* pgvector specifics.
*Strong answer:* Section 8 — HNSW gives good recall without needing a training step tied to a fixed table size the way IVFFlat's `lists` parameter does, which suits a table that grows incrementally.

### Distributed Systems
**Q: What guarantees does Celery + Redis actually give you here, and what doesn't it guarantee?**
*Testing:* whether "I used a queue" is understood at a shallow or deep level.
*Strong answer:* Section 13 — `task_acks_late` means a crashed worker's task is redelivered; it does *not* give you exactly-once delivery, hence the DB-level unique constraint doing the real idempotency work; Redis Pub/Sub itself has no message persistence/replay, which is why the frontend also does a plain fetch as a fallback rather than relying purely on SSE.

### AI/ML
**Q: How do you know the cross-encoder is actually running and not just cosine similarity relabeled?**
*Testing:* rigor/honesty about "real ML."
*Strong answer:* `tests/test_reranker_model.py` runs the actual `sentence_transformers.CrossEncoder`, verified in this session to produce a real relevance-logit margin (6.52 vs. −11.37) between a relevant and irrelevant chunk — this couldn't come from a stubbed function.

### Security
**Q: How do you stop someone from uploading a malicious file?**
*Testing:* input validation thinking.
*Strong answer:* Section 15's table — extension, MIME type, and magic-byte checks; be honest that there's no antivirus/malware scan of the actual file bytes.

### Performance
**Q: What's the single biggest performance bottleneck in this system right now?**
*Testing:* self-awareness about the actual implementation, not a generic answer.
*Strong answer:* The LLM call itself (a network round-trip, or a full local-model forward pass) dominates per-question latency; it's also the one stage with no caching at all — asking the same question twice re-runs the entire pipeline including a fresh LLM call.

### Testing
**Q: Why do your ML-model tests not mock the model?**
*Testing:* testing philosophy.
*Strong answer:* the project's own explicit requirement was "no fake ML" — a mocked embedding model would prove nothing about whether BGE-M3 actually produces valid, normalized, non-NaN 1024-dim vectors; the tests are marked `slow` specifically because they pay the real cost of loading real weights, which is the tradeoff for genuine confidence.

---

# 29. "Why did you use X?" Questions

- **Why FastAPI?** Native async, automatic OpenAPI docs, Pydantic-based validation shared between API schemas and the LLM output schema.
- **Why PostgreSQL + pgvector (not a dedicated vector DB)?** One transactionally-consistent system for both relational and vector data; Section 22.
- **Why Redis (not Kafka/RabbitMQ)?** Already needed for Pub/Sub; reused as the Celery broker to avoid a third infrastructure piece.
- **Why Celery?** Mature, well-understood Python task queue with built-in retry/ack semantics that fit a synchronous-worker-process model naturally alongside `asyncio.run()` for the actual async work.
- **Why Next.js (App Router)?** File-based routing, built-in TypeScript/Tailwind tooling, and route groups (`(shell)`) that let the dashboard chrome wrap most pages while `/login` opts out cleanly.
- **Why BGE-M3 specifically?** A strong, free, locally-runnable multilingual embedding model with a 1024-dim output — no per-call API cost, and satisfies the project's zero-mandatory-paid-infrastructure constraint.
- **Why a cross-encoder for reranking (not just a bigger vector top-K)?** Cross-encoders score the query and document jointly and are demonstrably better at fine-grained relevance discrimination than cosine similarity — verified directly in this project's own tests.
- **Why RRF for fusion (not a weighted score blend)?** Rank-based fusion avoids the need to calibrate two differently-scaled scores (cosine distance vs. BM25 score) against each other.
- **Why real Okapi BM25 instead of Postgres `ts_rank`?** `ts_rank` is a different (non-BM25) relevance heuristic; the project's spec explicitly required not mislabeling it.
- **Why Groq with an Ollama fallback (not just OpenAI)?** OpenAI/Anthropic APIs were explicitly excluded by the project's cost constraint; Groq is fast hosted inference when a key is available, Ollama guarantees the system runs with zero paid dependency at all.
- **Why asynchronous (Celery) processing instead of synchronous?** A questionnaire can have hundreds of rows, each needing an embedding call, two retrieval queries, a rerank pass, and an LLM call — far too slow to hold an HTTP request open for.
- **Why SSE instead of polling or WebSockets?** One-directional progress updates fit SSE's model exactly; simpler than WebSockets, more real-time than polling.
- **Why is there no JWT/OAuth?** The project's scope was to demonstrate multi-tenant architecture end-to-end; the dev-auth layer was explicitly designed (per its own docstring) to be swapped for real auth later without touching route logic, since every route already depends on an abstract `OrgContext`.

---

# 30. Deep-Dive Questions Interviewers May Ask

**"What happens if two Celery workers pick up the same job at once?"** Both would compute a similar `already_done` set and could attempt the same row; the `UNIQUE(job_id, row_number)` constraint means only one insert wins, the other hits `IntegrityError`, which is caught and treated as a benign duplicate-skip, not a crash.

**"What happens when Redis is unavailable?"** `/api/health` reports it as disconnected; `task.delay(...)` calls to enqueue work would fail (uncaught in the current code, surfacing as a 500 on upload); an open SSE connection would fail to subscribe.

**"How do you prevent prompt injection from a malicious PDF?"** Honestly: only via the system prompt's instruction to treat the evidence as information, not commands — there's no dedicated injection-detection step or sanitization of retrieved chunk content beyond the `[Evidence N | page P]` labeling. This is an acknowledged gap (Section 15).

**"Why does reranking improve retrieval, mechanistically?"** A bi-encoder (used for the initial vector search) compresses each piece of text into one fixed vector *independently* of the query, so any query-specific nuance is lost at index time; a cross-encoder sees the query and document together in one forward pass and can attend across both, at the cost of not being pre-computable/indexable — hence using it only on the small, already-narrowed candidate set.

**"How did you measure Recall@5?"** `scripts/run_rag_eval.py` ingests the real sample policy PDF, runs the actual retrieval pipeline for each of the 8 eval questions, and checks whether a substring from the expected source section appears in the top-5 vector-search results' content — measured, not estimated, but on a very small (n=5 answerable) hand-built dataset, not an external benchmark.

**"How do you prevent cross-tenant data leakage?"** Section 16 in full — every query filters `organization_id`; verified by a dedicated test; the honest caveat is that this is application-code discipline, not a database-enforced constraint.

**"What happens if the LLM provider times out?"** The Ollama client uses a 60-second `httpx` timeout; a timeout raises `httpx.HTTPError`, caught and re-raised as `LLMUnavailableError`, which causes `generate_answer` to move on to the next provider (or refuse, if it was the last one).

**"Why `task_acks_late=True` and what's the tradeoff?"** A task is only removed from the Redis queue after it *completes* — so a worker crash mid-task means the task gets redelivered to another worker, which is why idempotency (the unique constraint) is load-bearing, not decorative. The tradeoff: if a task *doesn't* actually crash but just runs very long, it stays "in flight" and un-acknowledged for that whole duration, which is fine for this project's workloads but would need tuning (e.g., visibility timeouts) at much larger scale.

---

# 31. Resume Claims Verification

| Resume Claim | Evidence in Code | Confidence | How to Explain in Interview |
|---|---|---|---|
| "Built a multi-tenant FastAPI + PostgreSQL/pgvector backend" | `app/core/security.py`, `app/models/*`, live-verified schema (Section 8/24) | **High** | Describe the `organization_id`-filtered query pattern directly; be ready to name the actual isolation gap (no DB-level RLS) if pushed |
| "Storing 1024-dimensional BGE-M3 embeddings" | `EMBEDDING_DIM = 1024` in `embedding_model.py`; verified live | **High** | Cite the exact test that verified it |
| "Hybrid retrieval fusing BM25 and dense vector search via Reciprocal Rank Fusion" | `app/rag/bm25.py`, `vector_retriever.py`, `rrf.py` | **High** | Walk through the formula and `k=60` from memory |
| "Cross-encoder reranking" | `app/ml/reranker_model.py`, real verified score margin | **High** | Cite the 6.52 vs. −11.37 example directly |
| "Groq and Ollama LLM integration with a strict JSON contract" | `app/ml/llm/*`, `app/schemas/llm.py`, `llm_service.py` | **High** | Explain the retry-then-refuse flow |
| "Asynchronous, idempotent, crash-safe processing pipeline" | `UNIQUE(job_id, row_number)`, `_existing_row_numbers`, `task_acks_late=True` | **High** | Be precise: idempotency is a DB constraint, not just in-memory logic |
| "Live progress via Server-Sent Events" | `jobs.py::job_events`, `job_service.py`, `useJobEvents.ts` | **High** | Name the Redis Pub/Sub channel pattern |
| "Evaluation harness measuring Recall@5/@10, Reranker Recall@3" | `scripts/run_rag_eval.py` | **High**, but **flag the sample size** | Say plainly: n=5 answerable questions from the project's own 8-question set, not an external benchmark — a 100% figure here should never be quoted without that context |
| "45 passing automated tests" | Verified via `pytest --collect-only` and a full run in this session | **High** | Know the breakdown: 40 don't need live infra, 5 do (integration) |
| Any specific **ingestion throughput** number (e.g., "pages/minute") | No benchmark of this kind exists anywhere in the codebase or scripts | **Not verifiable — do not claim** | If asked, say it was never benchmarked, not "fast" |
| Any specific **Recall@5 lift percentage** (e.g., "+34% vs. vector-only") | No ablation comparing hybrid vs. vector-only retrieval exists | **Not verifiable — do not claim** | Explain what *would* be needed to measure this (run retrieval twice per question, vector-only and hybrid, compare Recall@K) |
| Any **RAGAS faithfulness score** | `ragas` is not a dependency anywhere in `requirements.txt`; no RAGAS integration exists | **Fabricated if claimed — do not use** | If pressed, say a custom (not RAGAS) evaluation harness exists instead, and describe it honestly |
| Any **latency (e.g., time-to-first-token) number** | No latency benchmarking code exists | **Not verifiable — do not claim** | Same as above — say it wasn't measured |
| Any **"cut review time by X%"** business-impact claim | No production usage / user study exists; there is no "before" baseline to compare against | **Fabricated if claimed — do not use** | This kind of claim requires real usage data this project has never had |

---

# 32. Things I MUST Know Before the Interview

**10 most important concepts:** Reciprocal Rank Fusion (formula + k=60); real Okapi BM25 vs. Postgres `ts_rank`; cross-encoder vs. bi-encoder; the strict-JSON zero-hallucination contract + retry-then-refuse flow; the 4-signal confidence formula and its exact weights; row-level multi-tenancy and its real isolation boundary; Celery idempotency via `UNIQUE(job_id, row_number)`; SSE via Redis Pub/Sub; HNSW vs. IVFFlat; the Windows/psycopg async event-loop incompatibility.

**10 most important files:** `app/rag/pipeline.py`, `app/rag/rrf.py`, `app/rag/bm25.py`, `app/services/llm_service.py`, `app/workers/tasks.py`, `app/core/database.py`, `app/core/security.py`, `alembic/versions/0001_initial_schema.py`, `frontend/app/(shell)/review/[jobId]/page.tsx`, `backend/scripts/run_rag_eval.py`.

**10 most important functions:** `run_retrieval`, `reciprocal_rank_fusion`, `score_candidates` (BM25), `RerankerModel.rerank`, `generate_answer`, `compute_final_confidence`, `apply_human_review_gate`, `_process_questionnaire_async`, `get_org_context`, `ingest_document`.

**10 most important architectural decisions:** PostgreSQL+pgvector over a dedicated vector DB; real application-layer BM25 over `ts_rank`; RRF over score-blending; cross-encoder reranking as a distinct stage; Groq-primary/Ollama-fallback; Celery+Redis for async processing; row-level (not schema-level) multi-tenancy; SSE over WebSockets/polling; a strict Pydantic-validated LLM output contract; an application-level confidence score independent of the LLM's self-report.

**10 metrics to remember (with caveats):** 45/45 tests passing; 1024-dim embeddings; norm ≈ 1.0000, 0 NaNs; cross-encoder margin ≈ 6.52 vs. −11.37; RRF k=60; confidence weights 0.30/0.20/0.15/0.35; 6 database tables; 18 API endpoints; Recall@5/@10/Reranker-Recall@3 = 100% **on n=5**; Answer Support Rate = 0% in the one completed run (small local model limitation, not a retrieval failure).

**10 likely questions:** see Section 28 in full — at minimum, be ready for: "walk me through one question through the pipeline," "how do you guarantee idempotency," "how do you prevent cross-tenant leakage — precisely," "why real BM25 instead of `ts_rank`," "how do you know the cross-encoder is really running," "what happens if both LLM providers are down," "what's your biggest performance bottleneck," "how would you validate the confidence weights," "what's not tested," and "what would you benchmark next."

**10 potential weaknesses/gaps to own proactively:** no DB-level Row Level Security (isolation is application-code discipline); no JWT/OAuth (explicit dev placeholder); no caching layer at all; no pagination on list endpoints; no CI/CD pipeline; no frontend automated tests; no prompt-injection defense beyond the system prompt; retry logic declared (`max_retries=2`) but not actually invoked in the Celery task bodies; the small local LLM fallback under-answers relative to a larger model; no ablation study isolating hybrid retrieval's actual benefit over vector-only.

---

# 33. Final Cheat Sheet

### Architecture
Next.js (client components, `lib/api.ts`) → FastAPI (`app/api/routes`) → services → rag/ml layers → PostgreSQL+pgvector / Redis. Celery worker does the actual ML work; SSE (via Redis Pub/Sub) streams progress back.

### Tech Stack
Python 3.12, FastAPI, SQLAlchemy 2.0 async, Alembic, psycopg3, Celery, Redis, PyMuPDF, pandas/openpyxl, SentenceTransformers (BGE-M3 + MiniLM cross-encoder), Groq/Ollama, Next.js 16, TypeScript, Tailwind 4, shadcn/ui (`@base-ui/react`), Docker Compose.

### Data Flow
PDF → per-page extract → ~500-token chunks (75 overlap) → BGE-M3 batch embed → pgvector. Question → embed → vector search (top 30) + BM25 (top 30) → RRF k=60 (top 15) → cross-encoder (top 5) → LLM (strict JSON) → confidence gate → `JobResult`.

### Key Algorithms
RRF: `1/(60+vector_rank) + 1/(60+bm25_rank)`. BM25: real Okapi via `rank_bm25`, over a Postgres-FTS-narrowed candidate set. Cross-encoder: joint (query, doc) scoring, top-15→top-5. Confidence: `0.30·rerank + 0.20·agreement + 0.15·evidence + 0.35·llm_conf`.

### AI/ML
BGE-M3 (1024-dim, local), `ms-marco-MiniLM-L-6-v2` (reranker, local), Groq (primary, optional) / Ollama `llama3.2:1b` (fallback, local). Strict `{answer, confidence_score, source_clause}` JSON, one retry, else `REQUIRES_HUMAN_REVIEW`.

### Database
6 tables: organizations, users, documents, document_chunks, jobs, job_results. HNSW (cosine) on `embedding`, GIN on `to_tsvector(content)`. `UNIQUE(job_id, row_number)` = idempotency. Isolation = `organization_id` filter, everywhere, app-level.

### Security
Dev-header auth (`X-Dev-User-Email` → org by email domain) — explicitly not production auth. Filename sanitization, magic-byte + MIME checks, path-resolution guard, CORS allowlist, secret redaction in logs. No JWT/RBAC/encryption-at-rest/CSRF.

### Performance
Batched embeddings, singleton models (loaded once/process), HNSW+GIN indexes, async processing (no blocking uploads), SSE not polling. No caching anywhere, no pagination.

### Metrics (real, measured)
45/45 tests pass · 1024-dim, norm 1.0, 0 NaN · reranker margin 6.52 vs −11.37 · RRF k=60 verified exact · confidence weights sum to 1.0 · 6 tables / 18 endpoints live-verified · Recall@5/@10/Reranker@3 = 100% (n=5) · Answer Support = 0% (one run, small-model limitation).

### Important Files
`app/rag/pipeline.py`, `rrf.py`, `bm25.py` · `app/services/llm_service.py` · `app/workers/tasks.py` · `app/core/database.py`, `security.py` · `alembic/versions/0001_initial_schema.py` · `frontend/.../review/[jobId]/page.tsx` · `scripts/run_rag_eval.py`.

### Interview Talking Points
Real hybrid retrieval, not vector-only. Real BM25, not `ts_rank` relabeled. Real cross-encoder execution, verified with an actual score margin. Idempotency is a DB constraint, not just code. Confidence isn't the LLM's self-report alone. Isolation is real but app-level, not DB-enforced — say so unprompted. Two genuine cross-platform bugs fixed and understood (Windows/psycopg event loop; torch/transformers CVE compatibility). Evaluation numbers are real but small-sample — never oversell them.
