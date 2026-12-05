# Native PWA Web Push Notifications

## Table of Contents
* [Overview and Architectural Context](#overview-and-architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Subscription and Reminder Delivery Lifecycle](#subscription-and-reminder-delivery-lifecycle)
* [API Endpoints and Data Models](#api-endpoints-and-data-models)
* [VAPID Key Provisioning and iOS Requirements](#vapid-key-provisioning-and-ios-requirements)
* [Testing and Quality Verification](#testing-and-quality-verification)

---

## Overview and Architectural Context

Native PWA Web Push (`#167`, PR `#168`) delivers deadline alerts directly to students' iOS 16.4+ (installed Home Screen PWA) and Android devices without requiring external Telegram or WhatsApp bots. Notifications fire 24 hours, 1 hour, and 15 minutes before pending deadlines across Google Classroom, DUTIC Moodle, and manual tasks, reusing the existing 2-minute Supabase `pg_cron` job dispatcher (`POST /api/v1/internal/jobs/dispatch`).

* **Target Functional Domain:** Codebase Architecture & Offline-First PWA (`architecture_and_core`)
* **Primary Source Files:**
  * Backend Router: `backend/app/api/v1/push.py`
  * Cryptographic Sender (RFC 8291 + RFC 8292): `backend/app/services/messaging/web_push.py`
  * Reminder Scheduler: `backend/app/services/messaging/web_push_reminders.py`, `backend/app/services/jobs/scheduler_dispatch.py`
  * Persistence Model & Migration: `backend/app/models/push_subscription.py`, `backend/alembic/versions/k84a2b3c4d5e_add_push_subscriptions.py`
  * Frontend Service Worker & UI: `frontend/public/sw.js`, `frontend/src/hooks/useWebPush.ts`, `frontend/src/lib/web-push.ts`, `frontend/src/components/views/ajustes/PushNotificationSection.tsx`
* **Associated Issues:** Issue `#167` (PR `#168`)
* **Related Guides:** [[Offline Resilience and IndexedDB|Offline-Resilience-and-IndexedDB]], [[Production Deployment and Hardening|Production-Deployment-and-Hardening]]

---

## Anatomy of the Service (Layered Architecture)

1. **Controller Layer (`backend/app/api/v1/push.py`):** Mounted under `/api/v1/push`. Enforces JWT authentication and `@unsa.edu.pe` institutional email verification, validates HTTPS push endpoints against SSRF/private network targets (`validate_push_endpoint`), manages device subscriptions, and triggers live verification alerts.
2. **Cryptographic & Reminder Service Layer (`web_push.py`, `web_push_reminders.py`):** Implements W3C Web Push payload encryption using RFC 8291 (`aes128gcm`) and VAPID ES256 JWT authentication (RFC 8292). Automatically prunes stale or revoked device endpoints (`HTTP 404` / `410 Gone`) on delivery failure.
3. **Storage & PWA Client Layer:** Stores per-device `endpoint`, `p256dh`, `auth`, `user_agent`, and `last_used_at` in `push_subscriptions` (PostgreSQL 16). The client registers subscriptions through `navigator.serviceWorker.ready.pushManager.subscribe(...)` and renders system notifications via `frontend/public/sw.js` `push` and `notificationclick` listeners.

---

## Subscription and Reminder Delivery Lifecycle

```mermaid
---
title: Native PWA Web Push Subscription and Scheduled Reminder Flow
---
sequenceDiagram
    autonumber
    actor Student as UNSA Student (iOS / Android PWA)
    participant SW as Service Worker (sw.js)
    participant API as FastAPI (/api/v1/push)
    participant DB as Supabase PostgreSQL 16
    participant Cron as Supabase pg_cron
    participant PushSvc as Browser Push Service (APNs / FCM)

    Student->>API: GET /api/v1/push/config
    API-->>Student: { configured: true, public_key, subscription_count }
    Student->>SW: pushManager.subscribe(applicationServerKey)
    SW-->>Student: PushSubscription (endpoint, p256dh, auth)
    Student->>API: POST /api/v1/push/subscriptions
    API->>DB: Upsert PushSubscription row
    API-->>Student: HTTP 201 Created

    loop Every 2 minutes
        Cron->>API: POST /api/v1/internal/jobs/dispatch
        API->>DB: Query pending tasks due in 24h / 1h / 15m
        API->>PushSvc: Encrypted RFC 8291 payload + VAPID ES256 JWT
        PushSvc-->>SW: Push event delivered to device
        SW-->>Student: Display native OS notification
    end
```

---

## API Endpoints and Data Models

### REST Endpoints (`/api/v1/push`)
| Method | Endpoint | Response | Responsibility |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/push/config` | `PushConfigResponse` | Returns VAPID configuration status, public key, and active device count |
| `POST` | `/api/v1/push/subscriptions` | `PushSubscriptionResponse` (`201`) | Validates and upserts a device push subscription for the current student |
| `DELETE` | `/api/v1/push/subscriptions` | `204 No Content` | Removes a specific device endpoint owned by the current student |
| `POST` | `/api/v1/push/test` | `PushTestResponse` | Sends an immediate verification notification and prunes `410 Gone` endpoints |

### Persistence Schema (`push_subscriptions`)
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `UUID` (PK) | Unique subscription identifier |
| `user_id` | `UUID` (FK -> `users.id`) | Owning institutional student |
| `endpoint` | `TEXT` (Unique) | HTTPS push service endpoint validated against non-public hosts |
| `p256dh` | `TEXT` | Client P-256 ECDH public key (base64url) |
| `auth` | `TEXT` | Client 16-byte authentication secret (base64url) |
| `user_agent` | `VARCHAR(255)` | Truncated browser/device identifier |
| `last_used_at` | `TIMESTAMPTZ` | Timestamp of last successful delivery |

---

## VAPID Key Provisioning and iOS Requirements

1. Generate a P-256 VAPID key pair locally (never commit `VAPID_PRIVATE_KEY` to git):
   ```bash
   python3 -c "from app.services.messaging.web_push import generate_vapid_keypair; pub, priv = generate_vapid_keypair(); print('VAPID_PUBLIC_KEY=' + pub); print('VAPID_PRIVATE_KEY=' + priv)"
   ```
2. Configure `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT` (`mailto:soporte@campusunsa.edu.pe`) in Vercel Backend environment variables.
3. **iOS 16.4+ Requirement:** Safari only exposes `PushManager` for installed standalone PWAs. Students on iOS must tap **Share -> Add to Home Screen** and launch CampusUNSA from the Home Screen icon before enabling notifications in **Ajustes**.

---

## Testing and Quality Verification

```bash
# Backend unit tests (RFC 8291 encryption, VAPID signing, SSRF endpoint validation, reminder windows)
docker compose exec backend python -m pytest tests/test_web_push.py -v

# Frontend PushNotificationSection and hook unit tests
docker compose exec frontend npx vitest run src/components/views/ajustes/PushNotificationSection.test.tsx
```
