
# Secretarial Helpdesk and Ticketing

## Table of Contents

- [Overview & Architectural Context](#overview--architectural-context)
- [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
- [Request & Data Lifecycle](#request--data-lifecycle)
- [Schemas & Models Reference](#schemas--models-reference)
- [Testing & Quality Verification](#testing--quality-verification)
- [Common Issues & Troubleshooting](#common-issues--troubleshooting)

## Overview & Architectural Context

User Story #13 implements REQ-19. In the Hugo tab, a student can confirm a formal administrative escalation to faculty secretariat. The portal assigns a tracking code and keeps the student's own requests and resolutions available. A secretary works in their recorded faculty, and administrators use the staff queue across faculties. The [[role and permission model|Role-Based-Access-Control-RBAC]] provides the shared authentication boundary.

A new request starts in `OPEN` with a unique `TICK-<Lima year>-<four characters>` code. Staff advance it to `IN_REVIEW`, `RESOLVED` and `CLOSED`. The student can withdraw an `OPEN` request, which adds a closure entry to the audit history. Requests made before this feature remain readable and use the student's profile faculty when the ticket has no faculty snapshot.

## Anatomy of the Service (Layered Architecture)

| Layer | File or runtime | Responsibility |
| --- | --- | --- |
| Portal | `frontend/src/components/views/SecretarialTickets.tsx` | Confirm escalation, filter the staff queue by faculty, CUI or status, present the resolution and show unread notices. |
| Controller | `backend/app/api/v1/tickets.py` | Verify the session, enforce student or staff permissions and validate the endpoint parameters. |
| Domain | `backend/app/services/ticket_lifecycle.py` | Scope queries before filtering, assign the tracking code and enforce permitted transitions under row locks. |
| Storage | `backend/app/models/ticket.py` | Persist the ticket, immutable events and one resolution notice per ticket. |
| Delivery | `backend/app/services/ticket_notifications.py` | Claim pending notices, verify the current WhatsApp link, send a tracking-only message and retry temporary delivery failures. |

The faculty snapshot comes from the student's institutional profile. A student without a recorded faculty can select a destination supported by an active secretary. A secretary without a faculty has an empty work queue. The periodic notice request runs in the foreground portal. Ticket text is held in session memory and excluded from the service worker's persistent API cache.

## Request & Data Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor Student
    actor Secretary
    participant Portal
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Worker as Notification worker
    participant Evolution as Evolution API

    Student->>Portal: Confirm escalation
    Portal->>API: POST /api/v1/tickets with request UUID
    API->>DB: Insert OPEN ticket and audit event in one transaction
    API-->>Portal: 201 with tracking code and detail
    Secretary->>API: GET /api/v1/tickets/all with faculty or CUI
    API-->>Secretary: Queue filtered within authorized scope
    Secretary->>API: PATCH ticket to IN_REVIEW
    API->>DB: Append review event
    Secretary->>API: PATCH ticket to RESOLVED with official text
    API->>DB: Commit resolution, audit event and notification together
    API-->>Secretary: Return resolved ticket
    par Portal notification
        Portal->>API: GET /api/v1/tickets/notifications
        API-->>Portal: Return unread notice
        Student->>Portal: Open the official resolution
        Portal->>API: Acknowledge notice after authorized detail read
    and WhatsApp notification
        Worker->>DB: Claim due notice with SKIP LOCKED
        Worker->>Evolution: Send tracking code to linked student
        Worker->>DB: Record delivery or schedule a retry
    end
```

## Schemas & Models Reference

| Model Name | Role | File Location | Key Attributes |
| --- | --- | --- | --- |
| `TicketCreate` | REST input | `backend/app/schemas/ticket.py` | UUID, subject, description, confirmation and optional faculty. |
| `TicketDetail` | Authorized portal response | `backend/app/schemas/ticket.py` | Tracking code, state, faculty, official resolution and ordered history. |
| `Ticket` | Lifecycle record | `backend/app/models/ticket.py` | Unique tracking code, student and request UUID uniqueness, current status. |
| `TicketAuditEvent` | Append-only history | `backend/app/models/ticket.py` | Ticket, actor, previous and new state, timestamp and ordinal. PostgreSQL rejects update, delete and truncate. |
| `TicketNotification` | Portal notice and WhatsApp job | `backend/app/models/ticket.py` | Unique ticket ID, student ID, read timestamp, delivery timestamp, attempts and next attempt. |

The combined backend starts the ticket and task workers independently and shares a single outbound Evolution gateway. Alembic revision `j67a2b3c4d5e` joins both migration histories before worker startup. See [[gateway configuration|WhatsApp-Gateway-and-Evolution-API]] for schema settings and how to retain existing Evolution sessions.

## Testing & Quality Verification

Run from the repository root against the local Docker environment.

```bash
docker compose exec backend alembic upgrade head
docker compose exec backend alembic check
docker compose exec backend python -m pytest tests/test_ticket_lifecycle.py tests/test_rbac.py -q
cd frontend
npm run test:e2e -- e2e/secretarial-tickets.spec.ts
```

The focused backend tests cover explicit confirmation, duplicate submissions, illegal transitions, staff and student scopes, notification ownership, channel retries and database audit rejection. Set `RBAC_TEST_DATABASE_URL` to an isolated PostgreSQL test database to exercise its trigger. The browser tests cover the student and secretary flows and verify that students can open a resolution notice from a different portal tab.

## Common Issues & Troubleshooting

| Symptom | What to check |
| --- | --- |
| The staff queue is empty | Check the user's active secretary role, assigned faculty, exact CUI filter and selected status. |
| A student cannot choose a faculty | Check the student's profile and whether an active secretary is assigned to the destination. |
| The notice is present in the portal but absent on WhatsApp | Check the verified phone link, `EVOLUTION_API_URL`, `EVOLUTION_INSTANCE_NAME`, `EVOLUTION_API_KEY` and the pending delivery row. The worker starts with an Evolution API key. Unlinked users receive the portal notice and the worker revisits the job later. |
| A repeated or stale transition returns HTTP 409 | Reload the ticket before retrying. A committed resolution creates exactly one portal notice. Delivery through the external provider may be repeated after an ambiguous response. |
| Old tickets have no history | The migration preserves legacy rows and starts recording their audit history on the next actual transition. |
