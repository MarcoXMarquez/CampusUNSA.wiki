# Welcome to the CampusUNSA Knowledge Base

CampusUNSA is an offline-resilient, centralized academic operating hub engineered for the 25,000+ students and faculty members of Universidad Nacional de San Agustin de Arequipa (UNSA) across its three campuses: Area de Ingenierias, Area de Biomedicas, and Area de Sociales.

This wiki provides comprehensive developer guides, architectural sequence diagrams, integration specifications, and operational runbooks modeled under the structural rigor of the **Oppia** documentation framework.

> [!NOTE]
> CampusUNSA is governed by strict engineering directives: absolute Zero-Emoji policy, English-only repository artifacts, institutional `@unsa.edu.pe` Google OAuth verification, Stitch-First UI standards, and Test-Driven Development (TDD) with >= 80% coverage.

---

## Table of Contents
* [Fast-Track Directory by Contributor Role](#fast-track-directory-by-contributor-role)
* [Recent Architecture and Feature Milestones](#recent-architecture-and-feature-milestones)
* [System Context and Architecture Snapshot](#system-context-and-architecture-snapshot)
* [Core Technology Matrix](#core-technology-matrix)
* [Separation of Concerns and Layered Anatomy](#separation-of-concerns-and-layered-anatomy)
* [Testing and Verification Quickstart](#testing-and-verification-quickstart)
* [Community and Governance Standards](#community-and-governance-standards)

---

## Fast-Track Directory by Contributor Role

Choose the learning pathway that matches your engineering mission:

* **[[New Developers|Contributing-to-CampusUNSA]]:** Containerized setup, coding conventions, Stitch-First UI rules, and your first Pull Request.
* **[[System Architects|Overview-of-CampusUNSA-Architecture]]:** Split-project Vercel Serverless topology, layered backend anatomy, and request lifecycles.
* **[[Security and Identity|Auth-and-Institutional-SSO]]:** Institutional `@unsa.edu.pe` OAuth2 authorization code flow, [[Hybrid Onboarding and Sign-In|Hybrid-Onboarding-and-Sign-In]], and [[RBAC|Role-Based-Access-Control-RBAC]].
* **[[Academic Sync Engineers|Google-Classroom-Sync-Service]]:** Google Classroom, [[DUTIC Moodle iCal Sync|DUTIC-Moodle-Extraction-Service]], current-year filtering, and periodic background sweeps.
* **[[Messaging and AI Engineers|Hugo-Task-Messaging]]:** [[Hugo Knowledge Assistant|Hugo-Knowledge-Assistant]], Telegram Bot, WhatsApp Cloud/Evolution API, and [[Task Bots and Deadline Reminders|Task-Bots-and-Deadline-Reminders]].
* **[[Frontend and PWA Engineers|Frontend-Architecture-and-PWA]]:** Apple iOS design tokens, [[Offline Resilience and IndexedDB|Offline-Resilience-and-IndexedDB]], [[Native PWA Web Push Notifications|Native-PWA-Web-Push-Notifications]], and [[Interface Motion and Dock Navigation|Interface-Motion-and-Dock-Navigation]].
* **[[Quality Assurance|Verification-Oracle-and-Quality-Gates]]:** Zero-emoji gates, Pytest/Vitest suites, UI directives gate, black-box QA, and [[Peak Load Verification|Peak-Load-Verification]].
* **[[DevOps and Production|Production-Deployment-and-Hardening]]:** Vercel (Frontend + Backend Serverless), Supabase PostgreSQL + `pg_cron` + Storage, Upstash TLS Redis, and CI-gated `deploy` promotion.

---

## Recent Architecture and Feature Milestones

The knowledge base has been synchronized with the latest Sprints 6–9 deliveries:

* **Serverless Cloud Migration (#162):** FastAPI backend migrated to Vercel Serverless (`RUNTIME_MODE=serverless` + Fluid Compute) backed by Supabase PostgreSQL (`:6543` / `:5432`) and Upstash TLS Redis. See [[Production Deployment and Hardening|Production-Deployment-and-Hardening]].
* **Periodic Academic Sync & Current-Year Filter (#165):** Automated `pg_cron` + client-assisted refreshes for Google Classroom and DUTIC Moodle with `America/Lima` current-year filtering. See [[Google Classroom Sync Service|Google-Classroom-Sync-Service]] and [[DUTIC Moodle Extraction Service|DUTIC-Moodle-Extraction-Service]].
* **Native PWA Web Push Reminders (#167):** W3C Web Push (RFC 8291 `aes128gcm` + RFC 8292 VAPID ES256) delivering 24h, 1h, and 15m deadline alerts to iOS 16.4+ Home Screen PWAs and Android. See [[Native PWA Web Push Notifications|Native-PWA-Web-Push-Notifications]].
* **Hugo Assistant Workspace & Omnichannel Task Messaging (#135, #142, #144, #155):** Unified in-app RAG assistant, Telegram Bot, WhatsApp Cloud API, and secretarial escalation flow. See [[Hugo Knowledge Assistant|Hugo-Knowledge-Assistant]] and [[Hugo Task Messaging|Hugo-Task-Messaging]].
* **Native Mobile PWA Polish & Gestures (#148, #151, #158, #169):** Gesture-driven Liquid Glass dock, native viewport/status bar synchronization, portal backdrops, and interactive swipe-down-to-dismiss iOS modal sheets. See [[Frontend Architecture and PWA|Frontend-Architecture-and-PWA]] and [[Interface Motion and Dock Navigation|Interface-Motion-and-Dock-Navigation]].
* **Hybrid Auth, OAuth2 Code Exchange & Security Audit (#137, #138, #147):** First-launch onboarding, Google-verified credentials, server-side OAuth2 code flow, and full repository security hardening. See [[Hybrid Onboarding and Sign-In|Hybrid-Onboarding-and-Sign-In]] and [[Security and Reliability Audit|Security-and-Reliability-Audit]].

---

## System Context and Architecture Snapshot

```mermaid
---
title: CampusUNSA Split-Project Serverless and Omnichannel Architecture
---
flowchart LR
    PWA["Next.js 14 PWA<br>(Vercel Frontend / Offline IndexedDB)"]
    Push["W3C Web Push<br>(iOS 16.4+ & Android)"]
    Channels["Messaging Channels<br>(Telegram / WhatsApp Cloud / Evolution)"]
    Backend["FastAPI ASGI Core<br>(Vercel Backend Serverless)"]
    Postgres[("Supabase PostgreSQL 16<br>ACID + Storage + pg_cron")]
    RedisCache[("Upstash Redis 7<br>TLS 300s OTP & Locks")]

    PWA -->|HTTPS / REST| Backend
    Backend -->|VAPID ES256 Push| Push
    Channels -->|Authenticated Webhooks| Backend
    Backend -->|Transaction Pooler :6543| Postgres
    Postgres -->|pg_cron / pg_net Jobs| Backend
    Backend -->|rediss TLS| RedisCache
```

---

## Core Technology Matrix

| Subsystem | Technology Stack | Operational Responsibility |
| :--- | :--- | :--- |
| **Client Frontend** | Next.js 14, React 18, TypeScript, Konsta UI v4, Tailwind CSS | Stitch-first iOS-native PWA, gesture dock (`Tareas`, `Horario`, `+`, `Hugo`, `Ajustes`), IndexedDB cache, Web Push |
| **Backend REST API** | FastAPI, Python 3.11, Pydantic v2, Vercel Fluid Compute | Institutional `@unsa.edu.pe` OAuth2/hybrid auth, course catalog, Classroom/DUTIC sync, Hugo RAG, Web Push, internal cron jobs |
| **Relational Storage** | Supabase PostgreSQL 16, SQLAlchemy 2.0, Alembic | ACID storage for users, courses, schedules, assignments, tickets, `push_subscriptions`, private `lost-found` bucket |
| **Ephemeral Cache** | Upstash Redis 7 (`rediss://`) | 300-second OTP pairing tokens, webhook deduplication, retry queues, distributed job dispatch locks |
| **Messaging Ingress** | Telegram Bot API, Meta WhatsApp Cloud API, Evolution API | Omnichannel Hugo task queries, task creation, and automated deadline reminders |

---

## Separation of Concerns and Layered Anatomy

CampusUNSA isolates backend responsibilities across three tiers:
1. **Controller / Router Layer (`backend/app/api/v1/`):** FastAPI routers enforcing JWT verification, institutional `@unsa.edu.pe` domain bounds, Pydantic v2 validation, and constant-time internal cron authentication across `auth`, `classroom`, `dutic`, `courses`, `tasks`, `schedule`, `tickets`, `hugo`, `push`, `webhooks`, `internal`, and `health`.
2. **Domain Service & Repository Layer (`backend/app/services/`, `backend/app/repositories/`):** Pure business logic including `classroom_sync.py`, `dutic_ical.py`, `year_filter.py`, `academic_sync_dispatch.py`, `web_push.py`, `web_push_reminders.py`, `scheduler_dispatch.py`, and `task_parser.py`.
3. **Storage / Model Layer (`backend/app/models/`, `backend/alembic/`):** SQLAlchemy 2.0 ORM entities mapped to PostgreSQL 16 with safe Alembic `include_object` table filtering.

---

## Testing and Verification Quickstart

All contributors must validate local changes against the deterministic verification oracle:

```bash
# Run complete verification oracle (zero-emoji, Ruff, Pytest coverage >= 80%, Vitest, TSC, UI directives, load gate)
./scripts/verify.sh

# Run backend pytest suite with coverage report
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-report=term-missing

# Validate frontend static UI directives gate
node scripts/verify-ui-directives.mjs
```

---

## Community and Governance Standards

All contributions must follow our core engineering directives:
1. **Zero-Emoji Prohibition:** No emojis in code, docstrings, tests, commits, or documentation.
2. **English-Only Policy:** All repository and wiki artifacts must be authored in standard technical English (Spanish `es-PE` is restricted strictly to user-facing UI product copy).
3. **Automated Verification:** All changes must pass `./scripts/verify.sh` prior to merge.
4. **Conventional Commits:** `<type>(<scope>): <description>` enforced locally and in CI hygiene checks.
