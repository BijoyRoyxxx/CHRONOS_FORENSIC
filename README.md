<div align="center">

# ⏱️ CHRONOS

### Digital Forensics Timeline Reconstruction & Temporal Analysis Platform

*Deterministically ingest, normalize, correlate, and replay multi-source forensic evidence with cryptographic integrity and an optional read-only AI investigation assistant.*

<br/>

<a href="https://chronos-frontend-wmbr.onrender.com" target="_blank">
  <img src="https://img.shields.io/badge/🚀_OPEN_LIVE_APP-CHRONOS_FORENSIC-00C853?style=for-the-badge&logo=render&logoColor=white&labelColor=0F172A" alt="Open Live App" height="52" />
</a>

<br/><br/>

[![Backend API](https://img.shields.io/badge/API-chronos--srwe.onrender.com-3B82F6?style=flat-square&logo=fastapi&logoColor=white)](https://chronos-srwe.onrender.com/api/health)
[![API Health](https://img.shields.io/badge/Health_Check-/api/health-10B981?style=flat-square)](https://chronos-srwe.onrender.com/api/health)
[![Frontend](https://img.shields.io/badge/React_18-TypeScript-61DAFB?style=flat-square&logo=react&logoColor=0F172A)](./frontend)
[![Backend](https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white)](./backend)
[![Storage](https://img.shields.io/badge/Upstash-Redis-00E9A3?style=flat-square&logo=redis&logoColor=0F172A)](https://upstash.com/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](./frontend)

</div>

---

## ✨ Live Deployment

| Service | URL | Host |
| --- | --- | --- |
| **Live Web App** | [https://chronos-frontend-wmbr.onrender.com](https://chronos-frontend-wmbr.onrender.com) | Render Static Site |
| **Backend API** | [https://chronos-srwe.onrender.com](https://chronos-srwe.onrender.com) | Render Web Service |
| **API Health Check** | [https://chronos-srwe.onrender.com/api/health](https://chronos-srwe.onrender.com/api/health) | FastAPI |

> **Tip:** Free-tier Render services may take a few seconds to wake up on the first request after inactivity.

---

## 📌 Overview

**CHRONOS** helps investigators reconstruct reliable timelines from heterogeneous log sources (`CSV`, `JSON`) without losing evidentiary provenance. Every original record, timestamp, and SHA-256 hash is preserved while deterministic engines normalize timezones, reject ambiguous dates, detect clock drift, correlate related events, and flag suspicious sequences.

An **optional, read-only, evidence-grounded AI assistant** (Google Gemini or NVIDIA NIM) can answer investigator questions using sanitized, case-scoped excerpts — while **deterministic analysis always remains authoritative**.

---

## 🚀 Key Features

- **🔐 Cryptographic Integrity & Audit Trail** — SHA-256 hashing of uploaded evidence, on-demand integrity verification (`verify-integrity`), and append-only case audit logging.
- **🕒 Strict Temporal Normalization** — Explicit per-file timezone and slash-date format (`DD/MM/YYYY` / `MM/DD/YYYY`) configuration. Ambiguous or timezone-missing timestamps remain unresolved rather than silently guessed.
- **🔗 Deterministic Event Correlation** — Cross-source correlation linking related events across disparate log formats.
- **📉 Clock-Drift Hypotheses** — Automated detection of potential clock skew across evidence sources.
- **🚨 Suspicious Sequence Detection** — Rule-based identification of potential anomaly patterns for analyst review.
- **📊 Interactive Timeline & Attack Replay** — Visual timelines (`vis-timeline`), correlation graphs (`@xyflow/react`), charts (`recharts`), and step-by-step **Replay** with event inspection and controls.
- **🧪 What-If Scenario Engine** — Explore hypothetical timing/sequence adjustments without mutating original evidence.
- **📄 PDF Reporting** — Export structured investigation and What-If reports via `jsPDF` + `jsPDF-AutoTable`.
- **🤖 Optional Read-Only AI Assistant** — Opt-in integration with **Google Gemini** or **NVIDIA NIM** featuring secret redaction, strict Pydantic validation, anti-hallucination citation filtering, and safe deterministic fallback.
- **🎯 One-Click Demo Case** — Load bundled synthetic evidence (`access_logs.csv`, `auth_events.json`) via `/api/demo/load`.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Investigator Browser] --> FE["Frontend (React + Vite + TypeScript)"]
    FE -->|REST /api| BE["Backend (FastAPI + Python)"]
    BE --> TEMP["Temporal Engine\n(Normalize · Validate · Correlate · Drift · Suspicious)"]
    BE --> STORE["Storage Layer\n(Upstash Redis / In-Memory Fallback)"]
    BE --> AUTH["Auth & Sessions\n(Local + Optional OAuth)"]
    BE -. Optional Opt-In .-> AI["Read-Only AI Assistant\n(Google Gemini / NVIDIA NIM)"]
```

### Frontend Views

| View | Purpose |
| --- | --- |
| **Landing & Sign In** | Public entry point and investigator authentication |
| **Create Investigation & Upload Centre** | Create cases and upload evidence with explicit timezone/date rules |
| **Dashboard** | Case summary metrics and status overview |
| **Timeline** | Interactive multi-source forensic timeline (`vis-timeline`) |
| **Replay** | Step-by-step chronological playback with inspector & summary modal |
| **Correlations** | Interactive cross-source event relationship graph (`@xyflow/react`) |
| **Anomalies** | Suspicious sequence findings and temporal validation issues |
| **What-If** | Non-destructive counterfactual timing analysis |
| **Integrity** | SHA-256 verification and audit trail |
| **Reports** | Exportable investigation and What-If PDF reports |

---

## 📂 Project Structure

```text
CHRONOS FORENSIC/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI routes
│   │   ├── assistant/      # Optional read-only AI client, prompts, retrieval & validation
│   │   ├── temporal/       # Normalization, validation, correlation, drift & suspicious engines
│   │   ├── auth.py         # Authentication & OAuth handling
│   │   ├── config.py       # Pydantic settings
│   │   ├── models.py       # Data models
│   │   ├── services.py     # Case orchestration & integrity verification
│   │   ├── storage.py      # Upstash Redis + in-memory fallback
│   │   └── main.py         # FastAPI app entrypoint
│   ├── synthetic_data/     # access_logs.csv, auth_events.json
│   ├── tests/              # Pytest suite
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api/            # API client & TypeScript types
│   │   ├── auth/           # Session helpers
│   │   ├── components/     # Layout, replay, inspector, AI panel, FX components
│   │   ├── context/        # Auth, Case, Theme contexts
│   │   ├── pages/          # Dashboard, Timeline, Replay, Correlations, Anomalies, What-If, Integrity, Reports
│   │   └── utils/          # Event helpers, What-If engine, PDF generators
│   ├── package.json
│   └── vite.config.ts
├── DEPLOYMENT.md           # Hosting setup, launch gates & operational checklist
└── README.md
```

---

## ⚡ Quick Start (Local Development)

### Prerequisites

- **Python** 3.11+
- **Node.js** 18+ and npm
- *(Optional)* Upstash Redis credentials (without them, the backend automatically uses a non-persistent in-memory fallback)

### 1. Start the Backend

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload
```

Backend runs at `http://127.0.0.1:8000` (health check: `http://127.0.0.1:8000/api/health`).

### 2. Start the Frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173` and automatically proxies `/api` requests to `http://127.0.0.1:8000`.

### 3. Run Tests

```powershell
cd backend
pytest -q
```

Frontend production build check:

```powershell
cd frontend
npm run build
```

---

## 🕒 Timestamp Configuration

When uploading evidence, pass `source_timezones` as a JSON object keyed by filename. Slash dates must declare an explicit `date_format` (`DD/MM/YYYY` or `MM/DD/YYYY`):

```json
{
  "access_logs.csv": { "timezone": "Asia/Kolkata", "date_format": "DD/MM/YYYY" },
  "auth_events.json": { "timezone": "UTC" }
}
```

Example upload using the bundled synthetic dataset:

```powershell
curl.exe -X POST http://127.0.0.1:8000/api/cases -H "Content-Type: application/json" -d "{\"name\":\"Demo investigation\"}"
curl.exe -X POST http://127.0.0.1:8000/api/cases/{case_id}/upload `
  -F "files=@backend\synthetic_data\access_logs.csv" `
  -F "source_timezones={\"access_logs.csv\":{\"timezone\":\"Asia/Kolkata\",\"date_format\":\"DD/MM/YYYY\"}}"
```

Then run `POST /api/cases/{case_id}/reconstruct` to generate deterministic correlations, clock-drift hypotheses, timestamp validation counts, and suspicious-sequence findings.

---

## 🔌 API Reference

| Category | Method & Endpoint | Description |
| --- | --- | --- |
| **Health** | `GET /api/health` | Service health check |
| **Demo** | `POST /api/demo/load` | Create & load a demo case with synthetic data |
| **Cases** | `POST /api/cases` · `GET /api/cases` · `GET /api/cases/{case_id}` | Create, list, and retrieve cases |
| **Evidence** | `POST /api/cases/{case_id}/upload` | Upload CSV/JSON logs with timezone rules |
| **Events** | `GET /api/cases/{case_id}/events` | Retrieve normalized & raw event records |
| **Analysis** | `POST /api/cases/{case_id}/reconstruct` · `GET /api/cases/{case_id}/analysis` | Run reconstruction and fetch analysis results |
| **Timeline** | `GET /api/cases/{case_id}/timeline` | Fetch timeline-ready ordered events |
| **Integrity** | `POST /api/cases/{case_id}/verify-integrity` | Verify SHA-256 integrity of case evidence |
| **Audit & Notes** | `GET /api/cases/{case_id}/audit` · `GET/POST /api/cases/{case_id}/notes` | Audit log and analyst notes |
| **Auth** | `POST /api/auth/register` · `POST /api/auth/login` · `GET /api/auth/me` · `POST /api/auth/logout` | Local account authentication |
| **OAuth** | `GET /api/auth/oauth/providers` · `GET /api/auth/oauth/{provider}/start` · `callback` | Optional OAuth flow |
| **AI Assistant** | `GET /api/ai/status` · `POST /api/cases/{case_id}/assistant/query` | Check AI status and run read-only case-scoped queries |

---

## ⚙️ Environment Variables

### Frontend Static Site (`frontend/.env`)

| Key | Example / Production Value |
| --- | --- |
| `VITE_API_BASE_URL` | `https://chronos-srwe.onrender.com/api` |

### Backend Web Service (`backend/.env`)

| Key | Value / Notes |
| --- | --- |
| `ALLOWED_ORIGINS` | `["https://chronos-frontend-wmbr.onrender.com"]` |
| `UPSTASH_REDIS_REST_URL` | Your Upstash Redis REST URL *(required for persistent storage in production)* |
| `UPSTASH_REDIS_REST_TOKEN` | Your Upstash Redis REST token *(keep secret)* |

### Optional Cloud AI Assistant (Backend Only)

| Key | Default / Example |
| --- | --- |
| `CHRONOS_AI_ENABLED` | `true` to enable, `false` to disable |
| `CLOUD_AI_PROVIDER` | `gemini` (or `nvidia`) |
| `CLOUD_AI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta` |
| `CLOUD_AI_API_KEY` | Your provider API key *(keep secret — never expose in frontend env vars)* |
| `CLOUD_AI_MODEL` | `gemini-2.0-flash` / `gemini-3.5-flash-lite` (or `meta/llama-3.1-70b-instruct` for NVIDIA NIM) |
| `CHRONOS_AI_TIMEOUT_SECONDS` | `30` |

> **Security Note:** Never commit `.env` files, API keys, or Redis tokens. Free-tier AI providers may use submitted requests to improve their services — use synthetic data unless your evidence-handling policy permits external sharing.

---

## 📚 Additional Documentation

- [DEPLOYMENT.md](./DEPLOYMENT.md) — Hosting setup, launch gates, and operational checklist
- [backend/README.md](./backend/README.md) — Backend details, timestamp configuration, and AI assistant security model

---

<div align="center">

<a href="https://chronos-frontend-wmbr.onrender.com" target="_blank">
  <img src="https://img.shields.io/badge/LAUNCH_CHRONOS_LIVE-↗-00C853?style=for-the-badge&labelColor=0F172A" alt="Launch CHRONOS Live" height="40" />
</a>

<sub>Built for deterministic, verifiable digital forensics.</sub>

</div>
