# Welcome to the CampusUNSA Knowledge Base

CampusUNSA is an offline-resilient, centralized academic operating hub engineered for the 25,000+ students and faculty members of Universidad Nacional de San Agustin de Arequipa (UNSA) across its three campuses: Area de Ingenierias, Area de Biomedicas, and Area de Sociales.

This wiki provides comprehensive developer guides, architectural sequence diagrams, integration specifications, and administrative workflows modeled under the high-rigor standards of the **Oppia** documentation framework.

---

## Fast-Track Directory by Contributor Role

Choose the learning pathway that matches your mission:

* **[[New Developers|Contributing-to-CampusUNSA]]:** 5-minute containerized setup, coding standards, and your first PR.
* **[[System Architects|Overview-of-CampusUNSA-Architecture]]:** C4 Level 1 context, Level 2 container topologies, and request lifecycles.
* **[[Integrators & Security|Auth-and-Institutional-SSO]]:** Google Workspace OAuth2 (@unsa.edu.pe) and Evolution API WhatsApp gateways.
* **[[Quality Assurance|Verification-Oracle-and-Quality-Gates]]:** Zero-emoji policies, Pytest coverage >= 80%, and verification runbooks.
* **[[Administrative Staff|Secretarial-Helpdesk-and-Ticketing]]:** Bureaucracy flowcharts and secretarial handoff queues.

---

## Core System Architecture Snapshot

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

## Community & Governance Standards

All contributions must follow our core engineering directives:
1. **Zero-Emoji Prohibition:** No emojis in code, docstrings, tests, or documentation.
2. **English-Only Policy:** All repository and wiki artifacts must be authored in technical English.
3. **Automated Verification:** All changes must pass `./scripts/verify.sh` prior to merge.
