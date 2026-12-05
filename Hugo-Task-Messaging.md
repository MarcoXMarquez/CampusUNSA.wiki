# Hugo Task Messaging and Channel Activation

## Table of Contents
* [Overview and Architectural Context](#overview-and-architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Supported Channels and Provider Configuration](#supported-channels-and-provider-configuration)
* [Request and Reminder Lifecycle](#request-and-reminder-lifecycle)
* [Meta WhatsApp Utility Template Specification](#meta-whatsapp-utility-template-specification)
* [Schemas and Environment Reference](#schemas-and-environment-reference)
* [Pilot Acceptance Checks and Testing](#pilot-acceptance-checks-and-testing)

---

## Overview and Architectural Context

Hugo Task Messaging (`#144`, PR `#146`) unifies student-owned academic tasks across the CampusUNSA PWA, Telegram, and WhatsApp so students can query pending deadlines, inspect Classroom/DUTIC instructions and links, create new tasks with full PWA fields, and receive automated 24-hour reminders from any linked channel.

* **Target Functional Domain:** Conversational Gateway & NLP (`messaging_and_nlp`)
* **Primary Source Files:**
  * Webhooks & Linking Routers: `backend/app/api/v1/webhooks.py`, `backend/app/api/v1/messaging.py`
  * Internal Job Dispatcher: `backend/app/api/v1/internal_jobs.py`
  * Messaging & Reminder Services: `backend/app/services/messaging/`, `backend/app/services/jobs/scheduler_dispatch.py`
  * Deployment Runbook: `docs/architecture/hugo-task-messaging-deployment.md`
* **Associated Issues:** Issue `#142`, Issue `#144` (PR `#146`)
* **Related Guides:** [[Task Bots and Deadline Reminders|Task-Bots-and-Deadline-Reminders]], [[WhatsApp Gateway and Evolution API|WhatsApp-Gateway-and-Evolution-API]], [[Redis Cache and OTP State Machines|Redis-Cache-and-OTP-State-Machines]]

---

## Anatomy of the Service (Layered Architecture)

1. **Ingress Controller Layer:** Authenticates Telegram webhook requests (`X-Telegram-Bot-Api-Secret-Token`) and WhatsApp Cloud/Evolution webhook payloads (`X-Hub-Signature-256` / Evolution API key) before passing normalized messages to the conversational state machine.
2. **Channel Parity & Domain Layer:** Resolves the linked student account via verified channel binding (Telegram `chat_id` or verified WhatsApp E.164 phone number), queries the shared academic task repository, creates tasks with source origin metadata, and schedules idempotent 24-hour reminders.
3. **Storage & Ephemeral State Layer:** Persists assignments and channel links in PostgreSQL 16 while Redis 7 stores 300-second OTP pairing codes, atomic webhook deduplication keys, retry queues, and distributed dispatch locks.

---

## Supported Channels and Provider Configuration

### Telegram Bot Channel
1. Create a bot via BotFather and store the Bot API token securely in backend secrets.
2. Set `TELEGRAM_BOT_USERNAME`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, and `TASK_REMINDERS_ENABLED=true`.
3. Register the HTTPS callback `https://<backend-host>/api/v1/webhooks/telegram` via Telegram `setWebhook` (`allowed_updates: ["message"]`) using the matching secret token.
4. Students link their account from the PWA deep link flow and access the chat menu for pending tasks, today's tasks, weekly tasks, task creation, and assignment lookup.

### WhatsApp Cloud API (`WHATSAPP_PROVIDER=cloud`)
Designed for pure serverless production deployments (Vercel + Supabase + Upstash) without maintaining a long-lived Baileys container:
1. Configure `WHATSAPP_PROVIDER=cloud`, `WHATSAPP_BOT_NUMBER`, `WHATSAPP_CLOUD_PHONE_ID`, `WHATSAPP_CLOUD_API_VERSION`, `WHATSAPP_CLOUD_ACCESS_TOKEN`, `WHATSAPP_CLOUD_APP_SECRET`, and `WHATSAPP_CLOUD_VERIFY_TOKEN`.
2. Register `https://<backend-host>/api/v1/webhooks/whatsapp-cloud` in Meta WhatsApp Manager. Incoming events are HMAC-verified against `WHATSAPP_CLOUD_APP_SECRET` and filtered to the configured phone ID.
3. Students link via the PWA 6-digit OTP code (strict 300-second Redis TTL).
4. Set `WHATSAPP_CLOUD_REMINDER_TEMPLATE` only after Meta approves the Spanish `UTILITY` template. Leaving it blank keeps outbound template reminders disabled while interactive replies remain active.

### Evolution API (`WHATSAPP_PROVIDER=evolution`)
Retained for self-hosted Docker Compose environments running Evolution API / Baileys. Deploy only one WhatsApp provider per backend instance and drain existing queues before switching providers.

---

## Request and Reminder Lifecycle

```mermaid
---
title: Hugo Omnichannel Task Creation and 24-Hour Reminder Flow
---
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant Channel as Telegram / WhatsApp Cloud
    participant API as FastAPI Webhook Router
    participant Redis as Upstash Redis 7
    participant DB as Supabase PostgreSQL 16
    participant Cron as Supabase pg_cron

    Student->>Channel: Send 6-digit OTP or task command
    Channel->>API: HTTPS POST /api/v1/webhooks/{telegram|whatsapp-cloud}
    API->>Redis: Verify webhook dedup key & OTP TTL (300s)
    API->>DB: Read or create student-owned task record
    DB-->>API: Confirmed task with origin & due date
    API-->>Channel: Send interactive confirmation with board parity

    loop Every 2 minutes
        Cron->>API: POST /api/v1/internal/jobs/dispatch (Bearer INTERNAL_CRON_SECRET)
        API->>Redis: Acquire distributed dispatch lock
        API->>DB: Query pending tasks entering 24h window
        API->>Channel: Deliver single idempotent reminder
        API->>DB: Mark reminder dispatched
    end
```

---

## Meta WhatsApp Utility Template Specification

Submit a Spanish (`es_PE` / `es`) template under category `UTILITY` in Meta WhatsApp Manager with four positional body parameters:
1. `{{1}}`: Task title
2. `{{2}}`: Course name
3. `{{3}}`: Local deadline (`America/Lima`)
4. `{{4}}`: Assignment URL or CampusUNSA board guidance

```text
Recordatorio de CampusUNSA sobre una entrega pendiente.

Tarea: {{1}}
Curso: {{2}}
Fecha limite: {{3}}
Enlace o indicacion: {{4}}

Abre CampusUNSA para consultar el estado de esta entrega.
```

---

## Schemas and Environment Reference

| Variable | Channel | Purpose |
| :--- | :--- | :--- |
| `TELEGRAM_BOT_USERNAME` / `TELEGRAM_BOT_TOKEN` | Telegram | Bot identity and outbound Bot API authentication |
| `TELEGRAM_WEBHOOK_SECRET` | Telegram | Shared secret validated on inbound webhook headers |
| `WHATSAPP_PROVIDER` | WhatsApp | Selects `cloud` (Meta Graph API) or `evolution` (Baileys) |
| `WHATSAPP_CLOUD_PHONE_ID` / `WHATSAPP_CLOUD_ACCESS_TOKEN` | WhatsApp Cloud | Authorized sender identity and Graph API bearer token |
| `WHATSAPP_CLOUD_APP_SECRET` / `WHATSAPP_CLOUD_VERIFY_TOKEN` | WhatsApp Cloud | Webhook signature validation and verification challenge |
| `WHATSAPP_CLOUD_REMINDER_TEMPLATE` | WhatsApp Cloud | Approved Meta `UTILITY` template name for 24h reminders |
| `TASK_REMINDERS_ENABLED` | All | Master toggle for scheduled channel reminder sweeps |

---

## Pilot Acceptance Checks and Testing

```bash
# Run backend messaging, webhook, and reminder tests
docker compose exec backend python -m pytest tests/ -k "telegram or whatsapp or reminder" -v
```

### Live Pilot Checklist
* Create a task with all PWA fields in both Telegram and WhatsApp and verify identical fields and channel origin on the PWA board.
* Query synchronized Classroom and DUTIC tasks containing assignment instructions and deep links.
* Confirm a pending linked task inside the 24-hour window delivers exactly one reminder, completed tasks are skipped, and repeated scheduler sweeps do not send duplicates.
* Confirm account isolation: a second student account cannot query or mutate another student's tasks.
