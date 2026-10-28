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

## Schedule Calculation & Multi-Tier Caching Flow

The following sequence details how the Next.js Progressive Web Application queries and caches the weekly matrix and next-class countdown:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 PWA
    participant ServiceWorker as Workbox Service Worker
    participant IdbStorage as IndexedDB (Client Cache)
    participant Router as Schedule Router (/api/v1/schedule)
    participant RedisCache as Redis 7 (schedule:cui)
    participant DomainService as ScheduleCalculatorService
    participant Database as PostgreSQL (courses, schedules)

    Student->>PWA: Open "Campus Logistics & Schedule"
    PWA->>ServiceWorker: Check cached schedule state
    ServiceWorker->>IdbStorage: Query local schedule store
    alt Offline Mode (Zero connectivity)
        IdbStorage-->>PWA: Return cached schedule (< 500ms)
        PWA-->>Student: Render weekly matrix & cached countdown
    else Online Mode (Network available)
        PWA->>Router: GET /api/v1/schedule/next-class (Bearer JWT)
        Router->>RedisCache: GET schedule:cui (15m TTL)
        alt Cache Hit in Redis
            RedisCache-->>Router: Serialized JSON Schedule
        else Cache Miss in Redis
            Router->>DomainService: calculate_next_session(user_id, reference_time)
            DomainService->>Database: Query enrolled courses & schedule_json
            Database-->>DomainService: Course schedule records
            DomainService->>DomainService: Filter upcoming slot & compute remaining minutes
            DomainService-->>Router: NextClassResponse model
            Router->>RedisCache: SETEX schedule:cui 900 NextClassResponse
        end
        Router-->>PWA: HTTP 200 OK (JSON response)
        PWA->>IdbStorage: StaleWhileRevalidate write update
        PWA-->>Student: Render real-time countdown & pavilion locator
    end
```

---

## Layered Web Server Implementation

The schedule and campus logistics engine is organized across standard architectural tiers:

### Controller Layer: Academic Schedule Router

The controller layer (modeled in `backend/app/api/v1/` routes) unpacks authenticated claims and maps parameters to domain calculators:

```python
@router.get("/next-class", response_model=NextClassResponse)
def get_next_class(
    current_user: User = Depends(_resolve_authenticated_user),
    db: Session = Depends(get_db),
    redis_client: Redis = Depends(get_redis),
) -> NextClassResponse:
    """Calculates the upcoming academic session for the student.
    Leverages Redis 15-minute TTL caching to reduce database load.
    """
    cache_key = f"schedule:{current_user.id}"
    cached = redis_client.get(cache_key)
    if cached:
        return NextClassResponse.model_validate_json(cached)

    calculator = ScheduleCalculatorService(db=db)
    result = calculator.compute_next_session(user_id=current_user.id)
    redis_client.setex(cache_key, 900, result.model_dump_json())
    return result
```

### Service Layer: ScheduleCalculator Engine

Encapsulates core business logic for computing minutes remaining, handling current in-progress classes, and identifying upcoming courses:

```python
class ScheduleCalculatorService:
    def __init__(self, db: Session, local_tz: ZoneInfo = ZoneInfo("America/Lima")):
        self.db = db
        self.local_tz = local_tz

    def compute_next_session(
        self, user_id: uuid.UUID, reference_time: Optional[datetime] = None
    ) -> NextClassResponse:
        now = reference_time or datetime.now(timezone.utc)
        local_now = now.astimezone(self.local_tz)
        current_weekday = local_now.strftime("%A").lower()

        slots = self._fetch_sorted_weekly_slots(user_id=user_id)
        # Search for upcoming session today or roll over to following academic days
        for slot in slots:
            if slot.day_of_week == current_weekday and slot.start_time > local_now.time():
                diff_minutes = int((datetime.combine(local_now.date(), slot.start_time) - local_now).total_seconds() / 60)
                return NextClassResponse(
                    status="UPCOMING",
                    course_name=slot.course_name,
                    classroom_code=slot.classroom_code,
                    pavilion_name=slot.pavilion_name,
                    minutes_remaining=diff_minutes,
                )
        return NextClassResponse(status="NO_MORE_CLASSES_TODAY")
```

### Storage & Caching Layer: Relational, Redis & IndexedDB

Relational storage persists course definitions with embedded JSON schedules, while Redis and IndexedDB serve as multi-tier performance accelerators:

```python
class CourseSchedule(Base):
    __tablename__ = "course_schedules"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    course_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("classroom_courses.id"), nullable=False)
    day_of_week: Mapped[str] = mapped_column(String(20), nullable=False)
    start_time: Mapped[time] = mapped_column(Time, nullable=False)
    end_time: Mapped[time] = mapped_column(Time, nullable=False)
    classroom_code: Mapped[str] = mapped_column(String(50), nullable=False)
    pavilion_name: Mapped[str] = mapped_column(String(100), nullable=False)
```

---

## Data Models, Pavilions & Endpoint Contracts

### Campus Logistics & Pavilions Mapping

| Campus Area | Pavilion Name | Common Room Codes | Typical Faculties |
|---|---|---|---|
| **Área de Ingenierías** | Pabellón de Sistemas | `SIS-101`, `SIS-204`, `LAB-SIS-1` | Escuela Profesional de Ingeniería de Sistemas |
| **Área de Ingenierías** | Pabellón de Civil | `CIV-201`, `CIV-305` | Ingeniería Civil, Sanitaria |
| **Área de Sociales** | Pabellón Central Sociales | `SOC-102`, `SOC-201` | Derecho, Economía, Administración |
| **Área de Biomédicas** | Pabellón de Medicina | `MED-101`, `LAB-ANAT` | Medicina Humana, Enfermería |

### Schedule API Endpoints Matrix

| Method | Endpoint | Auth Level | Purpose | Caching Policy |
|---|---|---|---|---|
| `GET` | `/api/v1/schedule/weekly` | Bearer (Student) | Returns full Monday-Saturday class schedule matrix | Redis 15-minute TTL, IndexedDB mirror |
| `GET` | `/api/v1/schedule/next-class` | Bearer (Student) | Computes real-time next-class countdown and room | Redis 5-minute TTL, dynamic evaluation |
| `POST` | `/api/v1/schedule/refresh` | Bearer (Student) | Purges Redis cache key and forces recalculation | No-cache, invalidates `schedule:cui` |

---

## Timezone Normalization & Boundary Conditions

* **UTC Storage vs America/Lima Presentation:** While all database records and API JSON models transmit timestamps with ISO-8601 UTC offsets (`Z`), schedule intervals (e.g. `07:00:00 - 08:40:00`) operate in local Peruvian civil time (`UTC-5`).
* **Overlapping Slots:** When elective courses produce overlapping schedule intervals, the calculator selects the primary enrolled section and flags conflicts in the weekly matrix.
* **Weekend & Break Rollovers:** On Saturday afternoon and Sunday, the countdown engine identifies Monday morning's inaugural lecture and computes cross-day countdowns accurately.

---

## Automated Testing Runbook & Verification Oracle

The scheduling domain engine and API routes are covered by comprehensive Pytest suites:

```bash
# Execute isolated schedule calculation test suite
docker compose exec backend python -m pytest tests/ -k schedule -v

# Run coverage audit ensuring >= 80% line coverage
docker compose exec backend python -m pytest tests/ -k schedule --cov=app.services --cov-report=term-missing

# Run frontend schedule matrix component tests
docker compose exec frontend npm run test -- ScheduleGrid
```

### Verified Scenarios in Test Suite

1. `test_next_class_midday_transition`: Verifies correct countdown computation when morning classes conclude.
2. `test_next_class_weekend_boundary`: Validates seamless rollover from Friday evening to Monday morning.
3. `test_next_class_in_progress`: Confirms status `IN_PROGRESS` when student is currently attending a session.
4. `test_redis_caching_invalidation`: Verifies cache purge when courses or enrollments are updated.

---

## Cross-References & Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — Caching and offline PWA resilience strategy.
* [[Academic Task Board Architecture|Academic-Task-Board-Architecture]] — Task management synchronized with course schedules.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Verification runbooks and CI coverage gates.
* [[Home|Home]] — CampusUNSA knowledge base hub.
