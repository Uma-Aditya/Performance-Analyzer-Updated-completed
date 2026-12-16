# Performance Analyzer (Completed Edition)

A full-stack academic performance analytics, AI-assisted assessment, and campus placement management platform built with FastAPI, SQLAlchemy, React, TypeScript, and Google Gemini.

## Overview

This repository is the extended and completed iteration of [Performance-Analyzer-Updated](https://github.com/Uma-Aditya/Performance-Analyzer-Updated). In addition to academic analytics, AI-generated MCQ tests, timed student assessments, PDF report exports, and placement tracking, this version adds pending student registration approvals, branch management, dynamic Gemini model fallback configuration, bulk-upload sample datasets, and backend unit tests.

## Features

### Implemented
- **Role-Based Portals:** Dedicated login and dashboards for Admin, Faculty/HOD/TPO, and Students.
- **Pending Student Registration & Branch Management:** Students register into a pending queue (`PendingStudent` model) for administrator approval or bulk approval/rejection (`PendingRegistrations.tsx`), organized by academic `Branch` records (`useBranches.ts`).
- **Marks Upload & Analytics:** Bulk Excel/CSV marks ingestion (`pandas`, `openpyxl`), normalized score analytics, at-risk detection, and Recharts dashboards.
- **AI Test & Variation Generation:** Uses `google-generativeai` (`>=0.7.2`) with `GEMINI_MODEL` and `GEMINI_MAX_OUTPUT_TOKENS` configuration and `list_models.py` diagnostic helper.
- **Timed Tests & PDF Reports:** Online timed student assessments and ReportLab PDF performance reports.
- **Placement Hub:** Job postings, eligibility filtering, and application stage history tracking.
- **Sample Data & Tests:** Includes `bulk_upload_data/`, `backend/test_data/`, `backend/sample_bulk_questions.xlsx`, and `backend/tests/test_question_generation.py`.

### Unused / Leftover Files
- `@tensorflow/tfjs` and `@tensorflow-models/coco-ssd` remain in `Performance-Analyzer/package.json` but are not imported in `src/`.
- `Performance-Analyzer/src/data/` mock files remain alongside live API calls.

## Technology Stack

- **Backend:** Python, FastAPI `0.103.1`, Uvicorn `0.23.2`, SQLAlchemy `2.0.20`, Pydantic `2.4.2`, Pandas `2.1.0`, `openpyxl 3.1.5`, ReportLab `4.0.4`, `google-generativeai >=0.7.2`, Pytest `7.4.3`, HTTPX `0.25.2`
- **Database:** SQLite by default (`sqlite:///./database.sqlite`), PostgreSQL-ready (`psycopg2-binary 2.9.9`)
- **Frontend:** React `^18.3.1`, TypeScript `^5.5.3`, Vite `^5.4.17` (`@vitejs/plugin-react-swc`), Tailwind CSS `^3.4.11`, shadcn/ui (Radix UI), React Router `^6.26.2`, TanStack React Query `^5.56.2`, React Hook Form + Zod, Recharts `^2.12.7`, Framer Motion `^12.6.3`, SheetJS (`xlsx ^0.18.5`)

## Project Folder Structure

```text
Performance-Analyzer-Updated-completed/
├── README.md
├── backend/
│   ├── .env.example
│   ├── list_models.py            # Utility to list available Gemini models
│   ├── main.py                   # FastAPI app, 19 SQLAlchemy models, and API routes
│   ├── requirements.txt
│   ├── routes.txt                # Route inventory
│   ├── sample_bulk_questions.xlsx
│   ├── test_data/                # Sample CSV/XLSX test datasets
│   └── tests/
│       └── test_question_generation.py
├── Performance-Analyzer/
│   ├── package.json
│   ├── refactor_branches.js
│   ├── vite.config.ts            # Frontend dev server (port 8080)
│   └── src/
│       ├── App.tsx
│       ├── config.ts             # API_BASE_URL configuration
│       ├── components/           # Includes admin/PendingRegistrations.tsx
│       ├── hooks/                # Includes useBranches.ts
│       └── pages/
├── bulk_upload_data/             # Sample faculty, student, question, and marks files
├── installation_guide/           # Step-by-step text setup notes
├── pptWebsites/reviews/          # HTML review presentation pages
├── required_software/            # Software prerequisite notes
└── sample_bulk_questions.json
```

## Prerequisites

- Python 3.10+
- Node.js (v18+) and npm
- Google Gemini API key (`GEMINI_API_KEY`)

## Installation and Setup

### 1. Backend Setup

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate | macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env` from `backend/.env.example`:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.0-flash
GEMINI_MAX_OUTPUT_TOKENS=4096
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_admin_password
DATABASE_URL=sqlite:///./performance_analyzer.db
```

### 2. Frontend Setup

```bash
cd Performance-Analyzer
npm install
```

Optionally configure `VITE_API_BASE_URL` in `Performance-Analyzer/.env` (defaults to `http://localhost:5000` in `src/config.ts`).

## How to Run

Start the backend (listens on port `5000` in `backend/main.py`):

```bash
cd backend
uvicorn main:app --host 0.0.0.0 --port 5000
```

Start the frontend (port `8080` in `vite.config.ts`):

```bash
cd Performance-Analyzer
npm run dev
```

Run backend tests:

```bash
cd backend
pytest
```

## Known Limitations

- **Port Mismatch Between Code and Guides:** `backend/main.py` (`uvicorn.run(..., port=5000)`) and `Performance-Analyzer/src/config.ts` default to port `5000`, whereas `installation_guide/*.txt` documents `--port 8000`.
- **Duplicate Route Definitions:** `backend/main.py` defines `@app.post("/api/sections/add")` twice and `@app.get("/api/jobs")` twice.
- **Hardcoded Model in `build_gemini_model()`:** `backend/main.py` hardcodes `'gemini-2.5-flash'` inside `build_gemini_model()` instead of calling `get_gemini_model_name()`.
- **Auth & CORS Simplifications:** Uses unsalted SHA-256 password hashing (`hashlib.sha256`), `allow_origins=["*"]` CORS, and hardcoded fallback admin credentials if env vars are omitted.

## License

No license file is currently present in this repository.
