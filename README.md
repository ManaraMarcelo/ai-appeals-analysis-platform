# AI-Powered Appeals Analysis Platform

![cover](cover.svg)

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Durable%20Queue-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM%20%2F%20Engine-D71F00)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI-412991)
![Gemini](https://img.shields.io/badge/LLM-Gemini-4285F4)
![PyMuPDF](https://img.shields.io/badge/PDF-PyMuPDF-EE4C2C)
![Selenium](https://img.shields.io/badge/Automation-Selenium-43B02A?logo=selenium&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/Parsing-BeautifulSoup-3A7CA5)

> **Job-Oriented Backend Platform** — legal appeals analysis with durable PostgreSQL-backed job queue, specialized domain workers, feature flag migration control, and operational reconciliation.

---

## Overview

High-volume legal appeals analysis requires reading complex legal texts, applying domain-specific rules per case type, persisting results in structured tables, and recovering from failures — all while running continuously without downtime.

This platform evolves a batch scan approach into a durable job-oriented architecture. Appeals are submitted as jobs persisted in PostgreSQL, reserved by specialized consumer workers, processed by domain-specific analysis cores, and reconciled when they reach inconsistent states. Legacy scan behavior coexists under feature flags, enabling gradual migration without risk.

The technical value lies in four pillars:

- **Durable job queue in PostgreSQL** — jobs survive process restarts, enabling reliable exactly-once processing without an external queue broker
- **Specialized consumers per domain** — each legal analysis core is a dedicated consumer, keeping domain logic isolated and individually evolvable
- **Feature flag migration control** — legacy scan mode, consumer mode, and post-processing steps are individually togglable, making migration rollback trivial
- **Tested contracts** — job schemas, consumer interfaces, adapters, and repository operations all have automated tests, reducing regression risk in a critical production flow

---

## Architecture

```mermaid
flowchart TD
    A[Pipeline — continuous loop] --> B[Reconciliator — optional pre-stage]
    B --> C{Mode flags}
    C -- legacy scan --> D[Legacy Scan Workers]
    C -- consumer mode --> E[Job Repository — fetch eligible jobs]
    E --> F[Consumer — reserve job by type]
    F --> G[Adapter — locate legal text + context]
    G --> H[Domain Analysis Core — AI + rules]
    H --> I{Result}
    I -- success --> J[Job Repository — complete job]
    I -- retry --> K[Job Repository — reschedule job]
    I -- terminal failure --> L[Job Repository — cancel job]
    J --> M[Post-processing — legacy flags]
    D --> M

    N[Web Scraper — Selenium + BS4] -.fetch text.-> G
    O[PDF Extractor — PyMuPDF] -.extract text.-> G
    P[AI Inference — OpenAI / Gemini] -.analysis.-> H
```

### Architectural Blocks

- **Orchestration** — main loop that initializes engines and configurations, runs the reconciliator, then drives consumer or legacy workers based on feature flags; designed for long-running operation
- **Job repository** — PostgreSQL-backed durable queue with reserve, complete, reschedule, and cancel operations; reservation uses row-level locking to prevent duplicate processing
- **Consumer workers** — specialized per appeal type, each consumer reserves a batch of eligible jobs, processes them through the domain core, and updates job status after each result
- **Adapter layer** — locates and extracts legal text for each job from multiple sources (PDF files, web scraping, database text fields) and normalizes it before passing to the domain core
- **Domain analysis core** — applies AI inference and domain-specific rules to produce a structured analysis result; designed as a pure function that takes context and returns a result
- **Reconciliator** — queries for jobs stuck in intermediate states (reserved but not completed, created but never reserved) and advances or resets them based on configurable timeouts

---

## Key Technical Challenges

### 1. Building a reliable queue without an external broker
Adding a dedicated queue broker (Kafka, RabbitMQ, SQS) would require new infrastructure and operational expertise. The existing PostgreSQL database was already the system of record.

**How I solved it:**
- Jobs are rows in a PostgreSQL table with explicit status transitions (created → reserved → completed/cancelled)
- Reservation uses `SELECT ... FOR UPDATE SKIP LOCKED` to prevent two consumers from reserving the same job
- Job timeout and reconciliation handle the case where a consumer crashes without completing

### 2. Migrating from batch scan to job-based processing without downtime
A full cutover from the legacy scan to job-based processing would require simultaneous changes to data ingestion, processing, and persistence — too risky for a continuously running system.

**How I solved it:**
- Feature flags control which modes are active: legacy scan, consumer mode, and each post-processing step can be toggled independently
- Both modes write to the same result tables, so downstream consumers see no difference
- Migration progresses by appeal type, enabling validation before full commitment

### 3. Handling diverse legal text sources
Appeals text comes from PDFs, web court systems (requiring scraping), and database records. Each source has different failure modes and extraction quality.

**How I solved it:**
- The adapter layer abstracts text sourcing behind a common interface
- PyMuPDF handles PDF extraction; Selenium + BeautifulSoup handle web court system scraping
- Each source has its own error handling, with fallback to the next available source when possible

### 4. Ensuring domain analysis correctness under migration pressure
Switching AI providers, updating prompts, or changing analysis logic during an active migration can introduce regressions that are hard to detect without formal validation.

**How I solved it:**
- Contract tests cover job schemas, consumer interfaces, repository operations, and adapter outputs
- Entrypoint tests validate that the pipeline initializes and runs without errors in consumer mode
- Domain cores are pure functions, enabling unit tests with fixed inputs and expected outputs

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Core language | Python 3.11+ | Long-running process support, rich ecosystem |
| Durable queue | PostgreSQL + SQLAlchemy | Zero new infrastructure; leverages existing database |
| AI inference | OpenAI + Gemini | Multi-provider support for quality, cost, and availability |
| PDF extraction | PyMuPDF | Reliable text extraction from legal appeal documents |
| Web scraping | Selenium + BeautifulSoup | Court system access where no API is available |
| Data processing | pandas | Batch job queries and result inspection |
| Testing | automated test suite | Contract, entrypoint, repository, and adapter coverage |
| Configuration | python-dotenv + feature flags | Credential separation and migration control |

---

## Architecture Decisions

**PostgreSQL as queue over external broker** — the database already held all relevant state; adding a queue broker would have introduced new infrastructure without proportional benefit at the current scale.

**Feature flags over migration cutover** — toggling modes independently allows validation of each migration step in production before commitment, with instant rollback capability.

**Specialized consumers over a monolithic worker** — each appeal type has its own consumer with dedicated analysis logic, preventing cross-domain coupling and enabling independent evolution.

**Reconciliation as a scheduled pre-stage** — making reconciliation part of the pipeline loop rather than an ad-hoc script ensures stuck jobs are resolved automatically on every cycle.

---

## Results

- **Incremental migration** from batch scan to job-based processing with zero downtime and full feature flag control
- **Durable job processing** with zero lost jobs due to process restarts, achieved through PostgreSQL-persisted state
- **Specialized domain coverage** across multiple appeal types through dedicated consumers without duplicating infrastructure
- **Production confidence** via tested contracts on all critical integration points — job schema, consumer interface, repository, and adapter

---

## What I'd Do Differently

1. **Async consumer workers** — current consumers are synchronous; async I/O would significantly increase throughput for I/O-bound operations like AI inference and web scraping
2. **Dead letter queue** — cancelled jobs currently stay in the main table; a separate dead letter table would enable structured failure analysis without cluttering the active queue
3. **Observability dashboard** — consumer throughput, job age, retry rates, and cancellation rates are queryable via SQL but not surfaced in a real-time dashboard
4. **Prompt versioning** — tracking which prompt version produced each analysis result would enable targeted reprocessing when prompts are updated
5. **Distributed consumers** — single-process consumers limit horizontal scaling; a coordinator that distributes job reservations across multiple processes would unlock higher throughput

---

## Running Locally

```bash
pip install -r requirements.txt
python src/pipeline.py
```

> Environment variables, database credentials, and integration details have been intentionally omitted for this public portfolio version.

---

## Author

**Marcelo Manara** — Software Engineer | AI Systems · Cloud · Python · AWS

[![LinkedIn](https://img.shields.io/badge/LinkedIn-marcelo--manara-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/marcelo-manara)
[![GitHub](https://img.shields.io/badge/GitHub-ManaraMarcelo-181717?logo=github&logoColor=white)](https://github.com/ManaraMarcelo)
[![Portfolio](https://img.shields.io/badge/Portfolio-portifolio--peach--beta.vercel.app-000000?logo=vercel&logoColor=white)](https://portifolio-peach-beta.vercel.app)
