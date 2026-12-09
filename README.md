<div align="center">

<br />

# ORBIS

### *See the Market With a Clearer Lens.*

Source-linked equity research, financial fundamentals, market intelligence, and citation-grounded AI analysis for **NSE-listed Indian companies** — built into one unified workspace.

<br />

[![React](https://img.shields.io/badge/React_18-0F172A?style=for-the-badge&logo=react&logoColor=38BDF8)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript_5-0F172A?style=for-the-badge&logo=typescript&logoColor=38BDF8)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=for-the-badge&logo=fastapi&logoColor=10B981)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python_3.12-0F172A?style=for-the-badge&logo=python&logoColor=F59E0B)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-0F172A?style=for-the-badge&logo=postgresql&logoColor=38BDF8)](https://www.postgresql.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge&labelColor=1E293B&color=10B981)](./LICENSE)

<br />

[Live Demo (Vercel)](https://equity-lens-ixld.vercel.app/) · [Backend API (Render)](https://equitylens-iuwl.onrender.com) · [GitHub Repository (Placeholder)](https://github.com/your-username/orbis) · [API Inventory](./docs/API_INVENTORY.md) · [Research Method](./docs/RESEARCH_METHOD.md) · [Deployment Guide](./docs/DEPLOYMENT.md)

<br />

</div>

> **Informational Use & Data Policy:** Orbis is built strictly for informational equity research — it is **not investment advice**, and AI outputs can be inaccurate. In production (`DATA_PROFILE=public`), restricted third-party data feeds (prices, scraped financials, index labels, and news) remain disabled by default until proper display rights or commercial licenses are configured. See [Providers & Policy](./docs/PROVIDERS.md) for details.

---

## Overview

**Orbis** is a full-stack FinTech and AI research platform designed for analyzing **NSE-listed Indian equities**. It brings together company discovery, delayed price action, reported financial statements, headline news, watchlists with side-by-side peer comparison, heuristic multi-dimensional AI research reports, and a document-grounded Q&A Copilot inside a single, verifiable interface.

Unlike generic financial chatbots that guess numbers from model memory, Orbis is engineered around **strict source provenance**: every price, metric, news headline, and AI claim is linked back to its underlying source, timestamp, and freshness status—or explicitly refused when evidence is unavailable.

---

## Problem Statement

Equity research in Indian public markets is heavily fragmented across disconnected platforms:

- **Scattered data sources:** Company master listings, quarterly results, balance sheets, shareholding patterns, price charts, and market news live on separate websites with inconsistent formats.
- **Time-consuming peer comparisons:** Analysts and retail investors repeatedly copy numbers across tabs to compare margins, ROCE, leverage, and promoter activity across companies.
- **Unverified AI summaries:** Standard LLM wrappers frequently hallucinate financial figures, blend stale facts with current quarters, or omit citations—making them unsafe for serious research workflows.

---

## Our Solution

Orbis consolidates the entire research loop into one coherent, policy-aware platform:

1. **Unified Company Workspace:** Search any NSE-listed issuer by name, ticker, or ISIN and inspect quotes, OHLCV charts, financial statements, shareholding trends, and headline news in one place.
2. **Deterministic Metrics + Grounded AI:** Quantitative scores are computed transparently in code via a documented rubric, while language models only summarize verified evidence with mandatory `[n]` citations.
3. **Programmatic Verification Loop:** Every AI narrative passes automated figure-and-citation checks followed by a bounded critique-and-revision pass so unsupported claims are caught and disclosed.
4. **PostgreSQL FTS Copilot:** Ask natural-language questions about a company and receive concise, citation-backed answers retrieved directly from stored financial tables and news documents—never from ungrounded memory.

---

## Key Features

| Capability | Description |
| :--- | :--- |
| **Company Search & Profiles** | Search NSE-listed equities by name, symbol, or ISIN with optional sector and market-cap (`large` / `mid` / `small`) filters, delayed quotes, and `1M`–`5Y` OHLCV price charts. |
| **Financial Fundamentals** | Track key quality and valuation signals including revenue & net profit YoY growth, operating profit margin (OPM) trends, ROCE, borrowings-to-equity, and promoter / FII / DII shareholding shifts. |
| **Financial Statements & Peer Compare** | Inspect consolidated or standalone `Quarterly Results`, `Profit & Loss`, `Balance Sheet`, `Cash Flow`, `Ratios`, and `Shareholding` tables, plus side-by-side multi-company watchlist comparisons. |
| **Market & News Search** | Monitor top NSE gainers and losers across index segments alongside deduplicated, source-attributed company news powered by Exa search. |
| **AI Research Assistant** | Asynchronous background research jobs evaluate **Fundamentals**, **News Sentiment**, and **Alternative / Ownership Signals** with confidence scoring, programmatic verification, critique/revision, and 24-hour evidence-hash reuse. |
| **Context-Aware RAG Copilot** | Document-grounded Q&A (`POST /api/v1/ask`) using PostgreSQL Full-Text Search (`tsvector` + `ts_rank_cd`), strict SQL company/owner isolation, HTML-escaped prompt blocks, and explicit refusal when evidence is insufficient. |

---

## Technology Stack

### Frontend
- **React 18 & TypeScript** — Component-driven SPA bootstrapped with **Vite 7** and **React Router 7**.
- **Tailwind CSS & shadcn/ui** — Accessible Radix UI primitives with clean tabular financial formatting.
- **TanStack Query & Zod** — Resilient API state management, polling for async research jobs, and runtime schema validation.
- **Recharts** — Interactive OHLCV and price-trend visualizations.

### Backend & Data Layer
- **Python 3.12 & FastAPI** — Async-ready REST API with Pydantic v2 contracts, bounded request admission semaphore, CORS, security headers, and `Argon2` cookie sessions (`HttpOnly`, `SameSite=Lax`, CSRF token validation).
- **PostgreSQL 17 & SQLAlchemy 2.0 + Alembic** — Persistent storage for users, sessions, NSE company master, `financial_facts`, `research_jobs`, `research_reports`, `rate_limit_counters`, and `documents` / `document_chunks` with native `TSVECTOR` full-text search.

### Data Providers & AI / RAG
- **Screener.in & Yahoo Finance** — HTML parser for consolidated/standalone financial statements & shareholding (`providers/screener.py`), plus unofficial delayed quote, OHLCV, and spark movers client (`providers/yahoo.py`), each host-pinned and policy-gated.
- **Exa & Firecrawl** — **Exa** (`providers/exa.py`) powers live headline/news search with URL normalization and daily budget controls; **Firecrawl** (`firecrawl-py`) is retained only in `requirements-legacy.txt` for historical/legacy ingestion scripts and is excluded from the active runtime.
- **Groq, Gemini & RAG** — **Groq** (`openai/gpt-oss-20b` by default) drives research narratives, news sentiment labelling, and Copilot answers; **Google Gemini** (`gemini-2.5-flash`) is supported as an opt-in Copilot provider (`COPILOT_PROVIDER=gemini` with `GEMINI_BILLING_ENABLED=true`). Active Copilot RAG runs over **PostgreSQL Full-Text Search** (`services/copilot.py`), while earlier semantic-embedding experiments using **ChromaDB** remain preserved in `backend/rag/` and `backend/legacy/`.

---

## System Architecture

```mermaid
flowchart TB
    classDef client fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#F8FAFC
    classDef api fill:#1E293B,stroke:#10B981,stroke-width:1.5px,color:#F8FAFC
    classDef svc fill:#1E293B,stroke:#64748B,stroke-width:1.5px,color:#E2E8F0
    classDef db fill:#0B1324,stroke:#38BDF8,stroke-width:1.5px,color:#E2E8F0
    classDef ext fill:#172033,stroke:#F59E0B,stroke-width:1.5px,color:#FEF3C7

    Browser["Browser Client<br/>(React 18 + Vite + TanStack Query)"]:::client
    Proxy["Same-Origin Proxy<br/>(Vite Dev Proxy / Vercel Rewrites)"]:::client

    subgraph Backend["FastAPI Application (backend/main.py & core/app.py)"]
        direction TB
        Guard["Admission Semaphore · CORS · Security Headers · CSRF & Session Auth"]:::api
        Routers["REST Routers (/auth/*, /api/v1/*)<br/>companies · market · financials · news · watchlists · research · ask"]:::api

        subgraph Services["Domain Services & Workers"]
            direction LR
            CoreSvc["Company, Market,<br/>Fundamentals & News"]:::svc
            Research["Async Research Jobs<br/>(Rubric + Groq Narrate + Critique)"]:::svc
            Copilot["RAG Copilot<br/>(PG FTS Retrieve + Grounded QA)"]:::svc
        end

        Policy["Policy Gate & ProviderClient<br/>(DATA_PROFILE, Budgets, Circuit Breakers, Host Pinning)"]:::api
    end

    PG[("PostgreSQL 17<br/>Companies · FinancialFacts · Watchlists<br/>ResearchJobs · Documents & FTS tsvector")]:::db

    subgraph Providers["External Data & AI Providers"]
        direction LR
        NSE["NSE CSVs<br/>(Company Master & Indices)"]:::ext
        MarketSrc["Yahoo Finance & Screener.in<br/>(Policy-Gated Quotes & Financials)"]:::ext
        NewsSrc["Exa Search<br/>(Headlines & Attribution)"]:::ext
        LLM["Groq / Gemini<br/>(Structured JSON Inference)"]:::ext
    end

    Browser --> Proxy
    Proxy --> Guard
    Guard --> Routers
    Routers --> CoreSvc
    Routers --> Research
    Routers --> Copilot
    CoreSvc --> Policy
    Research --> Policy
    Copilot --> Policy
    CoreSvc --> PG
    Research --> PG
    Copilot --> PG
    Policy --> NSE
    Policy --> MarketSrc
    Policy --> NewsSrc
    Policy --> LLM
```

---

## Project Structure

```text
.
├── backend/
│   ├── core/                  # FastAPI factory, DB engine/pools, ORM models, auth, policy, rate limits
│   ├── migrations/            # Alembic schema migrations (0001 -> 0007)
│   ├── providers/             # Host-pinned clients: groq, gemini, exa, screener, yahoo, fixtures
│   ├── routers/               # Versioned /api/v1/* and /auth/* route handlers
│   ├── scripts/               # Company master importer (import_companies.py), DB init & E2E seeders
│   ├── services/              # Domain logic: companies, market, fundamentals, news, copilot
│   │   └── research/          # Async job queue, rubric scoring, evidence collector, LLM agents
│   ├── tests/                 # Pytest suite (auth, policy, security, reliability, research, copilot)
│   ├── agents/                # Legacy multi-agent debate modules (archived / non-runtime)
│   ├── rag/                   # Legacy ChromaDB RAG pipeline (archived / non-runtime)
│   ├── storage/               # Legacy raw/semantic/structured store helpers
│   ├── main.py                # Uvicorn production entrypoint
│   ├── requirements.txt       # Lean pinned production runtime dependencies
│   └── requirements-dev.txt   # Runtime + pytest & pip-audit
├── frontend/
│   ├── e2e/                   # Playwright E2E specs, fixture servers, and CSP security checks
│   ├── src/
│   │   ├── auth/              # AuthContext and protected route wrappers
│   │   ├── components/        # PriceChart, FinancialTable, ResearchPanel, AskPanel, NewsFeed, UI
│   │   ├── hooks/             # TanStack Query hooks and research job polling
│   │   ├── landing/           # Public landing page sections and visualizations
│   │   ├── lib/               # Financial formatters, Zod validators, query client
│   │   ├── pages/             # Home, CompanyDetail, WatchlistsPage, WatchlistAnalysis, Login/Register
│   │   ├── services/          # Typed API client with CSRF handling
│   │   └── test/              # Vitest unit and component test suites
│   ├── package.json
│   └── vercel.json            # SPA fallback, security headers/CSP, and /api + /auth rewrites
├── docs/                      # API_INVENTORY, PROVIDERS, RESEARCH_METHOD, DEPLOYMENT, E2E, audits
├── Images/                    # Application UI screenshots
├── CONTRIBUTION.md
├── LICENSE
└── render.yaml                # Render backend deployment blueprint
```

---

## Installation and Setup

### Prerequisites
- **Python 3.12+**
- **Node.js 20+** and `npm`
- **PostgreSQL 15+** (or Docker for local Postgres 17)

### 1. Start PostgreSQL

```bash
docker run -d --name orbis_pg \
  -e POSTGRES_PASSWORD=dev \
  -e POSTGRES_DB=orbis \
  -p 127.0.0.1:55433:5432 \
  postgres:17
```

### 2. Backend Setup

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Install dependencies, configure `backend/.env` (for the Docker instance above, set `DATABASE_URL=postgresql+psycopg2://postgres:dev@127.0.0.1:55433/orbis`), run migrations, and import the NSE company master:

```bash
pip install -r requirements-dev.txt
cp .env.example .env
alembic upgrade head
python scripts/import_companies.py
uvicorn main:app --port 8000
```

#### Backend Environment Variables (Names Only)

Configure `backend/.env` based on [`backend/.env.example`](./backend/.env.example) — never commit real keys or passwords:

| Variable | Purpose |
| :--- | :--- |
| `ENVIRONMENT` | Runtime mode: `development`, `test`, or `production` |
| `DATABASE_URL` | PostgreSQL SQLAlchemy connection string (legacy `POSTGRES_URL` also supported) |
| `ALLOWED_ORIGINS` | Comma-separated allowed browser origins (e.g., `http://localhost:8080`) |
| `DATA_PROFILE` | `public` (restricted sources off) or `personal` (local owner/dev use) |
| `ENABLE_YAHOO`, `ENABLE_SCREENER`, `ENABLE_NSE_INDEX`, `ENABLE_NEWS`, `ENABLE_NEWS_EXCERPTS` | Optional per-source boolean overrides |
| `COPILOT_PROVIDER`, `GEMINI_BILLING_ENABLED` | Select `groq` (default) or `gemini` (requires billing flag in public mode) |
| `GROK_API_KEY`, `GEMINI_API_KEY`, `EXA_API_KEY` | Provider API credentials (kept server-side only; `GROK_API_KEY` holds the Groq key) |
| `GROQ_MODEL`, `GEMINI_MODEL` | Optional model overrides (`openai/gpt-oss-20b` / `gemini-2.5-flash` defaults) |
| `RESEARCH_PER_USER_PER_DAY`, `ASK_PER_USER_PER_HOUR`, `LOGIN_ATTEMPTS_PER_15MIN` | Per-user and auth rate-limit budgets |
| `YAHOO_REQUESTS_PER_MINUTE`, `EXA_REQUESTS_PER_DAY`, `GROQ_REQUESTS_PER_DAY`, `GEMINI_REQUESTS_PER_DAY` | Global provider call ceilings |
| `SESSION_TTL_HOURS`, `SESSION_IDLE_HOURS`, `COOKIE_SECURE`, `TRUSTED_PROXY_HOPS` | Session lifetime and reverse-proxy security settings |

### 3. Frontend Setup

From the repository root:

```bash
cd frontend
npm install
npm run dev
```

The Vite dev server starts at `http://localhost:8080` and proxies `/api` and `/auth` to `http://127.0.0.1:8000` so cookies stay same-origin. Leave `VITE_API_URL` unset in local proxy and Vercel production setups.

### 4. Verification & Test Suites

```bash
# Backend unit & integration tests (from repository root; uses a disposable local test database)
cd backend
ENVIRONMENT=test DATABASE_URL=postgresql+psycopg2://postgres:dev@127.0.0.1:55433/orbis_test python -m pytest

# Frontend typecheck, lint, unit tests, and production build (from repository root)
cd frontend
npm run typecheck && npm run lint && npm test && npm run build

# Full-stack Playwright E2E suite (see docs/E2E.md for local DB prerequisites)
npm run e2e
```

---

## Screenshots / Demo

| Deployment | Live URL |
| :--- | :--- |
| **Frontend (Vercel)** | [https://equity-lens-ixld.vercel.app/](https://equity-lens-ixld.vercel.app/) |
| **Backend API (Render)** | [https://equitylens-iuwl.onrender.com](https://equitylens-iuwl.onrender.com) |

> *Note: Several captured interface previews below reflect an earlier UI milestone while core research workflows remain representative.*

| Discover & Market Movers | Company Overview & Price Chart |
| :---: | :---: |
| ![Orbis Home & Market Movers](./Images/Home.png) | ![Orbis Company Overview](./Images/Overview.png) |
| **Quarterly Financials** | **AI Research Report** |
| ![Orbis Financials Table](./Images/Financials.png) | ![Orbis AI Research Report](./Images/AIReport.png) |
| **Watchlist Management** | **Peer Comparison Analysis** |
| ![Orbis Watchlists](./Images/Watchlist.png) | ![Orbis Watchlist Comparison](./Images/WatchlistAnalysis1.png) |

---

## Future Improvements

- **Licensed Data Feeds:** Integrate commercially licensed market price, fundamentals, and news APIs to enable full capabilities in public production deployments.
- **BSE Equity Coverage:** Expand company master ingestion beyond NSE-listed securities to support BSE-only listings.
- **Automated Document & Transcript Ingestion:** Connect the deferred PDF, annual report, and earnings-call transcript ingestion pipeline to enrich Copilot context.
- **Alternative Data Signals:** Add compliant data sources for hiring activity, web traffic, and MCA filing signals (currently reported transparently as unmeasured).
- **Account Lifecycle Enhancements:** Add email delivery for account verification and self-service password reset flows.
- **Expanded E2E Matrix:** Extend browser verification beyond Chromium and emulated mobile viewports to Firefox/WebKit and real devices.

---

## Contributors

Contributions are welcome! Please review [CONTRIBUTION.md](./CONTRIBUTION.md) before opening a pull request.

- **Ankita** (`@ankita261152`)
- **Tejesh** (`@Tejeshub`)
- **Vipul**
- **Contributors** — See repository commit history for all contributors.

<div align="center">

---

Built with precision and source accountability · Licensed under the [MIT License](./LICENSE)

</div>
