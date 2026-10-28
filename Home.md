# Welcome to the CampusUNSA Knowledge Base

CampusUNSA is an offline-resilient, centralized academic operating hub engineered for the 25,000+ students and faculty members of Universidad Nacional de San Agustin de Arequipa (UNSA) across its three major campuses: Area de Ingenierias, Area de Biomedicas, and Area de Sociales.

This wiki provides comprehensive developer guides, architectural sequence diagrams, integration specifications, and administrative workflows modeled under the high-rigor standards of the **Oppia** documentation framework.

> [!NOTE]
> CampusUNSA is governed by strict engineering directives: absolute Zero-Emoji policy, English-only repository artifacts, institutional `@unsa.edu.pe` Google OAuth verification, and Test-Driven Development (TDD) with >= 80% coverage.

---

## Table of Contents
* [Fast-Track Directory by Contributor Role](#fast-track-directory-by-contributor-role)
* [System Context and Architecture Snapshot](#system-context-and-architecture-snapshot)
* [Core Technology Matrix](#core-technology-matrix)
* [Separation of Concerns and Layered Anatomy](#separation-of-concerns-and-layered-anatomy)
* [Testing and Verification Quickstart](#testing-and-verification-quickstart)
* [Community and Governance Standards](#community-and-governance-standards)

---

## Fast-Track Directory by Contributor Role

Choose the learning pathway that matches your engineering mission:

* **[[New Developers|Contributing-to-CampusUNSA]]:** 5-minute containerized setup, coding standards, and your first Pull Request.
* **[[System Architects|Overview-of-CampusUNSA-Architecture]]:** C4 Level 1 context, Level 2 container topologies, and request lifecycles.
* **[[Integrators & Security|Auth-and-Institutional-SSO]]:** Google Workspace OAuth2 (@unsa.edu.pe) and Evolution API WhatsApp gateways.
* **[[Quality Assurance|Verification-Oracle-and-Quality-Gates]]:** Zero-emoji policies, Pytest coverage >= 80%, and verification runbooks.
* **[[Administrative Staff|Secretarial-Helpdesk-and-Ticketing]]:** Bureaucracy flowcharts and secretarial handoff queues.

---

## System Context and Architecture Snapshot

```mermaid
---
title: CampusUNSA Dual-Channel High-Level Architecture
---
flowchart LR
    PWA["Next.js 14 PWA<br>(Offline / IndexedDB)"]
    WhatsApp["WhatsApp Ingress<br>(Evolution API Gateway)"]
    Backend["FastAPI Core Service<br>(Python 3.11 / REST)"]
    Postgres[("PostgreSQL 16<br>ACID Relational Storage")]
    RedisCache[("Redis 7<br>300s OTP & Queues")]

    PWA -->|HTTPS / REST| Backend
    WhatsApp -->|Webhook Events| Backend
    Backend --> Postgres
    Backend --> RedisCache
```

---

## Core Technology Matrix

The platform harmonizes modern web performance with institutional security bounds:

| Subsystem | Technology Stack | Operational Responsibility |
| :--- | :--- | :--- |
| **Client Frontend** | Next.js 14, React 18, Tailwind CSS | Offline-first PWA, IndexedDB caching, task board |
| **Backend REST API** | FastAPI, Python 3.11, Pydantic v2 | Institutional OAuth, sync engines, ticketing |
| **Relational Storage** | PostgreSQL 16, SQLAlchemy 2.0 | ACID transaction boundary, student & course models |
| **Ephemeral Cache** | Redis 7, redis-py | 300s OTP pairing tokens, rate limiting, queues |
| **Messaging Ingress** | Evolution API, Baileys | Omnichannel WhatsApp webhook ingest & outbound alerts |

---

## Separation of Concerns and Layered Anatomy

CampusUNSA isolates responsibilities into three foundational backend tiers:
1. **Controller / Router Layer:** Handled by FastAPI routers (`app/api/v1/endpoints/`), enforcing JWT verification, request validation, and HTTP status codes.
2. **Service Layer:** Business logic encapsulated in `app/services/` (e.g. `classroom_sync.py`, `dutic_scraper.py`, `task_nlp.py`).
3. **Storage / Model Layer:** SQLAlchemy 2.0 ORM entities in `app/models/` mapped to PostgreSQL 16 tables with Alembic versioning.

---

## Testing and Verification Quickstart

All contributors must validate local changes against our deterministic verification oracle:

```bash
# Verify entire test suite, linters, and zero-emoji compliance
./scripts/verify.sh

# Run backend pytest suite with branch coverage gate
docker compose exec backend python -m pytest tests/ -v --cov=app --cov-report=term-missing
```

---

## Community and Governance Standards

All contributions must follow our core engineering directives:
1. **Zero-Emoji Prohibition:** No emojis in code, docstrings, tests, or documentation.
2. **English-Only Policy:** All repository and wiki artifacts must be authored in technical English.
3. **Automated Verification:** All changes must pass `./scripts/verify.sh` prior to merge.
4. **Conventional Commits:** `<type>(<scope>): <description>` validated locally by `.githooks/commit-msg`.
