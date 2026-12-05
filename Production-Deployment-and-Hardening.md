# Production Deployment and Hardening

## Table of Contents
* [Overview & Operational Objectives](#overview--operational-objectives)
* [Layered Production Topology](#layered-production-topology)
* [End-to-End Secure Request Lifecycle](#end-to-end-secure-request-lifecycle)
* [Production Environment Configuration](#production-environment-configuration)
* [Security Hardening & Defense-in-Depth](#security-hardening--defense-in-depth)
* [Actionable Deployment Runbook](#actionable-deployment-runbook)
* [Backup, Disaster Recovery & High Availability](#backup-disaster-recovery--high-availability)
* [Monitoring, Telemetry & Health Auditing](#monitoring-telemetry--health-auditing)
* [Troubleshooting & Incident Response](#troubleshooting--incident-response)
* [Related Documentation](#related-documentation)

---

## Overview & Operational Objectives

CampusUNSA delivers critical academic, schedule, and administrative services to the student body and faculty of Universidad Nacional de San Agustín de Arequipa (UNSA). Production deployments must maintain high availability, sub-500ms latency, zero data loss, and ironclad defense against unauthorized access.

Following the Oppia production operations benchmark, CampusUNSA implements an immutable containerized deployment strategy. Production releases are treated as deterministic, repeatable transitions backed by automated health checks, blue-green deployment mechanics, and strict rollbacks.

### Key Operational Invariants
1. **Zero Downtime Transitions:** Application service updates must be executed without interrupting in-flight student requests.
2. **Strict Institutional Boundaries:** All public endpoints enforce HTTPS with TLS 1.3, while Google OAuth authentications are strictly restricted to verified `@unsa.edu.pe` accounts.
3. **Immutability & Non-Root Execution:** All container workloads run under dedicated, unprivileged system accounts inside minimal Alpine Linux base images.

> [!IMPORTANT]
> Never deploy unverified code directly to production. The unified verification oracle (`./scripts/verify.sh`) must pass with exit code 0 prior to triggering any production deployment pipeline.

---

## Layered Production Topology

The production architecture is segregated into three defense-in-depth tiers:

```mermaid
flowchart TD
    subgraph Tier1["1. Edge & Reverse Proxy Layer (Nginx TLS 1.3 / Cloudflare)"]
        direction TB
        T1["• TLS termination, HSTS enforcement, DDoS mitigation, rate limiting<br/>• Path routing: / -> Next.js PWA, /api/v1/ -> FastAPI, /whatsapp/ -> Evolution<br/>• Hardened security headers (CSP, X-Frame-Options, X-Content-Type-Options)"]
    end

    subgraph Tier2["2. Application Service Layer (FastAPI Core & Next.js Standalone)"]
        direction TB
        T2["• Gunicorn process manager with multiple Uvicorn worker threads<br/>• Stateless container scaling across host cores<br/>• RequestCapacityController preventing worker thread pool saturation"]
    end

    subgraph Tier3["3. Storage, Cache & Message Gateway Layer"]
        direction TB
        T3["• PostgreSQL 16 Enterprise with SSL client connections and WAL archiving<br/>• Redis 7 cluster with password authentication and allkeys-lru memory policy<br/>• Evolution API v2 gateway with encrypted SQLite / PostgreSQL session storage"]
    end

    Tier1 --> Tier2
    Tier2 --> Tier3
```

---

## End-to-End Secure Request Lifecycle

The following sequence diagram traces a secure production request traversing the hardened edge proxy to backend services and persistence stores:

```mermaid
sequenceDiagram
    autonumber
    actor User as UNSA Student (PWA / Mobile)
    participant Edge as Edge Nginx (TLS 1.3)
    participant Core as FastAPI Backend (Uvicorn)
    participant Capacity as Request Capacity Guard
    participant Cache as Redis 7 Cache
    participant DB as PostgreSQL 16 DB

    User->>Edge: HTTPS GET /api/v1/classroom/courses
    Note over Edge: Terminate TLS 1.3 & enforce HSTS
    Edge->>Edge: Check rate limit & IP connection bounds
    Edge->>Core: Forward request (X-Forwarded-For, X-Real-IP)
    Core->>Capacity: Check active worker capacity
    Capacity-->>Core: Permit request
    Core->>Core: Validate JWT signature & @unsa.edu.pe claim
    opt Query Cache
        Core->>Cache: GET course_cache:<student_id>
        Cache-->>Core: Cache miss
    end
    Core->>DB: Execute query with indexed lookup
    DB-->>Core: Return course records
    Core->>Cache: SETEX course_cache:<student_id> 300 <payload>
    Core-->>Edge: HTTP 200 OK + JSON payload
    Edge-->>User: Encrypted HTTP 200 OK + Security Headers
```

---

## Production Environment Configuration

Production secrets and operational parameters must be loaded via secure environment variable injection (e.g., Docker Secrets or AWS Parameter Store):

| Variable Name | Required Scope | Production Value / Pattern | Security Purpose |
| :--- | :--- | :--- | :--- |
| `ENVIRONMENT` | All Services | `production` | Disables debug mode and Swagger UI docs in production |
| `SECRET_KEY` | Backend | High-entropy 64-char string | Cryptographic signing key for HS256 JWT tokens |
| `POSTGRES_PASSWORD` | DB & Backend | High-entropy 32-char string | Authenticates application to PostgreSQL 16 |
| `REDIS_PASSWORD` | Cache & Backend | High-entropy 32-char string | Authenticates connections to Redis 7 |
| `GOOGLE_CLIENT_ID` | Auth & Frontend | Institutional OAuth Client ID | Restricts OAuth login flow to verified UNSA client |
| `GOOGLE_CLIENT_SECRET` | Backend Auth | Institutional OAuth Secret | Validates server-to-server Google token exchanges |
| `EVOLUTION_API_KEY` | WhatsApp Gateway | High-entropy 48-char string | Authenticates internal webhook calls to Evolution API |

---

## Security Hardening & Defense-in-Depth

### 1. Hardened HTTP Response Headers
The edge proxy must inject strict security headers on every response:
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline';" always;
```

### 2. Container Security & Non-Root Users
All production container images enforce unprivileged execution:
```dockerfile
# Enforce non-root execution in Dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

---

## Actionable Deployment Runbook

### Phase 1: Pre-Flight Verification
Execute the verification suite locally or in CI before building deployment artifacts:
```bash
# Verify linters, tests, and load performance
./scripts/verify.sh
```

### Phase 2: Building Immutable Production Images
```bash
# Build optimized production containers with build-time secrets
docker compose -f docker-compose.prod.yml build --no-cache
```

### Phase 3: Executing Database Migrations
```bash
# Apply pending schema migrations prior to container rollout
docker compose -f docker-compose.prod.yml run --rm backend alembic upgrade head
```

### Phase 4: Zero-Downtime Service Rollout
```bash
# Start updated containers with health monitoring
docker compose -f docker-compose.prod.yml up -d --remove-orphans
```

### Phase 5: Post-Deployment Smoke Verification
```bash
# Verify edge health endpoint responds within SLA
curl -f https://campus.unsa.edu.pe/api/v1/health || exit 1
```

---

## Backup, Disaster Recovery & High Availability

To protect student records, schedules, and ticket logs from hardware failure or data corruption, automated backups run on an hourly schedule:

### 1. PostgreSQL Relational Database Backup
```bash
# Generate compressed snapshot with consistent transactional state
docker compose exec -T postgres pg_dump -U postgres -d campusunsa -F c -b -v -f /backups/campusunsa_$(date +%Y%m%d_%H%M%S).dump
```

### 2. PostgreSQL Disaster Recovery Restore
```bash
# Restore database from snapshot into fresh container
docker compose exec -T postgres pg_restore -U postgres -d campusunsa -v -c /backups/target_snapshot.dump
```

### 3. Redis Persistence
Redis is configured with Append-Only File (`AOF`) logging enabled:
```conf
appendonly yes
appendfsync everysec
maxmemory 512mb
maxmemory-policy allkeys-lru
```

---

## Monitoring, Telemetry & Health Auditing

CampusUNSA microservices expose standardized health probes for container orchestrators and monitoring agents:
* **Liveness Probe:** `GET /api/v1/health` verifies application process responsiveness.
* **Readiness Probe:** Asserts active connections to PostgreSQL (`pg_isready`) and Redis (`redis-cli ping`).
* **Resource Monitoring:** Docker cgroups monitor memory resident set size (RSS) and core CPU utilization.

> [!NOTE]
> If database response time exceeds 2,000ms or memory utilization exceeds 85%, alerting hooks dispatch incident tickets to system administrators.

---

## Troubleshooting & Incident Response

### 1. High CPU Throttling Under Peak Enrollment Load
* **Symptom:** API latency spikes above 1,500ms; container cgroups report CPU throttling.
* **Resolution:** Increase Uvicorn worker count in Gunicorn configuration (`--workers 4`) and verify PostgreSQL connection pool size matches worker concurrency.

### 2. Redis Out of Memory Errors (`OOM command not allowed`)
* **Symptom:** Redis logs show memory limit reached; session and OTP tokens fail to write.
* **Resolution:** Verify `maxmemory-policy allkeys-lru` is active to evict stale keys and check that OTP tokens carry explicit 300-second TTL expirations.

### 3. TLS Handshake Failures on Edge Proxy
* **Symptom:** `SSL_ERROR_NO_CYPHER_OVERLAP` reported by student browsers.
* **Resolution:** Verify Nginx configuration includes modern cipher suites (`TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256`) and valid certificate chains.

---

## Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Docker Environment and Tooling|Docker-Environment-and-Tooling]]
* [[Database Migrations Guide|Database-Migrations-Guide]]
* [[Continuous Load Testing Procedures|Continuous-Load-Testing-Procedures]]
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]]
* [[Backend Tests Guide|Backend-Tests-Guide]]
* [[Auth and Institutional SSO|Auth-and-Institutional-SSO]]
* [[Home|Home]]


---

## Serverless Cloud Production Topology: Vercel + Supabase + Upstash (#162)

CampusUNSA migrated from container PaaS hosting to a split-project serverless cloud topology (`#162`, PRs `#163` and `#164`; authoritative guide in `docs/deployment/vercel-supabase-upstash-guide.md`).

```mermaid
---
title: Split-Project Serverless Production Topology and CI-Gated Promotion
---
flowchart LR
    U[Student Browser / PWA] --> FE[Vercel Frontend: Next.js 14]
    FE -->|HTTPS REST API| BE[Vercel Backend: FastAPI Serverless]
    TG[Telegram / WhatsApp Webhooks] -->|HTTPS POST| BE
    BE -->|Transaction Pooler :6543 + NullPool| S[(Supabase PostgreSQL 16)]
    BE -->|rediss TLS| R[(Upstash Redis 7)]
    CRON[Supabase pg_cron + pg_net] -->|POST /api/v1/internal/jobs/dispatch| BE
```

### Core Platform Components
* **Vercel Project 1 (`frontend/`, Production Branch `deploy`):** Hosts the Next.js 14 PWA (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_GOOGLE_CLIENT_ID`).
* **Vercel Project 2 (`backend/`, Production Branch `deploy`):** Runs FastAPI via Vercel Fluid Compute (`backend/api/index.py`, `backend/vercel.json`, `RUNTIME_MODE=serverless`, `MAX_INFLIGHT_REQUESTS=6`, native FastAPI routing without legacy rewrites). Enforces 3 MiB photo / 4 MiB PDF ceilings to stay safely below Vercel Hobby's 4.5 MiB request body limit.
* **Supabase (PostgreSQL 16 + Storage + `pg_cron`):**
  * Transaction Pooler (`:6543`, `?sslmode=require`) for runtime `DATABASE_URL` with SQLAlchemy `NullPool`.
  * Session Pooler (`:5432`) stored in GitHub Actions secret `DATABASE_MIGRATION_URL` for automated `alembic upgrade head` prior to promotion.
  * Private Storage bucket `lost-found` (`LOST_FOUND_STORAGE_*`).
  * `pg_cron` + `pg_net` (`docs/deployment/supabase-pg-cron-setup.sql`) calling `/api/v1/internal/jobs/dispatch` every 2 minutes and `/api/v1/internal/jobs/sync-academic` periodically using Supabase Vault secrets (`campusunsa_api_url`, `campusunsa_cron_secret`).
  * Daily Vercel cron (`0 8 * * *` -> `/api/v1/health`) keeping Supabase Free active past its 7-day inactivity threshold.
* **Upstash Redis 7 (`rediss://`):** Stores 300-second OTP codes, webhook deduplication, retry queues, and distributed dispatch locks.
* **CI-Gated Promotion (`.github/workflows/promote-deploy.yml`):** Only commits that pass all `ci.yml` gates on `main` trigger automated Alembic migrations and promote the protected `deploy` branch to Vercel.
* **Native Web Push & Messaging Secrets:** Configure `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` (see [[Native PWA Web Push Notifications|Native-PWA-Web-Push-Notifications]]) and Telegram / WhatsApp Cloud tokens (see [[Hugo Task Messaging|Hugo-Task-Messaging]]).
