# Database Structure and Entity Models

## Table of Contents
* [Data Architecture and Modeling Philosophy](#data-architecture-and-modeling-philosophy)
* [Entity-Relationship Diagram](#entity-relationship-diagram)
* [Core SQLAlchemy 2.0 Entity Models](#core-sqlalchemy-20-entity-models)
  * [User and UserProfile Entities](#user-and-userprofile-entities)
  * [ClassroomCourse and ClassroomAssignment Entities](#classroomcourse-and-classroomassignment-entities)
  * [Student Helpdesk Ticket Entity](#student-helpdesk-ticket-entity)
* [Deduplication and Integrity Constraints](#deduplication-and-integrity-constraints)
* [Layered Architecture: Storage Tier Separation](#layered-architecture-storage-tier-separation)
* [Transaction Lifecycle and Idempotent Upsert Flow](#transaction-lifecycle-and-idempotent-upsert-flow)
* [Database Schema and Column Reference](#database-schema-and-column-reference)
* [Actionable Testing and Migration Runbooks](#actionable-testing-and-migration-runbooks)
* [Related Architecture Documentation](#related-architecture-documentation)

---

## Data Architecture and Modeling Philosophy

CampusUNSA utilizes PostgreSQL 16 as its primary relational datastore, combined with SQLAlchemy 2.0 typed declarative models. The database architecture is designed around several strict principles:
1. **Relational ACID Consistency:** Critical student identities, academic records, and secretarial tickets require absolute transactional integrity and foreign key enforcement.
2. **Strict Identity Isolation:** Institutional student accounts are keyed to unique `@unsa.edu.pe` email addresses, validated cryptographically against Google OAuth public keys.
3. **Idempotent Ingestion & Deduplication:** Coursework synchronized repeatedly from Google Classroom and DUTIC Moodle utilizes composite uniqueness constraints to prevent duplicate assignment records.
4. **Explicit Migration Versioning:** All schema transformations are tracked and versioned using Alembic migration scripts with safe table inclusion filters.

> [!IMPORTANT]
> Alembic migrations must always use the `include_object` filter in `env.py` to prevent accidental drops or modifications of unrelated database objects. All foreign keys must specify explicit `ondelete` cascading behaviors to prevent orphaned records.

---

## Entity-Relationship Diagram

The following entity-relationship diagram documents the schema structure, cardinality, foreign key links, and composite keys across the CampusUNSA database:

```mermaid
erDiagram
    USERS ||--|| USER_PROFILES : "1-to-1 profile"
    USERS ||--o{ USER_COURSE_ENROLLMENTS : "selects A-F groups"
    USERS ||--o{ USER_EXTERNAL_COURSES : "follows sources"
    USERS ||--o{ CLASSROOM_ASSIGNMENTS : "tracks completion"
    USERS ||--o{ TICKETS : "files as student"
    USERS ||--o{ TICKETS : "assigned as secretary"
    COURSE_CATALOG ||--o{ COURSE_EXTERNAL_SOURCES : "links external spaces"
    COURSE_CATALOG ||--o{ USER_COURSE_ENROLLMENTS : "enrolled catalog"
    COURSE_CATALOG ||--o{ COURSE_SCHEDULE_BLOCKS : "shared group timetable"
    COURSE_EXTERNAL_SOURCES ||--o{ USER_EXTERNAL_COURSES : "membership"
    COURSE_EXTERNAL_SOURCES ||--o{ CLASSROOM_ASSIGNMENTS : "ingests coursework"

    USERS {
        uuid id PK
        string email UK
        string cui UK
        string role
        string password_hash
        text google_refresh_token
        text moodle_calendar_url
        int inferred_curriculum_year
        boolean is_active
        string google_classroom_sync_status
        string moodle_calendar_sync_status
    }

    USER_PROFILES {
        uuid id PK
        uuid user_id FK
        string full_name
        string faculty
        string school
        string campus
        string avatar_url
    }

    COURSE_CATALOG {
        string code PK
        string name
        string normalized_name
        int curriculum_year
        int semester
        string component_types
    }

    COURSE_EXTERNAL_SOURCES {
        uuid id PK
        string origin
        string external_course_id
        string raw_name
        string course_code FK
        string component_type
        string mapping_status
    }

    USER_COURSE_ENROLLMENTS {
        uuid id PK
        uuid user_id FK
        string course_code FK
        string theory_group
        string lab_group
    }

    COURSE_SCHEDULE_BLOCKS {
        uuid id PK
        string course_code FK
        string term
        string component_type
        string group_code
        int day_of_week
        string start_time
        string end_time
        string room
    }

    CLASSROOM_ASSIGNMENTS {
        uuid id PK
        uuid user_id FK
        uuid external_source_id FK
        string classroom_assignment_id
        string title
        datetime due_date
        string state
        string origin
        boolean is_completed
    }

    TICKETS {
        uuid id PK
        string tracking_code UK
        uuid student_id FK
        uuid assigned_secretary_id FK
        string category
        string subject
        string status
        datetime created_at
        datetime resolved_at
    }
```

---

## Core SQLAlchemy 2.0 Entity Models

All models inherit from `app.core.database.Base` and leverage SQLAlchemy 2.0 `Mapped[...]` type annotations and `mapped_column(...)`.

### User and UserProfile Entities
Located in `backend/app/models/user.py`:
* **`User` Entity:** Serves as the central security and identity root for the entire platform. Tracks institutional email, student ID (CUI), role (`student`, `secretary`, `admin`), phone binding for WhatsApp OTP, and academic sync status.
* **`UserProfile` Entity:** Extends `User` via a strict 1-to-1 relationship with `uselist=False` and `cascade="all, delete-orphan"`. Stores university metadata including student full name, faculty, school, campus location, and avatar image URI.

### Unified Curriculum, External Sources & Schedule Entities
Located in `backend/app/models/classroom.py`:
* **`CourseCatalog` (`course_catalog`):** Seeded with 158 official UNSA Sistemas courses (71 from the 2017 study plan + 87 from the 2025 study plan) keyed by 7-digit official `code`.
* **`CourseExternalSource` (`course_external_sources`):** Shared platform course spaces (`origin` in `classroom`/`moodle`, unique on `(origin, external_course_id)`) linked to `course_catalog.code` (`LINKED`) or awaiting student resolution (`PENDING_LINK`).
* **`UserCourseEnrollment` (`user_course_enrollments`) & `UserExternalCourse` (`user_external_courses`):** Per-student enrollments holding personal `theory_group` and `lab_group` selections (`A-F`) cleanly isolated from shared external source mappings.
* **`CourseScheduleBlock` (`course_schedule_blocks`):** Shared collaborative timetable blocks keyed by `(course_code, term, component_type, group_code)` supporting `TEORIA`/`LABORATORIO` and multiple weekly sessions (`day_of_week` 1..7, `start_time`, `end_time`, `room`).
* **`ClassroomAssignment` (`classroom_assignments`):** Coursework assignments linked to `external_source_id`, deduplicated per `(user_id, classroom_assignment_id)`, tracking completion via `is_completed` (`d5e6f7a8b9c0`).

### Student Helpdesk Ticket Entity
Located in `backend/app/models/ticket.py`:
* **`Ticket` Entity:** Represents administrative support procedures, tuition requests, and document petitions. Enforces a SQL check constraint `ck_tickets_status` (`status IN ('OPEN', 'IN_REVIEW', 'RESOLVED', 'CLOSED')`) and a composite index `ix_tickets_status_created_at` on `(status, created_at)` for high-throughput secretarial queue triage.

---

## Deduplication and Integrity Constraints

To guarantee idempotent synchronization from external webhooks and periodic ingestion workers, the storage layer implements declarative constraints:

```python
# Composite Unique Constraints in Classroom Models
__table_args__ = (
    UniqueConstraint(
        "user_id",
        "classroom_course_id",
        name="uq_user_classroom_course",
    ),
    Index("idx_classroom_courses_user_id", "user_id"),
)
```

When new coursework is ingested from Google Classroom API or DUTIC Moodle webhooks:
1. The service layer initiates a scoped database session.
2. PostgreSQL evaluates the incoming record against `(user_id, classroom_assignment_id)`.
3. If an existing record matches, the transaction executes an `UPDATE` on mutable fields (`title`, `description`, `due_date`, `state`).
4. If no matching record exists, an `INSERT` executes cleanly without raising primary key collisions.

---

## Layered Architecture: Storage Tier Separation

Under the Oppia web server layered architecture pattern:
* **Controller Layer (`app/api/v1/`):** Receives HTTP requests and delegates immediately to services with injected `Session` dependencies.
* **Domain Service Layer (`app/services/`):** Manages entity transformations, business rules, and transaction boundaries.
* **Storage and Persistence Layer (`app/models/`):** Encapsulates relational schema definitions, constraints, and relationships. It contains zero business logic.

---

## Transaction Lifecycle and Idempotent Upsert Flow

The sequence diagram below models an idempotent database upsert transaction during Google Classroom coursework ingestion:

```mermaid
sequenceDiagram
    autonumber
    actor Worker as Sync Worker / API Service
    participant Service as ClassroomSyncService
    participant Session as SQLAlchemy Session (get_db)
    participant Model as ClassroomAssignment Model
    participant Postgres as PostgreSQL 16 Engine

    Worker->>Service: sync_assignments(user_id, raw_coursework)
    Service->>Session: begin_nested() / start transaction
    loop For Each Assignment in Raw Payload
        Service->>Model: Instantiate / map ClassroomAssignment
        Service->>Session: merge(assignment) OR insert with ON CONFLICT
        Session->>Postgres: SELECT / INSERT ... ON CONFLICT (user_id, classroom_assignment_id)
        alt Conflict Found
            Postgres-->>Session: Execute UPDATE SET title, due_date, updated_at
        else No Conflict
            Postgres-->>Session: Execute INSERT INTO classroom_assignments
        end
    end
    Service->>Session: commit()
    Session->>Postgres: COMMIT TRANSACTION
    Postgres-->>Session: Transaction committed successfully
    Service-->>Worker: Return PersistedCourseworkSummary(synced=8, updated=1)
```

---

## Database Schema and Column Reference

| Table Name | Column Name | PostgreSQL Type | Nullable | Constraints & Indices | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `users` | `id` | UUID | No | Primary Key, Indexed | Unique system identifier for student or staff |
| `users` | `email` | VARCHAR(255) | No | Unique, Indexed | Institutional `@unsa.edu.pe` email address |
| `users` | `password_hash` | VARCHAR(255) | Yes | Nullable | Salted PBKDF2 password hash for email login (`e7f8a9b0c1d2`) |
| `users` | `google_refresh_token` | TEXT | Yes | Nullable | Fernet-encrypted OAuth refresh token (`f87191643012`) |
| `users` | `moodle_calendar_url` | TEXT | Yes | Nullable | Fernet-encrypted Moodle iCal export URL (`f33782ec2f36`) |
| `users` | `inferred_curriculum_year` | INTEGER | Yes | Nullable | Student inferred UNSA plan (`2017` or `2025`, `a1b2c3d4e5f6`) |
| `course_catalog` | `code` | VARCHAR(20) | No | Primary Key | Official 7-digit UNSA curriculum course code |
| `course_external_sources` | `origin`, `external_course_id` | VARCHAR | No | Unique(`origin`, `external_course_id`) | Shared Classroom/Moodle space linked to catalog |
| `user_course_enrollments` | `user_id`, `course_code` | UUID, VARCHAR(20) | No | Unique(`user_id`, `course_code`) | Per-student `theory_group` and `lab_group` (`A-F`) |
| `course_schedule_blocks` | `course_code`, `term`, `component_type`, `group_code` | VARCHAR, INT | No | FK(`course_catalog.code`), Indexed | Shared weekly class sessions and classrooms (`b2c3d4e5f6a7`) |
| `classroom_assignments` | `classroom_assignment_id` | VARCHAR(100) | No | UniqueConstraint(`user_id`, `classroom_assignment_id`) | External coursework ID for idempotent upsert |
| `classroom_assignments` | `is_completed` | BOOLEAN | No | Default: false | Student task completion toggle (`d5e6f7a8b9c0`) |
| `classroom_assignments` | `due_date` | TIMESTAMPTZ | Yes | Indexed (`idx_classroom_assignments_due_date`) | Assignment deadline in UTC |
| `tickets` | `tracking_code` | VARCHAR(32) | No | Unique, Indexed | Public alphanumeric ticket identifier |
| `tickets` | `status` | VARCHAR(20) | No | CheckConstraint, Indexed | Lifecycle status (`OPEN`, `IN_REVIEW`, `RESOLVED`, `CLOSED`) |

---

## Actionable Testing and Migration Runbooks

To verify database models, integrity constraints, and migrations against a live containerized PostgreSQL database:

```bash
# 1. Apply pending database migrations to latest revision
docker compose exec backend alembic upgrade head

# 2. Generate a new migration revision based on model changes
docker compose exec backend alembic revision --autogenerate -m "add_academic_indices"

# 3. Check current Alembic migration revision
docker compose exec backend alembic current

# 4. Run Pytest database model and transaction test suite
docker compose exec backend python -m pytest tests/test_models.py tests/test_database.py -v --cov=app/models

# 5. Connect directly to PostgreSQL container for interactive SQL verification
docker compose exec postgres psql -U campusunsa_user -d campusunsa_db -c "\dt"

# 6. Verify table indices and unique constraints via psql
docker compose exec postgres psql -U campusunsa_user -d campusunsa_db -c "\d classroom_assignments"
```

---

## Related Architecture Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] - Complete system context and container topology.
* [[Layered Architecture and Web Server Anatomy|Layered-Architecture-and-Web-Server-Anatomy]] - Presentation, Service, and Storage layer separation.
* [[Offline Resilience and IndexedDB|Offline-Resilience-and-IndexedDB]] - Client-side IndexedDB mirroring and offline persistence.
* [[Google Classroom Sync Service|Google-Classroom-Sync-Service]] - Ingestion pipeline for courses and coursework.
* [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]] - Helpdesk ticket data models and triage state machines.
* [[Backend Tests Guide|Backend-Tests-Guide]] - Pytest suites and database fixtures.
