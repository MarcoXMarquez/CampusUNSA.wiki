# Secretarial Helpdesk and Ticketing System

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Request & Ticket Lifecycle](#request--ticket-lifecycle)
* [Schemas & Models Reference](#schemas--models-reference)
* [Role-Based Access Control & Security Policies](#role-based-access-control--security-policies)
* [Testing & Quality Verification](#testing--quality-verification)
* [Operational Queue Management](#operational-queue-management)

---

## Overview & Architectural Context

The Secretarial Helpdesk and Ticketing subsystem provides a reliable, auditable human escalation mechanism for student administrative inquiries across Universidad Nacional de San Agustin de Arequipa (UNSA). Implemented to satisfy **REQ-19** and **US-13**, this system serves as the formal fallback layer when automated bot responses, FAQs, or the [[Administrative Procedures Guide|Administrative-Procedures-Guide]] cannot resolve complex bureaucratic discrepancies.

The module allows students to submit support tickets, assigns unique tracking identifiers, enforces role-based queue isolation, and enables departmental secretaries and administrators to review, assign, and resolve open cases.

* **Target Functional Domain:** Student Support, Escalation & Workflow Triage
* **Primary Source Files:**
  * Router / Controller: `backend/app/api/v1/tickets.py`
  * Relational Model: `backend/app/models/ticket.py`
  * Response Schemas: `backend/app/schemas/ticket.py`
  * Access Control: `backend/app/core/permissions.py`
* **Related Specifications:** [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]], [[Administrative Procedures Guide|Administrative-Procedures-Guide]], [[Auth and Institutional SSO|Auth-and-Institutional-SSO]]

> [!NOTE]
> Student privacy is strictly enforced at the database query layer. Regular students are prohibited from querying the global active queue endpoint (`/api/v1/tickets/all`). Unauthorized attempts return `HTTP 403 Forbidden`. A student can only view their own submitted tickets through individual tracking endpoints.

---

## Anatomy of the Service (Layered Architecture)

Following the standard CampusUNSA layered web server pattern, the ticketing subsystem isolates controller, service, and persistence concerns:

```mermaid
flowchart TD
    subgraph Tier1["1. Controller Layer (FastAPI APIRouter)"]
        direction TB
        T1["• Endpoint: GET /api/v1/tickets/all<br/>• RBAC Dependency: has_role(['secretary', 'admin'], READ_ALL_TICKETS)<br/>• Pagination validation (Query limit: 1-100, offset >= 0)<br/>• Serializes output to list[TicketResponse]"]
    end

    subgraph Tier2["2. Domain Service Layer (Triage & State Transition Engine)"]
        direction TB
        T2["• Unique 32-character tracking code generation (e.g. CUNSA-TICK-2026-...)<br/>• State transition validation (OPEN -> IN_REVIEW -> RESOLVED -> CLOSED)<br/>• Secretary workload distribution and reassignment rules<br/>• Notification dispatch via email and WhatsApp"]
    end

    subgraph Tier3["3. Storage Layer (PostgreSQL 16 & SQLAlchemy 2.0 ORM)"]
        direction TB
        T3["• Declarative model Ticket mapped to tickets table<br/>• Foreign keys to users.id for student_id and assigned_secretary_id<br/>• Composite B-Tree index ix_tickets_status_created_at for rapid FIFO sorting<br/>• CheckConstraint ck_tickets_status ensuring data integrity"]
    end

    Tier1 --> Tier2
    Tier2 --> Tier3
```

### 1. Controller Layer
Located in `backend/app/api/v1/tickets.py`, the controller guards staff queue access. It enforces the `Permission.READ_ALL_TICKETS` claim via the `has_role` dependency and restricts the maximum query page size to 100 rows to prevent resource exhaustion.

### 2. Domain Service Layer
The domain service validates state machine transitions. It ensures that only tickets in `OPEN` or `IN_REVIEW` status appear in the operational triage queue, and records resolution timestamps (`resolved_at`) when transitioning to `RESOLVED`.

### 3. Storage Layer
Database persistence in `backend/app/models/ticket.py` uses SQLAlchemy 2.0. The composite index on `(status, created_at)` allows the server to efficiently query the oldest open tickets first (`FIFO` ordering) without requiring expensive full-table scans.

---

## Request & Ticket Lifecycle

The following sequence diagram models the lifecycle of an escalated student inquiry through the ticketing subsystem:

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (PWA / WhatsApp)
    actor Secretary as Departmental Secretary
    participant Router as Tickets Controller (FastAPI)
    participant Service as Ticket Domain Service
    participant DB as PostgreSQL 16
    participant Notify as Notification Service

    Student->>Router: POST /api/v1/tickets (category, subject, details)
    Note over Router: Authenticate JWT (Role: student)
    Router->>Service: Create ticket
    Service->>Service: Generate unique tracking code
    Service->>DB: INSERT INTO tickets (status='OPEN', ...)
    DB-->>Service: Return persisted Ticket record
    Service->>Notify: Send confirmation with tracking code
    Notify-->>Student: Deliver tracking code via email/WhatsApp
    Router-->>Student: HTTP 201 Created (TicketResponse)

    Secretary->>Router: GET /api/v1/tickets/all?limit=50&offset=0
    Note over Router: Verify Role (secretary/admin) & Permission
    Router->>DB: SELECT * FROM tickets WHERE status IN ('OPEN', 'IN_REVIEW') ORDER BY created_at ASC
    DB-->>Router: Return oldest active tickets
    Router-->>Secretary: HTTP 200 OK (list of TicketResponse)

    Secretary->>Router: PATCH /api/v1/tickets/{id}/assign (assigned_secretary_id)
    Router->>DB: UPDATE tickets SET status='IN_REVIEW', assigned_secretary_id=...
    DB-->>Router: Commit confirmed
    Router-->>Secretary: HTTP 200 OK (Status updated to IN_REVIEW)

    Secretary->>Router: POST /api/v1/tickets/{id}/resolve (resolution_notes)
    Router->>DB: UPDATE tickets SET status='RESOLVED', resolved_at=NOW()
    DB-->>Router: Commit confirmed
    Router->>Notify: Notify student of case resolution
    Notify-->>Student: Email / WhatsApp resolution message
    Router-->>Secretary: HTTP 200 OK (Ticket Closed)
```

---

## Schemas & Models Reference

### Database Model Definition (`backend/app/models/ticket.py`)

| Column Name | SQL Type | Nullable | Constraints & Indexes | Description |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | Primary Key, default `uuid.uuid4` | Unique internal ticket identifier |
| `tracking_code` | `VARCHAR(32)` | No | `UNIQUE`, `NOT NULL` | Human-readable tracking number |
| `student_id` | `UUID` | No | `ForeignKey("users.id")`, indexed | Submitting student reference |
| `assigned_secretary_id` | `UUID` | Yes | `ForeignKey("users.id")` | Assigned secretarial staff member |
| `category` | `VARCHAR(100)` | No | `NOT NULL` | Procedure classification |
| `subject` | `VARCHAR(255)` | No | `NOT NULL` | Concise summary of inquiry |
| `status` | `VARCHAR(20)` | No | `ck_tickets_status`, default `'OPEN'` | `'OPEN'`, `'IN_REVIEW'`, `'RESOLVED'`, `'CLOSED'` |
| `created_at` | `TIMESTAMPTZ` | No | `server_default=func.now()` | Ingestion timestamp |
| `resolved_at` | `TIMESTAMPTZ` | Yes | Nullable | Case resolution timestamp |

### API Schema Definition (`backend/app/schemas/ticket.py`)

| Schema Field | Data Type | Source Mapping | Visibility & Role |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `Ticket.id` | Public to authorized parties |
| `tracking_code` | `str` | `Ticket.tracking_code` | Shared with student for status checks |
| `student_id` | `UUID` | `Ticket.student_id` | Visible to staff; sanitized for external APIs |
| `assigned_secretary_id` | `UUID \| None` | `Ticket.assigned_secretary_id` | Assigned staff identifier |
| `status` | `Literal[...]` | `Ticket.status` | Strict enumeration matching DB check |

---

## Role-Based Access Control & Security Policies

Access control is centrally governed through `backend/app/core/permissions.py` and `backend/app/api/dependencies.py`:

```python
# Permission definition for staff queue
READ_ALL_TICKETS = "tickets:read_all"

# Controller route guard
@router.get("/all", response_model=list[TicketResponse])
def list_active_tickets(
    current_user: User = Depends(
        has_role(["secretary", "admin"], permissions=Permission.READ_ALL_TICKETS)
    ),
    db: Session = Depends(get_db),
    limit: int = Query(default=100, ge=1, le=100),
    offset: int = Query(default=0, ge=0),
):
    ...
```

The system strictly enforces four invariant security rules:
1. **Student Queue Isolation:** Students calling `GET /api/v1/tickets/all` receive `HTTP 403 Forbidden` with error code `INSUFFICIENT_PERMISSIONS`.
2. **Deactivated Staff Rejection:** Staff users whose `is_active` flag is set to `False` are immediately blocked (`HTTP 403 Forbidden: USER_INACTIVE`).
3. **Database Status Filter:** The staff queue endpoint exclusively queries tickets with `status IN ('OPEN', 'IN_REVIEW')`. Completed (`RESOLVED`, `CLOSED`) tickets are excluded to keep queue rendering lightweight.
4. **Hard Upper Bound on Pagination:** The `limit` query parameter is strictly validated (`1 <= limit <= 100`).

---

## Testing & Quality Verification

To verify the ticketing system and its access control boundaries, execute the targeted RBAC pytest suite:

```bash
# Run ticket RBAC and authorization tests
docker compose exec backend python -m pytest tests/test_rbac.py -k "ticket" -v

# Run full RBAC test suite with coverage
docker compose exec backend python -m pytest tests/test_rbac.py -v --cov=app/models/ticket --cov=app/api/v1/tickets

# Validate linter rules on ticket modules
docker compose exec backend ruff check app/models/ticket.py app/api/v1/tickets.py
```

### Pytest Verification Sample
```python
def test_student_cannot_list_all_tickets(ticket_client, ticket_db):
    student = add_user(ticket_db, role="student")
    headers = headers_for(student)
    response = ticket_client.get("/api/v1/tickets/all", headers=headers)
    assert response.status_code == 403
    assert response.json()["detail"]["code"] == "INSUFFICIENT_PERMISSIONS"
```

---

## Operational Queue Management

| Metric / Alert | Threshold | Actionable Procedure |
| :--- | :--- | :--- |
| Unassigned Tickets (`OPEN` > 24h) | > 10 tickets | Trigger notification to Head of Department Secretary. |
| Inactive Staff Assignment | Active ticket assigned to inactive staff | Reassign ticket back to unassigned `OPEN` pool. |
| Queue Query Latency | P95 > 200ms | Verify that index `ix_tickets_status_created_at` is being used via `EXPLAIN ANALYZE`. |

Related documentation: [[Home|Home]], [[Administrative Procedures Guide|Administrative-Procedures-Guide]], [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]], [[Backend Tests Guide|Backend-Tests-Guide]].


---

## Redesigned Hugo Assistant Workspace and Secretarial Escalation (#155)

Delivered in PR `#156`, secretarial ticketing is seamlessly integrated into the unified **Hugo** tab (`frontend/src/components/views/HugoAssistantView.tsx`):
* Students start by consulting **Hugo Chat** (`HugoChat.tsx`) for official UNSA regulations and administrative procedures (`[[Hugo Knowledge Assistant|Hugo-Knowledge-Assistant]]`).
* When human administrative intervention is required, students escalate directly into the redesigned secretarial ticket workspace (`SecretarialTickets.tsx` and `NewSecretarialTicket.tsx`) with adaptive Light/Dark iOS surfaces, structured status badges, and localized `es-PE` message catalogs (`frontend/src/lib/messages/secretarial-ticket-messages.ts`).
* End-to-end verification is automated in `frontend/e2e/hugo-chat.spec.ts`, `frontend/e2e/procedure-guide.spec.ts`, and `frontend/e2e/secretarial-tickets.spec.ts`.
