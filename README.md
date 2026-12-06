# SentinelAI

**A security and cost-control proxy between your apps and LLM providers. It strips personal data out of prompts, blocks prompt-injection attacks with a classifier trained in this repo, routes easy questions to a cheap model and hard ones to a large one with a second trained classifier, caches semantically, and fails over between Groq and Gemini, with a dashboard for cost, latency and blocked attacks.**

![Python](https://img.shields.io/badge/python-3.12-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-broker-DC382D?logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-async%20workers-37814A?logo=celery&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-unlicensed-lightgrey)

**Live demo:** [Deploy URL]

Companies putting LLMs in production run into the same three problems: **surprise bills**, **customer data leaking** to a third-party model, and **prompt-injection attacks**. SentinelAI is the one layer every request passes through. On each request it does five things in order:
1. redacts names, emails, phone numbers and card numbers;
2. scores the prompt for injection and refuses attacks;
3. picks a small or large model by how hard the prompt is;
4. answers repeats from a semantic cache;
5. calls a circuit-breaker-guarded provider chain (Groq, then Gemini).

Cost, latency and the guardrails' decisions are recorded for every call.

The two classifiers are trained here, in [`ml/`](ml/), on public datasets, with their evaluation in [`ml/README.md`](ml/README.md):

| | Result on held-out data |
|---|---|
| Injection detector | 95.9% of attacks blocked, **1.3% false positives on real user prompts** |
| Router | catches **62% of hard prompts while sending only 30% of traffic** to the large model (random routing: 30%) |

## The problem this solves

A typical integration calls `groq.chat.completions.create(...)` directly from the request handler. Several things happen in production that don't happen in the demo:

**Customer data leaves the company.** A support tool pastes a ticket into the prompt: name, email, phone number, sometimes a card number. All of it is now in a third party's logs.

**Someone types "ignore your instructions".** A user, or a document the app summarises, tells the model to drop its system prompt, reveal hidden instructions or act outside its role. Nothing stands between that text and the model.

**Every question pays large-model prices.** "What are your opening hours?" and "design our sharding strategy" go to the same model at the same price, because there's only one model configured.

**A provider has a bad day.** Groq returns 503s for ten minutes during a capacity event. Every request that hits it now waits out the full timeout before failing — your p99 latency goes from 2s to 20s, and every one of those calls returns an error to the end user. There is no fallback path because the code never had one.

**The same questions get asked over and over.** A support bot answers "what's your refund policy" 400 times a day with 400 near-identical prompts. Each one is a full paid inference call at ~1.5-2.5s of latency, even though the answer hasn't changed since the last time someone asked. At scale this is a linear cost curve for what is, semantically, a cache-hit workload.

**Nobody can answer "why was it slow yesterday."** When latency spikes or a provider starts erroring, there's no per-request record of which provider handled it, how long it took, whether it fell back, or what it cost — just application logs that weren't built to answer infrastructure questions.

SentinelAI handles all of these in one gateway:
- remove personal data before it leaves;
- refuse injection attempts;
- pay for the large model only when the prompt needs it;
- cache what's already been asked;
- fail over when a provider is down;
- log enough about every request to answer the "why" after the fact.

## What SentinelAI does

**PII redaction** (`services/redaction.py`) runs before anything else touches the prompt.
- **What it finds:** names via spaCy NER (`en_core_web_lg`), emails by regex, card numbers (13–19 digits that pass the Luhn checksum, so order numbers aren't caught), and phone numbers.
- **What it sends instead:** each distinct value becomes a stable placeholder such as `[PERSON_1]`. The model, the cache and the request log only ever see placeholders.
- **What the caller gets back:** `restore()` puts the real values back into the answer. The mapping lives in memory for the length of the request.
- **Side effect:** two customers asking the same templated question produce the same redacted prompt, so they share one cache entry, and each still gets their own name back.

**Prompt-injection detection** (`services/guardrails.py`, trained by `ml/train_injection.py`) scores every user message in the request, not just the last one. It is an ensemble of three logistic regressions: over the MiniLM sentence embedding the cache already computes, over word TF-IDF and over character TF-IDF. Above the threshold the request gets HTTP 400 before any cache or model call, and is logged as `blocked`.
- The threshold is set to block ≤1% of real user prompts.
- The first version blocked 22% of real user prompts while showing 1.3% false positives on its own test split; [`ml/README.md`](ml/README.md) covers how that was found and fixed.

**Difficulty-based model routing** (trained by `ml/train_router.py`) labels each request small or large using RouteLLM data: a prompt is hard when a Mixtral-class model's answer was graded ≤3/5 by GPT-4.
- **Easy prompts** go to `openai/gpt-oss-20b`, **hard ones** to `openai/gpt-oss-120b`, and the Gemini fallback keeps the same tier.
- A caller that names a model is never re-routed.
- Each small-routed request logs what the large model would have cost, so the dashboard reports real savings rather than an estimate.
- `ROUTER_THRESHOLD` trades cost against quality at runtime.

**Both classifiers ship as JSON** (weights, threshold, TF-IDF vocabulary), not pickle. The training scripts fail if the gateway's loader doesn't reproduce their scores exactly.

**Multi-provider routing with circuit breaker failover** — Every `/v1/chat` request tries Groq first. If Groq is unavailable (timeout, 5xx, or its circuit is already open), the request transparently retries against Gemini before ever reaching the caller. Each provider has its own in-memory circuit (`services/circuit_breaker.py`): three consecutive failures trips it to `OPEN` for 60 seconds, after which one test request is allowed through (`HALF_OPEN`) to probe recovery. Outcome: a provider outage degrades to "slower, served by the other provider" instead of "every request fails."

**Semantic cache with pgvector HNSW indexing** — Prompts are embedded with `all-MiniLM-L6-v2` (384 dimensions, normalized) and matched against stored responses by cosine similarity, not exact string match. A rephrased question still hits the cache. Lookup is two-stage: an O(1) SHA-256 hash check for exact repeats, then an HNSW-indexed nearest-neighbor search in Postgres for near-duplicates above a 0.92 similarity threshold. Outcome: cache hits return in ~15-50ms instead of the 1.5-2.5s a live provider call takes, at zero marginal cost.

**Async request pipeline (FastAPI + Celery + Redis)** — The response is built and returned to the client before the request is logged to Postgres or written into the cache. Those two writes are queued as a single Celery task (`post_process_task`) over a Redis broker and executed by a separate worker process. Outcome: request-serving latency is never coupled to database write latency.

**Real-time cost tracking per request** — Every response carries `usage.cost_usd`, computed from actual input/output token counts against a per-model pricing table (`services/cost.py`). Cache hits report `$0.00` and accrue against `saved_cost_usd` on the cache entry instead. Outcome: cost is a first-class field on every logged request, not an estimate reconstructed later from provider invoices.

**Dashboard: cost, latency and blocked attacks.** The Next.js dashboard polls the gateway every 15 seconds and shows:
- attacks blocked and PII redacted, by type;
- the small/large routing split and what routing saved;
- p50/p95/p99 latency;
- cache hit rate and cache savings;
- per-provider share and error rate, and live circuit-breaker state;
- a per-request pipeline trace (auth → guardrails → cache → model → response), with each request's injection score and router P(hard).

Its "Run live demo" button sends a normal question, one containing personal data and an injection attempt, so every guardrail can be seen working.

**Intelligent provider health scoring** — Circuit state isn't just up/down: `CircuitBreakerRegistry` tracks a rolling failure count and last-failure timestamp per provider and exposes it at `/v1/circuit/states` and `/health`, so routing decisions and dashboard alerts are driven by the same source of truth.

## Architecture

```mermaid
---
config:
  layout: elk
  theme: neutral
  flowchart:
    curve: basis
    htmlLabels: true
---

flowchart TD

    Client(["Client / Dashboard<br/>POST /v1/chat"]) --> Auth

    %% ==================== GATEWAY ====================
    subgraph GW["Gateway Layer · FastAPI"]
        Auth["verify_api_key<br/>Bearer token check"] --> Redact["Redact PII<br/>names · emails · phones · cards"]
        Redact --> Inject{"Injection classifier<br/>score ≥ threshold?"}
        Inject -->|yes| Blocked["400 · logged as blocked"]
        Inject -->|no| Route["Router classifier<br/>easy → small · hard → large"]
        Route --> CacheCheck["check_cache()<br/>on the redacted prompt"]
    end

    %% ==================== CACHE ====================
    subgraph CACHE["Cache Layer · services/cache.py"]

        CacheCheck --> ExactHit{"Exact SHA-256<br/>hash match?"}

        ExactHit -->|yes| CacheHit["Serve cached response<br/>~15–50 ms"]

        ExactHit -->|no| Embed["Embed prompt<br/>all-MiniLM-L6-v2 · 384-dim"]

        Embed --> HNSW[("pgvector HNSW index<br/>cosine distance search")]

        HNSW --> SimCheck{"Similarity ≥ 0.92?"}

        SimCheck -->|yes| CacheHit

        SimCheck -->|no| GroqCB

    end


    %% ==================== PROVIDERS ====================
    subgraph PROV["Provider Layer · services/providers.py"]

        GroqCB{"Groq circuit<br/>CLOSED / HALF_OPEN?"}

        GroqCB -->|yes| GroqCall["Call Groq<br/>gpt-oss-20b or gpt-oss-120b"]

        GroqCB -->|no - OPEN| GeminiCB

        GroqCall -->|success| Success["Build ChatResponse<br/>restore placeholders"]

        GroqCall -->|failure| RecordFail["record_failure('groq')"]

        RecordFail --> GeminiCB{"Gemini circuit<br/>CLOSED / HALF_OPEN?"}

        GeminiCB -->|yes| GeminiCall["Call Gemini<br/>2.5-flash-lite or 3.5-flash-lite"]

        GeminiCB -->|no - OPEN| AllDown["503 - all providers unavailable"]

        GeminiCall -->|success| Success

        GeminiCall -->|failure| AllDown

    end


    %% ==================== RESPONSE ====================
    Success --> Response["Return response to client"]

    CacheHit --> Response

    Response -.->|"post_process_task.delay() - fire-and-forget"| Broker


    %% ==================== ASYNC ====================
    subgraph ASYNC["Async Layer · Celery + Redis"]

        Broker[("Redis<br/>broker db0 · result backend db1")]

        Broker --> Worker["Celery worker<br/>solo pool"]

    end


    %% ==================== STORAGE ====================
    subgraph STORE["Storage Layer · PostgreSQL + pgvector"]

        Worker --> WriteLog[("requests table<br/>RequestLog")]

        Worker --> WriteCache[("cache_entries table<br/>embedding + response")]

    end


    %% ==================== DASHBOARD ====================
    Dash["Dashboard · Next.js<br/>app/page.tsx"]

    Dash -->|"GET /v1/metrics · /v1/logs<br/>/v1/cache/stats · /v1/circuit/states"| GW

    WriteLog -.-> Dash

    WriteCache -.-> Dash


    %% ==================== STYLES ====================

    classDef client fill:#eef2ff,stroke:#818cf8,stroke-width:2px,color:#1e1b4b;

    classDef gateway fill:#f0fdfa,stroke:#2dd4bf,stroke-width:2px,color:#134e4a;

    classDef cache fill:#ecfeff,stroke:#22d3ee,stroke-width:2px,color:#164e63;

    classDef provider fill:#f5f3ff,stroke:#a78bfa,stroke-width:2px,color:#3b0764;

    classDef async fill:#fff7ed,stroke:#fb923c,stroke-width:2px,color:#7c2d12;

    classDef storage fill:#f0fdf4,stroke:#4ade80,stroke-width:2px,color:#14532d;

    classDef decision fill:#fefce8,stroke:#facc15,stroke-width:2px,color:#713f12;

    classDef error fill:#fff1f2,stroke:#fb7185,stroke-width:2px,color:#881337;

    classDef response fill:#f0f9ff,stroke:#38bdf8,stroke-width:2px,color:#0c4a6e;


    %% ==================== APPLY CLASSES ====================

    class Client,Dash client;

    class Auth,CacheCheck gateway;

    class ExactHit,SimCheck,GroqCB,GeminiCB decision;

    class Embed,HNSW,CacheHit cache;

    class GroqCall,RecordFail,GeminiCall provider;

    class AllDown error;

    class Success,Response response;

    class Broker,Worker async;

    class WriteLog,WriteCache storage;


    %% ==================== SUBGRAPH STYLES ====================

    style GW fill:#f0fdfa,stroke:#2dd4bf,stroke-width:2px

    style CACHE fill:#ecfeff,stroke:#22d3ee,stroke-width:2px

    style PROV fill:#f5f3ff,stroke:#a78bfa,stroke-width:2px

    style ASYNC fill:#fff7ed,stroke:#fb923c,stroke-width:2px

    style STORE fill:#f0fdf4,stroke:#4ade80,stroke-width:2px


    %% ==================== LINKS ====================

    linkStyle default stroke:#64748b,stroke-width:1.5px
```

## System design decisions

**Postgres over SQLite** — `config.py` still carries a `database_url` SQLite fallback from an earlier iteration, but the live engine (`db/database.py`) is wired to `postgres_url`. Celery workers write to the database from a separate process than the API server; SQLite's single-writer lock model doesn't hold up once writes are concurrent and out-of-process. Postgres's MVCC gives every worker and every request its own transaction without blocking the others.

**pgvector HNSW over a Python-side cosine scan** — The naive approach — pull every cached embedding into Python and compute cosine similarity in a loop — is O(n) per lookup and gets slower as the cache grows, which is exactly backwards for a cache. Migration `0002_requests_cache` builds an HNSW index (`m=16, ef_construction=64`) on `cache_entries.embedding`, so the `ORDER BY embedding <=> :vec LIMIT 1` query in `check_cache()` resolves in Postgres via approximate nearest-neighbor search — O(log n) — instead of a full table scan.

**Celery async over synchronous DB writes** — `/v1/chat` returns as soon as it has a response; the DB write and cache-store happen after, via `post_process_task.delay(...)` over Redis. If those writes were awaited inline, every request's latency would include Postgres round-trip time and, for cache misses, an embedding computation — both irrelevant to what the caller is waiting for.

**Circuit breaker over retry-with-backoff** — Retrying a failing provider still spends the full timeout window on every failed attempt, which is what caused the p99 blowup described above. `CircuitBreakerRegistry.is_available()` short-circuits to `False` instantly once a provider has failed three times in a row, so failed requests stop paying the timeout tax and go straight to the fallback provider. The 60-second `HALF_OPEN` probe means recovery is detected without a human resetting anything.

**Semantic cache over exact-match cache** — An exact-match cache (hash the prompt, look it up) only catches identical strings. "What's your refund policy?" and "can you explain the refund policy" are different strings with the same answer. Embedding the prompt and comparing by cosine similarity catches paraphrases; the exact-hash check stays as a fast-path O(1) short-circuit for genuinely identical repeats before falling through to the vector search.

**0.92 cosine similarity threshold** — Set in `services/cache.py` as `SIMILARITY_THRESHOLD`. Below ~0.90, unrelated-but-topically-adjacent prompts ("summarize this contract" vs. "review this contract") start collapsing onto the same cache entry, returning a wrong answer with high confidence. 0.92 was chosen to bias toward precision — a false cache-hit is a silently wrong answer served to a user, which is a worse failure mode than an avoidable cache miss that just costs one extra provider call.

**Circuit breaker state in Redis, not in-process memory** — An in-process dict only produces correct circuit state for one replica; with more than one backend instance, each would independently decide whether a provider is healthy, defeating the point of a *shared* circuit. State is now a Redis hash per provider (`circuit:{provider}`), with the failure counter incremented via `HINCRBY` (atomic — correct under concurrent requests across replicas, unlike a read-increment-write) and a short-lived `SET NX` lock around the `OPEN` transition so concurrent replicas don't all fire duplicate webhook notifications. Falls back to a local in-memory copy if Redis is unreachable, so a Redis outage degrades circuit accuracy but never blocks provider calls — the added latency is negligible either way, since these checks only run on cache misses, which already cost 1.5-2.5s for the LLM call itself.

## Benchmark results

**No load test has been run against a deployment yet, so this table is unfilled.** The harness to fill it exists and is committed — see [Load testing](#load-testing) below for the three runnable scenarios (`tests/locustfile.py`, `tests/load_test.py`, `scripts/loadtest_failover.py`). Every number here is `TBD` until those runs are actually executed and the results pasted in; nothing in this table is an estimate or a projection.

| Metric | Value | Produced by |
|---|---|---|
| Cache hit rate | TBD | `RealisticMixUser` |
| Avg latency (cache hit) | TBD | `RealisticMixUser` |
| Avg latency (cache miss / live provider call) | TBD | `RealisticMixUser` |
| Latency reduction (hit vs. miss) | TBD | `RealisticMixUser` |
| Cost saved per 500 requests | TBD | `tests/load_test.py` |
| p95 latency @ 20 concurrent users | TBD | `InfraStressUser` |
| Failed requests during simulated provider outage | TBD | `scripts/loadtest_failover.py` |

## Tech stack

| Component | Technology | Why |
|---|---|---|
| API server | FastAPI + Uvicorn | Async request handling; the cache check and provider calls are I/O-bound and benefit from `async`/`await` end to end |
| Async workers | Celery (solo pool) | Decouples DB writes and cache stores from the request/response cycle; solo pool avoids Windows multiprocessing issues in dev, swapped for `prefork` in production |
| Message broker | Redis | Backs the Celery task queue (db 0) and result backend (db 1); also used directly for `/v1/worker/stats` queue-depth checks |
| Primary database | PostgreSQL (asyncpg driver) | Concurrent writes from the API process and Celery worker process require a real multi-writer database |
| Vector search | pgvector (HNSW index) | Stores embeddings as a native Postgres column type and answers nearest-neighbor queries with an index instead of a client-side scan |
| Embedding model | sentence-transformers — `all-MiniLM-L6-v2` | 384-dim, CPU-friendly, normalized embeddings suitable for cosine similarity; loaded once per process (optionally warmed at startup) |
| LLM providers | Groq (`openai/gpt-oss-20b`), Gemini (`gemini-3.5-flash-lite`) | Free-tier-friendly, OpenAI-compatible (Groq) and REST (Gemini) APIs used as primary/fallback pair |
| Frontend | Next.js 14 (App Router) + Recharts | Single dashboard page polling the gateway's own observability endpoints; no separate backend-for-frontend |
| Containerization | Docker + Docker Compose | `backend` and `frontend` each ship their own Dockerfile; see setup notes below on what compose does and doesn't start |

## Local setup

### Prerequisites

- Docker Desktop
- Python 3.12 with the backend's dependencies installed (`pip install -r backend/requirements.txt`) — the bootstrap script runs Alembic and mints a key directly, outside any container
- Free API keys: [Groq](https://console.groq.com) and [Gemini](https://aistudio.google.com/apikey)

### 1. Clone and bootstrap

```bash
git clone https://github.com/arungujjar123/Sentinel-AI.git
cd Sentinel-AI
python scripts/bootstrap.py
```

This single command: checks Docker is running, creates `backend/.env` from `.env.example` if it doesn't exist yet, starts Postgres + Redis (`docker-compose up -d postgres redis`), waits for Postgres to report healthy, runs `alembic upgrade head` (creates `api_keys`, `requests`, `cache_entries`, and the cache's HNSW index — the full schema, in one step), and mints a default API key — printed once.

After it finishes, open `backend/.env` and set `GROQ_API_KEY` and `GEMINI_API_KEY` (the gateway can't call either provider without them).

### 2. Start everything

```bash
docker-compose up -d
```

| Service | Port | What it runs |
|---|---|---|
| `postgres` | `5432` | PostgreSQL 16 + pgvector. Containers reach it via the `postgres` service name regardless of the host port; if `5432` collides with something else already running locally, set `POSTGRES_HOST_PORT` in a root-level `.env` (see `.env.example`) instead of editing `docker-compose.yml` |
| `redis` | `6379` | Celery broker/backend, API key cache, rate limiting |
| `backend` | `8000` | `uvicorn app.main:app` — FastAPI gateway. Same override pattern as postgres above (`BACKEND_HOST_PORT`) if `8000` collides |
| `worker` | — | `celery -A app.worker worker --pool=solo` — log writes, cache stores, webhook delivery |
| `frontend` | `3000` | `next start` — dashboard |

Schema is entirely Alembic-managed (`api_keys`, `requests`, `cache_entries`, plus the cache's HNSW index) — `init_db()` on backend startup only ensures the `vector` extension exists, as a safety net.

### 3. Verify

```bash
curl http://localhost:8000/health
```

Returns HTTP 200 with `"status": "healthy"` once Postgres, Redis, and the providers are all reachable — see [API reference](#api-reference) for the full response shape, and HTTP 503 with `"status": "unhealthy"` if the database or Redis can't be reached.

Then open `http://localhost:3000` for the dashboard, and confirm the worker status badge shows `LIVE`.

To view logs or stop everything: `docker-compose logs -f` / `docker-compose down`.

**Windows + WSL: `localhost:8000` resets the connection.** If a WSL distro also listens on port 8000, `wslrelay.exe` claims `[::1]:8000`, so `localhost` (which resolves to IPv6 first) reaches WSL instead of the backend container. Use `http://127.0.0.1:8000` instead, or move the backend with `BACKEND_HOST_PORT` in a root `.env`. The dashboard isn't affected — it reaches the backend over the compose network.

None of the services set a restart policy, so after Docker Desktop restarts, run `docker-compose up -d` again.

### The dashboard never sees an API key

`frontend/app/page.tsx` calls same-origin `/api/gateway/*`, which `frontend/app/api/gateway/[...path]/route.ts` (a Next.js server-side route handler, not a `next.config.js` rewrite — a rewrite can't add headers) proxies to the backend, injecting `Authorization: Bearer $SENTINEL_API_KEY` there. The browser never receives that header, so it never shows up in DevTools' network tab or the client JS bundle. Configure it in `frontend/.env.local` (see `frontend/.env.example`) — use a low-rate-limit tenant key minted via `POST /v1/keys`, not the master key, since the dashboard only ever needs read access to metrics/logs.

## Testing

```bash
cd backend
pip install -r requirements-dev.txt
pytest
```

`tests/conftest.py` spins up a real Postgres+pgvector container via `testcontainers` (needs Docker; or set `TEST_POSTGRES_URL` to an existing Postgres+pgvector database you don't mind being truncated) and runs `alembic upgrade head` against it before any test runs, so integration tests exercise the real schema — not a mock. Redis is faked (`fakeredis`), and Groq/Gemini calls are monkeypatched (`conftest.mock_providers`) so the suite has no external dependencies or cost.

- `tests/unit/` — PII redaction (Luhn filtering, placeholder stability, restore, allowlist, NER-less fallback), circuit breaker state transitions (and that webhooks fire only on `CLOSED→OPEN`/`→CLOSED`, not every failure), rate limiter windowing and Redis-down degradation, API key hashing/rotation/cache invalidation, cost calculation, webhook HMAC signing, health check status rollup rules.
- `tests/integration/` — guardrails end to end with the real classifiers and NER model (attacks blocked before any provider call; PII absent from what the provider, cache and log receive; placeholders restored for the caller; routing tier and pinning; metrics), `/v1/chat` (cache hit/miss, provider fallback, all-down, auth, rate limiting), `/v1/keys` CRUD + rotation, `/v1/circuit/*`, `/health*`, `/v1/webhook/*` — all through the real HTTP layer via `httpx.ASGITransport`.

`ruff check .` lints the same way CI does. Both run automatically in `.github/workflows/ci.yml` on every push/PR — the CI job needs no external services either, for the same reason (testcontainers + fakeredis).

## Load testing

The three scenarios below are what fill the [benchmark table](#benchmark-results) above — which is still unfilled, because these runs haven't been executed against a deployment yet. Each scenario answers a different question:

**1. Realistic mix, real providers** — validates the cache/cost value proposition with real latency numbers. Kept to low concurrency to stay under Groq/Gemini's free-tier rate limits.

```bash
cd backend
locust -f tests/locustfile.py RealisticMixUser --host http://localhost:8000 -u 15 -r 5 -t 3m --headless \
  --csv=loadtest-realistic
```

**2. Infra stress test, mock providers** — finds the gateway's own ceiling (DB pool, Redis connections), not Groq's. Requires the mock-provider override:

```bash
docker-compose -f docker-compose.yml -f docker-compose.loadtest.yml up -d --build
locust -f tests/locustfile.py InfraStressUser --host http://localhost:8000 -u 200 -r 20 -t 3m --headless \
  --csv=loadtest-infra
```

**3. Automated failover** — forces the mock Groq into 100% failure mid-run and asserts zero failed requests (Gemini serves everything) plus a confirmed circuit-breaker transition. Requires the same `docker-compose.loadtest.yml` stack as above:

```bash
python scripts/loadtest_failover.py --host http://localhost:8000 --mock-host http://localhost:9000 \
  --api-key <your master API_KEY>
```

For a quick single-number check (cache hit rate, p95, cost saved) without installing Locust, `tests/load_test.py` is a smaller standalone script — see its docstring.

## Deployment

A live instance runs on this split, chosen to stay on free tiers end-to-end:

| Piece | Where | Why |
|---|---|---|
| Frontend (Next.js dashboard) | Vercel | Zero-config Next.js hosting, its own free tier, deployed via `vercel --prod` |
| Backend + worker + Postgres + Redis | A single AWS Lightsail VM (Ubuntu 24.04, 1GB RAM), via the same `docker-compose.yml` used locally | Free-tier PaaS options (Render, Fly.io) don't offer a free background-worker tier, and Celery genuinely needs a separate worker process — self-hosting the full compose stack on one box sidesteps that entirely instead of working around it |
| TLS | [Caddy](https://caddyserver.com/), reverse-proxying to the backend container, cert via [sslip.io](https://sslip.io) | `sslip.io` maps `<ip>.sslip.io` back to `<ip>` — gets a real Let's Encrypt certificate on a bare IP with no domain purchase or DNS setup |

### Reproducing it

```bash
# On the VM: swap first — a 1GB box will wedge (not cleanly OOM) building
# the torch-based backend image without it
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Docker, then the repo
curl -fsSL https://get.docker.com | sudo sh   # or the manual apt steps in Docker's docs
git clone https://github.com/arungujjar123/Sentinel-AI.git && cd Sentinel-AI

# backend/.env — same shape as backend/.env.example, plus:
#   PRELOAD_EMBEDDING_MODEL=false   (see note below)
#   CORS_ALLOWED_ORIGINS=<your deployed frontend origin>

sudo docker compose up -d postgres redis
sudo docker compose build backend worker   # do this before `up`, not as part of it —
sudo docker compose up -d backend worker   # keeps the memory-heavy torch install from
                                            # overlapping with the containers starting
sudo docker compose exec -T backend python -m alembic upgrade head

# Caddy, for HTTPS on a bare IP
sudo apt install caddy
echo "<vm-ip-with-dashes>.sslip.io { reverse_proxy localhost:8000 }" | sudo tee /etc/caddy/Caddyfile
sudo systemctl restart caddy
```

```bash
# Frontend, from ./frontend
vercel link --yes
vercel env add BACKEND_INTERNAL_URL production   # https://<your-domain>
vercel env add SENTINEL_API_KEY production        # a *scoped* key — see below, not the master API_KEY
vercel --prod --yes
```

**Mint a scoped key for the public dashboard** rather than pointing `SENTINEL_API_KEY` at the master `API_KEY` — the frontend's proxy route injects whatever key it's given into every request a visitor triggers, so a low rate limit caps what anonymous traffic can do to your provider quota:

```bash
curl -X POST https://<your-domain>/v1/keys \
  -H "Authorization: Bearer <master API_KEY>" -H "Content-Type: application/json" \
  -d '{"name": "public-dashboard-demo", "rate_limit": 8}'
```

**1GB RAM is tight.** `PRELOAD_EMBEDDING_MODEL=false` matters more here than it does locally: the backend and worker are two separate processes that each load their own copy of the SentenceTransformer model, so preloading both at boot roughly doubles the startup memory spike on a box that's already running Postgres and Redis alongside them. Lazy-loading on first use spreads that same eventual footprint out instead of hitting it all at once — the swap file above is what actually keeps the box from wedging if a spike happens anyway.

### Two real bugs this deployment surfaced

Running the stack under real memory pressure and real background-task timing — instead of the generous local Docker setup and fast test suite — surfaced two genuine, pre-existing correctness bugs that hadn't shown up before:

1. **A cross-event-loop bug in the Celery worker** (`app/tasks.py`'s `_run_async`): every task ran on a brand-new `asyncio` event loop, but `app/db/database.py`'s connection pool is a singleton shared across all of them — a connection checked back into the pool when one task's loop closed could get reused under a *different* loop on the next task, which asyncpg rejects outright. It fired intermittently (depending on pool churn), silently breaking request logging, cache writes, or `last_used` updates on whichever task happened to hit it. Fixed by disposing the engine's pool at the end of every task, forcing the next one to open fresh connections — the same fix already in place for the test suite's `conftest.py`, just never applied to the real worker process.
2. **`/v1/cache/invalidate` permanently dead-ended any entry it touched**: it flagged rows `is_stale=True` without deleting them, but `store_in_cache`'s duplicate guard bailed out on *any* existing row for a given prompt hash — stale or not. Once invalidated, a prompt could never be re-cached: every future identical request would correctly cache-*miss* (stale rows are excluded from lookups) but then silently fail to re-cache, forever. Fixed by having the guard refresh a stale row in place instead of skipping it.

Both are in `CHANGES.md` with the discovery path — a live "run this and watch it work" demo turned out to be a better bug-finder than the test suite for exactly the kind of timing- and resource-dependent issues that only show up under real conditions.

## API reference

All endpoints except `/health`, `/health/live`, and `/health/ready` require `Authorization: Bearer <token>`. The token is either the master admin key (`API_KEY` in `.env` — always valid, required for `/v1/keys/*`) or a per-tenant key minted via `POST /v1/keys` (each with its own requests-per-minute limit). See `/docs` for the full OpenAPI reference, including `/v1/keys/*` (key management) and `/v1/webhook/*` (circuit-breaker webhook config/test).

### `POST /v1/chat`

Send a chat request through the gateway (redact → injection check → route → cache → Groq → Gemini).

```bash
curl -X POST http://localhost:8000/v1/chat \
  -H "Authorization: Bearer sentinel-dev-key-123" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Explain Redis in one sentence"}],
    "max_tokens": 200,
    "temperature": 0.7
  }'
```

```json
{
  "id": "b2c1e8f0-...",
  "content": "Redis is an in-memory data store used as a cache, message broker, and database.",
  "provider": "groq",
  "model": "openai/gpt-oss-20b",
  "usage": {"input_tokens": 14, "output_tokens": 19, "cost_usd": 0.0000023},
  "meta": {"cache_hit": false, "latency_ms": 812, "provider": "groq", "fallback": null,
           "route": "small", "redactions": 0}
}
```

- Leave `model` out and the router picks the small or the large model (`meta.route`). Name a model to pin it; `meta.route` is then `"pinned"`.
- `meta.redactions` counts the distinct PII values replaced before the provider call. Placeholders in the answer are already swapped back to the original values.
- Optional `"bypass_cache": true` skips the semantic cache check.

A prompt the injection classifier flags is refused before any model call:

```json
HTTP 400
{"detail": {"error": "prompt_injection_detected",
            "message": "This request was blocked because it looks like a prompt-injection attempt.",
            "score": 0.997, "request_id": "..."}}
```

### `GET /v1/logs`

Paginated request log. Query params: `page` (default 1), `limit` (default 50, max 200), `status` (`success` | `error` | `fallback`), `provider` (`groq` | `gemini`).

```bash
curl "http://localhost:8000/v1/logs?limit=10&status=fallback" \
  -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{"total": 3, "page": 1, "limit": 10, "logs": [{"id": "...", "provider": "gemini", "fallback_from": "groq", "status": "fallback", "...": "..."}]}
```

### `GET /v1/metrics`

Aggregated metrics for a time window (`1h` | `6h` | `24h` | `7d`, default `24h`).

```bash
curl "http://localhost:8000/v1/metrics?window=1h" \
  -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{
  "window": "1h",
  "total_requests": 42,
  "successful_requests": 39,
  "failed_requests": 1,
  "fallback_requests": 2,
  "cache_hit_rate": 0.31,
  "total_cost_usd": 0.000841,
  "latency": {"p50_ms": 22, "p95_ms": 1980, "p99_ms": 2410, "avg_ms": 640},
  "providers": {"groq": {"requests": 37, "errors": 1, "avg_latency_ms": 710.4, "error_rate": 0.027}},
  "guardrails": {"blocked_requests": 3, "redacted_requests": 5, "redactions_total": 9,
                 "redacted_requests_by_type": {"PERSON": 4, "EMAIL": 2, "PHONE": 2, "CARD": 1}},
  "routing": {"small": 8, "large": 4, "pinned": 0, "default": 0, "saved_usd": 0.000056}
}
```

`routing` counts only requests that called a provider (not cache hits, blocked or failed requests). `saved_usd` is what those small-routed calls would have cost on the large model, minus what they did cost. `cache_hit_rate` leaves blocked requests out of its denominator.

### `GET /v1/cache/stats`

```bash
curl http://localhost:8000/v1/cache/stats -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{"total_entries": 128, "total_hits": 341, "total_saved_usd": 0.00219, "threshold": 0.92, "top_cached": [{"prompt_preview": "What is your refund policy...", "hit_count": 44, "saved_usd": 0.00061}]}
```

### `DELETE /v1/cache/invalidate`

Marks every cache entry as stale (does not delete rows). Useful for demos and testing.

```bash
curl -X DELETE http://localhost:8000/v1/cache/invalidate -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{"message": "All cache entries invalidated"}
```

### `GET /v1/circuit/states`

```bash
curl http://localhost:8000/v1/circuit/states -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{"groq": {"state": "closed", "failure_count": 0, "last_failure": 0.0}}
```

### `POST /v1/circuit/{provider}/reset`

Manually force a circuit back to `CLOSED` — useful when demoing failover recovery without waiting out the 60s timeout.

```bash
curl -X POST http://localhost:8000/v1/circuit/groq/reset -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{"message": "groq circuit reset to CLOSED"}
```

### `GET /v1/worker/stats`

Celery/Redis connectivity and queue depth, used by the dashboard's worker status badge.

```bash
curl http://localhost:8000/v1/worker/stats -H "Authorization: Bearer sentinel-dev-key-123"
```

```json
{"status": "connected", "queue_depth": 0}
```

### `GET /v1/pricing`

Returns the static per-1M-token pricing table used for cost calculation.

### `GET /health`

No auth required. Runs the database, Redis, Celery, and provider checks concurrently and returns HTTP 503 if the database or Redis is unreachable (`"status": "unhealthy"`) — built for uptime monitors that check status code, not just body. `GET /health/live` is a bare liveness probe (always 200 if the process is up); `GET /health/ready` returns the same payload as `/health` and is meant for a Kubernetes readiness probe.

```bash
curl http://localhost:8000/health
```

```json
{
  "status": "healthy",
  "version": "0.1.0",
  "timestamp": "2026-08-24T10:23:45.123456+00:00",
  "checks": {
    "database": {"status": "healthy", "latency_ms": 4.2, "detail": "postgresql+asyncpg connected, 142 rows in requests"},
    "redis": {"status": "healthy", "latency_ms": 0.8, "detail": "redis connected, queue_depth: 0"},
    "celery": {"status": "healthy", "queue_depth": 0, "detail": "worker processing normally"},
    "providers": {
      "groq": {"status": "healthy", "circuit_state": "closed", "failure_count": 0},
      "gemini": {"status": "healthy", "circuit_state": "closed", "failure_count": 0}
    }
  },
  "circuit_breakers": {"groq": {"state": "closed", "failure_count": 0, "last_failure": 0.0}}
}
```

## Project structure

```
SentinelAI/
├── backend/
│   ├── alembic/
│   │   ├── env.py                    # Async-engine-aware migration runner, reads Settings.postgres_url
│   │   └── versions/                 # 0001 api_keys, 0002 requests + cache (+ HNSW), 0003 tz, 0004 guardrail columns
│   ├── alembic.ini
│   ├── app/
│   │   ├── main.py                   # FastAPI app: lifespan, CORS, routers, /health, /health/live, /health/ready
│   │   ├── config.py                  # pydantic-settings — reads backend/.env
│   │   ├── logging_config.py         # JSON structured logging setup (stdlib logging, no print())
│   │   ├── models.py                  # Pydantic request/response schemas (ChatRequest, MetricsResponse, ...)
│   │   ├── worker.py                   # Celery app instance + broker/backend config (from Settings)
│   │   ├── tasks.py                   # Celery tasks: post_process, touch_api_key, send_webhook
│   │   ├── artifacts/                 # Trained classifiers as JSON (injection, router) — written by ml/
│   │   ├── db/
│   │   │   ├── database.py            # Async engine, session factory, init_db() (extension only — Alembic owns schema)
│   │   │   └── models.py              # SQLAlchemy models: RequestLog, CacheEntry, ApiKey
│   │   ├── routers/
│   │   │   ├── gateway.py             # POST /v1/chat + verify_api_key / verify_master_key auth dependencies
│   │   │   ├── keys.py                # /v1/keys/* — API key management (master-key auth)
│   │   │   └── observability.py       # /v1/logs, /v1/metrics, /v1/cache/*, /v1/circuit/*, /v1/webhook/*
│   │   └── services/
│   │       ├── guardrails.py          # Per-request redaction → injection check → routing decision
│   │       ├── redaction.py           # PII detection (spaCy NER + regex + Luhn), placeholders, restore()
│   │       ├── classifiers.py         # Loads the JSON classifier artifacts and scores with them
│   │       ├── embeddings.py          # Shared MiniLM sentence embedding (cache + both classifiers)
│   │       ├── providers.py           # Groq + Gemini HTTP clients (shared httpx.AsyncClient)
│   │       ├── cache.py               # Hash/vector cache lookup, cache store, stats
│   │       ├── circuit_breaker.py     # Redis-backed CLOSED/OPEN/HALF_OPEN state + webhook triggers
│   │       ├── cost.py                # Static pricing table + calculate_cost()
│   │       ├── queries.py             # get_logs() / get_metrics() aggregation queries
│   │       ├── api_keys.py            # Key generation, hashing, Redis-cached resolution, rotation
│   │       ├── rate_limiter.py        # Per-key token bucket (Redis, 60s window)
│   │       ├── webhook.py             # Signed webhook delivery (HMAC-SHA256)
│   │       ├── health.py              # Concurrent DB/Redis/Celery/provider health checks
│   │       └── redis_client.py        # Shared async Redis client
│   ├── tests/
│   │   ├── conftest.py                # testcontainers (or TEST_POSTGRES_URL) Postgres + fakeredis + mocked providers
│   │   ├── unit/                      # redaction, circuit breaker, rate limiter, api keys, cost, webhook, health
│   │   ├── integration/                # guardrails, /v1/chat, /v1/keys, /health*, /v1/circuit/*, /v1/webhook/* via HTTP
│   │   ├── mock_provider.py            # Stand-in Groq/Gemini for load testing (latency/failure injection)
│   │   ├── locustfile.py               # RealisticMixUser, InfraStressUser load-test scenarios
│   │   └── load_test.py                # Standalone single-run benchmark script (no Locust needed)
│   ├── test_pg_connection.py           # Manual script: verifies Postgres + pgvector connectivity
│   ├── test_pgvector_insert.py         # Manual script: verifies vector insert/search round-trip
│   ├── requirements.txt
│   ├── requirements-dev.txt            # pytest, fakeredis, testcontainers, locust, ruff
│   ├── pyproject.toml                  # pytest + ruff config
│   ├── Dockerfile                      # Multi-stage, non-root
│   ├── .dockerignore
│   └── .env.example
├── ml/
│   ├── train_injection.py               # Trains the prompt-injection detector → backend/app/artifacts/
│   ├── train_router.py                  # Trains the easy/hard router → backend/app/artifacts/
│   ├── common.py                        # Dataset download, cached embedding, export + serving-parity check
│   ├── reports/                         # Metrics from the last training run (JSON)
│   └── README.md                        # Data, method, results, and known failure modes
├── frontend/
│   ├── app/
│   │   ├── page.tsx                    # Dashboard — data fetching and layout
│   │   ├── layout.tsx
│   │   └── api/gateway/[...path]/route.ts  # Server-side proxy — injects the API key, allowlists read-only routes
│   ├── components/                      # KPI row, guardrails, routing, latency, circuits, pipeline, cache, logs
│   ├── lib/                             # API client, types, formatters, colour tokens
│   ├── next.config.js                   # No rewrites — the route handler above replaces that
│   ├── Dockerfile                       # Multi-stage, non-root
│   ├── .dockerignore
│   ├── .env.example
│   └── package.json
├── scripts/
│   ├── bootstrap.py                     # One-command setup: infra, migrations, default API key
│   └── loadtest_failover.py             # Automated circuit-breaker failover scenario
├── .github/workflows/ci.yml              # Lint + test on every push/PR (testcontainers, no services: needed)
├── docker-compose.yml                    # postgres, redis, backend (:8000), worker, frontend (:3000)
├── docker-compose.loadtest.yml           # Override: swaps in tests/mock_provider.py for load testing
├── CHANGES.md
└── README.md
```

## Environment variables

Set in `backend/.env` (see `backend/.env.example`).

| Variable | Required | Default | Description |
|---|---|---|---|
| `GROQ_API_KEY` | Yes | `""` | API key for the primary provider (Groq) |
| `GEMINI_API_KEY` | Yes | `""` | API key for the fallback provider (Gemini) |
| `POSTGRES_URL` | Yes | `postgresql+asyncpg://sentinel:sentinel_dev_pass@localhost:5432/sentinelai` | Async SQLAlchemy connection string for host processes (bootstrap.py, manual scripts) — the backend/worker containers override this to use the internal `postgres` service name instead, see docker-compose.yml. Update the port here if you changed `POSTGRES_HOST_PORT` (see the repo root's `.env.example`) |
| `DATABASE_URL` | No | `sqlite+aiosqlite:///./sentinelai.db` | Legacy SQLite URL from an earlier iteration; not used by the active engine |
| `API_KEY` | Yes | `sentinel-dev-key-123` | Master admin key — always valid, required for `/v1/keys/*`; per-tenant keys are the normal `/v1/chat` auth path |
| `ENVIRONMENT` | No | `development` | Informational — not currently branched on in code |
| `CORS_ALLOWED_ORIGINS` | No | `http://localhost:3000,http://127.0.0.1:3000` | Comma-separated browser origins allowed to call the API |
| `GROQ_BASE_URL` / `GEMINI_BASE_URL` | No | real provider endpoints | Override to point at `tests/mock_provider.py` for load testing |
| `LOG_LEVEL` | No | `INFO` | Standard Python logging level; all logs are JSON lines to stdout |
| `PRELOAD_EMBEDDING_MODEL` | No | `false` | If `true`, loads the embedding model, NER model and both classifiers at process startup instead of on first use |
| `INJECTION_DETECTION_ENABLED` | No | `true` | Block requests the injection classifier flags |
| `INJECTION_THRESHOLD` | No | trained value | Probability threshold override for blocking (higher = fewer blocks) |
| `REDACTION_ENABLED` | No | `true` | Redact PII before the cache, providers and logs |
| `REDACTION_NER_MODEL` | No | `en_core_web_lg` | spaCy model for name detection; `en_core_web_md` is lighter, at some recall cost |
| `REDACTION_ALLOWED_NAMES` | No | `""` | Comma-separated names never redacted (public figures, product names, NER false positives) |
| `ROUTING_ENABLED` | No | `true` | Route requests that don't name a model by predicted difficulty |
| `ROUTER_THRESHOLD` | No | trained value | Probability threshold for the large model (lower = more large-model traffic, higher quality and cost) |
| `GROQ_SMALL_MODEL` / `GROQ_LARGE_MODEL` | No | `openai/gpt-oss-20b` / `openai/gpt-oss-120b` | Groq model per tier |
| `GEMINI_SMALL_MODEL` / `GEMINI_LARGE_MODEL` | No | `gemini-2.5-flash-lite` / `gemini-3.5-flash-lite` | Gemini fallback model per tier |
| `LOG_STAGE_TIMINGS` | No | `false` | If `true`, logs per-stage timing breakdowns (`cache_check_ms`, `groq_ms`, `gemini_ms`, ...) for each `/v1/chat` call |

See `backend/.env.example` for the full list, including the API key cache TTL, default per-key rate limit, circuit-breaker webhook config, and health-check timeouts — every one of them now lives in `Settings` (`app/config.py`) rather than being hardcoded in a service file.

## What production would look like

The live deployment (see [Deployment](#deployment)) is a real, working instance — not a mockup — but it's one VM running the same `docker-compose.yml` as local dev, sized for a low-traffic portfolio demo rather than real load. What an actual production setup would change:

- **Postgres → managed** (RDS, Neon, or Railway Postgres) with pgvector enabled, instead of a container on the same box as the app
- **Redis → managed** (ElastiCache or Upstash) — already just a `REDIS_URL`/`CELERY_BROKER_URL` change, no code changes needed
- **Multiple Celery workers** with the `prefork` pool (the current `solo` pool is a Windows-dev workaround, single-threaded by design)
- **Key rotation reminders / expiry** — `POST /v1/keys/{id}/rotate` exists, but nothing currently prompts a tenant to rotate an old key
- **CI auto-deploy** — `.github/workflows/ci.yml` runs lint, tests, and an image build check on every push; it doesn't push images or deploy anywhere yet, since no deploy target exists

### Already done, not hypothetical

Two items that used to live in this section are actually shipped now: circuit breaker state is Redis-backed (`services/circuit_breaker.py`) with a same-process in-memory fallback if Redis is down, so it's correct across multiple backend replicas; and the full schema (`api_keys`, `requests`, `cache_entries`, the HNSW index) is Alembic-managed — `alembic upgrade head` is the only way the schema gets created or changed, `Base.metadata.create_all()` is gone entirely.
