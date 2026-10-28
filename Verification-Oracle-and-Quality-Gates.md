# Verification Oracle and Quality Gates

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Layered Quality Gate Architecture](#layered-quality-gate-architecture)
* [Verification Oracle Execution Lifecycle](#verification-oracle-execution-lifecycle)
* [The Six Automated Quality Gates](#the-six-automated-quality-gates)
* [Actionable Execution Runbook](#actionable-execution-runbook)
* [Pre-Commit Hooks & Continuous Integration](#pre-commit-hooks--continuous-integration)
* [Troubleshooting & Gate Resolution Guide](#troubleshooting--gate-resolution-guide)
* [Related Documentation](#related-documentation)

---

## Overview & Architectural Context

In CampusUNSA, code stability, architectural integrity, and domain correctness are maintained through an automated, deterministic verification oracle. Modeled after the strict continuous delivery and testing standards of Oppia (`oppia/oppia.wiki`), our verification framework prevents defect regressions, style divergence, and security breaches before any commit enters the codebase.

The verification oracle serves as the definitive gatekeeper between local feature development and the shared repository. No branch may be merged into `main` without producing verifiable, reproducible evidence that all gates pass green in an isolated containerized environment.

### Core Principles
1. **Deterministic Oracles:** Verification scripts (`./scripts/verify.sh` on Linux/macOS and `./scripts/verify.ps1` on Windows) execute the exact same series of deterministic quality checks locally as executed in GitHub Actions CI pipelines.
2. **Zero Tolerance for Quality Defects:** Inviolable rules—such as the prohibition of unicode emojis, strict technical English documentation, and minimum coverage floors—are enforced programmatically.
3. **Fail-Closed Semantics:** Any defect detected in any stage immediately results in a non-zero exit code, aborting subsequent pipeline execution and preventing pull request merges.

> [!IMPORTANT]
> The `main` branch is protected and must remain deployable at all times. Developers and AI agents must run the verification oracle and obtain clean output before opening or updating any Pull Request.

---

## Layered Quality Gate Architecture

The quality gates audit all three tiers of the CampusUNSA web server anatomy, verifying boundaries between presentation, domain logic, and persistence:

```
+-----------------------------------------------------------------------------------+
| 1. Controller / Presentation Gates                                                |
|    - HTTP response schemas and status code contracts                              |
|    - Vitest component tests (app/page.test.tsx) and TypeScript type checks        |
|    - FastAPI router authorization scopes and input validation                     |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service & Logic Gates                                                   |
|    - Pytest unit tests across app/services/ (>= 80% coverage)                     |
|    - Specialized RBAC authorization logic (>= 90% branch coverage)                |
|    - Ruff linting and PEP8 formatting compliance                                  |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage, Concurrency & Performance Gates                                       |
|    - Database migration consistency and Alembic schema synchronization            |
|    - Redis 7 cache TTL lifecycle verification                                     |
|    - Continuous load testing with 1,000 synthetic concurrent student sessions    |
+-----------------------------------------------------------------------------------+
```

---

## Verification Oracle Execution Lifecycle

The following sequence diagram illustrates the lifecycle of a complete verification run executed by `./scripts/verify.sh`:

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as Engineer / AI Agent
    participant Oracle as verify.sh Oracle
    participant Git as Git Workspace Scanner
    participant Docker as Docker Compose Engine
    participant Backend as FastAPI Container (Pytest/Ruff)
    participant Frontend as Next.js Container (Vitest/TSC)
    participant LoadGate as Performance Oracle (Locust/Gate)

    Engineer->>Oracle: Execute ./scripts/verify.sh
    Oracle->>Git: [1/6] Scan modified files for unicode emojis
    Git-->>Oracle: Zero emojis confirmed
    Oracle->>Docker: [2/6] Inspect container health status
    Docker-->>Oracle: All services healthy (postgres, redis, backend, frontend)
    Oracle->>Backend: [3/6] Run Ruff linter (ruff check app tests)
    Backend-->>Oracle: Static analysis clean
    Oracle->>Backend: [4/6] Run Pytest suite with coverage (>= 80%, RBAC >= 90%)
    Backend-->>Oracle: Pytest passed (coverage thresholds satisfied)
    Oracle->>Frontend: [5/6] Run Vitest component tests
    Frontend-->>Oracle: Component test suite passed
    Oracle->>LoadGate: [6/6] Run load test gate (scripts/run_load_tests.py)
    LoadGate-->>Oracle: 1,000 concurrent user thresholds satisfied
    Oracle-->>Engineer: Verification SUCCESSFUL (Exit Code 0)
```

---

## The Six Automated Quality Gates

The verification pipeline executes six sequential gates. Every gate evaluates a distinct quality dimension:

| Gate # | Gate Identifier | Tooling / Engine | Strict Threshold | Failure Action |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Zero-Emoji Policy** | Regex Scan over Git diff | 0 unicode emojis across all modified files | Immediate abort; lists offending files and line numbers |
| 2 | **Docker Environment** | `docker compose ps` | All containers in `running` and `healthy` state | Aborts verification; instructs developer to run `docker compose up -d` |
| 3 | **Backend Linter** | `ruff check` | Zero PEP8 or typing warnings in `backend/app/` and `backend/tests/` | Reports linting errors; developer must fix or run `ruff --fix` |
| 4 | **Backend Pytest** | `pytest --cov=app` | >= 80% global coverage; >= 90% RBAC branch coverage | Halts with missing lines report; coverage must be expanded |
| 5 | **Frontend Vitest** | `npm run test` (Vitest) | 100% component tests passing in `jsdom` | Halts with failing component assertions and diffs |
| 6 | **Continuous Load** | `scripts/run_load_tests.py` | 1,000 users, 0 user errors, p95 latency <= SLA | Rejects build; generates CSV and resource log artifacts |

---

## Actionable Execution Runbook

### 1. Running the Complete Verification Oracle
Execute the verification suite from the project root directory:

```bash
# Linux / macOS / WSL
./scripts/verify.sh

# Windows PowerShell
./scripts/verify.ps1
```

### 2. Running Individual Gate Checks

#### Gate 1: Check Emojis Locally
```bash
# Check modified files for unicode emojis
python -c "
import subprocess, re, sys
files = subprocess.check_output(['git', 'diff', '--name-only', 'HEAD']).decode().splitlines()
emoji_re = re.compile(r'[\U00010000-\U0010ffff]', flags=re.UNICODE)
for f in files:
    try:
        content = open(f, encoding='utf-8').read()
        if emoji_re.search(content):
            print(f'Emoji found in {f}')
            sys.exit(1)
    except Exception:
        pass
print('Zero emojis detected.')
"
```

#### Gate 3: Run Backend Linter
```bash
docker compose exec backend ruff check app tests
```

#### Gate 4: Run Pytest Suite with Strict Coverage
```bash
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-branch --cov-report=term-missing --cov-fail-under=80
```

#### Gate 5: Run Frontend Component Tests
```bash
docker compose exec frontend npm run test
```

#### Gate 6: Run Continuous Load Performance Gate
```bash
python3 scripts/run_load_tests.py
```

---

## Pre-Commit Hooks & Continuous Integration

CampusUNSA implements defense-in-depth across the developer workflow:
1. **Local Pre-Commit Hooks:** Configured in `.githooks/` to prevent committing code that violates the Zero-Emoji or commit convention rules.
2. **Pre-Push Hooks:** Block force-pushes (`git push -f`, `--force-with-lease`) and reject unverified commits before they reach the remote repository.
3. **GitHub Actions CI:** Automatically runs the complete verification suite on all pull requests targeting `main`. Pull requests cannot be merged until all status checks report green.

> [!NOTE]
> All pull requests require a squash merge into `main`. This maintains a linear, clean commit history where every commit represents a verified, atomic feature delivery.

---

## Troubleshooting & Gate Resolution Guide

### 1. Gate 1 Fails: Emoji Detected
* **Diagnosis:** An emoji was inserted into a commit message, docstring, UI label, or markdown file.
* **Remedy:** Search for the emoji character in modified files using grep or regex (`rg '[\x{1F300}-\x{1F9FF}]'`) and remove it completely. Replace with standard technical English terms.

### 2. Gate 2 Fails: Docker Services Offline
* **Diagnosis:** Docker daemon is not active or containers have stopped.
* **Remedy:** Start the Docker daemon and launch services:
  ```bash
  docker compose up -d
  docker compose ps
  ```

### 3. Gate 4 Fails: Pytest Coverage Under 80%
* **Diagnosis:** Newly authored service or router logic lacks comprehensive branch testing.
* **Remedy:** Inspect the coverage report output in the terminal, identify lines marked under `Missing`, and author unit tests in `backend/tests/` that exercise those code paths.

### 4. Gate 6 Fails: Load Threshold Violation
* **Diagnosis:** High response latency under concurrent load or container resource limits exceeded.
* **Remedy:** Inspect `perf-results/<run-id>/orchestration.log` and `perf-results/<run-id>/resources.jsonl` to diagnose CPU throttling, memory leaks, or unindexed database queries.

---

## Related Documentation

* [[Backend Tests Guide|Backend-Tests-Guide]]
* [[Frontend Component Testing|Frontend-Component-Testing]]
* [[Continuous Load Testing Procedures|Continuous-Load-Testing-Procedures]]
* [[Docker Environment and Tooling|Docker-Environment-and-Tooling]]
* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]
* [[Home|Home]]
