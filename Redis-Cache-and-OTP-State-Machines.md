# Redis Cache and OTP State Machines

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [OTP Lifecycle & State Machine](#otp-lifecycle--state-machine)
* [Request Capacity & Rate Limiting](#request-capacity--rate-limiting)
* [Schemas & Redis Key Taxonomy](#schemas--redis-key-taxonomy)
* [Testing & Quality Verification](#testing--quality-verification)
* [Operational Runbook & Memory Policies](#operational-runbook--memory-policies)

---

## Overview & Architectural Context

The Redis Cache and OTP State Machine infrastructure forms the high-throughput, low-latency ephemeral data layer for the CampusUNSA platform. Built upon an isolated **Redis 7** container, this subsystem fulfills critical non-functional requirements including **REQ-16** (5-Minute OTP Phone Binding), rate-limiting capacity governance, session caching, and webhook idempotency deduplication.

Unlike relational storage in PostgreSQL, Redis manages volatile operational state that requires strict time-to-live (TTL) expiration guarantees. In particular, binding a physical WhatsApp phone number to an authenticated student account requires a cryptographic 6-digit One-Time Password (OTP) that expires after exactly 300 seconds (5 minutes).

* **Target Functional Domain:** In-Memory Caching, Security Tokens & State Machines
* **Primary Source Files:**
  * Client Provider: `backend/app/core/redis.py`
  * Capacity & Rate Limiting: `backend/app/core/request_capacity.py`
  * System Configuration: `backend/app/core/config.py`
  * Authentication Integration: `backend/app/core/security.py`
* **Related Specifications:** [[Auth and Institutional SSO|Auth-and-Institutional-SSO]], [[WhatsApp Gateway and Evolution API|WhatsApp-Gateway-and-Evolution-API]], [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]

> [!IMPORTANT]
> The OTP expiration window is strictly capped at 300 seconds (5 minutes). Stored verification keys must be atomically deleted upon first successful verification to prevent replay attacks and token re-use.

---

## Anatomy of the Service (Layered Architecture)

The Redis integration architecture spans three distinct functional tiers:

```
+-----------------------------------------------------------------------------------+
| 1. Controller Layer (FastAPI APIRouters & Dependencies)                           |
|    - FastAPI dependency injection via get_redis()                                 |
|    - Rate limiting capacity interceptors guarding high-cost endpoints             |
|    - OTP request and verification endpoints under /api/v1/auth/phone              |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service Layer (State Machines & Cryptographic Security)                |
|    - Cryptographic OTP generation (secrets.randbelow)                             |
|    - Verification state transitions: UNVERIFIED -> PENDING_OTP -> VERIFIED        |
|    - Sliding window / token bucket rate limiting algorithms                       |
|    - Inbound webhook idempotency validation (SETNX msg_dedup:{id})               |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage Layer (Redis 7 In-Memory Engine & PostgreSQL Synchronization)          |
|    - Redis 7 instance with volatile-lru eviction policy and persistent AOF        |
|    - PostgreSQL 16 updates on successful verification (users.is_phone_verified)   |
+-----------------------------------------------------------------------------------+
```

### 1. Controller Layer
In `backend/app/core/redis.py`, the global Redis connection pool is exposed through the FastAPI dependency `get_redis()`. Endpoints inject this dependency to perform atomic cache operations without managing raw socket lifecycles.

### 2. Domain Service Layer
The OTP pairing service orchestrates user identity binding. It verifies that the requesting user possesses an active `@unsa.edu.pe` institutional session, generates an unguessable 6-digit code, writes the token with a 300-second TTL to Redis, and triggers outbound WhatsApp transmission via [[WhatsApp Gateway and Evolution API|WhatsApp-Gateway-and-Evolution-API]].

### 3. Storage Layer
The physical data resides in Redis memory, protected by Redis client timeouts (`socket_timeout=5`). Upon successful OTP redemption, the service persists the verified phone number to PostgreSQL in a single ACID transaction.

---

## OTP Lifecycle & State Machine

The following sequence diagram models the verification and pairing lifecycle from initial phone registration to atomic Redis token consumption:

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (PWA / App)
    participant Router as Auth Controller (FastAPI)
    participant Service as OTP State Service
    participant Redis as Redis 7 Ephemeral Store
    participant Evo as Evolution API Gateway
    participant DB as PostgreSQL 16

    Student->>Router: POST /api/v1/auth/phone/request-otp (phone="+51987654321")
    Note over Router: Authenticate JWT (@unsa.edu.pe)
    Router->>Service: generate_and_store_otp(phone)
    Service->>Service: Generate secure 6-digit code (e.g. "482910")
    Service->>Redis: SETEX otp:phone:+51987654321 300 "482910"
    Redis-->>Service: OK (TTL initialized to 300s)
    Service->>Evo: Dispatch WhatsApp template with code
    Evo-->>Student: Deliver WhatsApp verification message
    Router-->>Student: HTTP 200 OK (OTP Sent, expires in 300s)

    Student->>Router: POST /api/v1/auth/phone/verify-otp (code="482910")
    Router->>Service: verify_and_consume_otp(phone, "482910")
    Service->>Redis: GET otp:phone:+51987654321
    alt Token Expired or Not Found (TTL elapsed)
        Redis-->>Service: null
        Service-->>Router: Verification Failed (Expired)
        Router-->>Student: HTTP 400 Bad Request (OTP_EXPIRED)
    else Token Matches
        Redis-->>Service: "482910"
        Service->>Redis: DEL otp:phone:+51987654321
        Note over Redis: Atomic invalidation prevents replay
        Service->>DB: UPDATE users SET phone_number, is_phone_verified=True
        DB-->>Service: Commit confirmed
        Service-->>Router: Verification Succeeded
        Router-->>Student: HTTP 200 OK (Phone Bound Successfully)
    end
```

---

## Request Capacity & Rate Limiting

To safeguard backend services against denial-of-service and brute-force attacks, `backend/app/core/request_capacity.py` leverages Redis to enforce capacity limits:

```python
import time
from redis import Redis

def check_rate_limit(redis_client: Redis, key: str, max_requests: int, window_seconds: int) -> bool:
    """
    Enforces a fixed-window rate limiter in Redis.
    Returns True if the request is permitted, False if limit is exceeded.
    """
    current_bucket = int(time.time() // window_seconds)
    bucket_key = f"ratelimit:{key}:{current_bucket}"
    
    current_count = redis_client.incr(bucket_key)
    if current_count == 1:
        redis_client.expire(bucket_key, window_seconds + 5)
        
    return current_count <= max_requests
```

---

## Schemas & Redis Key Taxonomy

To prevent namespace collisions across microservices sharing the Redis instance, all keys strictly adhere to a standardized taxonomy:

| Key Pattern | Redis Data Type | TTL (Seconds) | Purpose & Invariant |
| :--- | :--- | :--- | :--- |
| `otp:phone:{phone_number}` | `string` | `300` | Stores 6-digit verification code. Deleted immediately upon consumption. |
| `otp:attempts:{phone_number}` | `string` (int) | `300` | Rate limiter tracking failed verification attempts (max 5 before lockout). |
| `msg_dedup:{message_id}` | `string` | `3600` | Deduplication lock for inbound WhatsApp webhook messages. |
| `ratelimit:{ip_or_user}:{bucket}` | `string` (int) | Window + 5 | Request counter for endpoint capacity management. |
| `classroom:sync:{user_id}` | `string` | `1800` | Synchronization status lock preventing concurrent Google Classroom jobs. |

---

## Testing & Quality Verification

The Redis cache subsystem is validated using both containerized integration tests and in-memory test mocks (`fakeredis`):

```bash
# Execute security and capacity tests
docker compose exec backend python -m pytest tests/test_security.py tests/test_request_capacity.py -v

# Run verification with code coverage
docker compose exec backend python -m pytest tests/test_request_capacity.py -v --cov=app/core/request_capacity --cov=app/core/redis
```

### Pytest Verification of OTP Expiration
```python
import pytest
from unittest.mock import MagicMock

def test_otp_expires_after_300_seconds():
    mock_redis = MagicMock()
    phone = "+51987654321"
    
    # Simulate expired key (Redis returns None after 300s)
    mock_redis.get.return_value = None
    
    result = verify_and_consume_otp(mock_redis, phone, "123456")
    assert result is False
    mock_redis.delete.assert_not_called()
```

---

## Operational Runbook & Memory Policies

| Operation | Diagnostic CLI Command | Expected Threshold / Action |
| :--- | :--- | :--- |
| Check Memory Usage | `docker compose exec redis redis-cli info memory` | `used_memory` should stay under 256MB. |
| Inspect Active OTPs | `docker compose exec redis redis-cli keys "otp:phone:*"` | Keys should fluctuate dynamically and auto-expire. |
| Check Eviction Policy | `docker compose exec redis redis-cli config get maxmemory-policy` | Must return `volatile-lru`. |
| Flush Ephemeral Keys | `docker compose exec redis redis-cli --scan --pattern "ratelimit:*" \| xargs redis-cli del` | Clears throttled buckets without dropping OTPs. |

Related documentation: [[Home|Home]], [[Auth and Institutional SSO|Auth-and-Institutional-SSO]], [[WhatsApp Gateway and Evolution API|WhatsApp-Gateway-and-Evolution-API]], [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]].
