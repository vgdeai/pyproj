# KnowledgeHub API — Five-Day Python Engineering Project

## Objective
Build an API-first knowledge platform that collects public web content, processes and stores it, enables semantic search, and answers questions with source citations. The primary goal is collaborative, hands-on Python and backend engineering learning. No custom UI or private/business data is required.

**Duration:** Five days, approximately 3–4 focused hours per day. **Team:** Two collaborators (learner and peer mentor). **Interface:** Swagger/OpenAPI, curl or Postman. No personal or employer data is required.

## Use case and scope
Collect 20–30 public articles from a permitted source (for example, a public technical documentation site or a blog with an RSS feed). Extract titles, text, publication dates and URLs. Support ingestion, search and grounded question answering. Start with HTML; PDF, CSV and additional sources are stretch goals.

Respect robots.txt, site terms, copyright and rate limits; prefer official APIs or RSS where available. Do not bypass authentication, paywalls or anti-bot controls. Store only content permitted for the project. Use local HTML fixtures for repeatable tests.

## Technology stack
| Layer | Technology | Learning focus |
|---|---|---|
| Language | Python 3.12+, uv | Typing, modules, environments, packaging |
| Collection | httpx, BeautifulSoup, feedparser (optional) | HTTP, parsing, async I/O |
| API | FastAPI, Pydantic | REST, validation, dependency injection |
| Database | Supabase PostgreSQL | SQL, constraints, transactions, indexes |
| Persistence | supabase-py / PostgreSQL RPC | Repository pattern, database functions |
| Storage | Supabase Storage (optional) | Raw HTML and object storage |
| Security | Supabase Auth, JWT, RLS | Authentication, authorization, isolation |
| Vector search | pgvector | Embeddings, cosine distance, HNSW |
| AI | OpenAI SDK | Embeddings, grounded generation |
| Orchestration | Plain Python; LangGraph optional | State, routing, tool calling |
| Quality | pytest, Ruff | Testing, linting |
| Delivery | GitHub, Docker, GitHub Actions | Reproducible builds and CI |

## Architecture
```mermaid
flowchart TD
    A[Public website or RSS] --> B[Python collector]
    C[Swagger / Postman] --> D[FastAPI]
    D --> E[JWT validation and authorization]
    E --> F[Ingestion service]
    F --> B
    B --> G[Extract, clean, normalize, deduplicate]
    G --> H[Chunk and embed]
    H --> I[(Supabase PostgreSQL + pgvector)]
    G -. optional raw archive .-> J[Supabase Storage]
    E --> K[Search service]
    K --> I
    E --> L[Question answering service]
    L --> K
    L --> M[LLM]
    M --> N[Answer with citations]
```
Use a modular monolith, not microservices. Start with bounded synchronous ingestion; introduce durable background jobs only if time permits.

## Five-day implementation plan

### Day 1 — Python, web scraping and REST
- Set up Git repository, uv, virtual environment, FastAPI and pytest.
- Learn Python collections, functions, classes, type hints, exceptions, iterators, decorators and async/await through implementation.
- Implement a collector for one allowlisted public source using httpx and BeautifulSoup; optionally discover URLs via RSS.
- Extract structured article records; handle HTTP errors, timeouts, rate limits and malformed HTML.
- Create health and ingestion endpoints; test parser using local HTML fixtures.
- Security: restrict outbound requests to approved hosts, reject private/internal addresses and validate redirects to mitigate SSRF.

**Acceptance:** Fetch and parse at least five permitted articles; return validated records through an API. Parser tests pass.

### Day 2 — Data modelling, persistence and security
- Create Supabase project and SQL migrations; define documents and chunks tables.
- Learn primary/foreign keys, unique constraints, joins, indexes, transactions and upserts.
- Implement repository and service layers; persist collected documents and content hashes.
- Implement Supabase Auth JWT validation (signature, issuer, audience and expiry) and owner-based access.
- Enable RLS and use user-scoped credentials for user-facing database operations. Keep privileged credentials server-side and out of logs and Git.
- Test duplicate ingestion and cross-user access denial.

**Acceptance:** Documents persist across restarts; re-ingestion does not duplicate records; users cannot read another user's private records.

### Day 3 — Data engineering, embeddings and retrieval
- Implement extract → clean → normalize → deduplicate → chunk → embed → load pipeline.
- Track processing state, errors, source URL, content hash and ingestion timestamp.
- Generate embeddings using a configurable embedding model (e.g. text-embedding-3-small, default 1536 dimensions); match the database vector dimension to the configured output.
- Implement exact cosine similarity search with pgvector and compare it with HNSW approximate nearest-neighbor indexing.
- Add PostgreSQL full-text search if time permits; hybrid ranking is optional.
- Discuss batching, retries, idempotency, lineage, data quality and incremental ingestion.

**Acceptance:** At least 20 articles are indexed; semantic queries return relevant chunks with source metadata. Reprocessing unchanged content avoids duplicate chunks.

### Day 4 — RAG and AI orchestration
- Build question-answering flow: validate query → retrieve authorized chunks → construct prompt → generate answer → return citations.
- Treat scraped content as untrusted data, not instructions; do not allow it to trigger tools or privileged actions.
- Return structured responses; abstain when retrieved evidence is insufficient.
- Create a small golden dataset of ten questions, expected source URLs and unanswerable questions.
- Optional: implement a LangGraph workflow with retrieval, relevance check, answer and abstention nodes.

**Acceptance:** Answers contain verifiable source URLs; unsupported questions produce an explicit insufficient-evidence response; no cross-user retrieval.

### Day 5 — Testing, delivery and architecture review
- Add unit and integration tests for parsing, ingestion, authorization, search and question answering.
- Mock external services in automated tests; run a separate live smoke test if credentials are available.
- Add structured logs, request IDs, timeouts and bounded retries; record latency and errors without logging secrets.
- Add Dockerfile, environment-variable template, GitHub Actions lint/test workflow and setup instructions.
- Demonstrate end-to-end ingestion → search → question answering through Swagger.
- Review scaling options: queue/workers, distributed processing, caching, observability and managed cloud deployment.

**Acceptance:** A fresh checkout can run using documented setup; CI passes; end-to-end demo works. Google Cloud deployment is explicitly deferred to Phase 2.

## API contracts
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/ingest` | Collect from an approved source |
| GET | `/documents` | List authorized documents |
| GET | `/documents/{id}` | Retrieve metadata |
| DELETE | `/documents/{id}` | Delete document and dependent chunks |
| POST | `/search` | Semantic retrieval |
| POST | `/ask` | Grounded question answering |
| GET | `/jobs/{id}` | Optional background job status |

Example request: `POST /ask`
```json
{"question":"How does approximate nearest-neighbor search work?","top_k":5}
```
Example response shape (illustrative):
```json
{"answer":"An answer grounded in retrieved passages.","citations":[{"document_id":"example-id","url":"https://example.org/article","chunk_id":"example-chunk"}],"status":"answered"}
```

## Data model
| Table | Key fields |
|---|---|
| documents | id, owner_id, canonical_url, title, content, content_hash, fetched_at, status |
| chunks | id, document_id, chunk_index, text, embedding, embedding_model |
| ingestion_jobs (optional) | id, owner_id, status, attempts, error, created_at, completed_at |

Use unique constraints on `(owner_id, canonical_url)` and `(document_id, chunk_index)`, foreign keys with appropriate deletion behavior, and RLS policies on all user-owned data. When content changes, replace stale chunks consistently. Ensure search RPCs enforce the caller's access policies.

## Repository layout
```text
knowledgehub-api/
  app/
    main.py
    api/              # routes and dependencies
    core/             # configuration, security, logging
    schemas/          # Pydantic contracts
    repositories/     # database access
    services/         # ingestion, search, answering
    pipelines/        # collection, cleaning, chunking, embedding
    agents/           # optional LangGraph workflow
  migrations/
  tests/fixtures/
  docs/
  .github/workflows/
  .env.example
  .gitignore
  pyproject.toml
  uv.lock
  Dockerfile
  README.md
```

## Concepts to understand, not just implement
| Implementation | Engineering concept / discussion |
|---|---|
| HTTP collector | HTTP lifecycle, concurrency, rate limiting, backpressure |
| FastAPI | ASGI, event loop, dependency injection, API contracts |
| PostgreSQL | ACID, MVCC, indexing, query plans |
| JWT and RLS | AuthN vs AuthZ, token expiry, tenant isolation |
| Ingestion pipeline | ETL, idempotency, incremental loads, lineage |
| Embeddings | Dense vectors, dimensions, cosine similarity |
| HNSW | Graph-based ANN, recall vs latency, index build cost |
| RAG | Retrieval quality, grounding, context windows, evaluation |
| LangGraph (optional) | State machines, conditional routing, tool calling |
| Docker and CI | Reproducibility, deployment, quality gates |

For each concept discuss: **What is it? How does it work internally? Why choose it? What can fail? How would it scale?**

## Collaboration model
- Peer mentor: explain concepts, pair program, review pull requests and help debug.
- Learner: actively implement core functionality, write tests and explain design decisions.
- Daily cadence: 30 minutes design/concepts, 2 hours implementation, 45 minutes review/testing, 15 minutes recap (adjust as needed).
- Create one GitHub issue per day, small feature branches and reviewable pull requests. Record key architecture decisions in `docs/`.
- Avoid AI-generated code that neither participant can explain. Never commit credentials.

## Definition of done
- [ ] One compliant public source collected and parsed.
- [ ] At least 20 documents stored and searchable.
- [ ] Secure REST APIs and tested access isolation.
- [ ] Embeddings and semantic retrieval implemented.
- [ ] Grounded answers with citations and abstention behavior.
- [ ] Automated tests, Dockerfile, CI and reproducible README.
- [ ] End-to-end demonstration without a custom UI.

## Phase 2 — Google Cloud deployment (after the five-day MVP)
**Goal:** Deploy the same backend to GCP without rewriting business logic. Keep Supabase PostgreSQL/pgvector initially; migration to GCP data services is a later architectural exercise.

1. **Cloud Run service:** Containerize FastAPI and deploy an HTTPS API using Cloud Run, with a non-public service by default. Understand container start-up, `PORT`, autoscaling, concurrency, minimum instances, and timeouts. Configure authentication for authorized clients rather than exposing ingestion/admin APIs anonymously.
2. **Artifact Registry + Cloud Build:** Build and store versioned container images. Add GitHub Actions or Cloud Build deployment with workload identity federation rather than long-lived JSON service-account keys.
3. **Secret Manager + IAM:** Store Supabase connection details and LLM keys in Secret Manager; use dedicated least-privilege service accounts. Validate network connectivity and use TLS.
4. **Cloud Run Jobs + Cloud Scheduler:** Move scheduled scraping/ETL into a bounded Cloud Run Job triggered on a schedule. Manage per-site rate limits, retries, checkpointing, and deduplication. Use Cloud Tasks or Pub/Sub only when durable asynchronous fan-out is justified.
5. **Observability:** Cloud Logging, Monitoring and Error Reporting, with request correlation, error-rate and latency dashboards, alerts, cost budgets, and explicit teardown instructions.
6. **Cloud architecture exercises (optional):** Compare Supabase Storage vs GCS; PostgreSQL vs Cloud SQL or AlloyDB; a synchronous API vs Pub/Sub-based event processing; self-managed pgvector vs a managed vector/search option. Diagram IAM, networking, latency, costs and operational trade-offs.

**Phase 2 acceptance:** Authorized user can call FastAPI on a deployed Cloud Run URL, scraper job runs under a separate identity, no secrets are committed, CI/CD is repeatable, and budget alerts are configured. Costs may apply.

## GitHub collaboration and privacy checklist
- Put the code in a **private** repository; this restricts repository access but does not hide participating GitHub usernames from collaborators.
- If account separation matters, create and use a separate neutral GitHub account; a profile display-name change alone does not hide an existing username. This is separation, not guaranteed anonymity.
- Invite the other developer as a repository collaborator with only the required access. Do not add an organization owner purely to collaborate on a repository.
- Enable GitHub email privacy and use the account's GitHub-provided `noreply` email for commits; configure `git config user.name` and `git config user.email` in the repository before the first commit.
- Review author names/emails in existing commits and remove any sensitive data **before** sharing. Changing configuration does not rewrite existing Git history.
- Check `.gitignore`, `.env.example`, README, issue/PR descriptions, CI logs and screenshots for private details or API keys.

## Future scope — engineering learning backlog
- **More connectors:** RSS + HTML + PDF + CSV with connector plugins, crawling policies and source provenance.
- **Distributed data engineering:** Pub/Sub, Cloud Run Jobs, Dataflow/Apache Beam, retry queues, dead-letter queues, incremental updates and data quality checks.
- **Analytics and data products:** BigQuery, dbt-style transformations, data contracts, lineage, semantic layer, metrics APIs and dimensional modelling.
- **Advanced search:** Hybrid BM25 + vectors, HNSW tuning, reranking, metadata filters, relevance evaluation and experiment tracking.
- **Agentic AI:** LangGraph multi-step routing, restricted tools, memory/checkpointing, approval gates, prompt-injection defenses and golden-dataset evaluation.
- **Production reliability:** OpenTelemetry tracing, SLOs, load tests, cache design, CI/CD progressive rollout, IaC (Terraform), security scanning and cost controls.

## Scope guardrails
Five days is an MVP target, not a production-readiness commitment. Prioritize the complete scrape-to-answer path. Multiple websites, PDF/CSV support, durable queues, hybrid search, LangGraph, advanced monitoring and cloud deployment are stretch goals. Supabase and LLM API credentials are prerequisites for live integration; use fixtures and mocks until available. The specific public source should be agreed on Day 1.
