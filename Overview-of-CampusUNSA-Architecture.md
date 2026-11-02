# Overview of CampusUNSA Architecture

## Table of Contents
* [Executive Architectural Summary](#executive-architectural-summary)
* [C4 Model - Level 1: System Context](#c4-model---level-1-system-context)
* [C4 Model - Level 2: Container Topology](#c4-model---level-2-container-topology)
* [Layered Anatomy and Separation of Concerns](#layered-anatomy-and-separation-of-concerns)
* [Cross-Tier Request and Data Lifecycle](#cross-tier-request-and-data-lifecycle)
* [Core Technology Stack Matrix](#core-technology-stack-matrix)
* [Actionable Testing and Verification Runbooks](#actionable-testing-and-verification-runbooks)
* [Related Architecture Documentation](#related-architecture-documentation)

---

## Executive Architectural Summary

CampusUNSA is an offline-resilient, centralized academic management platform engineered specifically for the university community of Universidad Nacional de San Agustin de Arequipa (UNSA). The platform provides unified academic access through two complementary channels:
1. A modern Progressive Web Application (PWA) built on Next.js 14 App Router, React 18, TypeScript, and Tailwind CSS with local IndexedDB client caching.
2. An automated conversational WhatsApp assistant orchestrated through FastAPI, Baileys via Evolution API, and Redis TTL queues.

The architecture prioritizes zero recurring cloud licensing costs, sub-500 ms offline responsiveness inside high-density university pavilions, and strict institutional security requiring `@unsa.edu.pe` Google Workspace authentication.

> [!IMPORTANT]
> All repository artifacts, code, tests, and documentation strictly adhere to zero unicode emojis and technical English. Google OAuth authentication rejects any domain other than `@unsa.edu.pe` with HTTP 403 `DOMAIN_NOT_ALLOWED`.

---

## C4 Model - Level 1: System Context

The system context diagram illustrates the boundary of the CampusUNSA platform and its integration points with students, administrative staff, and external institutional identity providers:

```mermaid
flowchart TD
    Student["UNSA Student<br>(Undergraduate / Graduate)"]
    Secretary["Faculty Secretary<br>(Administrative Staff)"]

    System["CampusUNSA Platform<br>(PWA & Conversational Hub)"]

    GoogleAuth["Google Identity Platform<br>(OAuth2 @unsa.edu.pe)"]
    ClassroomAPI["Google Classroom API<br>(Coursework & Schedules)"]
    WhatsAppNet["WhatsApp Network<br>(Student Mobile Messaging)"]

    Student -->|Interacts via Browser / Mobile| System
    Student -->|Sends informal messages / tasks| WhatsAppNet
    WhatsAppNet -->|Inbound Webhooks| System

    Secretary -->|Manages tickets & procedures| System

    System -->|Authenticates users| GoogleAuth
    System -->|Ingests courses & assignments| ClassroomAPI
```

---

## C4 Model - Level 2: Container Topology

The container topology decomposes the system into isolated Docker services communicating over private virtual bridge networks:

```mermaid
flowchart TD
    subgraph Clients["Client Tier"]
        Browser["Mobile / Desktop Browser<br>(PWA Container - Next.js 14)"]
        WhatsAppClient["WhatsApp Mobile App"]
    end

    subgraph Ingress["Ingress & Gateway Tier"]
        Nginx["Reverse Proxy / Nginx<br>(Port 80/443 SSL Termination)"]
        Evolution["Evolution API Gateway<br>(Baileys Engine - Port 8080)"]
    end

    subgraph AppTier["Application Tier"]
        FastAPI["FastAPI Backend Core<br>(Python 3.11 - Port 8000)"]
        Worker["Async Background Worker<br>(Celery / Asyncio Task Queue)"]
    end

    subgraph DataTier["Data Persistence & Caching Tier"]
        Postgres[("PostgreSQL 16 Database<br>(Users, Tasks, Tickets, Logs)")]
        RedisCache[("Redis 7 In-Memory Store<br>(Cache, Queues, 5-min OTP TTL)")]
    end

    subgraph ExternalServices["External APIs"]
        GoogleIdentity["Google OAuth2 API"]
        GoogleClassroom["Google Classroom REST API"]
    end

    Browser -->|HTTPS / WSS| Nginx
    WhatsAppClient -->|E2E Messaging| Evolution

    Nginx -->|Proxy /api| FastAPI
    Nginx -->|Proxy Static / SSR| Browser

    Evolution -->|Webhook POST Events| FastAPI

    FastAPI -->|Enqueue Jobs| RedisCache
    Worker -->|Consume Jobs| RedisCache

    FastAPI -->|Relational Queries| Postgres
    Worker -->|Sync Data| Postgres

    FastAPI -->|Read / Write Fast Cache| RedisCache

    FastAPI -->|Token Verification| GoogleIdentity
    Worker -->|Fetch Coursework| GoogleClassroom
```

---

## Layered Anatomy and Separation of Concerns

CampusUNSA adheres to the Oppia-standard three-tier web server architecture pattern, enforcing strict separation of concerns across presentation, business logic, and storage persistence:

1. **Controller Layer (APIRouter):** Located in `backend/app/api/v1/`. Handles HTTP request binding, route declaration, query parameter extraction, JWT bearer token verification, and Pydantic v2 schema validation. Controllers do not execute raw SQL or perform direct business computations.
2. **Domain Service Layer:** Located in `backend/app/services/`. Encapsulates domain business logic, such as Google Classroom ingestion (`classroom_sync.py`), DUTIC Moodle synchronization (`dutic_sync.py`), and natural language task parsing (`task_parser.py`). Domain services are pure Python classes independent of HTTP presentation.
3. **Storage and Model Layer:** Located in `backend/app/models/` and `backend/app/core/database.py`. Manages relational schemas using SQLAlchemy 2.0 declarative mappings (`User`, `ClassroomCourse`, `ClassroomAssignment`, `Ticket`) and fast transient key-value caching using Redis 7.

```
+-----------------------------------------------------------------------------------+
| 1. Controller Layer (FastAPI APIRouters in app/api/v1/)                           |
|    - Endpoint registration, JWT claim verification, Pydantic input validation     |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service Layer (Business Logic in app/services/)                         |
|    - Idempotent transformations, algorithmic parsing, sync adapters               |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage Layer (SQLAlchemy 2.0 ORM in app/models/ & Redis 7 Cache)              |
|    - Typed declarative models, transaction lifecycle, composite constraints       |
+-----------------------------------------------------------------------------------+
```

---

## Cross-Tier Request and Data Lifecycle

The following sequence diagram models the end-to-end request lifecycle across the frontend PWA, backend controller, domain service, Redis cache, and PostgreSQL database:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 PWA (IndexedDB)
    participant Ingress as Nginx Reverse Proxy
    participant Controller as FastAPI Controller (api/v1)
    participant Service as Domain Service Layer
    participant Redis as Redis 7 Cache
    participant DB as PostgreSQL 16 Database

    Student->>PWA: Access academic dashboard
    alt Client Offline (Cache-First)
        PWA->>PWA: Load courses & assignments from local IndexedDB
        PWA-->>Student: Render dashboard immediately (< 500 ms)
    else Client Online (Stale-While-Revalidate)
        PWA->>Ingress: GET /api/v1/classroom/courses
        Ingress->>Controller: Forward request with Bearer JWT
        Controller->>Controller: Validate JWT claims & @unsa.edu.pe domain
        Controller->>Service: Get enrolled courses for student
        Service->>Redis: Check cache key 'courses:user:{user_id}'
        alt Cache Hit
            Redis-->>Service: Return cached JSON payload
        else Cache Miss
            Service->>DB: Query classroom_courses & assignments
            DB-->>Service: Return mapped SQLAlchemy entities
            Service->>Redis: SETEX 'courses:user:{user_id}' 900 (15m TTL)
        end
        Service-->>Controller: Return validated course list
        Controller-->>Ingress: HTTP 200 OK + Pydantic serialized schema
        Ingress-->>PWA: Deliver JSON response
        PWA->>PWA: Update local IndexedDB mirror
        PWA-->>Student: Display synchronized academic data
    end
```

---

## Core Technology Stack Matrix

| Tier / Component | Technology | Version | Architectural Responsibility |
| :--- | :--- | :--- | :--- |
| Frontend Framework | Next.js (App Router) | 14.1.4 | Server and client rendering, PWA service worker, responsive UI |
| Frontend Language | TypeScript | 5.4.3 | Strict static type checking, zero `any` allowance |
| Local Offline Store | IndexedDB | W3C Standard | Offline data mirror for schedules, tasks, and syllabus items |
| Backend Framework | FastAPI | 0.110+ | Asynchronous REST API, dependency injection, OpenAPI docs |
| Backend Runtime | Python | 3.11 | Asynchronous core, strict typing annotations |
| ORM & Persistence | SQLAlchemy | 2.0+ | Typed `Mapped` declarative models, transactions, Alembic migrations |
| Relational Database | PostgreSQL | 16.0 | ACID relational storage, foreign keys, unique composite indexes |
| In-Memory Cache | Redis | 7.2 | Session tokens, 300-second OTP TTL, rate limiters, job queues |
| Messaging Gateway | Evolution API | Baileys engine | WhatsApp multi-device integration and webhook dispatching |
| Container Platform | Docker Compose | v2 | Declarative multi-container orchestration and bridge networking |

---

## Actionable Testing and Verification Runbooks

All backend and frontend services must pass automated quality gates prior to pull request integration:

```bash
# 1. Start all containerized microservices in background
docker compose up -d

# 2. Execute backend unit and integration test suite with coverage
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-report=term-missing

# 3. Execute Ruff static analysis and linting
docker compose exec backend ruff check app tests

# 4. Execute frontend component test suite
docker compose exec frontend npm run test

# 5. Run TypeScript strict type verification
docker compose exec frontend npx tsc --noEmit

# 6. Execute unified repository verification oracle
./scripts/verify.sh
```

### Coverage Assertions and Quality Gates
* **Backend Coverage Target:** Pytest coverage across `app/` must equal or exceed **80%**.
* **Zero Emojis:** Verified by `scripts/wiki_validator.py` and git pre-commit hooks.
* **No-Force Git Policy:** Server and client hooks reject `git push --force`.

---

## Related Architecture Documentation

* [[Home|Home]] - CampusUNSA project mission and overview.
* [[Layered Architecture and Web Server Anatomy|Layered-Architecture-and-Web-Server-Anatomy]] - In-depth breakdown of Controller, Service, and Storage tiers.
* [[Database Structure and Entity Models|Database-Structure-and-Entity-Models]] - Schema definitions, relationships, and Alembic migrations.
* [[Offline Resilience and IndexedDB|Offline-Resilience-and-IndexedDB]] - Client-side caching and offline sync pipelines.
* [[Auth and Institutional SSO|Auth-and-Institutional-SSO]] - Google OAuth2 authentication flow and token security.
* [[Backend Tests Guide|Backend-Tests-Guide]] - Comprehensive Pytest guidelines and test suites.
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]] - CI/CD verification oracles and quality gates.
