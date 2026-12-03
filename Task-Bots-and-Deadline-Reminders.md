# Task Bots and Deadline Reminders

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Request & Data Lifecycle](#request--data-lifecycle)
* [Schemas & Models Reference](#schemas--models-reference)
* [Testing & Quality Verification](#testing--quality-verification)
* [Common Issues & Troubleshooting](#common-issues--troubleshooting)


---

## Overview & Architectural Context

The messaging channels share the academic task board. Students link WhatsApp or Telegram, save dated tasks using natural language, and list their pending work with `/tareas`. The reminders worker checks the 24-hour and one-hour windows. See [issue #142](https://github.com/MarcoXMarquez/CampusUNSA/issues/142) and [PR #141](https://github.com/MarcoXMarquez/CampusUNSA/pull/141).

## Anatomy of the Service (Layered Architecture)

Authenticated provider webhooks admit private messages to Redis. A recoverable worker uses the shared task service and validates the active student before storing the assignment. Its channel adapter sends the confirmation. Separate workers look up pending assignments in PostgreSQL and record successful reminders by deadline, channel, and window.

## Request & Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant Bot as Linked messaging channel
    participant Ingress as FastAPI and Redis
    participant Worker as Task and reminder workers
    participant DB as PostgreSQL
    Student->>Bot: Send a task and deadline
    Bot->>Ingress: Deliver authenticated update
    Ingress-->>Bot: Acknowledge after queue admission
    Worker->>Ingress: Claim delivery
    Worker->>DB: Verify student and persist task
    Worker->>Bot: Send confirmation
    Worker->>DB: Claim due reminder and verify current link
    Worker->>Bot: Send reminder
    Worker->>DB: Record successful delivery
```

## Schemas & Models Reference

| Model | Purpose |
| --- | --- |
| `QueuedTelegramTask` | Typed private message, provider update identifier, and receipt time |
| `ClassroomAssignment` | Student-owned task and its source, deadline, and completion state |
| `TaskReminderDelivery` | Per-assignment delivery status keyed by deadline, channel, and window |

## Testing & Quality Verification

Run `pytest tests/test_task_bots.py` and the repository verification oracle. Use the isolated Redis and PostgreSQL test services for queue and deduplication coverage. The Playwright task board suite exercises provenance and task details in both color schemes. Smoke-test each configured provider with an authorized student account before a production rollout.

## Common Issues & Troubleshooting

For missing confirmations, verify provider webhook registration and queue health. For missing reminders, verify that the student channel remains linked, the assignment has an upcoming deadline, and the backend is continuously running. See the deployment guide for Evolution and Telegram setup.
