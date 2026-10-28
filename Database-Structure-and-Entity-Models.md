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
    USERS ||--o{ CLASSROOM_COURSES : "enrolled courses"
    USERS ||--o{ CLASSROOM_ASSIGNMENTS : "assigned coursework"
    CLASSROOM_COURSES ||--o{ CLASSROOM_ASSIGNMENTS : "contains"
    USERS ||--o{ TICKETS : "files as student"
    USERS ||--o{ TICKETS : "assigned as secretary"

    USERS {
        uuid id PK
        string email UK
        string cui UK
        string role
        string phone_number UK
        boolean is_active
        string classroom_sync_status
        datetime last_classroom_sync_at
        datetime created_at
        datetime updated_at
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

    CLASSROOM_COURSES {
        uuid id PK
        uuid user_id FK
        string classroom_course_id
        string name
        string section
        string alternate_link
        datetime created_at
        datetime updated_at
    }

    CLASSROOM_ASSIGNMENTS {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        string classroom_assignment_id
        string title
        text description
        datetime due_date
        float max_points
        string state
        string alternate_link
        string origin
        datetime created_at
        datetime updated_at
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

### ClassroomCourse and ClassroomAssignment Entities
Located in `backend/app/models/classroom.py`:
* **`ClassroomCourse` Entity:** Represents an academic course section enrolled by a student. Deduplicated using the composite unique constraint `uq_user_classroom_course` on `(user_id, classroom_course_id)`.
* **`ClassroomAssignment` Entity:** Represents coursework, homework, lab reports, or exams pulled from Google Classroom or DUTIC Moodle. Enforces the composite unique constraint `uq_user_classroom_assignment` on `(user_id, classroom_assignment_id)`. Includes dedicated B-tree indexes on `due_date` to accelerate chronological schedule queries.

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
| `users` | `cui` | VARCHAR(20) | Yes | Unique, Indexed | UNSA University Student Code (CUI) |
| `users` | `role` | VARCHAR(50) | No | Default: 'student' | System role (`student`, `secretary`, `admin`) |
| `users` | `classroom_sync_status` | VARCHAR(50) | No | Default: 'NOT_SYNCED' | Sync lifecycle status (`NOT_SYNCED`, `SYNCED`, `ERROR`) |
| `user_profiles` | `user_id` | UUID | No | FK(`users.id`), Unique, Indexed | 1-to-1 foreign key with cascading delete |
| `user_profiles` | `full_name` | VARCHAR(255) | No | None | Student or secretary formal full name |
| `classroom_courses` | `classroom_course_id` | VARCHAR(100) | No | UniqueConstraint(`user_id`, `classroom_course_id`) | External course identifier from Google Classroom |
| `classroom_assignments` | `classroom_assignment_id` | VARCHAR(100) | No | UniqueConstraint(`user_id`, `classroom_assignment_id`) | External coursework ID for idempotent upsert |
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
