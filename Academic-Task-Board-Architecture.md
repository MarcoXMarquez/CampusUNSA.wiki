# Academic Task Board Architecture

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Multi-Channel Task Ingestion & Urgency Flow](#multi-channel-task-ingestion--urgency-flow)
* [Layered Web Server Implementation](#layered-web-server-implementation)
  * [Controller Layer: NLP & Task Parsing Endpoints](#controller-layer-nlp--task-parsing-endpoints)
  * [Service Layer: NLP Extraction & Urgency Evaluation](#service-layer-nlp-extraction--urgency-evaluation)
  * [Storage Layer: Unified Assignment & Task Schema](#storage-layer-unified-assignment--task-schema)
* [Urgency Traffic Light Windows & Data Schemas](#urgency-traffic-light-windows--data-schemas)
* [Offline-First Synchronization & PWA Caching](#offline-first-synchronization--pwa-caching)
* [Automated Testing Runbook & Coverage Standards](#automated-testing-runbook--coverage-standards)
* [Cross-References & Related Documentation](#cross-references--related-documentation)

---

## Overview & Architectural Context

The Academic Task Board is CampusUNSA's central student productivity nexus. In traditional university workflows, academic obligations are scattered across distinct Google Classrooms, disparate Moodle course sections, and conversational exchanges on informal WhatsApp study groups. Consequently, students struggle with deadline visibility and mismanage preparation times.

The Academic Task Board solves this through a unified, multi-channel aggregation engine coupled with an automated urgency traffic light system. Assignments pulled from Google Classroom, coursework extracted from DUTIC Moodle, and ad-hoc deadlines extracted by the NLP engine from natural language WhatsApp messages converge into a single, offline-first Kanban board.

> [!NOTE]
> All deadlines across Google Classroom, DUTIC Moodle, and conversational messages are normalized into strict UTC ISO-8601 timestamps upon ingestion. The dynamic urgency classification (Red, Yellow, Green) is evaluated in real time on both the server API and client PWA against the student's current system clock.

---

## Multi-Channel Task Ingestion & Urgency Flow

The task board consolidates three distinct input channels into a synchronized persistence repository:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant WhatsApp as WhatsApp / Webhook
    participant Router as API Router (/api/v1/)
    participant NlpService as NLPTaskParserService
    participant ClassroomSync as ClassroomSyncService
    participant DuticSync as DuticSyncService
    participant Database as PostgreSQL (assignments)
    participant PWA as Next.js 14 Task Board (UI)

    par Classroom Synchronization
        ClassroomSync->>Database: Ingest coursework (origin="classroom")
    and Moodle Synchronization
        DuticSync->>Database: Ingest timeline tasks (origin="moodle")
    and WhatsApp Ingestion
        Student->>WhatsApp: "Entregar informe de redes este viernes a las 11pm"
        WhatsApp->>Router: POST /api/v1/nlp/parse-task
        Router->>NlpService: parse(ParseTaskRequest)
        NlpService-->>Router: TaskDraft(title, course, due_date_utc)
        Router->>Database: Upsert ClassroomAssignment (origin="whatsapp")
    end
    Student->>PWA: View Academic Task Board
    PWA->>Database: Query active assignments & tasks
    Database-->>PWA: Assignments dataset
    PWA->>PWA: Compute urgency thresholds (<24h, 24-72h, >72h)
    PWA-->>Student: Render Kanban board with Red/Yellow/Green indicators
```

---

## Layered Web Server Implementation

Following Oppia-caliber architectural layering, task extraction and board management are structured across clean, modular layers:

### Controller Layer: NLP & Task Parsing Endpoints

Exposed in `backend/app/api/v1/nlp.py`, the controller accepts natural language strings, verifies the student's institutional role via RBAC, and invokes parser services:

```python
@router.post("/parse-task", response_model=ParseTaskResponse)
async def parse_task(
    payload: ParseTaskRequest,
    current_user: User = Depends(has_role(["student"])),
    parser: NLPTaskParserService = Depends(get_task_parser),
) -> ParseTaskResponse:
    """Extract a draft task or request clarification without creating a database record.
    Guarded by RBAC to ensure only active students can invoke NLP extraction.
    """
    return await parser.parse(payload)
```

### Service Layer: NLP Extraction & Urgency Evaluation

The domain service `backend/app/services/task_parser.py` coordinates date parsing (`task_dates.py`) and structured LLM extraction (`task_llm.py`), normalizing relative temporal phrases (such as *"este viernes"* or *"mañana al mediodía"*) into concrete UTC datetimes:

```python
class NLPTaskParserService:
    def __init__(self, provider: Optional[StructuredLLMClient] = None):
        self.provider = provider

    async def parse(self, request: ParseTaskRequest) -> ParseTaskResponse:
        reference = request.reference_time
        user_tz = ZoneInfo(request.timezone)
        # Extract title, course hint, and localized deadline
        draft, clarification = await self._extract_draft_or_clarify(request, user_tz, reference)
        if clarification:
            return ParseTaskResponse(
                status="needs_clarification",
                task=draft,
                clarification=clarification,
                source="fallback",
            )
        return ParseTaskResponse(
            status="parsed",
            task=draft,
            clarification=None,
            source="ollama" if self.provider else "fallback",
        )
```

### Storage Layer: Unified Assignment & Task Schema

Persisted in PostgreSQL 16 (`backend/app/models/classroom.py`), the model supports polymorphic task origins and tracks completion state:

```python
class ClassroomAssignment(Base):
    __tablename__ = "classroom_assignments"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4, index=True)
    user_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False)
    course_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("classroom_courses.id", ondelete="CASCADE"), nullable=False)
    classroom_assignment_id: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    title: Mapped[str] = mapped_column(String(500), nullable=False)
    description: Mapped[Optional[str]] = mapped_column(Text, nullable=True)
    due_date: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True, index=True)
    state: Mapped[str] = mapped_column(String(50), default="PUBLISHED", nullable=False)
    origin: Mapped[str] = mapped_column(String(50), default="classroom", nullable=False)
```

---

## Urgency Traffic Light Windows & Data Schemas

### Urgency Classification Thresholds

| Traffic Light Level | Time Window Remaining | Visual Indicator | Recommended Student Action |
|---|---|---|---|
| **Critical Urgency** | `< 24 hours` | Red Badge | Immediate priority; pending submission requires submission |
| **Approaching Deadline** | `24 hours to 72 hours` | Yellow Badge | Active work; schedule preparation session |
| **Standard / Low Urgency** | `> 72 hours` (or no date) | Green Badge | Normal pacing; review instructions and resources |

### Task Board Schema Contracts

| Field Name | Type | Model/Schema | Constraints & Semantics |
|---|---|---|---|
| `message` | `string` | `ParseTaskRequest` | 1-2000 characters input string from WhatsApp/PWA |
| `reference_time` | `datetime (UTC)` | `ParseTaskRequest` | Anchor timestamp for relative date resolution |
| `timezone` | `string` | `ParseTaskRequest` | Valid IANA time zone (default `America/Lima` / `UTC`) |
| `status` | `enum` | `ParseTaskResponse` | `parsed` or `needs_clarification` |
| `origin` | `string` | `ClassroomAssignment` | Origin identifier (`classroom`, `moodle`, `whatsapp`, `manual`) |

---

## Offline-First Synchronization & PWA Caching

1. **Local IndexedDB Mirror:** The Next.js frontend maintains an IndexedDB repository (`campusunsa_offline_store`) holding current tasks and course metadata.
2. **Instant Paint (< 500ms):** When the student opens the task board within campus facilities lacking network connectivity, the board renders instantly using cached IndexedDB records.
3. **Background Sync Reconciliation:** When network connectivity is restored, the Service Worker issues a synchronization request to fetch newly published assignments and update task states.

---

## Automated Testing Runbook & Coverage Standards

The task board and parsing subsystems are verified via Pytest and Vitest test suites:

```bash
# Execute NLP task parsing and extraction tests
docker compose exec backend python -m pytest tests/test_task_parser.py tests/test_task_llm.py -v

# Run coverage audit ensuring the 80% coverage quality gate
docker compose exec backend python -m pytest tests/test_task_parser.py tests/test_task_llm.py --cov=app.services.task_parser --cov=app.services.task_dates --cov-report=term-missing

# Run frontend Vitest component tests for Task Board urgency styling
docker compose exec frontend npm run test -- AcademicHubCard
```

### Verified Scenarios in Test Suite

1. `test_parse_task_explicit_deadline`: Confirms correct extraction of exact ISO deadlines and course matching.
2. `test_parse_task_relative_dates`: Verifies resolution of relative expressions against reference timestamps.
3. `test_parse_task_needs_clarification`: Validates prompts for missing deadlines or vague input.
4. `test_timezone_normalization_utc`: Proves deadlines are stored in UTC regardless of client timezone.

---

## Cross-References & Related Documentation

* [[Google Classroom Sync Service|Google-Classroom-Sync-Service]] — Ingestion pipeline for Google coursework.
* [[DUTIC Moodle Extraction Service|DUTIC-Moodle-Extraction-Service]] — Moodle calendar and assignment extractor.
* [[Class Schedules and Campus Logistics|Class-Schedules-and-Campus-Logistics]] — Class schedule and room navigation.
* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — Web server architecture and caching strategy.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Verification runbooks and CI pipeline rules.
