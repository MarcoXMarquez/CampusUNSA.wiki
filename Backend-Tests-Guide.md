# Backend Tests Guide

## Table of Contents
* [Overview & Testing Philosophy](#overview--testing-philosophy)
* [Layered Testing Architecture](#layered-testing-architecture)
* [Test Execution Lifecycle](#test-execution-lifecycle)
* [Test Suite Taxonomy & Structure](#test-suite-taxonomy--structure)
* [Fixtures & Dependency Overrides](#fixtures--dependency-overrides)
* [Actionable Testing Runbook](#actionable-testing-runbook)
* [Quality Gates & Threshold Assertions](#quality-gates--threshold-assertions)
* [Troubleshooting & Common Failure Modes](#troubleshooting--common-failure-modes)
* [Related Documentation](#related-documentation)

---

## Overview & Testing Philosophy

CampusUNSA implements a strict Test-Driven Development (TDD First) discipline across the entire Python FastAPI backend. The test suite is designed following the Oppia automated testing benchmark, enforcing robust regression prevention, verifiable behavior isolation, and comprehensive branch coverage.

All backend features must adhere to three non-negotiable quality pillars:
1. **Red-Green-Refactor Lifecycle:** Unit and integration tests defining expected domain invariants must be authored and verified failing before any controller or service code is committed.
2. **Deterministic Isolation:** Test cases must never depend on live external network connections (such as Google OAuth endpoints, DUTIC scraping targets, or WhatsApp Baileys gateways). Mock fixtures and dependency overrides isolate external variability.
3. **High Coverage Gates:** General backend test coverage must consistently exceed the 80% repository baseline, while security-critical modules (such as Role-Based Access Control under US-03) must meet or exceed a 90% branch coverage threshold.

> [!IMPORTANT]
> Writing tests without assertions or writing tests post-implementation as an afterthought violates the repository engineering standard. Every pull request must include unit test suites demonstrating coverage for both nominal flows and adversarial edge cases.

---

## Layered Testing Architecture

The backend test suite mirrors the three-tier web server architecture of CampusUNSA, verifying contracts and state transitions across every boundary:

```
+-----------------------------------------------------------------------------------+
| 1. Controller / Router Test Layer                                                 |
|    - FastAPI TestClient invocations against /api/v1/ endpoints                    |
|    - Status code validation, schema deserialization, JWT claim enforcement        |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Service / Business Logic Test Layer                                            |
|    - Pure Python domain service functions and deterministic calculations          |
|    - NLP task extraction, DUTIC normalization, schedule calculation logic         |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage / Persistence Test Layer                                               |
|    - SQLAlchemy 2.0 ORM sessions and repository query execution                   |
|    - PostgreSQL entity lifecycle, Redis cache invalidation, transactional rollbacks|
+-----------------------------------------------------------------------------------+
```

### Separation of Concerns in Tests
* **Controller Layer:** Tests in `tests/test_auth.py`, `tests/test_classroom.py`, `tests/test_dutic.py`, and `tests/test_rbac.py` utilize the Starlette `TestClient` to verify HTTP headers, request validation, response models, and security middleware.
* **Service Layer:** Tests in `tests/test_task_parser.py` and `tests/test_task_llm.py` isolate algorithmic processing without invoking HTTP transport, asserting deterministic outputs for dates, natural language parsing, and institutional course synchronization.
* **Storage Layer:** Tests mock or bind against clean database transactions via `mock_db_session` and `mock_redis_client`, verifying ORM mappings and query filters without mutating persistent development databases.

---

## Test Execution Lifecycle

The following sequence diagram illustrates the lifecycle of an isolated test execution running through `pytest` and FastAPI dependency overrides:

```mermaid
sequenceDiagram
    autonumber
    actor Runner as Pytest Test Runner
    participant Client as FastAPI TestClient
    participant App as FastAPI Application
    participant Dep as Dependency Overrides
    participant Service as Domain Service Layer
    participant MockDB as Mock SQLAlchemy Session
    participant MockRedis as Mock Redis Client

    Runner->>Client: Invoke test_endpoint(client, mock_db_session, mock_redis_client)
    Client->>App: Send HTTP GET / POST request
    App->>Dep: Resolve get_db() and get_redis()
    Dep-->>App: Provide mock_db_session & mock_redis_client
    App->>Service: Delegate domain business logic
    Service->>MockDB: Execute query / add / flush
    MockDB-->>Service: Return mock query result
    Service->>MockRedis: Read / write cache key
    MockRedis-->>Service: Return mock cache value
    Service-->>App: Return domain response model
    App-->>Client: HTTP response (status, headers, payload)
    Client-->>Runner: Assert status_code, JSON schema, and mock calls
    Runner->>Dep: Clear dependency overrides in fixture teardown
```

---

## Test Suite Taxonomy & Structure

The backend test directory is organized into specialized test modules targeting discrete architectural responsibilities:

| Test Module | Primary Scope | Target Layer | Key Dependencies Tested |
| :--- | :--- | :--- | :--- |
| `tests/test_auth.py` | Google OAuth institutional validation | Controller & Service | Institutional `@unsa.edu.pe` email verification, JWT generation |
| `tests/test_classroom.py` | Google Classroom courses and coursework | Controller, Service, Storage | Classroom synchronization, course listing, assignment models |
| `tests/test_dutic.py` | DUTIC Moodle scraping and caching | Service & Storage | Academic course scraping, student assignment sync, session cache |
| `tests/test_health.py` | System health and container liveness | Controller & Storage | Database connectivity check, Redis ping, uptime monitor |
| `tests/test_rbac.py` | Role-based access control and scopes | Controller & Security | Student, Professor, and Admin permissions (US-03 gate) |
| `tests/test_security.py` | Cryptographic tokens and domain defense | Core Security | JWT signing, domain validation, header sanitization |
| `tests/test_task_parser.py` | Heuristic academic task extraction | Service | Date extraction, priority assignment, assignment categorization |
| `tests/test_task_llm.py` | Fallback LLM natural language parsing | Service (AI) | Structured JSON schema generation, prompt evaluation |
| `tests/test_request_capacity.py` | Request throttling and concurrency guard | Core Concurrency | Worker capacity limits, queue overflow prevention |
| `tests/test_load_oracle.py` | Continuous load threshold evaluation | Performance Gate | Locust statistical summaries, latency percentiles, error rates |

---

## Fixtures & Dependency Overrides

Central fixtures are managed in `backend/tests/conftest.py`. The standard fixture pattern replaces production database connections and Redis network sockets with fast, side-effect-free mocks:

```python
import pytest
from unittest.mock import MagicMock
from fastapi.testclient import TestClient
from app.main import app
from app.core.database import get_db
from app.core.redis import get_redis

@pytest.fixture
def mock_db_session():
    """Provides a mocked SQLAlchemy database session simulating successful operations."""
    session = MagicMock()
    session.execute.return_value = MagicMock()
    return session

@pytest.fixture
def mock_redis_client():
    """Provides a mocked Redis client that responds positively to health checks."""
    client = MagicMock()
    client.ping.return_value = True
    return client

@pytest.fixture
def client(mock_db_session, mock_redis_client):
    """Provides TestClient with dependency overrides for database and cache layers."""
    app.dependency_overrides[get_db] = lambda: mock_db_session
    app.dependency_overrides[get_redis] = lambda: mock_redis_client
    with TestClient(app) as test_client:
        yield test_client
    app.dependency_overrides.clear()
```

---

## Actionable Testing Runbook

Execute backend tests inside the running Docker container or locally in an isolated virtual environment:

### 1. Complete Test Suite with Global Coverage
```bash
# Execute entire pytest suite with coverage report
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-branch --cov-report=term-missing --cov-fail-under=80
```

### 2. Targeted RBAC Security Coverage Gate (US-03)
```bash
# Verify authorization logic exceeds the 90% branch coverage threshold
docker compose exec backend python -m pytest tests/test_rbac.py -v --cov=app.api.dependencies --cov=app.core.permissions --cov-branch --cov-report=term-missing --cov-fail-under=90
```

### 3. Static Code Analysis and Linting
```bash
# Run Ruff linter across backend application and test modules
docker compose exec backend ruff check app tests

# Apply safe automated linter corrections
docker compose exec backend ruff check --fix app tests
```

### 4. Running Specific Test Subsets
```bash
# Run Google Classroom, SSRF iCal, Curriculum Unification, and Schedule suites
docker compose exec backend python -m pytest tests/test_curriculum_unification.py tests/test_course_schedule.py tests/test_dutic_ical.py tests/test_assignment_completion.py -v

# Run natural language task parser and security tests
docker compose exec backend python -m pytest tests/test_task_parser.py tests/test_task_llm.py tests/test_security.py -v
```

---

## Quality Gates & Threshold Assertions

All backend code changes submitted via Pull Request must satisfy the automated quality gates verified in `./scripts/verify.sh` (`247 passed, 4 skipped` requiring `COMPLETION_TEST_DATABASE_URL`, `87.69%` branch coverage):

```
[PASS] Zero Unicode Emojis: All docstrings, test names, and comments are clean.
[PASS] Global Backend Branch Coverage: >= 80% across backend/app/ (verified 87.69%).
[PASS] RBAC Authorization Coverage: >= 90% across app/core/permissions.py and dependencies (45 passed, 100.00%).
[PASS] Ruff Linter: Zero errors or style violations (ruff check app tests).
[PASS] Type Safety: Comprehensive Python type hints on all functions and Pydantic v2 schemas.
```

> [!NOTE]
> Coverage failure aborts CI execution immediately. If new branches or edge cases are added to domain services, matching test assertions must accompany them.

---

## Troubleshooting & Common Failure Modes

### 1. Database Socket Connection Errors During Pytest
* **Symptom:** `OperationalError: could not connect to server: Connection refused`.
* **Root Cause:** A test is calling an endpoint or service that bypasses the `get_db` dependency override or accesses a direct database engine.
* **Resolution:** Ensure the endpoint uses FastAPI `Depends(get_db)` and verify the test receives the `client` fixture configured in `conftest.py`.

### 2. Coverage Below Required Threshold
* **Symptom:** `FAIL Required test coverage of 80% not reached. Total coverage: 78.4%`.
* **Root Cause:** New conditional branches, error handling blocks, or fallback clauses were added without corresponding test cases.
* **Resolution:** Inspect the terminal `Missing` line column in the coverage table and author unit tests exercising those specific missing branches.

### 3. Dependency Override Leakage Across Tests
* **Symptom:** Tests pass in isolation but fail when run in batch mode.
* **Root Cause:** `app.dependency_overrides` was modified inside a test function without being cleared in a `finally` block or fixture teardown.
* **Resolution:** Always use the standard `client` fixture which automatically executes `app.dependency_overrides.clear()` on teardown.

---

## Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]]
* [[Continuous Load Testing Procedures|Continuous-Load-Testing-Procedures]]
* [[Auth and Institutional SSO|Auth-and-Institutional-SSO]]
* [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]
* [[Home|Home]]


---

## Expanded Sprint 8–9 Backend Verification Suites

Recent modules include dedicated isolated test suites enforcing the >= 80% coverage threshold:
* **Academic Year Filter & Periodic Sync (`#165`):** `backend/tests/test_academic_year_filter.py` and `backend/tests/test_periodic_academic_sync.py`.
* **Native PWA Web Push (`#167`):** `backend/tests/test_web_push.py` (RFC 8291 encryption, VAPID ES256 signing, endpoint SSRF validation, 24h/1h/15m reminder sweeps, and `410 Gone` cleanup).
* **Hugo Omnichannel Messaging & Reminders (`#142`, `#144`):** Telegram/WhatsApp Cloud webhook authentication, shared Redis fixtures, idempotent 24h reminder delivery, and strict student account isolation tests.
* **Black-Box Regression Coverage (`#160`):** End-to-end black-box browser and workflow verification documented in [[Frontend Component Testing|Frontend-Component-Testing]].
