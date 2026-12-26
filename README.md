# KnowledgeHub API

## Objective
Build an API-first knowledge platform that collects public web content, processes and stores it, enables semantic search, and answers questions with source citations. No custom UI is required.

**Duration:** Five days, approximately 3–4 focused hours per day. **Team:** Two developers. **Interface:** Swagger/OpenAPI, curl or Postman.

## Use case and scope
Collect 20–30 public articles from a permitted source (for example, a public technical documentation site or a blog with an RSS feed). Extract titles, text, publication dates and URLs. Support ingestion, search and grounded question answering. Start with HTML; PDF, CSV and additional sources are stretch goals.

Respect robots.txt, site terms, copyright and rate limits; prefer official APIs or RSS where available. Do not bypass authentication, paywalls or anti-bot controls. Store only content permitted for the project. Use local HTML fixtures for repeatable tests.

## Technology stack
| Layer | Technology | Engineering stack responsibilities |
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
- Implement using Python collections, functions, classes, type hints, exceptions, iterators, decorators and async/await through implementation.
- Implement a collector for one allowlisted public source using httpx and BeautifulSoup; optionally discover URLs via RSS.
- Extract structured article records; handle HTTP errors, timeouts, rate limits and malformed HTML.
- Create health and ingestion endpoints; test parser using local HTML fixtures.
- Security: restrict outbound requests to approved hosts, reject private/internal addresses and validate redirects to mitigate SSRF.

**Acceptance:** Fetch and parse at least five permitted articles; return validated records through an API. Parser tests pass.

### Day 2 — Data modelling, persistence and security
- Create Supabase project and SQL migrations; define documents and chunks tables.
- Apply primary/foreign keys, unique constraints, joins, indexes, transactions and upserts.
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
    api/v1/           # versioned routes
    core/             # configuration, security, exceptions, logging
    domain/           # entities and protocols
    schemas/          # Pydantic contracts
    scrapers/         # base, HTML, RSS, factory
    repositories/     # persistence interfaces and implementations
    services/         # application use cases
    adapters/         # Supabase and embedding integrations
    pipelines/        # extract, transform, load, orchestrator
    agents/           # optional LangGraph workflow
  migrations/
  tests/
    unit/
    integration/
    contract/
    fixtures/
  docs/
    architecture.md
    data-model.md
    api-contracts.md
    deployment.md
    adr/
  sample_data/
  .github/workflows/
  .env.example
  .gitignore
  pyproject.toml
  uv.lock
  Dockerfile
  README.md
  CONTRIBUTING.md
```

## Python implementation standards
Implement incrementally: start with a working function, extract typed contracts, introduce classes where state or interchangeable behavior warrants them, then integrate and test each component. Use composition by default; avoid speculative abstraction.

| Requirement | Implementation and verification |
|---|---|
| OOP: encapsulation, abstraction, inheritance, polymorphism | Define a scraper Protocol or ABC and HTML implementation; add RSS implementation when needed; test substitutability. |
| Composition and SOLID | Inject scraper, parser and repository into ingestion service; mock dependencies in tests. |
| Python object model and collections | Use dataclasses for domain records, sets for deduplication, dictionaries for metadata; avoid mutable default arguments. |
| Typing and generics | Type public interfaces and reusable repository contracts where appropriate; validate API boundaries with Pydantic. |
| Decorators and closures | Implement timing or logging wrapper preserving metadata; use bounded retries only for transient failures. |
| Iterators and generators | Stream article records in bounded batches; test empty and large inputs. |
| Context managers | Close HTTP clients and database resources on success and failure. |
| Async and concurrency | Use async HTTP with bounded concurrency; compare sequential and concurrent timings; avoid blocking the event loop. |
| Exceptions | Define domain errors and map them to consistent HTTP responses. |

## Design patterns and dependency boundaries
| Pattern | Project application |
|---|---|
| Strategy | Swappable scraper, chunking and retrieval implementations. |
| Factory | Select registered source connector from validated configuration. |
| Repository | Isolate database operations behind typed contracts. |
| Adapter | Wrap Supabase and embedding SDKs. |
| Dependency injection | Wire dependencies at the application boundary using FastAPI dependencies. |
| Pipeline | Compose independent ingestion stages with explicit inputs and outputs. |
| Unit of Work (where required) | Use a database transaction or atomic RPC for document/chunk updates; do not simulate transactions across independent HTTP calls. |
| Decorator | Timing and logging around service calls. |
| Observer / Circuit Breaker (future) | Event notifications and external dependency resilience. |

API routes delegate to services; services depend on domain contracts; adapters implement those contracts. Keep business logic independent of FastAPI and provider SDKs. Record material decisions in ADRs. Apply DRY, KISS and YAGNI.

## Engineering requirements by component
| Implementation | Engineering considerations |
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

For each component document design rationale, failure behavior, trade-offs and scaling constraints.

## Detailed implementation and verification specifications

### Day 1 — Python engineering and networking
| Technical requirement | Implementation / verification |
|---|---|
| Python object model, mutability, references, collections, hashing | Deduplicate URLs with a set; explain hash collisions and list vs set complexity. |
| Functions, closures, decorators, generators, context managers | Write a timing decorator and streaming article iterator; explain lazy evaluation and resource cleanup. |
| Classes, composition, protocols, typing, exceptions | Define a collector interface and interchangeable implementations; compare inheritance and composition. |
| Packaging, modules, virtual environments, dependency locking | Build an importable package with uv; explain reproducibility and dependency resolution. |
| HTTP, DNS, TCP, TLS, connection pooling | Trace a scraping request; explain HTTPS, keep-alive, timeouts and HTTP status codes. |
| CPython, GIL (standard build), threads, processes, asyncio | Compare sequential and bounded concurrent HTTP requests; explain I/O vs CPU-bound work, event loops and blocking calls. |
| FastAPI, ASGI, Pydantic, dependency injection | Implement typed endpoints; explain request lifecycle, middleware, validation and 422 responses. |

### Day 2 — Persistence, security and service design
| Technical requirement | Implementation / verification |
|---|---|
| Relational modelling, normalization, keys, constraints | Design documents/chunks schema; explain integrity and denormalization trade-offs. |
| SQL joins, indexes, B-tree, query plans | Run EXPLAIN on a lookup before and after an index; explain index write overhead. |
| ACID, MVCC, isolation, locks, transactions | Simulate competing updates; explain lost updates and atomic upserts. |
| Repository/service boundaries, connection pools | Separate persistence from domain logic; explain connection exhaustion. |
| OAuth/OIDC, JWT, AuthN vs AuthZ | Validate signed access tokens; distinguish 401 and 403 and explain expiry, revocation and JWKS rotation. |
| User identity vs workload identity, least privilege, RLS | Test two users and a background service; explain why a privileged key must not bypass user authorization. |

### Day 3 — Data engineering and retrieval internals
| Technical requirement | Implementation / verification |
|---|---|
| ETL vs ELT, batch vs streaming, data contracts | Draw raw, cleaned and serving layers; compare when each processing model is appropriate. |
| Idempotency, incremental ingestion, checkpoints, lineage | Re-run ingestion and simulate partial failure; explain at-least-once processing and deduplication. |
| Partitioning, sharding, replication, consistency | Design a hypothetical million-document pipeline; explain hot partitions and replication lag. |
| Tokenization, chunking, embedding models and dimensions | Embed similar and dissimilar sentences; distinguish embedding generation from vector indexing. |
| Dot product, cosine similarity, Euclidean distance | Compute similarity in Python and compare with pgvector results. |
| Exact nearest-neighbor search, ANN, HNSW | Compare exact and indexed search; explain graph layers, ef_search, recall@k and latency. Tiny datasets may not demonstrate index speedups. |
| Keyword retrieval, BM25, hybrid search, reranking | Explain lexical vs semantic matching; optionally implement a hybrid experiment. |

### Day 4 — AI and agentic system design
| Technical requirement | Implementation / verification |
|---|---|
| Transformer/token/context fundamentals | Explain tokens, attention at a conceptual level, context limits and inference cost. |
| RAG vs fine-tuning vs tool calling | Build retrieval-grounded answers; explain when each approach is appropriate. |
| Structured output, grounding, citations, abstention | Validate response schema and source references; test insufficient evidence. |
| Deterministic workflows vs autonomous agents | Draw a LangGraph state machine; explain conditional routing, tool boundaries and human approvals. |
| Prompt injection, authorization, evaluation | Test adversarial scraped text and cross-user access; measure retrieval recall and answer grounding on a golden dataset. |
| Semantic layer and NL-to-SQL (future enhancement) | Design governed metric definitions and read-only query tools; explain why vector retrieval is not a substitute for a business semantic layer. |

### Day 5 — Production engineering and system design
| Technical requirement | Implementation / verification |
|---|---|
| Unit, integration, contract and end-to-end tests | Mock external calls; explain what each test layer catches. |
| Docker images, containers, processes, networking | Build and run the API image; explain layers and container isolation. |
| CI/CD, Git reviews, versioning and rollback | Run quality gates and tag a release; explain deployment vs release. |
| Reliability, retries, jitter, circuit breakers, backpressure | Inject a timeout and upstream failure; explain retry amplification and graceful degradation. |
| Observability, logs, metrics, traces, SLI/SLO | Measure request latency and errors; propose an availability and latency objective. |
| System design, caching, queues, horizontal scaling | Estimate traffic and storage with explicit assumptions; design evolution from modular monolith to distributed pipeline. |

## Implementation and collaboration process
- Deliver one independently testable increment at a time; review interfaces before integrating components.
- Create GitHub issues with acceptance criteria, small feature branches and peer-reviewed pull requests.
- Document architecture decisions, benchmark results, failure tests and deferred requirements in `docs/`.
- Follow CONTRIBUTING.md for Git workflow; never commit credentials.

## Definition of done
- [ ] Typed interfaces, component boundaries and architecture decisions documented; tests cover key failure paths.
- [ ] One compliant public source collected and parsed.
- [ ] At least 20 documents stored and searchable.
- [ ] Secure REST APIs and tested access isolation.
- [ ] Embeddings and semantic retrieval implemented.
- [ ] Grounded answers with citations and abstention behavior.
- [ ] Automated tests, Dockerfile, CI and reproducible README.
- [ ] End-to-end demonstration without a custom UI.

## Phase 2 — Google Cloud deployment (after the five-day MVP)
**Goal:** Deploy the same backend to GCP without rewriting business logic. Keep Supabase PostgreSQL/pgvector initially; migration to GCP data services is a later migration option.

1. **Cloud Run service:** Containerize FastAPI and deploy an HTTPS API using Cloud Run, with a non-public service by default. Understand container start-up, `PORT`, autoscaling, concurrency, minimum instances, and timeouts. Configure authentication for authorized clients rather than exposing ingestion/admin APIs anonymously.
2. **Artifact Registry + Cloud Build:** Build and store versioned container images. Add GitHub Actions or Cloud Build deployment with workload identity federation rather than long-lived JSON service-account keys.
3. **Secret Manager + IAM:** Store Supabase connection details and LLM keys in Secret Manager; use dedicated least-privilege service accounts. Validate network connectivity and use TLS.
4. **Cloud Run Jobs + Cloud Scheduler:** Move scheduled scraping/ETL into a bounded Cloud Run Job triggered on a schedule. Manage per-site rate limits, retries, checkpointing, and deduplication. Use Cloud Tasks or Pub/Sub only when durable asynchronous fan-out is justified.
5. **Observability:** Cloud Logging, Monitoring and Error Reporting, with request correlation, error-rate and latency dashboards, alerts, cost budgets, and explicit teardown instructions.
6. **Cloud architecture evaluation (optional):** Compare Supabase Storage vs GCS; PostgreSQL vs Cloud SQL or AlloyDB; a synchronous API vs Pub/Sub-based event processing; self-managed pgvector vs a managed vector/search option. Diagram IAM, networking, latency, costs and operational trade-offs.

**Phase 2 acceptance:** Authorized user can call FastAPI on a deployed Cloud Run URL, scraper job runs under a separate identity, no secrets are committed, CI/CD is repeatable, and budget alerts are configured. Costs may apply.

## Future scope — engineering roadmap
- **More connectors:** RSS + HTML + PDF + CSV with connector plugins, crawling policies and source provenance.
- **Distributed data engineering:** Pub/Sub, Cloud Run Jobs, Dataflow/Apache Beam, retry queues, dead-letter queues, incremental updates and data quality checks.
- **Analytics and data products:** BigQuery, dbt-style transformations, data contracts, lineage, semantic layer, metrics APIs and dimensional modelling.
- **Advanced search:** Hybrid BM25 + vectors, HNSW tuning, reranking, metadata filters, relevance evaluation and experiment tracking.
- **Agentic AI:** LangGraph multi-step routing, restricted tools, memory/checkpointing, approval gates, prompt-injection defenses and golden-dataset evaluation.
- **Production reliability:** OpenTelemetry tracing, SLOs, load tests, cache design, CI/CD progressive rollout, IaC (Terraform), security scanning and cost controls.

## Scope guardrails
Five days is an MVP target, not a production-readiness commitment. Prioritize the complete scrape-to-answer path. Multiple websites, PDF/CSV support, durable queues, hybrid search, LangGraph, advanced monitoring and cloud deployment are stretch goals. Supabase and LLM API credentials are prerequisites for live integration; use fixtures and mocks until available. The specific public source should be agreed on Day 1.

## Collaboration and Git workflow

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming, issue ownership, commits, pull requests, reviews, CI, security and daily collaboration. Use short-lived branches from `main`; never commit secrets or push directly to `main`. GCP deployment is a future phase, not a five-day acceptance requirement.
