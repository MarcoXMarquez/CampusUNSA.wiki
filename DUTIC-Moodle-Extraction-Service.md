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

The DUTIC Moodle Extraction Service interfaces directly with the official UNSA virtual learning environment (*Aula Virtual DUTIC* at `aulavirtual.unsa.edu.pe`). Alongside Google Classroom, institutional courses, laboratories, and formal evaluations are managed through Moodle. CampusUNSA supports two synchronized ingestion modes:
1. **Persistent Moodle iCalendar (`RFC 5545`) Subscription (Primary, Zero-Cookie):** Students subscribe with their private Moodle calendar export URL (`POST /api/v1/dutic/ical/subscribe`), which is SSRF-validated, encrypted at rest in `users.moodle_calendar_url`, automatically synced upon subscription, and refreshed on demand (`POST /api/v1/dutic/ical/sync`).
2. **Internal AJAX Batch RPC Sync (Session Fallback):** Legacy batch RPC calls against `/lib/ajax/service.php` using `MoodleSession` cookies and CSRF `sesskey` tokens (`POST /api/v1/dutic/sync`).

> [!IMPORTANT]
> Full Server-Side Request Forgery (SSRF, CWE-918) hardening is enforced inside `DuticIcalService.validate_calendar_url` and `_verify_host_ip_safety` (`backend/app/services/dutic_ical.py`): only strict `https://aulavirtual.unsa.edu.pe` URLs resolving to public, non-loopback, non-private IP addresses are permitted, with HTTP redirects blocked.

Following Oppia-caliber architectural layering, the service isolates concerns across three tiers:
1. **Controller Layer (`app.api.v1.dutic`):** Exposes `/ical/status`, `/ical/subscribe` (triggers initial `sync_student_moodle_ical`), `/ical/sync`, `/sync`, `/courses`, and `/assignments`.
2. **Service Layer (`app.services.dutic_ical`, `app.services.dutic_sync`, `app.services.curriculum_resolver`):** Validates URLs and resolved DNS IPs, parses unfolded `VCALENDAR`/`VEVENT` records into UTC timestamps, extracts 7-digit UNSA course codes (e.g. `Curso 26B_20-1705275A` -> code `1705275`, theory group `A`), and reconciles catalog links.
3. **Storage Layer (`app.models.classroom` & `app.repositories.academic_repo`):** Deduplicates Moodle sources alongside Classroom under shared `CourseExternalSource`, `UserCourseEnrollment`, and `ClassroomAssignment` records (`origin="moodle"`).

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
| `GET` | `/api/v1/dutic/ical/status` | Bearer (Student) | Reports whether encrypted Moodle iCal subscription is configured | `200`, `401` |
| `POST` | `/api/v1/dutic/ical/subscribe` | Bearer (Student) | SSRF-validates, encrypts URL, and executes automatic initial iCal sync | `200`, `400`, `401` |
| `POST` | `/api/v1/dutic/ical/sync` | Bearer (Student) | Refreshes tasks from subscribed Moodle iCal feed into unified storage | `200`, `400`, `401` |
| `POST` | `/api/v1/dutic/sync` | Bearer (Student) | Ingests courses and timeline events via AJAX session RPC | `200`, `401`, `429`, `500` |
| `GET` | `/api/v1/dutic/courses` | Bearer (Student) | Retrieves all cached courses originated from Moodle | `200`, `401` |
| `GET` | `/api/v1/dutic/assignments` | Bearer (Student) | Retrieves all cached coursework assignments from Moodle | `200`, `401` |

### SSRF Controls & Unification Safeguards

* **Host & Scheme Allowlist (`DuticIcalService.validate_calendar_url`):** Requires `https` scheme and exact host `aulavirtual.unsa.edu.pe` with verified Moodle calendar export path (`/calendar/export_execute.php`).
* **DNS Resolution Guard (`_verify_host_ip_safety`):** Rejects private (`RFC 1918`), loopback, link-local (cloud metadata `169.254.169.254`), reserved, and multicast IP addresses with `HTTP 400 SSRF_DETECTED`.
* **Course Deduplication (`CurriculumResolverService`):** Extracts official 7-digit UNSA course codes and section suffixes from Moodle course identifiers (`Curso 26B_20-1705275A`) to merge Moodle tasks cleanly with Google Classroom courses under a single `CourseCatalog` entry.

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


---

## Current-Year Filter and Periodic Scheduled Sync (#165)

* **Current-Year Filtering (`backend/app/services/academic/year_filter.py`):** `dutic_ical.py` filters ingested Moodle iCal events against the active `America/Lima` calendar year so historical semesters do not clutter the current academic board.
* **Periodic Background Refresh (`backend/app/services/jobs/academic_sync_dispatch.py`):** Tracks per-student `last_moodle_sync_at` (Alembic revision `k83a2b3c4d5e_add_last_moodle_sync_at.py`) so Supabase `pg_cron` (`POST /api/v1/internal/jobs/sync-academic`) and `useAutoAcademicSync.ts` refresh stale DUTIC iCal subscriptions automatically.
* **Related Guide:** [[Google Classroom Sync Service|Google-Classroom-Sync-Service]]
