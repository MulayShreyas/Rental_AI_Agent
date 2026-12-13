# RentalAgent.ai — Multi-Source Rental Property Intelligence

An AI-powered rental property discovery SaaS with a modular **FastAPI** backend, a **React + TypeScript + Tailwind CSS** map-first frontend, multi-source live property crawling, **3D Vector Atlas & 2D interactive mapping**, **Neon PostgreSQL** user/shortlist persistence, and **multi-provider free AI** normalization with styled Excel/CSV exports.

---

## Live Architecture

| Layer | Platform | Details |
| :--- | :--- | :--- |
| **Frontend** | Vercel (Vite + React) | [rental-ai-agent.vercel.app](https://rental-ai-agent.vercel.app) (`VITE_API_BASE` points to the Render API) |
| **Backend API** | Render (Docker + FastAPI) | [rental-agent-api.onrender.com](https://rental-agent-api.onrender.com) (`GET /health`) |
| **Database** | Neon PostgreSQL | Lakebase Postgres (`users`, `revoked_tokens`, `user_shortlists`), with local SQLite fallback when `DATABASE_URL` is unset |

---

## Features

- **Landing Page & Auth Experience**
  - SaaS landing page (`LandingPage.tsx`), legal/documentation pages (`InfoPages.tsx`, `DocsModal.tsx`), and PBKDF2/HMAC token authentication (`AuthModal.tsx`).
  - **Day & Dark Themes** across the landing page, auth modal, dashboard, and map tiles.
- **Interactive 3D & 2D Map Discovery**
  - Dual **MapLibre GL 3D Vector Atlas (OpenFreeMap)** and **Leaflet** views (`PropertyMap.tsx`) with no paid map API key required.
  - Clickable/draggable search pin, radius filtering (`2 km` – `25 km` / `All`), marker clustering, nearest transit/IT/hospital hub distances, and instant map-to-card focus.
- **Analytics Dashboard, Shortlists & Filters**
  - Market insights (`AnalyticsDashboard.tsx`: average/median rent, range, direct-owner ratio), real-time filtering (`FilterBar.tsx`), side-by-side saved shortlist syncing (`ShortlistView.tsx`), and detail modals (`PropertyDetailModal.tsx`).
- **Multi-Source Live Data Fetching**
  - **India:** MagicBricks & SquareYards (Pune, Bengaluru, Mumbai, Hyderabad, Delhi NCR, Chennai, Kolkata, plus locality-level queries like `Baner, Pune`).
  - **US / Canada / UK / Global:** Craigslist (`New York`, `San Francisco`, `Austin`, `Chicago`, `London`, `Toronto`, etc.).
  - **Optional Facebook Marketplace & Groups:** Playwright stealth scraper (requires `FB_EMAIL` / `FB_PASSWORD`; skipped cleanly in lightweight HTTP deployments without Chromium).
- **Separated Prompt / Agent / Provider Architecture**
  - Prompts stored separately in `backend/prompts/`, LLM orchestration in `backend/agents/`, and multi-provider adapters in `backend/providers/`.
  - Supports **Google Gemini**, **Groq**, **OpenRouter**, **Cerebras**, **Mistral**, **Hugging Face**, plus a built-in zero-key heuristic parser fallback (`AiSettingsModal.tsx`).
- **Styled Exports**
  - Multi-sheet `.xlsx` workbook (listings + market summary + clickable listing URLs) and `.csv` downloads.

---

## Project Structure

```text
├── .github/workflows/   # ci-cd.yml (automated tests, PR previews, production deploys)
├── backend/
│   ├── agents/          # rental_search_agent.py, listing_ai_agent.py
│   ├── core/            # config.py (.env & paths), security.py (tokens & ownership)
│   ├── prompts/         # healthcheck.txt, listing_normalization.txt, system_json.txt
│   ├── providers/       # llm_client.py, registry.py
│   ├── routers/         # auth.py, config.py, discovery.py, search.py
│   ├── schemas/         # api.py (Pydantic request/response models)
│   ├── services/        # auth_store.py (Neon Postgres / SQLite), scraper.py, geocoder.py,
│   │                    # excel_generator.py, job_service.py
│   ├── main.py          # FastAPI app & CORS configuration
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/  # LandingPage, PropertyMap, AnalyticsDashboard, FilterBar,
│   │   │                # ShortlistView, AuthModal, AiSettingsModal, DocsModal, InfoPages
│   │   └── App.tsx
│   └── vercel.json      # SPA fallback rewrite rules
├── tests/               # Unit tests (test_backend.py) & live smoke script (live_agent_smoke.py)
├── Dockerfile           # Render / container runtime
├── render.yaml          # Render Web Service blueprint
├── neon.ts              # Neon CLI branch config (@neon/config)
├── .env.example         # Environment variable template
└── ISSUES.md            # Resolved bugs & SaaS roadmap log
```

---

## Free AI API Keys (Optional — No Credit Card Required)

| Provider | Env Variable | Free Tier Highlights | Get Key |
| :--- | :--- | :--- | :--- |
| **Google AI Studio (Gemini)** | `GEMINI_API_KEY` | Free Flash/Flash-Lite models | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| **Groq Cloud** | `GROQ_API_KEY` | Fast LPU inference (Llama 3.3 70B) | [console.groq.com/keys](https://console.groq.com/keys) |
| **OpenRouter** | `OPENROUTER_API_KEY` | Free models tagged `:free` | [openrouter.ai/keys](https://openrouter.ai/keys) |
| **Cerebras** | `CEREBRAS_API_KEY` | Generous free daily token quota | [cloud.cerebras.ai](https://cloud.cerebras.ai/) |
| **Mistral AI** | `MISTRAL_API_KEY` | Free Experiment tier | [console.mistral.ai/api-keys](https://console.mistral.ai/api-keys/) |
| **Hugging Face** | `HF_TOKEN` | Free monthly serverless inference credits | [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) |

---

## Local Quick Start

### 1. Backend (Windows PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
copy .env.example .env
uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

### 1. Backend (macOS / Linux / Git Bash)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
cp .env.example .env
uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

> **Database:** If `DATABASE_URL` is set in `.env` (for example, your Neon pooled connection string), `AuthStore` uses PostgreSQL (`"auth_backend": "postgres"` in `GET /health`). If omitted, it automatically falls back to local SQLite at `downloads/rental_agent.db`.

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Set `VITE_API_BASE` in `frontend/.env.local` only if the backend is not running on `http://localhost:8000`.

---

## Deployment Setup (Neon + Render + Vercel)

1. **Database (Neon PostgreSQL):**
   - Create/link a Neon project (`neon init`) and copy the **pooled** connection string into `DATABASE_URL`.
2. **Backend (Render via `render.yaml` & `Dockerfile`):**
   - Deploy from `main` using Docker runtime (`healthCheckPath: /health`).
   - Required env vars: `DATABASE_URL`, `AUTH_SECRET`, `APP_ADMIN_TOKEN`, `CORS_ORIGINS` (your Vercel frontend origin), and at least one AI key (e.g. `GEMINI_API_KEY`).
3. **Frontend (Vercel):**
   - Deploy `frontend/` with Vite build (`npm run build`, output `dist`, SPA rewrites in `frontend/vercel.json`).
   - Set `VITE_API_BASE` to your deployed Render backend URL (without a trailing slash).
4. **Automated CI/CD (`.github/workflows/ci-cd.yml`):**
   - Runs backend syntax + `unittest` and frontend TypeScript + Vite builds on every PR and push to `main`.
   - Render (`rental-agent-api`) auto-deploys on commits/merges to `main`.
   - Add `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` in **GitHub → Settings → Secrets and variables → Actions** to enable automatic Vercel PR preview comments and production deploys on `main`.

---

## Verification & Tests

```powershell
# Backend unit tests
.\.venv\Scripts\python.exe -m unittest discover -s tests -v

# Backend syntax verification
.\.venv\Scripts\python.exe -m compileall -q backend

# Frontend TypeScript check + production build
npm --prefix frontend run build
```

See [ISSUES.md](./ISSUES.md) for the QA history, resolved bug root causes, and roadmap items.
