# AI-Powered Document Processing Pipeline

A production-grade asynchronous document processing system where users upload documents (PDFs, CSVs), the platform processes them in the background using Claude API, extracts structured insights, and returns results through polling-based APIs.

This follows the same real-world architecture patterns used by platforms like Notion, Stripe, Deel, and modern SaaS data platforms.

---

# Problem Statement

Document-heavy workflows often require:

* Uploading files asynchronously
* Long-running background processing
* AI-powered extraction and summarization
* Reliable retries and failure handling
* Observability for production debugging
* Scalable architecture for high-volume usage

This project solves that using:

* **FastAPI** for APIs
* **PostgreSQL** for persistent state
* **Redis + ARQ** for async job queues
* **AWS S3** for document storage
* **Claude API** for intelligent extraction
* **Docker + Docker Compose** for local development
* **Alembic** for schema migrations
* **uv** for Python package management

---

# User Flow

## End-to-End Processing Flow

### 1. Upload Document

User calls:

```http
POST /documents
```

FastAPI immediately returns:

```json
{
  "job_id": "uuid",
  "status": "queued"
}
```

with HTTP:

```http
202 Accepted
```

---

### 2. Persist + Queue

The API:

* uploads file metadata to PostgreSQL
* stores processing state as `queued`
* uploads raw file to S3
* pushes job to ARQ worker queue

---

### 3. Background Processing

ARQ Worker:

* pulls job from queue
* downloads file from S3
* validates + parses file
* sends content to Claude API

---

### 4. AI Extraction

Claude returns:

* structured JSON
* summaries
* extracted insights
* normalized business fields

Worker stores output back in PostgreSQL.

Job status becomes:

```text
processing → completed
```

---

### 5. Status Polling

User checks progress:

```http
GET /documents/{job_id}/status
```

Response:

```json
{
  "job_id": "uuid",
  "status": "processing"
}
```

then later:

```json
{
  "status": "completed"
}
```

---

### 6. Fetch Results

User calls:

```http
GET /documents/{job_id}/result
```

System returns:

```json
{
  "summary": "...",
  "structured_output": {...},
  "insights": [...]
}
```

---

### 7. Failure Handling

If worker fails:

* automatic retries happen
* max retry = 3

After retry exhaustion:

```text
Job → Dead Letter Queue (DLQ)
```

Then:

* alert fires
* engineer investigates manually

---

# High-Level Architecture

```text
Client
   ↓
FastAPI API Layer
   ↓
PostgreSQL (job metadata)
   ↓
Redis Queue (ARQ)
   ↓
Worker Layer
   ↓
S3 + Claude API
   ↓
PostgreSQL (final results)
```

---

# Project Structure

```text
document-pipeline/
├── src/
│   └── document_pipeline/
│       ├── api/
│       ├── worker/
│       ├── core/
│       ├── db/
│       ├── models/
│       ├── schemas/
│       ├── services/
│       ├── integrations/
│       ├── utils/
│       └── observability/
├── tests/
├── migrations/
├── deployment/
├── docs/
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── uv.lock
└── README.md
```

---

# Setup Instructions

## Prerequisites

Install:

* Python 3.11+
* Docker
* Docker Compose
* Redis
* PostgreSQL
* uv

Install uv:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

# Local Development Setup

## Clone Repository

```bash
git clone <repo-url>
cd document-pipeline
```

---

## Create Environment File

```bash
cp .env.example .env
```

Update:

```env
DATABASE_URL=
REDIS_URL=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
S3_BUCKET=
CLAUDE_API_KEY=
```

---

## Install Dependencies

```bash
uv sync
```

---

## Run Database Migrations

```bash
uv run alembic upgrade head
```

---

## Start Services

```bash
docker compose up --build
```

---

# Running the App

## Start FastAPI

```bash
uv run uvicorn src.document_pipeline.main:app --reload
```

---

## Start Worker

```bash
uv run arq src.document_pipeline.worker.arq_worker.WorkerSettings
```

---

# API Endpoints

## Upload Document

```http
POST /documents
```

---

## Check Status

```http
GET /documents/{job_id}/status
```

---

## Fetch Result

```http
GET /documents/{job_id}/result
```

---

## Health Check

```http
GET /health
```

---

# Engineering Patterns Used

## Async Job Queue Pattern

Immediate response + background execution.

Used by:
Stripe, Notion, Deel

---

## Retry + DLQ Pattern

Safe failure handling for production reliability.

---

## Repository Pattern

Clean DB abstraction.

---

## Service Layer Pattern

Business logic separated from API layer.

---

## Factory + Strategy Patterns

Useful for parser engines and provider integrations.

---

## Observability-first Design

Metrics, tracing, logs, alerting.

---

# Production Considerations

This project is designed like a real backend system:

* idempotent workers
* retries + backoff
* DLQ handling
* structured logging
* monitoring
* alerting
* horizontal scaling
* infra-ready deployment
* clean architecture boundaries

---

# Future Improvements

Potential production upgrades:

* Webhooks instead of polling
* Multi-tenant architecture
* Role-based access
* Event-driven architecture with Kafka
* Kubernetes deployment
* Terraform-managed infrastructure
* OpenTelemetry tracing
* Prometheus + Grafana dashboards
* SQS instead of Redis queues
* LangChain / advanced document intelligence

---

# Why This Project Matters

This is not a CRUD app.

This demonstrates:

* backend architecture maturity
* distributed systems understanding
* async processing patterns
* production-grade reliability thinking
* system design depth

This is exactly the kind of project that stands out in senior backend interviews.

---

# License

MIT License
