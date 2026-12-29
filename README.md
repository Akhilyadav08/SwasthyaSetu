# SwasthyaSetu

A full-stack healthcare guidance web application built with **FastAPI**, **Python**, and **HTML/CSS/JavaScript** that helps users assess symptoms, understand potential risk levels, get specialist recommendations, track assessment history, and discover nearby healthcare facilities.

## Features

- **Symptom Risk Assessment (`POST /assess`)** — Evaluates age, symptoms (including free-text `other_symptoms` parsed via NLP), and duration to classify risk (`Low`, `Moderate`, `Urgent`), match potential conditions, and recommend relevant specialists.
- **Nearby Healthcare Finder (`GET /nearby-healthcare`, `GET /nearby-hospitals`)** — Finds nearby hospitals, doctors, clinics, and diagnostic labs using OpenStreetMap data.
- **Assessment History (`GET /assessment-history`)** — Stores and retrieves past assessments.
- **Auto Database Support** — Automatically uses **PostgreSQL** when reachable, or falls back to local **SQLite** (`DB_BACKEND=auto`).
- **Multilingual UI** — English and Hindi support across the frontend interface.
- **Interactive API Docs** — Built-in Swagger UI at `/docs` and health check endpoint at `/api/health`.

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Pydantic
- **Database:** PostgreSQL (`psycopg2-binary`) with automatic SQLite fallback
- **Frontend:** HTML, CSS, JavaScript (served directly by FastAPI)
- **Integrations:** OpenStreetMap, ABDM HFR/HPR & WHO sync modules
- **Testing:** Pytest, HTTPX

## Project Structure

```text
SwasthyaSetu/
├── backend/          # FastAPI server and API routes
├── data/             # Medical conditions dataset
├── database/         # DB connection (auto PostgreSQL/SQLite) & schema setup
├── frontend/         # HTML pages, CSS styles, and JS modules
├── services/         # NLP symptom parser, risk/condition/specialist matchers, nearby search
├── tests/            # API tests
├── .env.example      # Environment variable template
└── requirements.txt  # Python dependencies
```

## Run Locally

1. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .\.venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment (optional)**
   ```bash
   cp .env.example .env
   ```
   By default, `DB_BACKEND=auto` automatically uses SQLite if PostgreSQL is not running.

4. **Start the server**
   ```bash
   python -m uvicorn backend.main:app --host 127.0.0.1 --port 8001 --reload
   ```

5. **Open in browser**
   - App: `http://127.0.0.1:8001`
   - API Docs: `http://127.0.0.1:8001/docs`

## Author

- **Akhil Yadav** — [@Akhilyadav08](https://github.com/Akhilyadav08)
