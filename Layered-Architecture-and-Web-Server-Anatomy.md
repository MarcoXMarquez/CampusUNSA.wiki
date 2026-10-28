# Layered Architecture and Web Server Anatomy

## Table of Contents
* [Architectural Principles and Separation of Concerns](#architectural-principles-and-separation-of-concerns)
* [Three-Tier Layer Breakdown](#three-tier-layer-breakdown)
  * [1. Controller and Presentation Layer](#1-controller-and-presentation-layer)
  * [2. Domain Service and Business Logic Layer](#2-domain-service-and-business-logic-layer)
  * [3. Storage and Persistence Layer](#3-storage-and-persistence-layer)
* [Cross-Cutting Concerns and Request Pipeline](#cross-cutting-concerns-and-request-pipeline)
* [End-to-End Request and Execution Flow](#end-to-end-request-and-execution-flow)
* [Layer Boundary Matrix and Responsibilities](#layer-boundary-matrix-and-responsibilities)
* [FastAPI Route and Service Implementation Anatomy](#fastapi-route-and-service-implementation-anatomy)
* [Actionable Testing and Verification Runbooks](#actionable-testing-and-verification-runbooks)
* [Related Architecture Documentation](#related-architecture-documentation)

---

## Architectural Principles and Separation of Concerns

CampusUNSA adheres to the Oppia web server layered architecture benchmark. The codebase strictly decouples network transmission, presentation logic, domain computation, and database persistence into three explicit tiers. This strict separation prevents monolithic spaghetti dependencies, facilitates granular unit testing with mocks, and protects database connections from request starvation.

> [!NOTE]
> Under no circumstances may controllers execute raw SQL queries or instantiate database sessions directly. Similarly, domain services must never import FastAPI request or response objects, ensuring domain logic remains testable in pure Python environments.

```
+-----------------------------------------------------------------------------------+
| 1. Controller Layer (FastAPI APIRouters in app/api/v1/)                           |
|    - Route registration, HTTP status codes, Pydantic input/output validation      |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service Layer (Pure Business Logic in app/services/)                    |
|    - External API sync (Classroom/DUTIC), NLP task extraction, pure calculations  |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage Layer (SQLAlchemy 2.0 ORM in app/models/ & Redis 7 Cache)              |
|    - Declarative mapped entities, composite unique constraints, atomic commits    |
+-----------------------------------------------------------------------------------+
```

---

## Three-Tier Layer Breakdown

### 1. Controller and Presentation Layer
Located in `backend/app/api/v1/`, the presentation layer acts as the entrypoint for HTTP requests originating from the Next.js PWA, mobile clients, and webhook gateways (Evolution API).
* **Key Responsibilities:**
  * Defines RESTful routes using `APIRouter`.
  * Validates request payloads and query parameters using Pydantic v2 schemas (`backend/app/schemas/`).
  * Injects authentication dependencies (`get_current_user`, `verify_institutional_domain`).
  * Enforces role-based access control (RBAC) permissions (`student`, `secretary`, `admin`).
  * Serializes domain results into structured JSON HTTP responses with explicit status codes.
* **Registered Routers:**
  * `health.py`: Liveness and readiness probes (`/api/v1/health`).
  * `auth.py`: Google OAuth2 token verification and phone OTP verification (`/api/v1/auth`).
  * `classroom.py`: Academic course sync and assignment listing (`/api/v1/classroom`).
  * `dutic.py`: Moodle / DUTIC virtual classroom synchronization (`/api/v1/dutic`).
  * `nlp.py`: Natural language task and deadline extraction (`/api/v1/nlp`).
  * `tickets.py`: Student helpdesk ticketing and status transitions (`/api/v1/tickets`).

### 2. Domain Service Layer
Located in `backend/app/services/`, this layer encapsulates pure domain operations, business algorithms, and external system adapters.
* **Key Responsibilities:**
  * `classroom_sync.py`: Orchestrates Google Classroom REST API calls, extracts student courses and coursework, and maps external data into domain representations.
  * `dutic_sync.py`: Synchronizes academic materials and deadlines from the institutional DUTIC Moodle platform.
  * `task_parser.py` & `task_llm.py`: Parses unstructured text messages received from WhatsApp, isolates task titles, and resolves relative dates (e.g., "next Friday at 6pm") into ISO timestamps.
  * `task_dates.py`: Evaluates timezone shifts (America/Lima, UTC-5) and normalizes assignment deadlines.
* **Architectural Invariant:** Domain services receive sanitized domain arguments or Pydantic models and return typed domain objects or entities. They never raise direct HTTP exceptions; instead, they raise domain errors which controllers translate to appropriate HTTP status codes.

### 3. Storage and Persistence Layer
Located in `backend/app/models/` and `backend/app/core/database.py`, the storage layer governs persistent state and caching.
* **Key Responsibilities:**
  * Declarative ORM models using SQLAlchemy 2.0 `Mapped[...]` and `mapped_column(...)`.
  * Enforces referential integrity, foreign key cascades, and composite uniqueness constraints (e.g., `uq_user_classroom_assignment`).
  * Manages database connection pool admission via `app.core.request_capacity.RequestCapacityMiddleware`.
  * Interacts with Redis 7 for high-speed volatile caching (15-minute course cache, 300-second OTP tokens, and webhook idempotency locks).

---

## Cross-Cutting Concerns and Request Pipeline

All inbound HTTP requests traverse a controlled pipeline before reaching router handlers:

1. **Request Capacity Middleware (`RequestCapacityMiddleware`):** Restricts concurrent synchronous request processing to prevent saturating the PostgreSQL connection pool. Requests exceeding capacity are gracefully queued or rejected with HTTP 503.
2. **CORS Middleware:** Validates origins against `settings.BACKEND_CORS_ORIGINS` to allow authorized frontend clients while blocking unauthorized third-party origins.
3. **Authentication and Authorization Dependency:** Decodes incoming Bearer JWT tokens, validates the cryptographic signature, checks user active status, and confirms that the email ends with `@unsa.edu.pe`.
4. **Database Session Injection (`get_db`):** Yields a scoped SQLAlchemy `Session` within a context manager, committing on success and issuing an automatic rollback on unhandled exceptions.

---

## End-to-End Request and Execution Flow

The sequence diagram below traces an incoming coursework synchronization request across every architectural tier:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Next.js 14 PWA
    participant Middleware as RequestCapacityMiddleware
    participant Router as Classroom Router (api/v1/classroom)
    participant AuthGuard as JWT Security Dependency
    participant Service as ClassroomSyncService
    participant Google as Google Classroom API
    participant Storage as SQLAlchemy Models (ClassroomAssignment)
    participant DB as PostgreSQL 16 Database

    Client->>Middleware: POST /api/v1/classroom/sync
    Middleware->>Middleware: Acquire concurrency semaphore slot
    Middleware->>Router: Forward request to route handler
    Router->>AuthGuard: Verify Bearer JWT & @unsa.edu.pe domain
    AuthGuard-->>Router: Authenticated User entity (role: "student")
    Router->>Service: sync_user_assignments(db, user_id, credentials)
    Service->>Google: Fetch active coursework (courses.courseWork.list)
    Google-->>Service: Return Google Classroom coursework JSON
    Service->>Storage: Map payload to ClassroomAssignment entities
    Storage->>DB: Execute PostgreSQL upsert with composite constraint
    DB-->>Storage: Upsert committed (0 conflicts)
    Storage-->>Service: Return synchronized assignment records
    Service-->>Router: Return SyncResultSummary(synced=12, updated=2)
    Router-->>Middleware: HTTP 200 OK (Serialized JSON response)
    Middleware->>Middleware: Release concurrency semaphore slot
    Middleware-->>Client: Final HTTP 200 OK response
```

---

## Layer Boundary Matrix and Responsibilities

| Architectural Layer | Directory Location | Primary Responsibility | Permitted Inward Dependencies | Strictly Prohibited Actions |
| :--- | :--- | :--- | :--- | :--- |
| Presentation / Controller | `backend/app/api/v1/` | Route handling, request validation, HTTP status | Domain Services, Pydantic Schemas, Security Guards | Raw SQL queries, direct ORM commits, business loops |
| Domain Service | `backend/app/services/` | Business calculations, third-party API orchestration | Models, Core Utilities, External Client SDKs | FastAPI `Request`/`Response`, HTTP status code definitions |
| Persistence / Storage | `backend/app/models/` | Relational schemas, integrity constraints, indices | SQLAlchemy Base, typing annotations | Domain business rules, external HTTP client invocations |
| Caching & Queue | Redis 7 | OTP expiration, idempotency locks, fast reads | Core Redis client, serializers | Permanent authoritative entity storage |

---

## FastAPI Route and Service Implementation Anatomy

Below is an Oppia-caliber pattern demonstrating clean separation between router, service, and storage layers:

### Router Implementation (`backend/app/api/v1/classroom.py`)
```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from app.core.database import get_db
from app.api.deps import get_current_user
from app.models.user import User
from app.schemas.classroom import SyncResponseSchema
from app.services.classroom_sync import ClassroomSyncService

router = APIRouter()

@router.post("/sync", response_model=SyncResponseSchema, status_code=status.HTTP_200_OK)
def trigger_classroom_sync(
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db),
) -> SyncResponseSchema:
    """Controller: validates request, delegates to service, and formats output."""
    try:
        service = ClassroomSyncService(db=db)
        sync_result = service.sync_student_assignments(user=current_user)
        return SyncResponseSchema.model_validate(sync_result)
    except ValueError as err:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=str(err),
        )
```

### Service Implementation (`backend/app/services/classroom_sync.py`)
```python
from typing import Dict, Any
from sqlalchemy.orm import Session
from app.models.user import User
from app.models.classroom import ClassroomAssignment

class ClassroomSyncService:
    """Service: encapsulates business logic and database transaction coordination."""

    def __init__(self, db: Session) -> None:
        self.db = db

    def sync_student_assignments(self, user: User) -> Dict[str, Any]:
        if not user.is_active:
            raise ValueError("Inactive students cannot synchronize coursework")
        
        # Pure business transformation and persistent upsert
        # (External API calls and entity mapping executed here)
        return {"user_id": str(user.id), "status": "COMPLETED", "synced_count": 5}
```

---

## Actionable Testing and Verification Runbooks

To verify the layered separation and guarantee test coverage meets or exceeds the **80%** threshold:

```bash
# Execute isolated unit and integration test suite
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-report=term-missing

# Run Ruff linter to verify import separation and typing
docker compose exec backend ruff check app tests

# Test router endpoints via curl against local development server
curl -X GET http://localhost:8000/api/v1/health \
  -H "Accept: application/json"

# Validate database migration status in storage layer
docker compose exec backend alembic current
```

---

## Related Architecture Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] - High-level system context and container topology.
* [[Database Structure and Entity Models|Database-Structure-and-Entity-Models]] - Comprehensive data models, composite keys, and migrations.
* [[Offline Resilience and IndexedDB|Offline-Resilience-and-IndexedDB]] - Client-side storage and offline PWA synchronization.
* [[Auth and Institutional SSO|Auth-and-Institutional-SSO]] - Google OAuth token lifecycle and institutional security.
* [[Backend Tests Guide|Backend-Tests-Guide]] - Testing guidelines and coverage oracle standards.
