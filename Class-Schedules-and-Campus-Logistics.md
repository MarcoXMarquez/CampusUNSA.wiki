# Class Schedules and Campus Logistics Architecture

## Table of Contents
* [Overview & Campus Logistics Context](#overview--campus-logistics-context)
* [Schedule Calculation & Multi-Tier Caching Flow](#schedule-calculation--multi-tier-caching-flow)
* [Layered Web Server Implementation](#layered-web-server-implementation)
  * [Controller Layer: Academic Schedule Router](#controller-layer-academic-schedule-router)
  * [Service Layer: ScheduleCalculator Engine](#service-layer-schedulecalculator-engine)
  * [Storage & Caching Layer: Relational, Redis & IndexedDB](#storage--caching-layer-relational-redis--indexeddb)
* [Data Models, Pavilions & Endpoint Contracts](#data-models-pavilions--endpoint-contracts)
* [Timezone Normalization & Boundary Conditions](#timezone-normalization--boundary-conditions)
* [Automated Testing Runbook & Verification Oracle](#automated-testing-runbook--verification-oracle)
* [Cross-References & Related Documentation](#cross-references--related-documentation)

---

## Overview & Campus Logistics Context

A critical pain point for students at Universidad Nacional de San Agustín de Arequipa (UNSA) is navigating complex weekly schedules across geographically dispersed university campuses: *Área de Ingenierías*, *Área de Sociales*, and *Área de Biomédicas*. Thick pavilion construction materials frequently attenuate or completely block cellular mobile reception, causing conventional cloud-dependent schedule applications to stall.

CampusUNSA resolves this challenge through an offline-resilient class schedule engine paired with a real-time "Next Class" countdown calculator. Adhering to Oppia-grade modular architecture, the system combines server-side dynamic calculation with multi-tier caching (Redis 7 at the server edge and IndexedDB in the client PWA Service Worker) to deliver class details, room codes, and pavilion locations in under 500 ms under zero-connectivity conditions.

> [!IMPORTANT]
> All scheduling computations execute using timezone-aware representations anchored to the institutional timezone `America/Lima` (UTC-5). Server calculations convert stored ISO-8601 UTC timestamps into localized academic blocks to ensure correct countdown transitions during midday breaks and weekend boundaries.

---

## Schedule Calculation & Shared Persistence Flow

`HorarioView.tsx` (Stitch screen `8f97c6827b2340879e45669f1eaa5cbb`) replaces the placeholder calendar tab inside `MainNavigation.tsx`, keeping the 5-tab bottom bar (`Tareas`, `Horario`, `+`, `Hugo`, `Ajustes`) and activating dark OLED bottom bar chrome (`useDarkBottomBar`). The diagram below documents how shared section schedules flow between PostgreSQL and the client PWA:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 PWA (HorarioView)
    participant Router as Courses Router (/api/v1/courses)
    participant Repo as AcademicSyncRepository
    participant Database as PostgreSQL (course_schedule_blocks)

    Student->>PWA: Open "Horario" tab
    PWA->>Router: GET /api/v1/courses/enrolled & GET /api/v1/courses/assignments
    Router->>Repo: list_courses(user_id) & load matching CourseScheduleBlock rows
    Database-->>Repo: Shared blocks keyed by (course_code, term, component_type, group_code)
    Repo-->>Router: AcademicCourseResponse[] with schedule_blocks
    Router-->>PWA: HTTP 200 OK (courses + schedule_blocks + submission counts)
    PWA->>PWA: Evaluate "Siguiente" hero card in America/Lima (UTC-5)
    PWA-->>Student: Render next session countdown, weekly blocks, and pending counters

    Student->>PWA: Edit blocks or switch group (A-F)
    PWA->>Router: PUT /api/v1/courses/enrolled/{course_code}/schedule
    Router->>Repo: Update user_course_enrollments & dirty-checked course_schedule_blocks
    Repo->>Database: Commit collaborative group timetable
    Database-->>Router: Return updated AcademicCourseResponse
    Router-->>PWA: HTTP 200 OK (shared across classmates in same group)
```

---

## Layered Web Server Implementation

The shared schedule subsystem is organized across FastAPI controllers, repository batching, and SQLAlchemy 2.0 relational storage:

### Controller Layer: Courses & Schedule Endpoints

Exposed in `backend/app/api/v1/courses.py`, authenticated endpoints retrieve and atomically update schedule blocks per `(course_code, term, component_type, group_code)`:

```python
@router.get("/enrolled/{course_code}/schedule", response_model=List[CourseScheduleBlockResponse])
def get_enrolled_course_schedule(
    course_code: str,
    theory_group: Optional[str] = None,
    lab_group: Optional[str] = None,
    current_user: User = Depends(_resolve_authenticated_user),
    db: Session = Depends(get_db),
) -> List[CourseScheduleBlockResponse]:
    """Lists shared schedule blocks for a catalog course and optional A-F groups."""
    repo = AcademicSyncRepository(db)
    return repo.list_course_schedule_blocks(
        user_id=current_user.id,
        course_code=course_code,
        theory_group=theory_group,
        lab_group=lab_group,
    )
```

### Service Layer: ScheduleCalculator & Timezone Evaluation

Both backend (`backend/app/services/schedule_calculator.py`) and frontend (`frontend/src/lib/schedule-calculator.ts`) implement pure `ScheduleCalculator` logic anchored to `America/Lima` (UTC-5) across matching `theory_group` and `lab_group` (`A-F`) blocks:
* **`IN_PROGRESS`:** Selects active sessions (`start_time <= now < end_time`), breaking overlapping conflicts deterministically by earliest `end_time`, and transitions immediately at consecutive boundaries (e.g., `10:20` end to `10:20` start).
* **`UPCOMING_TODAY`:** Displays remaining countdown minutes (`"Próxima clase en X min"` in `HoyView.tsx` and `"Siguiente · en X min"` in `HorarioView.tsx`) alongside `room` and optional `pavilion`.
* **`NEXT_DAY`:** Rolls forward after the final class of the day (`isTomorrow` -> `"Mañana HH:MM"`, or cross-weekend `"Lun HH:MM"`).
* **Dashboard & Weekly Surfaces:** `HoyView.tsx` renders a compact tappable widget below the provider segmented filter (hidden when no blocks exist) that jumps directly to `HorarioView.tsx`, where students can switch between the default `Por curso` Stitch layout and the `Semana` day-by-day matrix.

### Storage Layer: Shared Group CourseScheduleBlock Schema

Defined in `backend/app/models/classroom.py` (Alembic revisions `b2c3d4e5f6a7` and `c4d5e6f7a8b9`), schedule blocks are shared collaboratively among all students enrolled in the same `(course_code, term, component_type, group_code)`:

```python
class CourseScheduleBlock(Base):
    __tablename__ = "course_schedule_blocks"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    course_code: Mapped[str] = mapped_column(ForeignKey("course_catalog.code", ondelete="CASCADE"), nullable=False)
    term: Mapped[str] = mapped_column(String(20), default="2026B", nullable=False)
    component_type: Mapped[str] = mapped_column(String(20), nullable=False)  # TEORIA | LABORATORIO
    group_code: Mapped[str] = mapped_column(String(5), nullable=False)       # A..F
    day_of_week: Mapped[int] = mapped_column(Integer, nullable=False)        # 1=Mon .. 7=Sun
    start_time: Mapped[str] = mapped_column(String(5), nullable=False)       # HH:MM
    end_time: Mapped[str] = mapped_column(String(5), nullable=False)         # HH:MM
    room: Mapped[Optional[str]] = mapped_column(String(120), nullable=True)
    pavilion: Mapped[Optional[str]] = mapped_column(String(120), nullable=True)
```

---

## Data Models, Pavilions & Endpoint Contracts

### Campus Logistics & Schedule Visual Spec

* **Stitch Palette (`8f97c6827b2340879e45669f1eaa5cbb`):** Pure `#000000` canvas background, `#1b080b` hero surface with `#3e1117` crimson hairline border, `#f26c6d` status accents, discrete `Por curso | Semana` toggle, monospace aligned session rows (`Lun 08:40–10:20 · Aula 204 · Pabellón Matilde Pérez`), and submission counters (`X/Y entregas · Z pendiente(s)` in `#f87171` when pending `Z > 0`).
* **`PENDING_LINK` Management:** Unmatched external Classroom/Moodle spaces render in a compact section below `MIS CURSOS`, letting students pick the catalog course, component, and group via `POST /api/v1/courses/sources/{source_id}/link`.

| Method | Endpoint | Auth Level | Purpose | Persistence Scope |
|---|---|---|---|---|
| `GET` | `/api/v1/courses/enrolled` | Bearer | Returns enrolled courses with batch-loaded `schedule_blocks` | PostgreSQL shared by section |
| `GET` | `/api/v1/courses/enrolled/{course_code}/schedule` | Bearer | Previews blocks for candidate `theory_group` / `lab_group` (`A-F`) | Read-only query |
| `PUT` | `/api/v1/courses/enrolled/{course_code}/schedule` | Bearer | Saves student `A-F` groups and dirty-checked shared weekly blocks (`room` & `pavilion`) | Atomic transaction |
| `PATCH` | `/api/v1/courses/enrolled/{course_code}/groups` | Bearer | Updates personal `theory_group` / `lab_group` (`A-F`) | Per-student enrollment |
| `GET` | `/api/v1/courses/schedule/next-class` | Bearer | Computes active or upcoming `NextClassResponse` in `America/Lima` | Computed / stateless |
| `GET` | `/api/v1/courses/schedule/weekly` | Bearer | Returns sorted 7-day `WeeklyScheduleResponse` matrix + countdown | Computed / stateless |

---

## Timezone Normalization & Boundary Conditions

* **UTC Storage vs America/Lima Presentation:** While all database records and API JSON models transmit timestamps with ISO-8601 UTC offsets (`Z`), schedule intervals (e.g. `07:00:00 - 08:40:00`) operate in local Peruvian civil time (`UTC-5`).
* **Overlapping Slots:** When elective courses produce overlapping schedule intervals, the calculator selects the primary enrolled section and flags conflicts in the weekly matrix.
* **Weekend & Break Rollovers:** On Saturday afternoon and Sunday, the countdown engine identifies Monday morning's inaugural lecture and computes cross-day countdowns accurately.

---

## Automated Testing Runbook & Verification Oracle

The scheduling domain engine and API routes are covered by comprehensive Pytest suites:

```bash
# Execute backend schedule & calculator suites
docker compose exec backend python -m pytest tests/test_course_schedule.py tests/test_schedule_calculator.py -v

# Execute frontend schedule calculator, HoyView, and HorarioView tests (Vitest)
docker compose exec frontend npx vitest run src/lib/__tests__/schedule-calculator.test.ts src/components/HoyView.test.tsx src/components/HorarioView.test.tsx
```

### Verified Scenarios in Test Suite

1. `test_enrolled_courses_include_empty_schedule_blocks_by_default`: Confirms default empty schedule list before blocks are configured.
2. `test_put_course_schedule_persists_multiple_sessions_updates_and_deletes`: Verifies multi-session (`Lun`/`Mie`) persistence, updates, and clean removal via `PUT /api/v1/courses/enrolled/{course_code}/schedule`.
3. `test_schedule_blocks_are_shared_across_students_in_same_group`: Proves collaborative visibility between classmates in the same `(course_code, component_type, group_code)` while isolating other sections.
4. `test_schedule_calculator.py`: Validates `ScheduleCalculator` across empty blocks, `UPCOMING_TODAY`, midday UTC-to-Lima consecutive transitions, overlapping tie-breaking, `NEXT_DAY` (`is_tomorrow`), weekend wraps, optional `pavilion` persistence, and `/schedule/next-class` + `/schedule/weekly`.
5. `HorarioView.test.tsx`, `HoyView.test.tsx`, & `schedule-calculator.test.ts`: Verifies the 6 mandatory UI states, compact dashboard countdown widget, `Por curso | Semana` toggle, `pavilion` persistence, and 24-hour boundary cases.

---

## Cross-References & Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — Caching and offline PWA resilience strategy.
* [[Academic Task Board Architecture|Academic-Task-Board-Architecture]] — Task management synchronized with course schedules.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Verification runbooks and CI coverage gates.
* [[Home|Home]] — CampusUNSA knowledge base hub.
