# GradeOps: A Human-in-the-Loop Examination Grading Pipeline

## 1. Abstract

GradeOps is a web platform that combines vision-language models with an agentic
LLM pipeline to evaluate scanned handwritten examinations against structured
rubrics. The system supports role-segregated workflows for Instructors and
Teaching Assistants, automates the most labour-intensive aspects of grading,
and preserves the human-in-the-loop oversight necessary for academic fairness.
This report describes the system's architecture, data model, grading pipeline,
security posture, and operational characteristics.

## 2. Problem Statement

Manual grading of large-volume handwritten examinations is time-consuming,
prone to inconsistency, and exposes graders to fatigue-induced bias.
Pre-existing automated grading systems are typically built around exact-match
rubrics and lack the linguistic and visual understanding needed to evaluate
free-form student responses or to award partial credit. GradeOps addresses
this gap by integrating three capabilities:

- Specialised optical-character recognition (OCR) for handwritten content
- An agentic large-language-model (LLM) grading pipeline that awards partial
  credit and produces per-criterion justifications
- A human review surface that allows Teaching Assistants to validate,
  override, or escalate AI proposals

## 3. System Architecture

### 3.1 Component Overview

The system is organised as three loosely coupled services:

| Component | Technology | Responsibility |
| --- | --- | --- |
| Frontend SPA | React 18, TypeScript, Vite, Tailwind CSS | Authentication, exam administration, PDF intake, grading visualisation |
| Backend API | FastAPI on Python 3.11 | REST API, authentication, persistence, grading orchestration |
| Database | PostgreSQL 16 | Relational store for users, exams, uploads, grading runs, and per-student grades |

The backend embeds the GradeOps rubric engine — a Python package implementing
the OCR and LangGraph grading pipelines — and exposes its capabilities behind
versioned API endpoints. Object-level data (uploaded PDF binaries) is
persisted to a named Docker volume mounted at `/data` inside the backend
container.

### 3.2 Deployment Topology

All services are orchestrated via Docker Compose. The `docker-compose.yml`
definition provisions a `postgres:16-alpine` container and a backend container
built from `backend/Dockerfile`. Database state survives container recreation
through a named volume (`gradeops_pgdata`); uploaded files survive likewise
through `gradeops_files`. The frontend is served by the Vite development
server during development and built to a static bundle for production
deployment.

## 4. Technology Stack

### 4.1 Backend

- **Web framework**: FastAPI 0.115 with asynchronous endpoints
- **ORM**: SQLAlchemy 2.0 with the asyncpg driver
- **Migrations**: Alembic, executed against a synchronous `psycopg2` driver
- **Authentication**: OAuth2 password flow with HS256-signed JWTs
  (`python-jose`), bcrypt password hashing via the `bcrypt` library directly
- **Configuration**: `pydantic-settings`, environment-variable driven

### 4.2 Frontend

- **Build tooling**: Vite 6 with TypeScript 5
- **UI**: React 18, react-router-dom v6
- **Styling**: Tailwind CSS 3 with custom semantic colour tokens (`ink`,
  `accent`)
- **HTTP**: axios with a bearer-token interceptor and 401-triggered automatic
  sign-out

### 4.3 Grading Pipeline

- **OCR**: Google Gemini Vision (`gemini-2.5-flash-lite` by default), accessed
  via `langchain-google-genai`
- **Agentic grading**: LangGraph state-graph orchestration with a verification
  step that triggers on grades flagged as suspicious (arithmetic mismatch,
  internal contradiction, low OCR confidence)
- **PDF rasterisation**: PyMuPDF

## 5. Authentication and Access Control

### 5.1 Identity Model

Users are stored in the `users` table with a UUID primary key, unique email,
bcrypt-hashed password, role (`INSTRUCTOR` or `TA`), and an `is_active` flag.
Roles are exposed through a PostgreSQL `ENUM` type for referential integrity
at the database layer.

### 5.2 Token Issuance

The `POST /api/v1/auth/login` endpoint accepts an OAuth2 password-flow form
payload and returns a signed JWT containing the user's UUID (`sub`), role,
and expiry (`exp`). Tokens have a default lifetime of 1440 minutes,
configurable via `ACCESS_TOKEN_EXPIRE_MINUTES`.

### 5.3 Role-Based Authorisation

Two FastAPI dependencies enforce access control:

- `get_current_user` verifies the bearer token, looks up the user, and rejects
  inactive accounts.
- `require_role(*allowed_roles)` composes on top of `get_current_user` and
  returns 403 Forbidden for unauthorised roles.

This pattern is applied to instructor-only endpoints (exam creation, grading
initiation) while leaving generic queries open to both roles. The frontend
mirrors role checks via the `PrivateRoute` component to provide responsive UX,
but the backend remains the authoritative enforcer.

## 6. Data Model

The schema is normalised and evolved through Alembic migrations.

### 6.1 Entities

| Table | Purpose | Key Columns |
| --- | --- | --- |
| `users` | Identity store | `id`, `email`, `hashed_password`, `role`, `is_active`, `created_at` |
| `exams` | One row per exam, owned by an instructor | `id`, `exam_id`, `course`, `title`, `rubric_json`, `owner_id`, `created_at` |
| `exam_pdfs` | Uploaded student-answer PDFs | `id`, `exam_fk`, `uploaded_by_id`, `filename`, `student_id`, `question_id`, `file_path`, `size_bytes`, `created_at` |
| `grading_runs` | History of grading executions per exam | `id`, `exam_fk`, `started_by_id`, `status`, `started_at`, `finished_at`, `error_msg`, `n_students`, `n_pdfs` |
| `student_grades` | One row per student per run | `id`, `exam_fk`, `run_fk`, `student_id`, `total_score`, `max_possible`, `needs_review`, `verified`, `flags`, `payload` |

### 6.2 Design Decisions

- **JSONB for rubrics and grade payloads.** Rubric structure is fully
  expressive (questions, criteria, deductions, policies); rather than
  normalise each level into its own table, the rubric is stored as a single
  JSONB document on `exams.rubric_json` and queried via PostgreSQL JSON
  operators when necessary. Per-student grade payloads are likewise stored as
  JSONB on `student_grades.payload`, preserving the full structured output
  while exposing summary fields (`total_score`, `flags`) as first-class
  columns for indexing and filtering.
- **Run-scoped grade rows.** Each `grading_run` produces a fresh set of
  `student_grades` rows, preserving an immutable history of grading attempts.
  The "latest run" is the default surface in both API and UI.
- **File-system blobs with database metadata.** PDFs are written to disk
  under `/data/exams/{exam_uuid}/{pdf_uuid}.pdf` and recorded in
  `exam_pdfs.file_path`. This avoids database bloat from binary content while
  keeping all metadata queryable.

## 7. Grading Pipeline

### 7.1 Workflow

1. An Instructor creates an exam by uploading a rubric JSON document. The
   rubric is validated against the Pydantic model `ExamRubric` (questions,
   per-question criteria with marks and conditions, deduction rules, and
   global policies).
2. Either an Instructor or a Teaching Assistant uploads student-answer PDFs.
   The filename convention `{student_id}_{question_id}.pdf` (e.g.
   `STU001_Q1.pdf`) is parsed at upload time, and the parsed identifiers are
   stored alongside each row.
3. The Instructor triggers a grading run. The backend:
   1. Loads all PDFs for the exam from disk
   2. Executes OCR on each PDF via Gemini Vision, yielding
      `(student_id, question_id, text, confidence)` tuples
   3. Groups OCR output by student
   4. Invokes the LangGraph grading agent, which scores each
      `(student, question)` pair against the rubric's criteria, applies
      deductions, and runs a verification pass for suspicious outputs
   5. Persists a `grading_runs` row plus one `student_grades` row per student
4. Results become visible to both Instructors and Teaching Assistants through
   the unified grades view.

### 7.2 Concurrency

OCR and grading calls are bounded by a semaphore-based concurrency limiter
(default of two concurrent requests) to respect upstream API rate limits.
The pipeline is fully asynchronous, allowing the FastAPI event loop to remain
responsive during long-running runs.

### 7.3 Flag System

Per-question and per-student grade objects carry a list of textual flags that
surface conditions warranting human attention:

| Flag | Meaning |
| --- | --- |
| `UNREADABLE` | OCR yielded effectively no usable text |
| `LOW_OCR_CONFIDENCE` | OCR confidence fell below the configured threshold |
| `LLM_PARSE_ERROR` | The grading agent could not parse a structured response |
| `LLM_API_ERROR` | Upstream LLM API returned an error |
| `NEEDS_REVIEW` | The verification step flagged the grade as questionable |
| `VERIFIED_APPROVED` | The verification step confirmed the original grade |
| `VERIFIED_CORRECTED` | The verification step adjusted the original grade |
| `MATH_CORRECTED` | Arithmetic mismatch was detected and rectified |

Flags drive UI affordances in the frontend (colour-coded badges using
Tailwind's semantic palette) and are queryable for downstream analytics.

## 8. API Surface

All endpoints are prefixed with `/api/v1`. Authentication is by
`Authorization: Bearer <token>` except for `/auth/register` and `/auth/login`.

| Method | Path | Roles | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | public | Creates a new user |
| `POST` | `/auth/login` | public | Issues a JWT |
| `GET` | `/users/me` | any | Returns the current user's profile |
| `POST` | `/exams` | INSTRUCTOR | Creates an exam from a rubric JSON |
| `GET` | `/exams` | any | Lists exams with PDF counts |
| `GET` | `/exams/{id}` | any | Exam detail including rubric |
| `POST` | `/exams/{id}/pdfs` | any | Multi-file PDF upload |
| `GET` | `/exams/{id}/pdfs` | any | Lists uploaded PDFs |
| `DELETE` | `/exams/{id}/pdfs` | any | Removes every PDF for an exam |
| `POST` | `/exams/{id}/grade` | INSTRUCTOR | Triggers a grading run |
| `GET` | `/exams/{id}/grades` | any | Returns the latest grading summary |
| `GET` | `/exams/{id}/runs` | any | History of grading runs |

The OpenAPI specification is served at `/docs` (Swagger UI) and
`/openapi.json`.

## 9. Frontend Architecture

The single-page application is organised under `frontend/src/`:

```
api/client.ts           Typed axios client and auth helpers
auth/AuthContext.tsx    React context exposing the authenticated user
auth/PrivateRoute.tsx   Route guard with optional role gating
pages/LoginPage.tsx
pages/HomePage.tsx
pages/ExamsPage.tsx
pages/CreateExamPage.tsx
pages/ExamDetailPage.tsx
pages/GradesSection.tsx
```

Key user flows:

1. **Authentication.** `/login` accepts email and password, calls
   `POST /auth/login`, stores the returned JWT in `localStorage`, and
   redirects to the home page.
2. **Exam list.** `/exams` renders a table of exams with PDF counts;
   Instructors see a "New exam" affordance, TAs do not.
3. **Rubric upload.** `/exams/new` parses the rubric JSON client-side,
   validates the required fields (`exam_id`, `course`, `total_marks`,
   `questions`), and submits to the backend.
4. **PDF intake.** `/exams/:id` provides a multi-file PDF upload with a
   client-side filename preview, parsed identifier display, and a clear-all
   action.
5. **Grading visualisation.** Results are rendered as a top-level metrics
   row plus per-student expandable cards. Each card displays the student's
   score, role-coloured flag badges, per-question marks and verification
   status, criterion-level justifications, and any applied deductions. CSV
   (one row per criterion) and JSON downloads are provided.

## 10. Security

- **Password storage.** bcrypt with a per-password salt; the upstream library
  is invoked directly rather than via `passlib` to avoid known
  incompatibilities in the latter's bcrypt backend probe under recent bcrypt
  releases.
- **Transport.** Production deployments are expected to terminate TLS at a
  reverse proxy in front of the backend container.
- **Secrets management.** Secrets (`SECRET_KEY`, `GEMINI_API_KEY`, database
  password, cloud-storage credentials) are sourced from environment
  variables. The repository's `.gitignore` excludes all `.env` files and
  credential JSON files.
- **Token validation.** JWTs are verified server-side on every request;
  invalid or expired tokens result in 401 Unauthorized. The frontend's axios
  interceptor clears the local token and redirects to login on 401.
- **CORS.** The backend's allowed origins are configurable via
  `BACKEND_CORS_ORIGINS`; the default permits only the local frontend
  development servers.

## 11. Operational Concerns

### 11.1 Migrations

Alembic migrations live under `backend/alembic/versions/`. The backend
container's startup command runs `alembic upgrade head` before launching
uvicorn, ensuring the schema is current. New migrations are introduced as
numbered files (`0001_initial.py`, `0002_exams.py`, `0003_grading.py`).

### 11.2 Observability

Application logging is routed through Python's standard `logging` module.
Failed grading runs persist their `error_msg` to the database, providing a
queryable failure record without requiring container log inspection.

### 11.3 Local Development

Developers run `docker compose up --build`, then
`docker compose exec backend python -m scripts.seed` to provision baseline
user accounts. The frontend is iterated separately via `npm run dev`. Both
backend (`uvicorn --reload`) and frontend (Vite HMR) support hot reloading,
shortening the inner-loop iteration cycle.

## 12. Future Work

- **Asynchronous job execution.** Grading currently runs inside the request
  thread. Moving execution to a background worker (Celery, RQ, or arq) would
  decouple latency from HTTP request lifetime and enable progress streaming.
- **Teaching Assistant review surface.** A keyboard-driven review screen
  (approve, override, escalate, next) for high-throughput inspection of AI
  proposals against cropped answer images.
- **Plagiarism analysis.** Cross-paper logic-similarity scoring on extracted
  answers, surfaced as a new flag and threshold-configurable in the rubric's
  global policies.
- **Alternative OCR backends.** Integration of Hugging Face vision-language
  models (Nougat, Qwen-VL) for on-premise execution where access to the
  Gemini API is undesirable.
- **Per-grade audit trail.** Append-only history of overrides, including the
  acting Teaching Assistant and the rationale, supporting downstream auditing
  and inter-rater analysis.

## 13. Repository Layout

```
GradeOPS/
├── docker-compose.yml
├── backend/
│   ├── app/
│   │   ├── api/v1/endpoints/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│   ├── alembic/
│   └── scripts/seed.py
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── auth/
│   │   └── pages/
│   └── package.json
├── gradeops/
│   └── rubric_engine/
└── .gitignore
```

## 14. Conclusion

GradeOps delivers a complete vertical slice of an AI-augmented examination
grading workflow: secure authentication, role-segregated workflows for
Instructors and Teaching Assistants, a structured rubric ingestion path,
automated OCR and LLM grading with verification, and a unified read surface
for graded results. The architecture is intentionally service-oriented and
migration-driven, leaving the planned features — asynchronous execution, the
Teaching Assistant review surface, plagiarism analysis, and alternative OCR
backends — to be layered in without disrupting the existing data model or API
contract.
