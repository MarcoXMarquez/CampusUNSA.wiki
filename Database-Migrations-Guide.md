# Database Migrations Guide

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Layered Schema Architecture](#layered-schema-architecture)
* [Migration Lifecycle & Execution Flow](#migration-lifecycle--execution-flow)
* [Alembic Configuration & Safe Table Filtering](#alembic-configuration--safe-table-filtering)
* [Historical Revision Registry](#historical-revision-registry)
* [Actionable Migrations Runbook](#actionable-migrations-runbook)
* [Offline vs Online Migration Execution](#offline-vs-online-migration-execution)
* [Engineering Directives & Quality Safeguards](#engineering-directives--quality-safeguards)
* [Troubleshooting & Conflict Resolution](#troubleshooting--conflict-resolution)
* [Related Documentation](#related-documentation)

---

## Overview & Architectural Context

In CampusUNSA, database state transitions, relational constraints, and schema evolution are governed by **Alembic** and **SQLAlchemy 2.0**. As the single source of truth for persistence, PostgreSQL 16 stores academic structures, institutional user profiles, coursework deadlines, and administrative tickets.

To prevent drift between application code and relational schemas, all database schema modifications must be recorded as declarative, version-controlled migration scripts. Direct SQL schema mutations against development or production databases without accompanying Alembic revisions are strictly prohibited.

### Core Architectural Principles
1. **Model-First Declarative Schema:** SQLAlchemy models in `backend/app/models/` define the desired schema state. Alembic detects diffs against the live database to generate idempotent migration files.
2. **Safe External Table Filtering:** The Alembic environment enforces strict object filtering (`include_object`) to guarantee that tables managed by companion services (such as Evolution API) sharing the PostgreSQL instance are never modified or dropped.
3. **Reversible Schema Operations:** Every migration script must define symmetrical `upgrade()` and `downgrade()` routines to guarantee safe rollbacks during failed production deployments.

> [!IMPORTANT]
> Never manually execute `CREATE TABLE`, `ALTER TABLE`, or `DROP TABLE` in PostgreSQL. Always author changes via SQLAlchemy models and generate versioned Alembic revisions.

---

## Layered Schema Architecture

Database schema management interacts across all three layers of the CampusUNSA web server anatomy:

```mermaid
flowchart TD
    subgraph Tier1["1. Controller & Validation Schema Layer (Pydantic v2)"]
        direction TB
        T1["• Request / Response models in app/schemas/ (e.g., UserResponse, CourseRead)<br/>• Validates incoming JSON payloads before domain service execution"]
    end

    subgraph Tier2["2. Domain Service & Entity Mapping Layer (SQLAlchemy 2.0 ORM)"]
        direction TB
        T2["• Declarative ORM models in app/models/ (e.g., User, ClassroomCourse, Ticket)<br/>• Defines relationships, foreign keys, constraints, and cascade policies"]
    end

    subgraph Tier3["3. Storage & Migration Engine Layer (Alembic / PostgreSQL 16)"]
        direction TB
        T3["• Migration scripts in alembic/versions/ tracked in alembic_version table<br/>• Executes DDL transactions inside isolated transaction blocks"]
    end

    Tier1 --> Tier2
    Tier2 --> Tier3
```

---

## Migration Lifecycle & Execution Flow

The following sequence diagram illustrates the lifecycle of creating, inspecting, and applying a database migration in CampusUNSA:

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Engineer / Agent
    participant Models as SQLAlchemy Models (app/models/)
    participant Alembic as Alembic Engine
    participant Filter as include_object Filter
    participant DB as PostgreSQL 16
    participant Version as alembic_version Table

    Dev->>Models: Define new entity or column
    Dev->>Alembic: alembic revision --autogenerate -m "add_column"
    Alembic->>DB: Inspect live relational schema
    DB-->>Alembic: Return reflected database tables
    Alembic->>Filter: Filter reflected tables through include_object()
    Filter-->>Alembic: Exclude foreign microservice tables
    Alembic->>Dev: Generate new version script in alembic/versions/
    Note over Dev: Code review: verify upgrade() and downgrade()
    Dev->>Alembic: alembic upgrade head
    Alembic->>DB: Begin DDL transaction
    Alembic->>DB: Execute DDL statements (ALTER / CREATE)
    Alembic->>Version: Update revision hash in alembic_version
    Alembic->>DB: Commit transaction
    DB-->>Dev: Schema successfully updated to head
```

---

## Alembic Configuration & Safe Table Filtering

A critical safeguard in CampusUNSA is the `include_object` hook configured in `backend/alembic/env.py`. This ensures that Alembic only inspects and mutates tables explicitly declared in CampusUNSA SQLAlchemy metadata:

```python
from app.core.database import Base
import app.models  # Ensures all models are registered on Base.metadata

target_metadata = Base.metadata

def include_object(object, name, type_, reflected, compare_to):
    """
    Filter out tables not defined in our SQLAlchemy metadata to avoid
    touching external tables managed by companion microservices (e.g. Evolution API).
    """
    if type_ == "table" and reflected and name not in target_metadata.tables:
        return False
    return True
```

This prevents accidental deletion of tables created by the Evolution API gateway or other third-party services that share the same PostgreSQL database instance.

---

## Historical Revision Registry

The repository maintains an immutable history of database revisions in `backend/alembic/versions/`:

| Revision ID | Description / Purpose | Key Tables Created or Modified | Target Domain |
| :--- | :--- | :--- | :--- |
| `b8aa7a68c948` | `create_users_and_user_profiles_tables` | `users`, `user_profiles` | Authentication & Identity |
| `c3d4e5f6a7b8` | `add_staff_ticket_queue` | `tickets`, `ticket_comments` | Helpdesk & Secretary Queue |
| `3e11c2a5ecd6` | `create_classroom_courses_and_` | `classroom_courses`, `classroom_assignments` | Academic Sync & Classroom |
| `f87191643012` | `add_google_refresh_token_to_users` | `users.google_refresh_token`, Classroom sync columns | Google Classroom OAuth |
| `f33782ec2f36` | `add_moodle_calendar_url_to_users` | `users.moodle_calendar_url`, Moodle sync columns | DUTIC Moodle iCal |
| `d5e6f7a8b9c0` | `add_assignment_completion` | `classroom_assignments.is_completed` | Urgency Task Board |
| `e7f8a9b0c1d2` | `add_password_hash_to_users` | `users.password_hash` | Institutional Email Auth |
| `f9a0b1c2d3e4` | `add_origin_to_classroom_courses` | `classroom_courses.origin` | Multi-Origin Course Sync |
| `a1b2c3d4e5f6` | `unify_course_catalog_sources_and_enrollments` | `course_catalog`, `course_external_sources`, `user_course_enrollments`, `user_external_courses`, `users.inferred_curriculum_year` | Curriculum Unification |
| `b2c3d4e5f6a7` | `add_course_schedule_blocks` | `course_schedule_blocks` | Shared Section Schedules |

---

## Actionable Migrations Runbook

Execute all database migration operations inside the running backend container:

### 1. Generate an Autogenerated Migration
```bash
# Generate a new migration based on SQLAlchemy model changes
docker compose exec backend alembic revision --autogenerate -m "describe_change_in_english"
```

### 2. Apply Pending Migrations to Database Head
```bash
# Upgrade the database schema to the latest revision
docker compose exec backend alembic upgrade head
```

### 3. Check Current Migration Status
```bash
# Display the currently applied migration revision hash
docker compose exec backend alembic current
```

### 4. Inspect Complete Migration History
```bash
# Display chronological list of all revisions
docker compose exec backend alembic history --verbose
```

### 5. Rollback Single Migration Step
```bash
# Downgrade by one revision step (use with caution)
docker compose exec backend alembic downgrade -1
```

---

## Offline vs Online Migration Execution

Alembic supports two operational modes defined in `backend/alembic/env.py`:
1. **Online Mode (`run_migrations_online`):** Alembic connects directly to PostgreSQL via the connection URI (`settings.DATABASE_URL`), opens a transactional connection using `NullPool`, and applies DDL statements immediately. Used in development and automated CI containers.
2. **Offline Mode (`run_migrations_offline`):** Alembic generates raw SQL scripts without opening a live database socket, emitting statements with literal binds. Used in regulated enterprise production environments where database administrators must review SQL scripts prior to deployment.

```bash
# Generate offline SQL script from current state to head
docker compose exec backend alembic upgrade head --sql > migration_plan.sql
```

---

## Engineering Directives & Quality Safeguards

1. **Review Generated Scripts:** Autogenerated migrations are drafts. Always inspect the generated `alembic/versions/*.py` file to verify index names, column nullability, and foreign key cascades.
2. **Explicit Foreign Key Indexes:** Always ensure foreign key columns (such as `user_id`, `course_id`) have explicit database indexes to maintain query throughput under concurrent load.
3. **No Published Rewrites:** Once a migration has been committed to `main`, its file must never be amended, deleted, or re-hashed. Schema corrections must be introduced as new forward migrations.

> [!NOTE]
> All migration files must adhere to the Zero-Emoji rule and technical standard English naming conventions.

---

## Troubleshooting & Conflict Resolution

### 1. Multiple Heads Detected (`MultipleHeadException`)
* **Symptom:** `CommandError: Multiple head revisions are present for given argument 'head'`.
* **Root Cause:** Two feature branches authored separate migrations from the same base revision.
* **Resolution:** Merge the branches with Alembic:
  ```bash
  docker compose exec backend alembic merge heads -m "merge_conflicting_migration_heads"
  docker compose exec backend alembic upgrade head
  ```

### 2. Migration Hanging on Table Lock
* **Symptom:** `alembic upgrade head` blocks indefinitely.
* **Root Cause:** An open transaction or uncommitted connection holds an exclusive lock on the target table.
* **Resolution:** Terminate hanging queries in PostgreSQL:
  ```sql
  SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction';
  ```

---

## Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Docker Environment and Tooling|Docker-Environment-and-Tooling]]
* [[Production Deployment and Hardening|Production-Deployment-and-Hardening]]
* [[Backend Tests Guide|Backend-Tests-Guide]]
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]]
* [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]
* [[Home|Home]]
