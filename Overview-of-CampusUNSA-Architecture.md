# Overview of CampusUNSA Architecture

## Table of Contents
* [System Context & Goals](#system-context--goals)
* [Web Server Anatomy (Layered Architecture)](#web-server-anatomy-layered-architecture)
* [Client Tier: Offline-First PWA](#client-tier-offline-first-pwa)
* [Messaging Tier: WhatsApp Evolution Gateway](#messaging-tier-whatsapp-evolution-gateway)
* [Data Tier: Relational and Caching](#data-tier-relational-and-caching)

---

## System Context & Goals

CampusUNSA operates under an offline-first modular monolithic architecture. Its primary design goal is ensuring sub-500ms data availability inside shielded university campus buildings without dependable cellular network signal.

---

## Web Server Anatomy (Layered Architecture)

Modeled after Oppia's web server architecture, our FastAPI backend isolates responsibilities into three distinct tiers:

```mermaid
---
title: Anatomy of a Web Request in CampusUNSA
---
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 PWA (Browser)
    participant Router as FastAPI Router (/api/v1/)
    participant Service as Business Domain Service
    participant Storage as SQLAlchemy 2.0 / PostgreSQL

    Student->>PWA: Inspect class schedule
    alt Offline Mode
        PWA-->>Student: Return cached schedule from IndexedDB (< 500ms)
    else Online Mode
        PWA->>Router: GET /api/v1/schedule/current
        Note over Router: Verify JWT & institutional @unsa.edu.pe claim
        Router->>Service: Compute next class countdown
        Service->>Storage: Query active course & pavilion
        Storage-->>Service: Return row records
        Service-->>Router: Return ScheduleResponse schema
        Router-->>PWA: HTTP 200 OK (JSON)
        PWA->>PWA: Update local IndexedDB cache
        PWA-->>Student: Render interactive schedule
    end
```

---

## Client Tier: Offline-First PWA

* Built using **Next.js 14 App Router** and **Tailwind CSS**.
* Employs Workbox Service Workers with `StaleWhileRevalidate` caching strategies.
* Stores courses, tasks, and student schedules inside IndexedDB.

---

## Data Tier: Relational and Caching

* **PostgreSQL 16:** Enforces relational integrity across users, courses, coursework, submissions, and tickets.
* **Redis 7:** Manages rate limiting, queue dispatching, and 5-minute (300-second) OTP token lifecycles.
