# Contributing to KnowledgeHub API

## 1. Overview

This document defines the engineering standards, development workflow, branching strategy, collaboration practices, and quality requirements for contributing to KnowledgeHub API.

All contributors are expected to follow these guidelines to maintain a clean, modular, secure, testable, and maintainable codebase.

The project follows an incremental development approach, with each capability implemented, tested, reviewed, and integrated independently.

## 2. Mandatory Prerequisites

Before starting development, all contributors must develop a clear understanding of Git, GitHub, and the branching strategy adopted by this project.

Contributors must be familiar with:

- Git working directory, staging area, local repository, and remote repository.
- Branch creation, switching, tracking, and deletion.
- Trunk-Based Development.
- Feature branching and branch lifecycle management.
- Git merge, rebase, and squash merge.
- Difference between `git fetch` and `git pull`.
- Merge conflict identification and resolution.
- Git reset, revert, restore, stash, and cherry-pick.
- Conventional commits and atomic commits.
- GitHub Issues and Pull Requests.
- Code reviews and approval workflows.
- Branch protection and CI quality gates.
- Git tags and semantic versioning.
- Secure management of credentials and secrets.

### Reference Documentation

- Git: https://git-scm.com/docs
- GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow
- Trunk-Based Development: https://trunkbaseddevelopment.com/
- Conventional Commits: https://www.conventionalcommits.org/

Contributors should understand the purpose and implications of Git commands before executing them, particularly commands that modify commit history.

## 3. Branching Strategy

The project follows **Trunk-Based Development with short-lived feature branches**.

The `main` branch is the single source of truth and must always remain stable, tested, and deployable.

### Branch Types

| Branch | Purpose |
|---|---|
| `main` | Stable and deployable code |
| `feat/*` | New functionality |
| `fix/*` | Bug fixes |
| `refactor/*` | Code restructuring |
| `test/*` | Test coverage improvements |
| `docs/*` | Documentation |
| `chore/*` | Tooling and maintenance |
| `perf/*` | Performance improvements |
| `hotfix/*` | Urgent production fixes |

### Branch Naming Convention

Use the following format:

`<type>/<issue-number>-<short-description>`

Examples:

- `feat/12-html-scraper`
- `feat/13-rss-ingestion`
- `refactor/14-scraper-oop`
- `feat/15-scraper-factory`
- `fix/16-http-timeout`
- `test/17-ingestion-pipeline`
- `docs/18-architecture`
- `chore/19-github-actions`

### Branching Rules

- Never commit directly to `main`.
- Always create branches from the latest version of `main`.
- Every branch must be associated with a GitHub Issue.
- Keep branches focused on a single capability or problem.
- Avoid long-lived feature branches.
- Prefer completing and merging branches within one working day.
- Do not maintain permanent developer-specific branches.
- Do not introduce a separate `develop` branch unless explicitly agreed.
- Delete feature branches after successful merging.
- Never force-push to `main` or another contributor's branch.

## 4. Standard Development Workflow

Every contribution must follow this sequence:

**GitHub Issue → Feature Branch → Implementation → Tests → Pull Request → Peer Review → CI Validation → Squash Merge → Branch Cleanup**

### Step 1: Create or Select a GitHub Issue

Each issue should contain:

- Problem statement.
- Expected functionality.
- Technical requirements.
- Acceptance criteria.
- Dependencies, if applicable.
- Assigned contributor.

### Step 2: Synchronize the Local Repository

Switch to `main` and retrieve the latest changes.

- `git switch main`
- `git pull --ff-only origin main`

### Step 3: Create a Feature Branch

Example:

`git switch -c feat/12-html-scraper`

### Step 4: Implement and Test

Implement the agreed functionality, add relevant tests, and validate the changes locally.

### Step 5: Review and Commit Changes

- `git status`
- `git diff`
- `git add <files>`
- `git commit -m "feat(scraper): implement HTML extraction"`

Avoid staging unrelated files or committing changes that have not been reviewed locally.

### Step 6: Push the Branch

`git push -u origin feat/12-html-scraper`

### Step 7: Create a Pull Request

Create a Pull Request targeting `main`, link the associated GitHub Issue, and request peer review.

### Step 8: Review and Merge

Once the required approval is received and CI checks pass, use **Squash and Merge**.

### Step 9: Clean Up

After merging:

- `git switch main`
- `git pull --ff-only origin main`
- `git branch -d feat/12-html-scraper`

Following a squash merge, Git may reject local branch deletion because the original commits are not directly present in `main`. Verify that the Pull Request was successfully merged before using `git branch -D`.

Delete the remote feature branch through GitHub after merging.

## 5. Incremental Implementation Strategy

The project must be developed incrementally rather than introducing all architectural abstractions and functionality in a single implementation.

Start with the simplest working implementation and progressively introduce improvements through independently reviewed Pull Requests.

### Example: Web Scraping Component

| Increment | Implementation |
|---|---|
| 1 | Basic functional Python scraper |
| 2 | HTTP response validation and exception handling |
| 3 | Refactor into classes and objects |
| 4 | Introduce encapsulation and component responsibilities |
| 5 | Define abstract interfaces or Protocols |
| 6 | Introduce Strategy pattern |
| 7 | Introduce Factory pattern |
| 8 | Add asynchronous HTTP processing |
| 9 | Add concurrency limits, retries and timeouts |
| 10 | Introduce configuration management |
| 11 | Expand unit and integration test coverage |
| 12 | Add structured logging and performance measurements |

Tests must accompany every increment.

Each increment should:

- Address a clearly defined engineering requirement.
- Preserve existing functionality.
- Be independently testable.
- Maintain backward compatibility where required.
- Avoid unrelated architectural changes.
- Be reviewed before introducing the next dependent increment.

Do not introduce unnecessary complexity or premature abstractions.

## 6. Python Engineering Standards

### General Standards

- Use Python 3.12 or later, subject to dependency compatibility.
- Follow PEP 8 and relevant Python conventions.
- Use meaningful names for variables, functions, classes, and modules.
- Use type hints for public functions and component interfaces.
- Use docstrings for public interfaces and non-obvious behaviour.
- Use Ruff for linting and formatting.
- Use Pytest for automated testing.
- Use `uv` for dependency and environment management.
- Commit the dependency lock file.
- Avoid wildcard imports.
- Avoid mutable global state.
- Avoid hardcoded configuration values.
- Avoid unnecessary dependencies.

### Python Language Features

Use appropriate Python language features where they improve implementation quality:

- Classes and objects.
- Encapsulation and abstraction.
- Inheritance and polymorphism.
- Composition.
- Abstract Base Classes.
- Protocols and structural typing.
- Dataclasses.
- Pydantic models.
- Type hints and generics.
- Decorators.
- Iterators and generators.
- Context managers.
- Exception handling.
- Async/await.
- Threading and multiprocessing where appropriate.

Each feature must be introduced based on a concrete engineering requirement.

### Concurrency Standards

- Use asynchronous I/O for concurrent network-bound operations where appropriate.
- Avoid blocking operations inside the asynchronous event loop.
- Introduce bounded concurrency using semaphores or equivalent mechanisms.
- Configure explicit connection and request timeouts.
- Reuse HTTP clients and connection pools where practical.
- Use multiprocessing or external workers for suitable CPU-intensive workloads.
- Handle task cancellation and resource cleanup correctly.

## 7. Object-Oriented Design

The codebase should follow sound object-oriented design principles.

### SOLID Principles

| Principle | Requirement |
|---|---|
| Single Responsibility | Each component should have a clearly defined responsibility |
| Open/Closed | Support extension without unnecessary modification of existing components |
| Liskov Substitution | Implementations must honour their interface contracts |
| Interface Segregation | Prefer small, focused interfaces |
| Dependency Inversion | Business logic should depend on abstractions rather than concrete infrastructure |

### Additional Design Principles

- Separation of concerns.
- High cohesion and low coupling.
- Composition over inheritance where appropriate.
- DRY — Don't Repeat Yourself.
- KISS — Keep It Simple.
- YAGNI — You Aren't Gonna Need It.
- Explicit dependencies over hidden dependencies.
- Prefer immutable domain objects where appropriate.

Avoid excessive inheritance hierarchies, unnecessary wrapper classes, and speculative abstractions.

## 8. Design Patterns

Design patterns should be introduced incrementally when justified by implementation requirements.

| Pattern | Intended Application |
|---|---|
| Factory | Source-specific scraper creation |
| Strategy | Interchangeable scraping, chunking and retrieval algorithms |
| Repository | Abstract persistence operations |
| Adapter | Integration with external services and providers |
| Dependency Injection | Component dependency management |
| Pipeline | Extraction, transformation and loading |
| Decorator | Logging, timing and retry behaviour |
| Unit of Work | Transaction management where required |
| Observer | Future event-driven processing |
| Circuit Breaker | Future external service resilience |

### Pattern Implementation Rules

- Identify the engineering problem before selecting a pattern.
- Prefer the simplest suitable implementation.
- Introduce patterns through focused Pull Requests.
- Document significant design decisions.
- Ensure patterns improve testability, extensibility, or maintainability.
- Do not introduce patterns solely to increase architectural complexity.

## 9. Architecture and Code Organization

The project follows a modular monolith with layered architecture and selected Clean Architecture principles.

### Component Responsibilities

| Layer | Responsibility |
|---|---|
| API | HTTP routing, request handling and response contracts |
| Schemas | Request and response validation |
| Domain | Business entities and interface contracts |
| Services | Business logic and orchestration |
| Repositories | Data access and persistence |
| Adapters | External system integrations |
| Scrapers | Source-specific data collection |
| Pipelines | Extraction, transformation and loading |
| Agents | AI workflow orchestration |
| Core | Configuration, security, exceptions and logging |
| Tests | Automated verification |

### Architectural Rules

- Keep API routes thin.
- Do not place business logic inside API handlers.
- Do not directly access the database from API routes.
- Keep external service integrations behind appropriate interfaces.
- Avoid circular dependencies.
- Keep domain logic independent of infrastructure where practical.
- Use dependency injection for interchangeable components.
- Separate API schemas from persistence and domain models where their responsibilities differ.
- Keep configuration centralized.
- Maintain consistent error handling across components.

The repository structure defined in `README.md` must be followed.

## 10. API Development Standards

- Use RESTful API conventions.
- Version public endpoints using `/api/v1`.
- Validate incoming requests using Pydantic.
- Return consistent response and error structures.
- Use appropriate HTTP status codes.
- Implement pagination for collection endpoints.
- Validate authentication and authorization.
- Maintain OpenAPI documentation.
- Implement idempotency for suitable ingestion operations.
- Avoid exposing internal exceptions or sensitive information.
- Introduce breaking API changes only after review.

All new endpoints must include relevant automated tests.

## 11. Data Engineering Standards

Data ingestion and transformation components must follow these principles:

- Separate extraction, transformation, and loading responsibilities.
- Respect website terms, robots.txt directives, and applicable data collection restrictions.
- Implement rate limits and request timeouts.
- Preserve source metadata and timestamps.
- Validate incoming records.
- Handle malformed or incomplete records.
- Implement duplicate detection.
- Ensure ingestion is idempotent where practical.
- Track ingestion status and failures.
- Maintain data lineage.
- Use batch operations where appropriate.
- Document schema changes.
- Introduce database migrations through version-controlled files.

Never perform unreviewed destructive database operations.

## 12. AI and Vector Search Standards

- Keep embedding providers behind defined interfaces.
- Document embedding model and vector dimensions.
- Maintain consistency between document and query embeddings.
- Version chunking and embedding configurations where required.
- Separate retrieval logic from answer generation.
- Return source references with generated answers.
- Handle insufficient retrieval results explicitly.
- Validate structured LLM outputs.
- Configure model timeouts and retry policies.
- Avoid sending credentials or sensitive data to external models.
- Maintain evaluation datasets for retrieval and answer quality.
- Track model usage, latency, and errors where practical.

Agentic workflows must have bounded execution, explicit state, and clearly defined tool permissions.

## 13. Commit Message Standards

The project follows Conventional Commits.

Format:

`<type>(<scope>): <description>`

Examples:

- `feat(scraper): implement RSS extraction`
- `feat(auth): validate JWT claims`
- `fix(pipeline): prevent duplicate ingestion`
- `refactor(repository): extract persistence interface`
- `test(search): validate empty retrieval results`
- `docs(api): update endpoint documentation`
- `chore(ci): configure linting checks`
- `perf(scraper): reuse HTTP connections`

### Commit Rules

- Keep commits small and atomic.
- Each commit should represent one logical change.
- Use meaningful descriptions.
- Avoid generic messages such as `changes`, `update`, or `final fix`.
- Do not commit incomplete or unrelated functionality.
- Do not commit generated files unnecessarily.
- Do not commit secrets, credentials, or local configuration.
- Do not rewrite shared commit history without agreement.

## 14. Pull Request Standards

Every change to `main` must be submitted through a Pull Request.

### Pull Request Requirements

Each Pull Request must contain:

- Clear title.
- Associated GitHub Issue.
- Summary of changes.
- Technical approach.
- Relevant architectural decisions.
- Testing performed.
- Known limitations.
- Configuration or database changes.
- Breaking changes, if any.

### Pull Request Template

**Summary**

Describe the functionality or problem addressed.

**Related Issue**

Link the associated GitHub Issue.

**Implementation**

Describe the technical changes and component responsibilities.

**Design Decisions**

Document relevant architectural choices, abstractions, and design patterns.

**Testing**

Describe unit tests, integration tests, and manual verification.

**Risks and Limitations**

Identify known risks, limitations, or follow-up requirements.

**Checklist**

- [ ] Changes address the associated issue.
- [ ] Code follows Python engineering standards.
- [ ] Component responsibilities are clearly defined.
- [ ] Design patterns are justified.
- [ ] Relevant tests have been added or updated.
- [ ] Existing tests pass.
- [ ] Linting and formatting checks pass.
- [ ] Documentation has been updated where required.
- [ ] No credentials or sensitive information are included.
- [ ] No unrelated changes are included.

## 15. Code Review Standards

Every Pull Request requires at least one peer approval before merging.

Code reviews must evaluate:

- Functional correctness.
- Python coding standards.
- Object-oriented design.
- SOLID principles.
- Design pattern suitability.
- Architectural boundaries.
- Readability and maintainability.
- Error handling.
- Security.
- Concurrency and resource management.
- Database transaction handling.
- Performance implications.
- Test coverage.
- Backward compatibility.

### Review Discipline

- Review the implementation, not only the final output.
- Understand significant changes before approving.
- Provide specific and actionable feedback.
- Explain the reasoning behind requested changes.
- Resolve all blocking comments before merging.
- Do not approve code that has not been reviewed.
- Re-review significant changes made after approval.
- Avoid unnecessary delays in reviewing small Pull Requests.

## 16. Merge Conflict Resolution

When a feature branch becomes outdated, synchronize it with `main` before merging.

For a feature branch owned exclusively by one contributor:

- `git fetch origin`
- `git rebase origin/main`

If conflicts occur:

- Inspect each conflicting file.
- Understand both implementations.
- Resolve conflicts without discarding valid functionality.
- Stage resolved files using `git add <file>`.
- Continue using `git rebase --continue`.
- Run relevant tests after resolution.

Use `git rebase --abort` if the operation needs to be cancelled.

If an already-published personal feature branch has been rebased, use `git push --force-with-lease` only after verifying that no other contributor's work will be overwritten.

Do not rebase shared branches without coordination. For shared feature branches, prefer merging the latest `main` into the branch unless otherwise agreed.

Never resolve conflicts by blindly accepting all incoming or current changes.

## 17. Testing Standards

Testing is part of implementation, not a separate final-stage activity.

### Test Categories

| Category | Purpose |
|---|---|
| Unit tests | Validate individual components |
| Integration tests | Validate interactions between components |
| API tests | Validate endpoints and HTTP contracts |
| Contract tests | Validate component and provider interfaces |
| Regression tests | Prevent recurrence of defects |
| Data quality tests | Validate ingestion and transformation |
| AI evaluation tests | Measure retrieval and response quality |
| Performance tests | Evaluate latency and throughput |

### Testing Requirements

- Add relevant tests with every implementation.
- Test successful and unsuccessful execution paths.
- Test edge cases.
- Mock external services in unit tests.
- Use controlled fixtures and synthetic data.
- Keep tests deterministic where practical.
- Do not depend on production credentials or production data.
- Do not disable failing tests without documented justification.

## 18. Continuous Integration

GitHub Actions should execute the following checks on Pull Requests:

- Dependency installation.
- Ruff linting.
- Ruff formatting validation.
- Type checking where configured.
- Pytest execution.
- Test coverage reporting.
- Dependency and security checks.
- Docker image build validation where applicable.

Example local quality checks:

- `uv sync --locked`
- `uv run ruff check .`
- `uv run ruff format --check .`
- `uv run pytest`

The `main` branch should be configured to require successful CI checks and peer approval before merging, where supported by the repository's GitHub plan.

## 19. Security and Secrets Management

- Never commit `.env` files.
- Maintain a sanitized `.env.example`.
- Never commit API keys, passwords, access tokens, or private keys.
- Use environment variables for sensitive configuration.
- Use GitHub Secrets for CI/CD credentials.
- Use least-privilege access.
- Validate all external input.
- Avoid logging credentials or sensitive payloads.
- Review dependencies for known vulnerabilities.
- Rotate any accidentally exposed credential immediately.
- Use private repositories unless public access is explicitly agreed.

### Git Identity Configuration

Contributors should configure the appropriate repository-specific Git identity.

- `git config --local user.name "Your GitHub Display Name"`
- `git config --local user.email "Your GitHub No-Reply Email"`

Use the exact no-reply email provided by GitHub when email privacy is required.

Verify the configured identity before committing:

- `git config --local user.name`
- `git config --local user.email`

Avoid including personal contact information, unrelated account identifiers, or confidential information in source code and documentation.

## 20. Architecture Decision Records

Significant technical decisions must be documented under `docs/adr/`.

Examples include:

- Selection of FastAPI.
- Selection of Supabase and PostgreSQL.
- Synchronous versus asynchronous processing.
- Scraper interface design.
- Repository abstraction.
- Embedding model selection.
- Vector indexing strategy.
- Authentication and authorization approach.
- GCP deployment architecture.

### ADR Format

Each Architecture Decision Record should contain:

- Title.
- Status.
- Context.
- Problem statement.
- Options considered.
- Decision.
- Rationale.
- Trade-offs.
- Consequences.

Use sequential naming:

- `0001-api-framework.md`
- `0002-database-selection.md`
- `0003-scraper-architecture.md`

## 21. GitHub Project Management

All work should be tracked using GitHub Issues and, where configured, GitHub Projects.

### Board Workflow

| Status | Meaning |
|---|---|
| Backlog | Identified but not ready |
| Ready | Requirements and acceptance criteria defined |
| In Progress | Implementation underway |
| In Review | Pull Request submitted |
| Done | Reviewed, tested and merged |

### Collaboration Rules

- Each issue must have a clear owner.
- Prefer one active implementation issue per contributor.
- Coordinate changes affecting shared components.
- Avoid simultaneous incompatible modifications to the same module.
- Communicate blockers early.
- Review dependent changes before starting subsequent implementation.
- Update issue status as work progresses.
- Record significant decisions in GitHub rather than relying solely on verbal discussions.

## 22. Daily Collaboration

Contributors should maintain a short daily synchronization covering:

- Changes completed.
- Pull Requests awaiting review.
- Current implementation.
- Technical decisions requiring discussion.
- Dependencies and blockers.
- Next implementation milestones.

At the end of each working day:

- Push relevant changes to the assigned feature branch.
- Update GitHub Issues.
- Submit completed functionality for review.
- Document unresolved problems.
- Ensure completed changes are tested.
- Keep `main` stable.

Incomplete work may be pushed to a feature branch but must not be merged into `main`.

## 23. Use of AI-Assisted Development

AI-assisted development tools may be used where appropriate.

However:

- Contributors remain responsible for all committed code.
- Generated code must be understood and reviewed.
- Generated implementations must follow the project architecture.
- Generated dependencies must be validated.
- Generated code must be tested.
- Large unreviewed code changes are not acceptable.
- Credentials, private data, and confidential information must not be shared with unauthorized external tools.
- AI-generated architectural decisions must be independently evaluated.

## 24. Release Management

Use Semantic Versioning:

`MAJOR.MINOR.PATCH`

Examples:

- `v0.1.0` — Initial MVP.
- `v0.2.0` — Additional ingestion and retrieval capabilities.
- `v0.2.1` — Bug fixes.
- `v1.0.0` — First stable release.

Create release tags only from validated commits on `main`.

Release notes should summarize:

- New features.
- Bug fixes.
- Breaking changes.
- Configuration changes.
- Database migrations.
- Known limitations.

## 25. Future Cloud Deployment Standards

Future GCP deployment must follow the same engineering and collaboration practices.

Additional requirements will include:

- Containerized application deployment.
- Cloud Run and Cloud Run Jobs.
- Infrastructure as Code.
- Service account management.
- Least-privilege IAM.
- Secret Manager integration.
- Workload Identity Federation where appropriate.
- Automated deployment pipelines.
- Environment-specific configuration.
- Centralized logging and monitoring.
- Deployment rollback procedures.
- Cost monitoring.
- Database migration management.

Infrastructure changes must be version-controlled, reviewed, and validated before deployment.

## 26. Definition of Done

A contribution is considered complete only when:

- [ ] Associated GitHub Issue is addressed.
- [ ] Acceptance criteria are satisfied.
- [ ] Implementation follows the agreed architecture.
- [ ] Python engineering standards are met.
- [ ] Relevant tests are implemented.
- [ ] Existing tests pass.
- [ ] Security requirements are satisfied.
- [ ] Documentation is updated.
- [ ] CI checks pass.
- [ ] Peer review is completed.
- [ ] Pull Request is merged into `main`.
- [ ] Feature branch is cleaned up.
- [ ] GitHub Issue is closed.

## 27. Core Engineering Principles

All contributions should prioritize:

**Correctness → Simplicity → Maintainability → Testability → Security → Performance → Scalability**

Build incrementally. Keep components focused. Make architectural decisions explicit. Maintain a stable main branch. Introduce complexity only when justified by actual project requirements.

These guidelines apply to all contributors throughout the project lifecycle.
