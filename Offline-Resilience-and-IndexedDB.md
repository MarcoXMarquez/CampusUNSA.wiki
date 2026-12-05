# Offline Resilience and IndexedDB

## Table of Contents
* [Overview and Architectural Context](#overview-and-architectural-context)
* [Service Worker Caching Strategy](#service-worker-caching-strategy)
* [IndexedDB Persistence and Offline Fast-Path](#indexeddb-persistence-and-offline-fast-path)
* [Offline Data Flow](#offline-data-flow)
* [Integration with Periodic Sync and Web Push](#integration-with-periodic-sync-and-web-push)
* [Testing and Quality Verification](#testing-and-quality-verification)

---

## Overview and Architectural Context

Concrete academic buildings across UNSA frequently block mobile carrier signals. CampusUNSA implements an offline-first PWA architecture (`#7`, PR `#104`, PR `#105`) guaranteeing sub-500ms access to tasks, weekly class schedules, next-class countdowns, and university procedure guides even with zero network connectivity.

* **Target Functional Domain:** Codebase Architecture (`architecture_and_core`)
* **Primary Source Files:**
  * Service Worker: `frontend/public/sw.js`
  * Offline Cache & IndexedDB Store: `frontend/src/lib/offline-cache.ts`, `frontend/src/hooks/useCampusSession.ts`
  * Background Sync Hook: `frontend/src/hooks/useAutoAcademicSync.ts`
  * Web Push Integration: `frontend/src/hooks/useWebPush.ts`
* **Associated Issues:** Issue `#7` (PRs `#104`, `#105`), Issue `#167` (PR `#168`)
* **Related Guides:** [[Frontend Architecture and PWA|Frontend-Architecture-and-PWA]], [[Native PWA Web Push Notifications|Native-PWA-Web-Push-Notifications]]

---

## Service Worker Caching Strategy

`frontend/public/sw.js` manages three distinct operational concerns:
1. **App Shell & Static Asset Precaching:** Serves core Next.js routes, icons, and bundled styles offline without depending on any external font CDNs.
2. **Offline Navigator Fast-Path (`#105`):** Immediately resolves navigation requests from cache when the browser reports offline state, avoiding hung network timeouts and keeping hydration within CI performance budgets.
3. **W3C Web Push Listeners (`#167`):** Handles background `push` events to display native deadline notifications and `notificationclick` events to focus or open the CampusUNSA PWA window. See [[Native PWA Web Push Notifications|Native-PWA-Web-Push-Notifications]].

---

## IndexedDB Persistence and Offline Fast-Path

* Student tasks, enrolled courses, weekly schedule blocks, and session metadata are persisted locally in IndexedDB whenever API fetches succeed.
* When connectivity drops, the UI renders cached IndexedDB records immediately and surfaces a non-blocking offline status banner (`"Sin conexion · mostrando datos guardados"`) without clearing loaded state.
* Optimistic UI mutations (such as task completion toggles) reconcile cleanly once connectivity returns.

---

## Offline Data Flow

```mermaid
---
title: CampusUNSA Offline-First Hydration and Cache Reconciliation
---
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 PWA
    participant SW as Service Worker (sw.js)
    participant IDB as IndexedDB Cache
    participant API as FastAPI Backend

    Student->>PWA: Launch CampusUNSA
    PWA->>IDB: Read cached tasks, courses, and schedule
    IDB-->>PWA: Return snapshot (< 500ms)
    PWA-->>Student: Render academic board immediately

    alt Network Offline
        PWA-->>Student: Display non-blocking offline banner
    else Network Online
        PWA->>SW: Fetch fresh /api/v1/tasks & /api/v1/schedule
        SW->>API: Authenticated HTTPS GET
        API-->>SW: Fresh JSON payload
        SW-->>PWA: Deliver updated state
        PWA->>IDB: Persist refreshed snapshot
        PWA-->>Student: Reconcile UI seamlessly
    end
```

---

## Integration with Periodic Sync and Web Push

* **Client-Assisted Sync (`useAutoAcademicSync.ts`):** When the student returns online and opens the PWA, the hook checks staleness timestamps and triggers lightweight background refreshes for Classroom and DUTIC feeds without blocking navigation.
* **Server-Initiated Alerts:** Even when the PWA is closed, Supabase `pg_cron` dispatches encrypted Web Push notifications directly to the service worker for 24h, 1h, and 15m deadline thresholds.

---

## Testing and Quality Verification

```bash
# Run frontend offline cache, session, and auto-sync unit tests
docker compose exec frontend npx vitest run src/hooks/useAutoAcademicSync.test.ts

# Run full frontend test suite
docker compose exec frontend npm run test
```
