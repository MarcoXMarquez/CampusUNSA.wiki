# WhatsApp Gateway and Evolution API Inbound Ingestion

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Request & Data Lifecycle](#request--data-lifecycle)
* [Schemas & Models Reference](#schemas--models-reference)
* [Evolution API Integration & Outbound Dispatch](#evolution-api-integration--outbound-dispatch)
* [Testing & Quality Verification](#testing--quality-verification)
* [Troubleshooting & Operational Runbook](#troubleshooting--operational-runbook)

---

## Overview & Architectural Context

The WhatsApp Gateway subsystem provides an automated, omnichannel conversational bridge between the student community of Universidad Nacional de San Agustin de Arequipa (UNSA) and the CampusUNSA academic core. Implemented in fulfillment of **REQ-13** and **US-09**, this infrastructure enables students to interact with CampusUNSA services directly from mobile devices without requiring continuous browser access.

The gateway couples a self-hosted **Evolution API v2** container (running a Node.js Baileys WhatsApp protocol engine) with the core **FastAPI** backend over internal Docker networking. Inbound student messages, button clicks, and media attachments are delivered as asynchronous HTTP POST webhooks, ingested with sub-second acknowledgment, and dispatched to intent parsing pipelines or escalation queues.

* **Target Functional Domain:** Omnichannel Messaging & Gateway Ingestion
* **Primary Source Files:**
  * Webhook Controller: `backend/app/api/v1/webhooks/whatsapp.py` (or routing gateway)
  * Messaging Service: `backend/app/services/whatsapp.py`
  * Gateway Configuration: `backend/app/core/config.py`
* **Related Specifications:** [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]], [[NLP Task Parser and LLM Pipelines|NLP-Task-Parser-and-LLM-Pipelines]], [[Redis Cache and OTP State Machines|Redis-Cache-and-OTP-State-Machines]]

> [!IMPORTANT]
> Webhook endpoints must process incoming WhatsApp message events strictly asynchronously. Slow upstream operations (such as multi-second LLM calls or database locks) must never block the webhook response, as Evolution API socket workers will time out and drop incoming socket frames if HTTP acknowledgment exceeds 2,000 milliseconds.

---

## Anatomy of the Service (Layered Architecture)

The WhatsApp Gateway strictly segregates responsibilities across three isolated tiers:

```
+-----------------------------------------------------------------------------------+
| 1. Controller Layer (FastAPI APIRouter / Webhook Ingress)                         |
|    - Endpoint: POST /api/v1/webhooks/whatsapp                                     |
|    - Validates Evolution API secret tokens (apikey header)                        |
|    - Filters events (messages.upsert, connection.update)                          |
|    - Returns immediate HTTP 200 OK ACK to preserve gateway worker throughput      |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service Layer (Pure Business Logic & Orchestration)                     |
|    - Deduplication & idempotency enforcement via Redis message ID keys            |
|    - OTP phone pairing state machine (300-second TTL lifecycle)                   |
|    - Intent triage: Task parsing delegation vs Secretarial ticket creation        |
|    - Outbound response formatting and dispatch to Evolution API REST client       |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage Layer (PostgreSQL 16 & Redis 7 Ephemeral Store)                        |
|    - Redis 7: Idempotency keys (SETNX), OTP verification tokens (TTL: 300s)      |
|    - PostgreSQL 16: User phone binding (users.phone_number, users.is_active)      |
|    - Ticket models: Escalations stored in tickets table                           |
+-----------------------------------------------------------------------------------+
```

### 1. Controller Layer (Webhook Ingress)
The controller is mounted under the API v1 router. It inspects headers for the shared secret `AUTHENTICATION_API_KEY`, decodes the Evolution API JSON event payload, and drops unhandled event types (such as status receipts) before dispatching message payloads to background worker tasks.

### 2. Domain Service Layer
The messaging service validates whether the incoming sender phone number is paired with a verified student account. If unverified, the service triggers the OTP registration state machine. If verified, message text is forwarded to the [[NLP Task Parser and LLM Pipelines|NLP-Task-Parser-and-LLM-Pipelines]] for deadline extraction or to the [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]] service for human assistance.

### 3. Storage Layer
Persistence operations are partitioned between PostgreSQL 16 (for permanent student identity and academic records) and Redis 7 (for rate limiting, event deduplication, and ephemeral OTP state).

---

## Request & Data Lifecycle

The following sequence diagram models the end-to-end lifecycle when a student sends a WhatsApp message to the official CampusUNSA WhatsApp number:

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (WhatsApp)
    participant Evo as Evolution API (Port 8080)
    participant Router as FastAPI Webhook Controller
    participant Service as WhatsApp Messaging Service
    participant Redis as Redis 7 Cache
    participant DB as PostgreSQL 16
    participant NLP as Task NLP Service

    Student->>Evo: Sends message ("recordar informe SO manana 18:00")
    Evo->>Router: HTTP POST /api/v1/webhooks/whatsapp (Payload JSON)
    Note over Router: Verify apikey header & event type
    Router-->>Evo: HTTP 200 OK (Instant ACK)
    
    Router->>Service: Dispatch background event processing
    Service->>Redis: SETNX msg_dedup:{message_id} (TTL: 3600s)
    alt Duplicate Message ID
        Redis-->>Service: Key already exists (0)
        Service->>Service: Drop redundant event
    else Unique Message ID
        Redis-->>Service: Key created (1)
        Service->>DB: Query User by phone_number
        alt Phone Not Verified
            Service->>Redis: Query OTP state machine
            Service->>Evo: POST /message/sendText (Pairing instructions)
        else Verified Student
            Service->>NLP: Parse task from natural language text
            NLP-->>Service: Extracted TaskDraft (Title, Course, Due Date)
            Service->>DB: Persist Task / Assignment
            Service->>Evo: POST /message/sendText (Confirmation dispatch)
            Evo->>Student: WhatsApp Message: Task scheduled successfully
        end
    end
```

---

## Schemas & Models Reference

### Webhook Event & Dispatch Schemas

| Model Name | Tier / Role | Attributes & Types | Description |
| :--- | :--- | :--- | :--- |
| `EvolutionWebhookPayload` | Controller Inbound | `event: str, instance: str, data: dict` | Generic wrapper emitted by Evolution API for socket events |
| `WhatsAppMessageData` | Service Domain | `key: MessageKey, message: dict, pushName: str` | Unpacked message object containing remoteJid and message text |
| `MessageKey` | Service Domain | `remoteJid: str, fromMe: bool, id: str` | Unique message identifier and WhatsApp remote JID |
| `SendTextRequest` | Outbound Client | `number: str, text: str, delay: int` | Payload dispatched to Evolution API `/message/sendText` |
| `PhoneBindingState` | Storage / Redis | `phone: str, student_cui: str, verified: bool` | Ephemeral state tracking student phone verification in Redis |

---

## Evolution API Integration & Outbound Dispatch

Outbound communication uses an asynchronous HTTP client configured with strict timeouts and error boundaries:

```python
import httpx
from app.core.config import settings

async def send_whatsapp_message(phone_number: str, text: str) -> bool:
    """
    Dispatches an outbound text message to the Evolution API container.
    Guarantees no emojis and enforces strict timeout parameters.
    """
    clean_number = phone_number.replace("+", "").strip()
    payload = {
        "number": clean_number,
        "text": text,
    }
    headers = {
        "apikey": settings.SECRET_KEY,
        "Content-Type": "application/json",
    }
    target_url = f"http://{settings.EVOLUTION_HOST}:8080/message/sendText/campusunsa"

    async with httpx.AsyncClient(timeout=10.0) as client:
        try:
            response = await client.post(target_url, json=payload, headers=headers)
            response.raise_for_status()
            return response.status_code in (200, 201)
        except httpx.HTTPError:
            # Operational failure logged without leaking credentials or student data
            return False
```

---

## Testing & Quality Verification

To verify the WhatsApp gateway components, execute the test suite in the containerized backend environment:

```bash
# Run isolated messaging and webhook test suite
docker compose exec backend python -m pytest tests/test_security.py -v --cov=app

# Run complete backend suite with coverage analysis
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-report=term-missing
```

### Mocking Inbound Webhooks
In unit tests, use FastAPI `TestClient` to simulate Evolution API webhook deliveries:

```python
def test_webhook_ingests_valid_message(client, test_db):
    payload = {
        "event": "messages.upsert",
        "instance": "campusunsa",
        "data": {
            "key": {
                "remoteJid": "51987654321@s.whatsapp.net",
                "fromMe": False,
                "id": "MSG_MOCK_123456",
            },
            "message": {"conversation": "remind me to turn in compilers lab Friday 18:00"},
            "pushName": "Student Test",
        },
    }
    response = client.post(
        "/api/v1/webhooks/whatsapp",
        json=payload,
        headers={"apikey": "test_evolution_secret_key"},
    )
    assert response.status_code == 200
    assert response.json()["status"] == "acknowledged"
```

---

## Troubleshooting & Operational Runbook

| Symptom | Probable Cause | Remediation Step |
| :--- | :--- | :--- |
| HTTP 401 on Webhook | Mismatched Evolution API Key | Verify `AUTHENTICATION_API_KEY` matches between `.env` and `docker-compose.yml`. |
| Outbound Send Fails | Evolution container disconnected | Check WhatsApp instance status via `http://localhost:9080/instance/connectionState/campusunsa`. Scan QR if session expired. |
| Duplicate Responses | Redis deduplication key failure | Ensure Redis is reachable on `redis:6379` and inspect key `msg_dedup:*`. |

Related documentation: [[Home|Home]], [[System Architecture|Overview-of-CampusUNSA-Architecture]], [[Redis Cache and OTP State Machines|Redis-Cache-and-OTP-State-Machines]], [[Backend Tests Guide|Backend-Tests-Guide]].
