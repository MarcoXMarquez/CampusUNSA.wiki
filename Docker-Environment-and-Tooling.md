# Docker Environment and Tooling

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Layered Container Architecture](#layered-container-architecture)
* [Container Startup & Health Lifecycle](#container-startup--health-lifecycle)
* [Service Inventory & Configuration Reference](#service-inventory--configuration-reference)
* [Actionable Developer Runbook](#actionable-developer-runbook)
* [Multi-Stage Builds & Optimization](#multi-stage-builds--optimization)
* [Testing & Tooling Inside Containers](#testing--tooling-inside-containers)
* [Troubleshooting & Container Recovery](#troubleshooting--container-recovery)
* [Related Documentation](#related-documentation)

---

## Overview & Architectural Context

CampusUNSA utilizes Docker Compose as the foundational infrastructure orchestration substrate across local development, continuous integration, and production staging. Adhering to the Oppia modular architecture standard, each architectural concern is isolated into dedicated, lightweight microservice containers connected through a private bridge network (`campusunsa-net`).

Containerization guarantees strict environmental parity between engineer workstations and production clouds, eliminating "works on my machine" discrepancies and ensuring deterministic execution of automated verification suites.

### Core Architectural Mandates
1. **Health-Driven Dependency Graphs:** High-level applications (FastAPI backend and Evolution API gateway) declare explicit `depends_on` relationships with `condition: service_healthy` targeting underlying state stores.
2. **Persistent Isolated Storage:** Relational database records, Redis transaction logs, and Evolution WhatsApp session tokens are persisted across container restarts using named local Docker volumes.
3. **Reproducible Tooling Execution:** All linting (`ruff`), unit testing (`pytest`, `vitest`), database migrations (`alembic`), and static analysis run inside running containers to maintain immutable tool versions.

> [!IMPORTANT]
> The verification oracle (`./scripts/verify.sh`) mandates that all core containers be running and reporting healthy before test execution begins. Never run tests against raw host environments without containerization.

---

## Layered Container Architecture

The container topology strictly mirrors the three-tier web server architecture of CampusUNSA:

```
+-----------------------------------------------------------------------------------+
| 1. Controller & Edge Layer Containers                                             |
|    - campusunsa-frontend: Next.js 14 App Router PWA on port 3000                  |
|    - campusunsa-evolution: Evolution API WhatsApp gateway on port 9080/8080      |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service Layer Container                                                 |
|    - campusunsa-backend: FastAPI Core API (Python 3.11) on port 9000/8000         |
|    - Orchestrates business rules, JWT auth, Classroom sync, and ticket flows     |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage & Infrastructure Layer Containers                                      |
|    - campusunsa-postgres: PostgreSQL 16 Alpine on port 5432 (volume: postgres_data)|
|    - campusunsa-redis: Redis 7 Alpine on port 6379 (volume: redis_data)           |
+-----------------------------------------------------------------------------------+
```

---

## Container Startup & Health Lifecycle

The following sequence diagram models the container initialization order and automated health checks enforced by Docker Compose:

```mermaid
sequenceDiagram
    autonumber
    actor CLI as Engineer / CI Runner
    participant Daemon as Docker Daemon
    participant DB as Postgres Container
    participant Cache as Redis Container
    participant Backend as FastAPI Backend
    participant Frontend as Next.js Frontend
    participant Gateway as Evolution API

    CLI->>Daemon: docker compose up -d
    Daemon->>DB: Start postgres:16-alpine
    Daemon->>Cache: Start redis:7-alpine
    loop Healthcheck Probes
        DB->>DB: pg_isready -U postgres -d campusunsa
        Cache->>Cache: redis-cli ping
    end
    DB-->>Daemon: Status: healthy
    Cache-->>Daemon: Status: healthy
    Daemon->>Backend: Start campusunsa-backend (depends_on: db, cache)
    Backend->>DB: Apply pending Alembic migrations
    loop Backend Healthcheck
        Backend->>Backend: curl -f http://localhost:8000/api/v1/health
    end
    Backend-->>Daemon: Status: healthy
    Daemon->>Frontend: Start campusunsa-frontend (depends_on: backend)
    Daemon->>Gateway: Start campusunsa-evolution (depends_on: db, cache)
    Frontend-->>CLI: Next.js ready at http://localhost:3000
    Backend-->>CLI: API ready at http://localhost:9000
```

---

## Service Inventory & Configuration Reference

The complete containerized topology is defined in `docker-compose.yml`:

| Service Name | Container Name | Base Image | Host Port | Internal Port | Healthcheck Probe | Volume Mounts |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `postgres` | `campusunsa-postgres` | `postgres:16-alpine` | `5432` | `5432` | `pg_isready -U postgres -d campusunsa` | `postgres_data:/var/lib/postgresql/data` |
| `redis` | `campusunsa-redis` | `redis:7-alpine` | `6379` | `6379` | `redis-cli ping` | `redis_data:/data` |
| `backend` | `campusunsa-backend` | Custom Python 3.11 | `9000` | `8000` | `curl -f http://localhost:8000/api/v1/health` | `./backend:/app` |
| `frontend` | `campusunsa-frontend` | Custom Next.js 14 | `3000` | `3000` | Process liveness | `./frontend:/app`, `/app/node_modules` |
| `evolution-api` | `campusunsa-evolution` | `evoapicloud/evolution-api`| `9080` | `8080` | Process liveness | `evolution_instances:/evolution/instances` |

---

## Actionable Developer Runbook

### 1. Environment Startup & Inspection
```bash
# Start all microservices in the background
docker compose up -d

# Inspect health and running status of all containers
docker compose ps

# Tail unified logs across all services
docker compose logs -f

# Tail logs for a specific service
docker compose logs -f backend
```

### 2. Executing Commands Inside Containers
```bash
# Open an interactive bash shell in the backend container
docker compose exec backend bash

# Open an interactive PostgreSQL client session
docker compose exec postgres psql -U postgres -d campusunsa

# Execute Redis CLI commands
docker compose exec redis redis-cli ping
```

### 3. Graceful Shutdown & Storage Reset
```bash
# Stop containers without destroying volume data
docker compose down

# Stop containers and destroy all persistent volumes (fresh reset)
docker compose down -v
```

---

## Multi-Stage Builds & Optimization

Production container images are defined using multi-stage `Dockerfile` patterns to minimize attack surfaces and disk footprints:
* **Frontend (`frontend/Dockerfile`):** Utilizes a builder stage to run `npm run build` and an alpine-based production runner stage, packaging only `.next/standalone` assets and public static files.
* **Backend (`backend/Dockerfile`):** Employs standard Python wheels caching, compiles binary extensions in a build stage, and copies clean dependencies into a slim runtime container.

---

## Testing & Tooling Inside Containers

The verification oracle and developer workflows rely on invoking test suites directly inside the running container context:

```bash
# 1. Run backend unit tests with code coverage
docker compose exec backend python -m pytest tests/ -v --cov=app

# 2. Run Ruff static analysis
docker compose exec backend ruff check app tests

# 3. Run frontend Vitest component tests
docker compose exec frontend npm run test

# 4. Run TypeScript compiler typecheck
docker compose exec frontend npx tsc --noEmit
```

> [!NOTE]
> Executing tests inside containers eliminates host operating system quirks and ensures identical results whether run on Ubuntu Linux, macOS, or Windows WSL2.

---

## Troubleshooting & Container Recovery

### 1. Container Exits with Code 137 (OOM Killer)
* **Root Cause:** Host system memory exhausted during heavy npm builds or concurrent load tests.
* **Resolution:** Increase Docker daemon memory allocation to at least 4 GB in Docker Desktop or engine configuration.

### 2. Port Binding Conflicts (`bind: address already in use`)
* **Root Cause:** Host already has a native PostgreSQL or Redis server bound to port 5432 or 6379.
* **Resolution:** Stop the host service (`sudo systemctl stop postgresql`) or reassign the mapped port in `.env` (e.g., `POSTGRES_PORT=5433`).

### 3. Database Healthcheck Timeout on First Boot
* **Root Cause:** Initial Postgres cluster generation takes longer than the default start period.
* **Resolution:** Increase `start_period: 20s` in `docker-compose.yml` or wait for the volume initialization to complete.

---

## Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Database Migrations Guide|Database-Migrations-Guide]]
* [[Production Deployment and Hardening|Production-Deployment-and-Hardening]]
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]]
* [[Backend Tests Guide|Backend-Tests-Guide]]
* [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]
* [[Home|Home]]
