<div align="center">

# Resume Grader

**RAG-based resume and job description gap analyzer**

Upload a PDF resume and paste a job description: Resume Grader embeds both, matches every job requirement against the closest part of the resume, and sorts each one into covered, partial or gap. A Gemini model then turns that match data into recruiter-style feedback, streamed to the browser as it is written.

[![CI](https://github.com/singhabhiav-21/resume_grader/actions/workflows/cicd.yml/badge.svg)](https://github.com/singhabhiav-21/resume_grader/actions/workflows/cicd.yml)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

[**Demo Video**](https://www.youtube.com/watch?v=ZfMPQVu_QVk) · [Getting Started](#getting-started) · [API](#api-reference) · [Roadmap](#roadmap)

<a href="https://www.youtube.com/watch?v=ZfMPQVu_QVk"><img width="720" height="405" alt="Resume Grader demo video" src="https://img.youtube.com/vi/ZfMPQVu_QVk/maxresdefault.jpg" /></a>

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Security](#security)
- [API Reference](#api-reference)
- [Database Design](#database-design)
- [Testing](#testing)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)

---

## About

Resume Grader is a full-stack RAG (Retrieval-Augmented Generation) application that compares a resume against a job description and returns a requirement-by-requirement gap analysis. I built it from scratch as a portfolio project to explore embedding-based semantic matching, RAG pipeline design and handling untrusted documents end to end.

**What this project demonstrates:**

- RAG pipeline design: header-aware chunking, sentence embeddings, vector search and threshold-based classification
- A FastAPI backend with JWT auth, per-resource ownership checks and Server-Sent Events streaming
- Defensive handling of untrusted input: PDF validation and a blocklist for job description text
- Prompt design that turns structured match data into specific, requirement-level LLM feedback

---

## Features

<table>
<tr>
<td width="50%" valign="top">

### Resume upload
- PDF only: checks the `%PDF` header, a 5 MB size cap, a 10-page cap, and rejects password-protected files
- Converted to Markdown with pymupdf4llm, then split by heading into education, skills, experience and projects
- Long sections are broken into chunks of about 1,500 characters for embedding

</td>
<td width="50%" valign="top">

### Job description input
- Plain text up to 6,000 characters, checked against a blocklist of shell, SQL, script and prompt-injection patterns
- Split by heading into requirements, optional ("nice to have") and responsibilities
- Benefits, perks, "about us" and similar sections are dropped

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Semantic matching
- Chunks are embedded with `all-MiniLM-L6-v2` and stored in per-job ChromaDB collections using cosine distance
- Each requirement and optional line is matched against the resume
- The closest match is bucketed: covered (distance under 0.70), partial (under 0.85) or gap

</td>
<td width="50%" valign="top">

### AI feedback
- The match data is turned into a prompt for Gemini (`gemini-3.5-flash`)
- The response is streamed to the client over Server-Sent Events
- Sections: overall assessment, strong matches, missing or weak areas, resume language and impact, improvements, interview risk areas

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### Accounts and jobs
Registration with name and password rules · bcrypt password hashing · JWT bearer tokens valid for 15 days · every analysis is a job owned by one user · job status tracked in PostgreSQL

</td>
</tr>
</table>

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11, FastAPI, Uvicorn, SQLAlchemy, Alembic, sentence-transformers, PyMuPDF, pymupdf4llm, google-genai, PyJWT, bcrypt |
| **Database** | PostgreSQL 15 (users and jobs), ChromaDB (embeddings, persisted to disk) |
| **Frontend** | React 19, Vite 8, oxlint |
| **DevOps** | Docker, Docker Compose, GitHub Actions |
| **Hosting** | Vercel (frontend), Railway (backend), Neon (PostgreSQL) |

---

## Architecture

```text
┌──────────────┐  HTTP + SSE   ┌──────────────┐        ┌──────────────┐
│    React     │ ────────────► │   FastAPI    │ ─────► │  PostgreSQL  │
│  (Vite SPA)  │ ◄──────────── │     API      │        │ users, jobs  │
└──────────────┘   streamed    └──────┬───────┘        └──────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
             ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
             │  PyMuPDF +   │  │  MiniLM-L6   │  │  Gemini API  │
             │ pymupdf4llm  │  │  + ChromaDB  │  │  (feedback)  │
             └──────────────┘  └──────────────┘  └──────────────┘
```

An analysis takes three requests, all tied to one `job_id`:

1. `POST /analyze/upload_resume`: validate the PDF, convert it to Markdown, chunk and embed it into `resume_{job_id}`
2. `POST /analyze/upload/job_description`: validate the text, split it into sections, embed it into `jd_{job_id}`
3. `POST /analyze/analyze/{job_id}`: match requirements to resume chunks, bucket them, delete both collections, then stream Gemini's feedback

<details>
<summary><b>Project structure</b></summary>

```text
resume_grader/
├── app/
│   ├── main.py             # FastAPI app, CORS, router registration
│   ├── routers/            # /auth and /analyze endpoints
│   ├── services/           # PDF and JD parsing, validation, embeddings, gap analysis, Gemini feedback
│   ├── models/             # SQLAlchemy models (users, jobs)
│   ├── tests/              # pytest unit tests
│   ├── Dockerfile          # backend image
│   └── requirements.txt
├── alembic/                # database migrations
├── frontend/               # React + Vite client, with its own Dockerfile
├── .github/workflows/      # CI: backend tests and migrations, frontend lint and build
└── docker-compose.yaml     # PostgreSQL, API and frontend
```

</details>

---

## Getting Started

### Option 1: Docker (recommended)

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

```bash
git clone https://github.com/singhabhiav-21/resume_grader.git
cd resume_grader

# 1. Create a .env file (see Environment Variables below)
# 2. Build and start
docker compose up --build

# 3. In a second terminal, create the database tables
docker compose exec api alembic upgrade head
```

The frontend runs at **http://localhost:5173** and the API at **http://localhost:8080** (interactive docs at `/docs`).

```bash
docker compose down          # stop
docker compose down -v       # stop and wipe data
```

### Option 2: Run locally

**Prerequisites:** Python 3.11, Node.js 20+ and a running PostgreSQL instance

```bash
git clone https://github.com/singhabhiav-21/resume_grader.git
cd resume_grader

# Backend (create .env first; set DB_HOST=localhost)
pip install -r app/requirements.txt
set -a; source .env; set +a      # Alembic reads the DB settings from the environment
alembic upgrade head
uvicorn app.main:app --reload --port 8080

# Frontend (in a second terminal)
cd frontend
npm install
npm run dev
```

The frontend runs at **http://localhost:5173** and the API at **http://localhost:8080**.

---

## Environment Variables

| Variable | Required | Description |
|---|:---:|---|
| `DB_USER` | Yes | PostgreSQL user |
| `DB_PASSWORD` | Yes | PostgreSQL password |
| `DB_NAME` | Yes | PostgreSQL database name |
| `DB_HOST` | Yes | PostgreSQL host (Docker Compose sets this to `db`) |
| `DB_PORT` | | PostgreSQL port (default `5432`) |
| `DB_SSLMODE` | | PostgreSQL SSL mode (default `prefer`) |
| `JWT_KEY` | Yes | Secret used to sign access tokens |
| `JWT_ALG` | Yes | JWT signing algorithm, for example `HS256` |
| `CHROMA_PATH` | Yes | Directory where ChromaDB stores its data (Docker Compose sets this to `/backend/app/chroma_db`) |
| `GEMINI_API_KEY` | Yes | Google Gemini API key, read by the google-genai client |
| `FRONTEND_URL` | | Origin allowed by CORS (default `http://localhost:5173`) |
| `PORT` | Docker | Port Uvicorn binds to inside the backend image |
| `VITE_API_URL` | | API base URL used by the frontend (default `http://localhost:8080`) |

<details>
<summary><b>Example <code>.env</code></b></summary>

```env
DB_USER=resume_user
DB_PASSWORD=change_me
DB_NAME=resume_db
DB_HOST=localhost
DB_PORT=5432
JWT_KEY=a_long_random_secret
JWT_ALG=HS256
CHROMA_PATH=/absolute/path/to/resume_grader/app/chroma_db
GEMINI_API_KEY=your_gemini_api_key
```

</details>

---

## Security

- **Passwords:** hashed with bcrypt. Registration requires at least 6 characters with an uppercase letter, a lowercase letter, a digit and a special character.
- **Authentication:** JWT bearer tokens signed with `JWT_KEY`, expiring after 15 days. All `/analyze` routes require a valid token.
- **Ownership:** every analysis is a row in the `jobs` table; the job description and analyze routes return 404 unless the job belongs to the caller.
- **PDF uploads:** size, page count, `%PDF` header and encryption are checked before parsing. The uploaded file only exists as a temporary file and is deleted once it has been converted.
- **Job description text:** capped at 6,000 characters and rejected if it matches patterns such as `rm -rf`, `<script`, `drop table`, `union select`, `../` or "ignore previous instructions".
- **Database access:** all queries go through the SQLAlchemy ORM, so values are always parameterized.
- **CORS:** only the origin in `FRONTEND_URL` is allowed.

> [!NOTE]
> These measures were built for learning and are not a substitute for a security review. The frontend keeps the access token in `localStorage`.

---

## API Reference

Interactive docs are served by FastAPI at `/docs` when the API is running.

<details>
<summary><b>Auth</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/register` | Create an account. JSON body: `name`, `email`, `password` |
| `POST` | `/auth/login` | Log in with form fields `username` (the email) and `password`. Returns a bearer token |
| `GET` | `/auth/me` | Return the current user's id |

</details>

<details>
<summary><b>Analysis</b> (bearer token required)</summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/analyze/upload_resume` | Upload a resume as multipart field `file` (PDF). Returns a new `job_id` |
| `POST` | `/analyze/upload/job_description` | JSON body: `description`, `job_id`. Embeds the job description for that job |
| `POST` | `/analyze/analyze/{job_id}` | Run the gap analysis and stream Gemini's feedback as `text/event-stream`. The job's vectors are deleted afterwards, so each job can be analyzed once |

</details>

---

## Database Design

| Table | Purpose |
|---|---|
| **users** | Accounts: UUID id, name, unique email, bcrypt password hash, date added, active flag |
| **jobs** | One row per analysis: `job_id`, owning `user_id`, status text (for example "Processing resume", "Completed", "Failed") and creation time |

The full schema is in [`alembic/versions/f1bfe51c6d66_initial_schema.py`](alembic/versions/f1bfe51c6d66_initial_schema.py). Embeddings are not stored in PostgreSQL: they live in two ChromaDB collections per job, `resume_{job_id}` and `jd_{job_id}`, which are deleted when the analysis runs.

---

## Testing

Tests use pytest and are configured in `pytest.ini` (test path `app/tests`). The current suite has two unit tests for user registration and login, with the database and bcrypt mocked, so no running database is needed. GitHub Actions (`.github/workflows/cicd.yml`) runs on every push and pull request to `main`, in two jobs:

- **Backend:** installs the Python dependencies, runs `alembic upgrade head` against a PostgreSQL 15 service container, then runs `pytest`
- **Frontend:** runs `npm ci`, `npm run lint` (oxlint) and `npm run build`

```bash
pytest
```

---

## Known Limitations

- The whole analysis runs inside the request; there is no background job queue.
- The covered / partial / gap thresholds were tuned by hand, not validated against labeled data.
- Only the single closest resume chunk is used for each requirement, and responsibilities are not scored.
- There is no OCR, so scanned or image-only resumes produce little or no text.
- Section headings are recognized with English keyword patterns; a resume or job description with unusual headings ends up as one unlabeled chunk.
- The PDF validator scrubs JavaScript and embedded files from its own in-memory copy, but the parser reads the original upload.
- If an analysis fails before it finishes, that job's ChromaDB collections are not cleaned up.

---

## Roadmap

- [ ] Background job queue for long-running analyses
- [ ] OCR fallback for scanned resumes
- [ ] Tests for the analyze routes and the RAG pipeline
- [x] Alembic migrations for users and jobs
- [x] CI that runs migrations, tests, lint and build on every push
- [x] Slow PDF, embedding, database and LLM work moved off the event loop
- [x] Resumes no longer written to disk during upload

---

<div align="center">

Built by [Abhinav Singh](https://github.com/singhabhiav-21)

</div>
