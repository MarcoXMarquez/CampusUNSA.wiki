# WhatsApp Gateway and Evolution API Inbound Ingestion

The US-09 implementation is tracked in [PR #127](https://github.com/MarcoXMarquez/CampusUNSA/pull/127)
on branch `feature/09-whatsapp-webhook-ingestion`.

## Table of Contents

- [Overview and architectural context](#overview-and-architectural-context)
- [Layered anatomy](#layered-anatomy)
- [Request and data lifecycle](#request-and-data-lifecycle)
- [Schemas and storage contracts](#schemas-and-storage-contracts)
- [Gateway configuration and outbound dispatch](#gateway-configuration-and-outbound-dispatch)
- [US-11 task scheduling and confirmation](#us-11-task-scheduling-and-confirmation)
- [Testing and verification](#testing-and-verification)
- [Troubleshooting](#troubleshooting)

## Overview and architectural context

US-09 implements REQ-13 by accepting Evolution API WhatsApp events at
`POST /api/v1/webhooks/whatsapp`. FastAPI validates the shared inbound API key,
normalizes the event, and writes it to Redis before acknowledging receipt.
Redis admission uses asynchronous I/O, preserving the HTTP response budget without
performing task extraction or student database lookups inside the request.

US-11 consumes the pending list and combines the existing NLP parser with
academic task storage and WhatsApp confirmation. Institutional identity and the
existing 300-second OTP pairing remain in their own services. See [[NLP Task Parser and LLM Pipelines|NLP-Task-Parser-and-LLM-Pipelines]]
and [[Redis Cache and OTP State Machines|Redis-Cache-and-OTP-State-Machines]].

## Layered anatomy

| Layer | Path | Responsibility |
| --- | --- | --- |
| Controller | backend/app/api/v1/webhooks.py | Authenticate before reading the body, enforce the body limit, validate messages, and select admission or quarantine. |
| Schemas | backend/app/schemas/webhook.py | Pydantic v2 event, message key, queue record, dead-letter and acknowledgment contracts. |
| Producer | backend/app/services/messaging/webhook_queue.py | Asynchronous Redis list producer and atomic duplicate suppression. |
| Connection lifecycle | backend/app/main.py | App-scoped Redis pool with bounded connection and socket timeouts, closed on shutdown. |
| Storage | Redis 7 lists and expiring string keys | Pending deliveries, dead letters and 24-hour deduplication markers. |
| Outbound adapter | backend/app/services/messaging/gateway.py | Existing EvolutionWhatsAppGateway and TelegramBotGateway ports. |

The new pool preserves the existing application startup and shutdown handlers,
including worker readiness hooks used by the continuous load harness.

## Request and data lifecycle

```mermaid
sequenceDiagram
    participant Evolution as Evolution API
    participant API as FastAPI webhook
    participant Producer as Async producer
    participant Redis as Redis 7
    participant Worker as Task scheduling worker
    Evolution->>API: POST message with apikey header
    alt Invalid or missing authentication
        API-->>Evolution: HTTP 401
    else Authenticated delivery
        API->>API: Validate and remove authentication metadata
        alt Malformed payload
            API->>Redis: LPUSH dead-letter record
        else New inbound message
            API->>Producer: Normalize event and message identity
            Producer->>Redis: Atomic deduplication and LPUSH
            Redis-->>Producer: Queued or duplicate
        end
        alt Redis admission failed or timed out
            API-->>Evolution: HTTP 503, retry delivery
        else Stored or safely ignored
            API-->>Evolution: HTTP 200 acknowledgment
        end
    end
    Worker->>Redis: Claim the pending event in US-11
```

## Schemas and storage contracts

| Contract | Fields and behavior |
| --- | --- |
| EvolutionMessageEvent | Normalized messages.upsert event, instance and data. |
| WhatsAppMessageKey | Nonempty id and remoteJid, strict boolean fromMe. |
| WhatsAppMessageData | Message key, nonempty JSON message object, and provider metadata. |
| QueuedWhatsAppEvent | Version 1, UTC receipt timestamp, normalized payload. |
| DeadLetterWebhook | Version 1, receipt timestamp, reason, sanitized JSON or a body digest. |
| WebhookAcknowledgment | queued, duplicate, ignored or dead_lettered. |

The processing list is `webhook:whatsapp:pending`; quarantine uses
`webhook:whatsapp:dead-letter`. Consumers use BRPOP for FIFO ordering.
Deduplication uses `webhook:event:<digest>` with an 86,400-second expiry.
The digest includes the instance, remote JID and provider message ID.
The Lua producer pushes the record before setting the marker, so an invalid
queue type does not suppress a subsequent retry. Concurrent deliveries execute
atomically in Redis.

Authentication fields are removed before storage. Invalid JSON is represented
by a SHA-256 digest because its credential fields cannot be safely redacted.
Neither queue is automatically trimmed or expired. Deployment operators must
control access and define retention for quarantined messages.
Outgoing bot echoes and unrelated events receive an ignored acknowledgment.

## Gateway configuration and outbound dispatch

Set `EVOLUTION_WEBHOOK_API_KEY` on the backend and configure the same value in
the per-instance webhook `apikey` header. `EVOLUTION_INSTANCE_NAME` defaults
to campusunsa. Use the webhook URL
`http://backend:8000/api/v1/webhooks/whatsapp` inside Compose, subscribe to
MESSAGES_UPSERT, disable byEvents, and leave base64 disabled.

The inbound credential is independent of the Evolution management API key.
An unconfigured inbound secret disables ingestion with HTTP 503.
The HTTP request body never supplies authentication.

Outbound messaging continues through EvolutionWhatsAppGateway.send_text. It
uses the configured gateway base URL and instance, the management apikey, and a
10-second HTTP timeout. Its payload contains number and text. Webhook ingestion
does not dispatch outbound messages or run the 300-second phone pairing flow.

In the shared deployment, task confirmation and [[secretarial resolution notices|Secretarial-Helpdesk-and-Ticketing]] share the configured gateway. Only task intake needs the inbound webhook key. Run the CampusUNSA migration to the single head before starting the workers.

Compose stores Evolution's Prisma tables in the `evolution` schema by default. Installations with an existing gateway initialized in the shared `public` schema must set `EVOLUTION_DATABASE_SCHEMA=public` before recreating the service to preserve its linked WhatsApp instance.

## US-11 task scheduling and confirmation

US-11 connects the webhook queue, WhatsApp identity binding, NLP parser, and
academic board. The adapter extracts text from a direct delivery and resolves
an active student by the verified phone number. The stored assignment belongs
to that student's UUID, which identifies the record containing the CUI.
PostgreSQL remains the source of truth for board ownership.

| Component | Contract |
| --- | --- |
| WhatsApp task worker | Atomically reserves pending events in Redis, retries expired jobs, and quarantines exhausted jobs. |
| TaskService.create_from_whatsapp | Reuses the structured parser, rechecks student ownership, and creates a single assignment per message. |
| Evolution adapter | Sends Task scheduled: Compilers Lab due Oct 16, 18:00 for the acceptance example in America/Lima. |
| ClassroomAssignment | Holds origin whatsapp, the reported course label, and a verified enrollment when matched. |
| Academic Board | Reads the student-owned assignment, shows its WhatsApp origin, and refreshes while visible. |

```mermaid
sequenceDiagram
    participant W as Task Worker
    participant R as Redis
    participant N as NLP Parser
    participant P as PostgreSQL
    participant E as Evolution API
    participant B as Academic Board
    W->>R: Claim next event with visibility deadline
    W->>P: Resolve verified phone to student
    W->>N: Parse student text, reference time and courses
    W->>P: Recheck identity and flush pending assignment
    W->>E: Send confirmation
    alt Dispatch accepted
        E-->>W: HTTP 200 or 201
        W->>P: Commit the assignment
        W->>R: Acknowledge event
        B->>P: List student-owned assignments via the API
    else Dispatch failed
        W->>P: Roll back the insert
        W->>R: Schedule a retry
    end
```

Configure both Evolution keys and the Evolution URL on the backend before
enabling the consumer. Apply Alembic migrations before rollout. To verify the
integration, run the backend WhatsApp task and worker tests with disposable
PostgreSQL and Redis instances. The outbound HTTP request is simulated in CI.
The independent systems can repeat a confirmation if Evolution accepts the
send before PostgreSQL loses the commit acknowledgment.

## Testing and verification

```bash
docker compose exec backend python -m pytest tests/test_whatsapp_webhook.py -v
docker compose exec backend python -m pytest tests/test_whatsapp_webhook_redis.py -v
docker compose exec backend ruff check app tests
./scripts/verify.sh
```

The mock-load test sends 50 concurrent authenticated requests and asserts every
acknowledgment completes under 200ms. The real Redis test checks 40 concurrent
copies, one stored record, the 24-hour TTL, and recovery after a wrong queue type.
Set WHATSAPP_WEBHOOK_TEST_REDIS_URL to a disposable Redis database. CI provides
Redis 7 for this test and preserves the existing backend coverage threshold.

The 1,000-user continuous harness exercises authenticated admission and
unauthenticated rejection through the actual endpoint and isolated Redis.
See the repository runbook at docs/testing/us09-whatsapp-webhook.md for
response codes, operational details, and provider source references.

## Troubleshooting

- HTTP 401 indicates an absent or mismatched header. The body apikey is ignored.
- HTTP 503 with WEBHOOK_NOT_CONFIGURED requires setting the inbound secret.
- HTTP 503 with WEBHOOK_QUEUE_UNAVAILABLE leaves Evolution free to retry.
- HTTP 413 indicates a body above 256 KiB; keep webhook base64 disabled.
- Unexpected instances and malformed authenticated messages go to quarantine.
- Review queue records through controlled tooling without logging credentials
  or student messages. Verify the FIFO consumer only removes records when its
  own processing acknowledgment strategy is ready.
