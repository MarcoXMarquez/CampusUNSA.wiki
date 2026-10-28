# Contributing to CampusUNSA

Welcome to the CampusUNSA contributor community! CampusUNSA is an offline-resilient, open academic hub built for the Universidad Nacional de San Agustin de Arequipa (UNSA).

This guide outlines our development workflow, architectural standards, local container setup, and mandatory quality gates modeled after the Oppia open source project.

> [!IMPORTANT]
> CampusUNSA strictly prohibits emojis in code, commits, docstrings, and documentation. All committed text must be in technical English. Merging requires squash commits and green checks across all CI gates.

---

## Table of Contents
* [Engineering Directives and Invariants](#engineering-directives-and-invariants)
* [Local Development Environment Setup](#local-development-environment-setup)
* [Layered Codebase Architecture](#layered-codebase-architecture)
* [Git and Conventional Commit Workflow](#git-and-conventional-commit-workflow)
* [Testing and Verification Oracle Runbooks](#testing-and-verification-oracle-runbooks)
* [Submitting a Pull Request](#submitting-a-pull-request)

---

## Engineering Directives and Invariants

Every contributor must uphold these foundational rules:

| Invariant | Standard | Enforcement Mechanism |
| :--- | :--- | :--- |
| **Zero Emojis** | Absolute prohibition in code, docs, git logs | `.githooks/pre-commit` and `scripts/verify.sh` |
| **English Language** | All repository artifacts in standard English | CI review gate and PR hygiene workflow |
| **No Force Flags** | No `git push --force` or `--force-with-lease` | `.githooks/pre-push` and GitHub branch rules |
| **Institutional Security** | Only `@unsa.edu.pe` Google Workspace accounts | Auth dependency gate returning HTTP 403 |
| **TDD First** | Tests written before business logic (coverage >= 80%) | Pytest `--cov-fail-under=80` |

---

## Local Development Environment Setup

CampusUNSA requires Docker Compose for fully reproducible microservice orchestration:

```bash
# 1. Clone the repository
git clone https://github.com/MarcoXMarquez/CampusUNSA.git
cd CampusUNSA

# 2. Configure environment variables
cp .env.example .env

# 3. Initialize local Git hooks
./.githooks/setup.sh

# 4. Bootstrap container stack in detached mode
docker compose up -d

# 5. Verify healthy service startup
docker compose ps
```

---

## Layered Codebase Architecture

Our backend follows a clean, three-layer separation of concerns:

```mermaid
---
title: Layered Architecture Lifecycle
---
sequenceDiagram
    autonumber
    actor Developer as Contributor
    participant Router as FastAPI Router (app/api/v1/)
    participant Service as Domain Service (app/services/)
    participant Storage as SQLAlchemy Models (app/models/)

    Developer->>Router: Invoke API endpoint
    Router->>Service: Delegate business logic
    Service->>Storage: Perform transactional ACID queries
    Storage-->>Service: Return ORM instances
    Service-->>Router: Serialize Pydantic schema
    Router-->>Developer: Return HTTP 200 OK
```

* **Controller / Router:** FastAPI endpoints in `backend/app/api/v1/endpoints/`.
* **Domain Service:** Reusable business operations in `backend/app/services/`.
* **Storage / Model:** PostgreSQL tables represented via SQLAlchemy 2.0 in `backend/app/models/`.

---

## Git and Conventional Commit Workflow

We follow standard Conventional Commits: `<type>(<scope>): <description>`.
The `<type>` must accurately reflect the changed artifact:

* `feat`: New business features or user stories (e.g. `feat(auth): add google sso`).
* `fix`: Bug or defect corrections (e.g. `fix(dutic): resolve scraper timeout`).
* `docs`: Documentation, wiki pages, or markdown updates (e.g. `docs(wiki): add contributing guide`).
* `test`: New or modified test suites (e.g. `test(rbac): add queue permission test`).
* `refactor`: Code reorganization without functional behavior alterations.
* `ci` / `chore`: Workflows, dependency bumps, or tool configuration.

---

## Testing and Verification Oracle Runbooks

Before committing or pushing, execute our unified verification oracle:

```bash
# Linux / macOS / WSL
./scripts/verify.sh

# Windows PowerShell
./scripts/verify.ps1

# Direct Backend Pytest Suite with Coverage
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-report=term-missing

# Static Code Analysis (Ruff)
docker compose exec backend ruff check app tests

# Frontend Vitest Suite
docker compose exec frontend npm run test
```

---

## Submitting a Pull Request

1. Ensure all tests and linters pass locally (`./scripts/verify.sh`).
2. Target your branch against `main` following `feature/XX-name`, `fix/XX-name`, or `docs/XX-name`.
3. Reference the target issue in your description: `Closes #X`.
4. Run the wiki engine to ensure documentation parity: `python scripts/wiki_engine.py --issue X`.
