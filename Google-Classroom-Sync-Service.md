# Google Classroom Sync Service

## Table of Contents
* [Overview & Architectural Purpose](#overview--architectural-purpose)
* [Ingestion & Deduplication Sequence](#ingestion--deduplication-sequence)
* [Layered Web Server Implementation](#layered-web-server-implementation)
  * [Controller Layer: Classroom Router](#controller-layer-classroom-router)
  * [Service Layer: API Client & Domain Ingestion](#service-layer-api-client--domain-ingestion)
  * [Storage Layer: Relational Schema & Unique Constraints](#storage-layer-relational-schema--unique-constraints)
* [Endpoint Specifications & Data Schemas](#endpoint-specifications--data-schemas)
* [Resilience, Rate Limiting & Error States](#resilience-rate-limiting--error-states)
* [Automated Testing Runbook & Quality Oracle](#automated-testing-runbook--quality-oracle)
* [Cross-References & Related Documentation](#cross-references--related-documentation)

---

## Overview & Architectural Purpose

The Google Classroom Synchronization Service serves as a core academic integration pipeline in CampusUNSA. It enables students to aggregate courses, coursework, assignments, and deadlines into a single, offline-resilient academic dashboard. By interfacing with the Google Classroom REST API v1, the service transforms external academic artifacts into normalized relational models stored within PostgreSQL 16.

> [!IMPORTANT]
> Google Classroom access tokens are subject to expiration and administrative revocation. When Google returns an `HTTP 401 Unauthorized` during synchronization, the service flags the student user entity with status `NEEDS_REAUTH` and safely interrupts the ingestion pipeline without corrupting existing records.

Following Oppia's layered web server principles, the subsystem separates concerns into:
1. **Controller Layer (`app.api.v1.classroom`):** Authenticates the student, parses request payloads, and exposes REST endpoints for synchronization and cached query retrieval.
2. **Service Layer (`app.services.classroom_sync`):** Houses the `ClassroomApiClient` HTTP connector, handles datetime parsing into UTC, evaluates idempotency, and manages transactional boundaries.
3. **Storage Layer (`app.models.classroom`):** Persists courses and assignments using composite unique constraints to guarantee zero-duplication ingestion.

---

## Ingestion & Deduplication Sequence

The synchronization flow coordinates between the student client, the Google Classroom REST API, and the PostgreSQL persistence layer:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 Frontend
    participant Router as Classroom Router (/api/v1/classroom)
    participant Service as ClassroomSyncService
    participant GoogleAPI as Google Classroom API v1
    participant Database as PostgreSQL (courses, assignments)

    Student->>PWA: Click "Sync Academic Hub"
    PWA->>Router: POST /api/v1/classroom/sync (refresh_token)
    Note over Router: Authenticate Student via JWT Bearer
    Router->>Service: sync_student_classroom(db, user, token)
    Service->>GoogleAPI: GET /v1/courses?courseStates=ACTIVE
    alt Token expired (HTTP 401)
        GoogleAPI-->>Service: HTTP 401 Unauthorized
        Service->>Database: UPDATE users SET classroom_sync_status='NEEDS_REAUTH'
        Service-->>Router: Raise HTTPException(401, NEEDS_REAUTH)
        Router-->>PWA: HTTP 401 Unauthorized
        PWA-->>Student: Prompt "Re-authenticate Google Account"
    else Token valid (HTTP 200)
        GoogleAPI-->>Service: Active courses JSON payload
        loop For each active course
            Service->>Database: Upsert ClassroomCourse (uq_user_classroom_course)
            Service->>GoogleAPI: GET /v1/courses/{courseId}/courseWork
            GoogleAPI-->>Service: Coursework assignments JSON payload
            loop For each assignment item
                Service->>Service: Parse dueDate & dueTime into UTC datetime
                Service->>Database: Upsert ClassroomAssignment (uq_user_classroom_assignment)
            end
        end
        Service->>Database: UPDATE users SET classroom_sync_status='SYNCED'
        Database-->>Service: Commit transaction
        Service-->>Router: Return SyncClassroomResponse(synced_courses, synced_assignments)
        Router-->>PWA: HTTP 200 OK (JSON statistics)
        PWA-->>Student: Display updated course assignments
    end
```

---

## Layered Web Server Implementation

### Controller Layer: Classroom Router

Exposed in `backend/app/api/v1/classroom.py`, this layer validates student identity claims and dispatches sync requests:

```python
@router.post("/sync", response_model=SyncClassroomResponse)
def sync_classroom(
    payload: SyncClassroomRequest,
    current_user: User = Depends(_resolve_authenticated_user),
    db: Session = Depends(get_db),
) -> SyncClassroomResponse:
    """Synchronizes active courses and coursework from Google Classroom.
    Requires an authenticated student.
    """
    return ClassroomSyncService.sync_student_classroom(
        db=db,
        user=current_user,
        token=payload.refresh_token,
    )
```

### Service Layer: API Client & Domain Ingestion

The domain service `backend/app/services/classroom_sync.py` abstracts external HTTP communication and date conversions:

```python
class ClassroomSyncService:
    @staticmethod
    def _parse_due_datetime(
        due_date: Optional[Dict[str, int]],
        due_time: Optional[Dict[str, int]],
    ) -> Optional[datetime]:
        """Converts Classroom API dueDate and dueTime maps into a timezone-aware UTC datetime."""
        if not due_date:
            return None
        year = due_date.get("year")
        month = due_date.get("month")
        day = due_date.get("day")
        if not (year and month and day):
            return None
        hours = due_time.get("hours", 23) if due_time else 23
        minutes = due_time.get("minutes", 59) if due_time else 59
        seconds = due_time.get("seconds", 59) if due_time else 59
        return datetime(year, month, day, hours, minutes, seconds, tzinfo=timezone.utc)
```

### Storage Layer: Relational Schema & Unique Constraints

Persisted via SQLAlchemy 2.0 ORM (`backend/app/models/classroom.py`), the schema prevents duplicated rows across sync runs using composite database keys:

```python
class ClassroomAssignment(Base):
    __tablename__ = "classroom_assignments"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4, index=True)
    user_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False)
    course_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("classroom_courses.id", ondelete="CASCADE"), nullable=False)
    classroom_assignment_id: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    title: Mapped[str] = mapped_column(String(500), nullable=False)
    due_date: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True, index=True)
    origin: Mapped[str] = mapped_column(String(50), default="classroom", nullable=False)

    __table_args__ = (
        UniqueConstraint("user_id", "classroom_assignment_id", name="uq_user_classroom_assignment"),
        Index("idx_classroom_assignments_due_date", "due_date"),
    )
```

---

## Endpoint Specifications & Data Schemas

### Classroom Service Endpoints

| Method | Route | Auth Required | Purpose | Status Codes |
|---|---|---|---|---|
| `POST` | `/api/v1/classroom/sync` | Bearer (Student) | Executes full synchronization of courses and assignments | `200`, `401`, `429`, `500` |
| `GET` | `/api/v1/classroom/courses` | Bearer (Student) | Returns all cached courses enrolled by the caller | `200`, `401` |
| `GET` | `/api/v1/classroom/assignments` | Bearer (Student) | Returns all cached coursework sorted by due date | `200`, `401` |

### Core Schema & Data Dictionary

| Field | Type | Model/Schema | Description |
|---|---|---|---|
| `classroom_course_id` | `string(100)` | `ClassroomCourse` | Unique identifier assigned by Google Classroom API |
| `classroom_assignment_id` | `string(100)` | `ClassroomAssignment` | Unique assignment identifier assigned by Google |
| `due_date` | `timestamp with tz`| `ClassroomAssignment` | Normalized UTC deadline timestamp |
| `origin` | `string(50)` | `ClassroomAssignment` | Ingestion source origin (`classroom` or `moodle`) |
| `status` | `string` | `SyncClassroomResponse` | Synchronization lifecycle state (`SYNCED`, `NEEDS_REAUTH`) |

---

## Resilience, Rate Limiting & Error States

* **HTTP 401 Re-Authentication:** Captured when OAuth refresh tokens expire. Flag `user.classroom_sync_status = "NEEDS_REAUTH"` alerts the client interface to prompt Google re-consent.
* **HTTP 429 Quota Exhaustion:** Handled with exponential backoff and surfaced via `GoogleClassroomRateLimitError` (`HTTP 429 RATE_LIMIT_EXCEEDED`).
* **Atomic Transactions:** Coursework ingestion occurs within transactional units. If coursework fetching fails midway for a specific course, previous validated courses remain consistent.

---

## Automated Testing Runbook & Quality Oracle

Test execution is verified via Pytest with deterministic mock responses from Google Classroom:

```bash
# Execute Google Classroom integration and unit test suite
docker compose exec backend python -m pytest tests/test_classroom.py -v

# Run coverage audit ensuring compliance with 80% threshold
docker compose exec backend python -m pytest tests/test_classroom.py --cov=app.services.classroom_sync --cov=app.api.v1.classroom --cov-report=term-missing

# Lint and check style violations
docker compose exec backend ruff check app/services/classroom_sync.py app/api/v1/classroom.py
```

### Verified Test Cases

1. `test_sync_classroom_success`: Asserts idempotent upsert of courses and assignment records.
2. `test_sync_classroom_401_marks_needs_reauth`: Validates error state transitions upon token expiration.
3. `test_sync_classroom_429_rate_limit`: Confirms proper translation of Google rate limit responses.
4. `test_get_courses_and_assignments_empty_and_populated`: Verifies relational retrieval for student profiles.

---

## Cross-References & Related Documentation

* [[DUTIC Moodle Extraction Service|DUTIC-Moodle-Extraction-Service]] — UNSA Moodle extraction into unified schema.
* [[Academic Task Board Architecture|Academic-Task-Board-Architecture]] — Urgency-coded visualization for synced assignments.
* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — Web server anatomy and storage design.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Pytest standards and execution runbooks.
