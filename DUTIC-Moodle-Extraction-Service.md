# DUTIC Moodle Extraction Service

## Table of Contents
* [Overview & Academic Motivation](#overview--academic-motivation)
* [Extraction & Session Lifecycle Sequence](#extraction--session-lifecycle-sequence)
* [Layered Web Server Implementation](#layered-web-server-implementation)
  * [Controller Layer: DUTIC Moodle Router](#controller-layer-dutic-moodle-router)
  * [Service Layer: Internal AJAX Batch Connector](#service-layer-internal-ajax-batch-connector)
  * [Storage Layer: Unified Coursework Models](#storage-layer-unified-coursework-models)
* [Endpoint Contracts & Data Specifications](#endpoint-contracts--data-specifications)
* [Session Expiration, Error Resilience & Security](#session-expiration-error-resilience--security)
* [Automated Testing Runbook & Quality Assurance](#automated-testing-runbook--quality-assurance)
* [Cross-References & Related Documentation](#cross-references--related-documentation)

---

## Overview & Academic Motivation

The DUTIC Moodle Extraction Service interfaces directly with the official UNSA virtual learning environment (*Aula Virtual DUTIC*). While Google Classroom hosts coursework for many engineering departments, numerous institutional courses, laboratories, and formal university evaluations are managed exclusively through Moodle. The DUTIC integration provides a non-invasive, automated bridge that consolidates these disparate academic streams into CampusUNSA's unified task repository.

> [!NOTE]
> Because the university Moodle instance does not enable the external Moodle Mobile REST API plugin (`webservice/rest/server.php`), CampusUNSA utilizes Moodle's native internal AJAX gateway (`/lib/ajax/service.php`). By executing authenticated batch RPC payloads authenticated via `MoodleSession` cookies and CSRF `sesskey` tokens, the extractor achieves high-fidelity synchronization without requiring administrative infrastructure changes.

Following Oppia-caliber architectural layering, the service isolates concerns across three tiers:
1. **Controller Layer (`app.api.v1.dutic`):** Provides endpoints for initiating Moodle synchronization and querying aggregated Moodle courses and assignments.
2. **Service Layer (`app.services.dutic_sync`):** Orchestrates batch RPC queries (`core_course_get_enrolled_courses_by_timeline_classification` and `core_calendar_get_action_events_by_timesort`), converts epoch deadlines into UTC timestamps, and classifies submission statuses.
3. **Storage Layer (`app.models.classroom`):** Persists normalized records into the shared `ClassroomCourse` and `ClassroomAssignment` tables tagged with `origin="moodle"`.

---

## Extraction & Session Lifecycle Sequence

The extraction pipeline handles session validation, batch queries, and idempotent upserts:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 Frontend
    participant Router as DUTIC Router (/api/v1/dutic)
    participant Service as DuticSyncService
    participant Client as DuticApiClient
    participant Moodle as UNSA Aula Virtual (/lib/ajax/service.php)
    participant Database as PostgreSQL (courses, assignments)

    Student->>PWA: Input MoodleSession & sesskey
    PWA->>Router: POST /api/v1/dutic/sync
    Router->>Service: sync_student_dutic(db, user, moodle_session, sesskey)
    Service->>Client: fetch_enrolled_courses(moodle_session, sesskey)
    Client->>Moodle: POST /lib/ajax/service.php?sesskey=... (batch RPC)
    alt MoodleSession expired or invalid
        Moodle-->>Client: HTTP 302 Redirect to login/index.php
        Client-->>Service: Raise DuticSessionExpiredError
        Service-->>Router: Raise HTTPException(401, NEEDS_REAUTH)
        Router-->>PWA: HTTP 401 Unauthorized (NEEDS_REAUTH)
        PWA-->>Student: Prompt "Session expired. Please re-enter Moodle credentials."
    else Session valid
        Moodle-->>Client: JSON response (enrolled courses list)
        Client-->>Service: List of course dictionaries
        Service->>Client: fetch_timeline_tasks(moodle_session, sesskey)
        Client->>Moodle: POST /lib/ajax/service.php (calendar action events)
        Moodle-->>Client: JSON response (timeline action events)
        Client-->>Service: List of active assignment dictionaries
        loop For each Moodle course
            Service->>Database: Upsert ClassroomCourse (id="moodle-{id}")
        end
        loop For each timeline task
            Service->>Database: Upsert ClassroomAssignment (id="moodle-{id}", origin="moodle")
        end
        Service->>Database: UPDATE users SET classroom_sync_status='SYNCED'
        Database-->>Service: Transaction committed
        Service-->>Router: Return SyncDuticResponse(synced_courses, synced_assignments)
        Router-->>PWA: HTTP 200 OK (Sync statistics)
        PWA-->>Student: Update unified task board
    end
```

---

## Layered Web Server Implementation

### Controller Layer: DUTIC Moodle Router

Exposed in `backend/app/api/v1/dutic.py`, this layer acts as the HTTP interface for student synchronization requests:

```python
@router.post("/sync", response_model=SyncDuticResponse)
def sync_dutic(
    payload: SyncDuticRequest,
    current_user: User = Depends(_resolve_authenticated_user),
    db: Session = Depends(get_db),
) -> SyncDuticResponse:
    """Synchronizes active courses and coursework from UNSA DUTIC Moodle.
    Requires Bearer authentication and valid MoodleSession cookies.
    """
    return DuticSyncService.sync_student_dutic(
        db=db,
        user=current_user,
        moodle_session=payload.moodle_session,
        sesskey=payload.sesskey,
    )
```

### Service Layer: Internal AJAX Batch Connector

The client service `backend/app/services/dutic_sync.py` constructs native batch JSON payloads matching official Moodle browser behavior:

```python
class DuticApiClient:
    BASE_URL = "https://aulavirtual.unsa.edu.pe/2026B"

    @classmethod
    def post_ajax_batch(
        cls, moodle_session: str, sesskey: str, calls: List[Dict[str, Any]]
    ) -> List[Any]:
        url = f"{cls.BASE_URL}/lib/ajax/service.php?sesskey={sesskey}"
        headers = {
            "Content-Type": "application/json",
            "Cookie": f"MoodleSession={moodle_session}",
            "Origin": cls.BASE_URL,
        }
        body = [
            {"index": i, "methodname": call["methodname"], "args": call.get("args", {})}
            for i, call in enumerate(calls)
        ]
        with httpx.Client(timeout=15.0) as client:
            response = client.post(url, headers=headers, json=body)
            if response.status_code in (302, 303, 401) or "loginform" in response.text:
                raise DuticSessionExpiredError("Moodle session expired")
            response.raise_for_status()
            return [entry.get("data") for entry in response.json()]
```

### Storage Layer: Unified Coursework Models

By mapping Moodle courses and assignments directly into `ClassroomCourse` and `ClassroomAssignment` with prefixed keys (e.g. `moodle-12345`), the system maintains a unified schema across heterogeneous academic platforms:

```python
# Upsert assignment with origin="moodle"
assignment = (
    db.query(ClassroomAssignment)
    .filter(
        ClassroomAssignment.user_id == user.id,
        ClassroomAssignment.classroom_assignment_id == f"moodle-{task_id}",
    )
    .first()
)
if not assignment:
    assignment = ClassroomAssignment(
        user_id=user.id,
        course_id=course.id,
        classroom_assignment_id=f"moodle-{task_id}",
        title=title,
        due_date=due_dt,
        origin="moodle",
    )
    db.add(assignment)
```

---

## Endpoint Contracts & Data Specifications

### DUTIC Moodle Service Endpoints

| Method | Endpoint | Authorization | Description | Status Codes |
|---|---|---|---|---|
| `POST` | `/api/v1/dutic/sync` | Bearer (Student) | Ingests courses and timeline events from Moodle | `200`, `401`, `429`, `500` |
| `GET` | `/api/v1/dutic/courses` | Bearer (Student) | Retrieves all cached courses originated from Moodle | `200`, `401` |
| `GET` | `/api/v1/dutic/assignments` | Bearer (Student) | Retrieves all cached coursework assignments from Moodle | `200`, `401` |

### Internal Moodle Web Service RPC Mapping

| Moodle Method Name | Request Arguments | Extracted Entity | Database Target |
|---|---|---|---|
| `core_course_get_enrolled_courses_by_timeline_classification` | `classification: "all", limit: 0, sort: "fullname"` | Enrolled courses | `ClassroomCourse` (prefixed `moodle-`) |
| `core_calendar_get_action_events_by_timesort` | `timesortfrom: now - 30d, limitnum: 50` | Timeline assignments | `ClassroomAssignment` (prefixed `moodle-`) |

---

## Session Expiration, Error Resilience & Security

* **Session Invalidation Detection:** Moodle signals expired sessions via HTTP redirects (`302 Moved Temporarily` to `/login/index.php`) or embedded JSON exceptions with code `requireloginerror`. Both conditions trigger `DuticSessionExpiredError` and return `HTTP 401 NEEDS_REAUTH`.
* **Credential Hygiene:** User passwords are never accepted, processed, or persisted. The client transmits ephemeral session cookies (`MoodleSession`) that expire automatically upon inactivity.
* **Transient Network Protection:** Network disconnects or timeouts trigger clean rollbacks, leaving previously synced coursework intact.

---

## Automated Testing Runbook & Quality Assurance

Verification is automated through Pytest with mocked Moodle AJAX responses:

```bash
# Execute isolated DUTIC Moodle test suite
docker compose exec backend python -m pytest tests/test_dutic.py -v

# Run coverage audit ensuring compliance with 80% threshold
docker compose exec backend python -m pytest tests/test_dutic.py --cov=app.services.dutic_sync --cov=app.api.v1.dutic --cov-report=term-missing

# Execute static analysis and linting
docker compose exec backend ruff check app/services/dutic_sync.py app/api/v1/dutic.py
```

### Verified Scenarios in Test Suite

1. `test_sync_dutic_success`: Verifies complete extraction of courses and timeline tasks into PostgreSQL.
2. `test_sync_dutic_session_expired_redirect`: Confirms HTTP 302 login redirects properly yield `HTTP 401 NEEDS_REAUTH`.
3. `test_sync_dutic_requireloginerror_json`: Verifies parsing of Moodle JSON exception responses.
4. `test_get_dutic_courses_and_assignments`: Asserts filtering by `origin="moodle"` and key prefixing.

---

## Cross-References & Related Documentation

* [[Google Classroom Sync Service|Google-Classroom-Sync-Service]] — Google Classroom integration using the same unified schema.
* [[Academic Task Board Architecture|Academic-Task-Board-Architecture]] — Urgency-coded board visualizing aggregated assignments.
* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — Monolithic architecture and database models.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Comprehensive test suite standards.
