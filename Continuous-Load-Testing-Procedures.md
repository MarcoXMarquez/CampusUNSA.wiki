# Continuous Load Testing Procedures

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Layered Load Testing Architecture](#layered-load-testing-architecture)
* [End-to-End Orchestration Lifecycle](#end-to-end-orchestration-lifecycle)
* [Locust Workload Scenarios & User Profiles](#locust-workload-scenarios--user-profiles)
* [Quality Gate Assertions & Resource Bounds](#quality-gate-assertions--resource-bounds)
* [Actionable Execution Runbook](#actionable-execution-runbook)
* [Evidence Preservation & Reporting](#evidence-preservation--reporting)
* [Troubleshooting & Performance Tuning](#troubleshooting--performance-tuning)
* [Related Documentation](#related-documentation)

---

## Overview & Architectural Context

In fulfillment of Non-Functional Requirement TECH-02 and the Oppia high-concurrency standard, CampusUNSA executes continuous, automated load testing to verify system resilience under peak university enrollment and academic announcement traffic.

The primary objective is validating that the modular monolith can comfortably sustain **1,000 concurrent student sessions** without latency degradation, connection dropouts, or database deadlocks. Load tests are not executed against production or shared development environments; instead, each run provisions a disposable, isolated Docker Compose environment seeded with synthetic institutional users.

### Architectural Principles
1. **Disposable Isolation:** Each load test run generates a unique execution ID (`run_id`), bootstrapping a dedicated Docker Compose network and database stack (`campusunsa-perf-<id>`).
2. **Deterministic Synthetic Identities:** 1,000 verified `@unsa.edu.pe` synthetic student and administrative identities are seeded prior to workload generation.
3. **Fail-Closed Performance Gate:** A shared evaluation gate (`backend/tests/load/gate.py`) verifies percentile latencies, CPU and memory utilization, and zero user error tolerance. Any violation immediately fails CI.

> [!IMPORTANT]
> Never run performance benchmarks against persistent development databases. Always execute load tests using the dedicated `scripts/run_load_tests.py` orchestrator to guarantee environment isolation and automated teardown.

---

## Layered Load Testing Architecture

The performance evaluation framework exercises all three layers of the CampusUNSA web server anatomy under sustained pressure:

```
+-----------------------------------------------------------------------------------+
| 1. Controller & Gateway Load Layer                                                |
|    - Nginx reverse proxy connection multiplexing and keep-alive pools             |
|    - FastAPI routing, rate limiting, and request capacity guards                  |
|    - HTTP 403 authorization denial verification under concurrency                 |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service & Concurrency Control Layer                                     |
|    - RequestCapacityController concurrency limiter (app/core/request_capacity.py) |
|    - Asynchronous task processing, NLP parsing, and classroom sync pipelines      |
|    - Thread pool health and async event loop non-blocking behavior                |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage, Cache & Infrastructure Layer                                          |
|    - PostgreSQL 16 connection pooling (SQLAlchemy NullPool / QueuePool)           |
|    - Redis 7 cache throughput and TTL key eviction rates                          |
|    - Container cgroup CPU and memory telemetry monitoring                         |
+-----------------------------------------------------------------------------------+
```

---

## End-to-End Orchestration Lifecycle

The following sequence diagram details the end-to-end execution lifecycle of a performance test run orchestrated by `scripts/run_load_tests.py`:

```mermaid
sequenceDiagram
    autonumber
    actor CLI as Developer / CI Pipeline
    participant Orchestrator as run_load_tests.py
    participant Compose as Docker Compose (perf)
    participant Seeder as seed_load_users.py
    participant Locust as Locust Load Engine
    participant Monitor as Resource Monitor
    participant Gate as Load Gate Evaluator

    CLI->>Orchestrator: python3 scripts/run_load_tests.py
    Orchestrator->>Compose: docker compose -p campusunsa-perf-<id> up -d
    Compose-->>Orchestrator: Containers healthy (postgres, redis, backend, nginx)
    Orchestrator->>Seeder: Seed 1,000 synthetic student accounts
    Seeder-->>Orchestrator: Accounts and JWT tokens prepared
    Orchestrator->>Monitor: Start container cgroup telemetry (resources.jsonl)
    Orchestrator->>Locust: Launch headless Locust (1,000 users, spawn rate 50)
    Locust->>Compose: Dispatch HTTP traffic across registered scenarios
    Compose-->>Locust: Return HTTP responses (latencies and status codes)
    Locust-->>Orchestrator: Export stats.csv, failures.csv, and summary.json
    Orchestrator->>Monitor: Terminate telemetry collection
    Orchestrator->>Gate: Evaluate violations(report, resources)
    Gate-->>Orchestrator: Assert 0 violations (SLA met)
    Orchestrator->>Compose: docker compose -p campusunsa-perf-<id> down -v
    Orchestrator-->>CLI: Performance Gate PASSED (artifacts preserved)
```

---

## Locust Workload Scenarios & User Profiles

Workload scenarios are centrally registered in `backend/tests/load/scenarios.py` to ensure complete coverage of core academic and administrative workflows:

| Route / Scenario | Method | Target Role | Expected Status | Architectural Scope |
| :--- | :--- | :--- | :--- | :--- |
| `/` | GET | Anonymous | 200 OK | Root health and routing banner |
| `/api/v1/health` | GET | Anonymous | 200 OK | Database and Redis connectivity probe |
| `/api/v1/auth/google` | POST | Student | 200 OK | Institutional OAuth claim exchange |
| `/api/v1/auth/me` | GET | Student | 200 OK | User profile and role verification |
| `/api/v1/tickets/all` | GET | Secretary | 200 OK | Administrative helpdesk queue inspection |
| `/api/v1/tickets/all` | GET | Student | 403 Forbidden | RBAC security enforcement under concurrency |
| `/api/v1/classroom/courses` | GET | Student | 200 OK | Synced course listing retrieval |
| `/api/v1/classroom/assignments` | GET | Student | 200 OK | Coursework and deadline aggregation |
| `/api/v1/classroom/sync` | POST | Student | 200 OK | Google Classroom synchronization trigger |
| `/api/v1/dutic/courses` | GET | Student | 200 OK | DUTIC Moodle academic courses |
| `/api/v1/dutic/assignments` | GET | Student | 200 OK | DUTIC assignment deadline feed |
| `/api/v1/dutic/sync` | POST | Student | 200 OK | DUTIC Moodle background synchronization |
| `/api/v1/nlp/parse-task` | POST | Student | 200 OK | Natural language task parsing service |

---

## Quality Gate Assertions & Resource Bounds

The load gate (`backend/tests/load/gate.py`) enforces strict, non-negotiable thresholds before declaring a build healthy:

```
[PASS] Concurrent Simulated Users: 1,000 active sessions.
[PASS] User Spawn Rate: 50 users/second linear ramp-up.
[PASS] Pacing Interval: 5 seconds between client requests.
[PASS] User Error Tolerance: Exactly 0 user-facing errors (0.00% failure rate).
[PASS] Response Latency (p50): <= 200ms across all endpoints.
[PASS] Response Latency (p95): <= 500ms across all endpoints.
[PASS] Response Latency (p99): <= 1,000ms across all endpoints.
[PASS] Container CPU Bounds: <= 80% peak core utilization.
[PASS] Container Memory Bounds: <= 512 MB per microservice container.
```

> [!NOTE]
> The oracle employs linear interpolation over exact response duration samples to prevent percentile bucket quantization errors.

---

## Actionable Execution Runbook

### 1. Standard Continuous Load Test Run
Execute the standard 1,000-user automated benchmark:

```bash
# Run isolated load test suite with automatic environment lifecycle
python3 scripts/run_load_tests.py
```

### 2. Custom Output Directory for Pull Request Evidence
Preserve performance reports for pull request attachments:

```bash
# Store artifacts in a custom directory
python3 scripts/run_load_tests.py --output perf-results/pr-validation-01
```

### 3. Proving Regression Detection with Injected Latency
Verify that the gate correctly fails and rejects builds when latency degrades:

```bash
# Inject 100ms artificial delay into user profile calls
python3 scripts/run_load_tests.py --delay-ms 100
```

---

## Evidence Preservation & Reporting

Every execution of `scripts/run_load_tests.py` produces immutable evidence artifacts in `perf-results/<run_id>/`:
* **`orchestration.log`:** Complete terminal output tracing container startup, user seeding, Locust progress, and gate evaluation.
* **`resources.jsonl`:** Time-series CPU percentage and memory resident set size (RSS) samples for every container.
* **`locust_stats.csv` & `locust_stats_history.csv`:** Detailed per-endpoint request counts, failures, and percentile latencies.
* **`locust_report.html`:** Interactive visual report with charts illustrating request rates and response time distributions.
* **`summary.json`:** Structured JSON machine-readable summary recording total requests, error counts, and gate verdict.

---

## Troubleshooting & Performance Tuning

### 1. Locust Connection Refused During Ramp-Up
* **Symptom:** `ConnectionRefusedError: [Errno 111] Connection refused`.
* **Root Cause:** Backend service took longer than the health check timeout to complete database migrations.
* **Resolution:** Inspect `perf_app.py` logs and verify `wait_ready.py` successfully receives `HTTP 200` from `/api/v1/health` before Locust initiates spawning.

### 2. Gate Failure on 95th Percentile Latency
* **Symptom:** `Violation: GET /api/v1/classroom/assignments p95 latency 620ms > 500ms`.
* **Root Cause:** Unindexed foreign key lookups in PostgreSQL or blocking synchronous I/O in the FastAPI event loop.
* **Resolution:** Ensure database indexes exist on `user_id` and `course_id` columns, and verify all external requests use non-blocking `httpx.AsyncClient`.

### 3. Container Out of Memory (OOM)
* **Symptom:** Backend container exits with code 137.
* **Root Cause:** Unbounded in-memory caching or leak in task parsing models.
* **Resolution:** Check `resources.jsonl` to pinpoint the memory spike, configure strict Redis TTLs, and limit batch sizes in database queries.

---

## Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]]
* [[Backend Tests Guide|Backend-Tests-Guide]]
* [[Docker Environment and Tooling|Docker-Environment-and-Tooling]]
* [[Production Deployment and Hardening|Production-Deployment-and-Hardening]]
* [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]
* [[Home|Home]]
