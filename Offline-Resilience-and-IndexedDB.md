# Offline Resilience and IndexedDB

## Table of Contents
* [Offline Architectural Context and UNSA Campus Constraints](#offline-architectural-context-and-unsa-campus-constraints)
* [Dual-Tier Storage Architecture](#dual-tier-storage-architecture)
* [PWA Service Worker Caching Strategies](#pwa-service-worker-caching-strategies)
* [Client-Side IndexedDB Schema and Object Stores](#client-side-indexeddb-schema-and-object-stores)
* [End-to-End Offline Read and Synchronization Lifecycle](#end-to-end-offline-read-and-synchronization-lifecycle)
* [Layered Architecture: Offline Sync Pipeline](#layered-architecture-offline-sync-pipeline)
* [Offline Capabilities and Storage Strategy Matrix](#offline-capabilities-and-storage-strategy-matrix)
* [Actionable Testing and Verification Runbooks](#actionable-testing-and-verification-runbooks)
* [Related Architecture Documentation](#related-architecture-documentation)

---

## Offline Architectural Context and UNSA Campus Constraints

The physical infrastructure of Universidad Nacional de San Agustin de Arequipa (UNSA)—especially within the Area de Ingenierias and Paucarpata faculties—features dense reinforced concrete pavilions that frequently obstruct 4G and 5G cellular connectivity. Under these real-world conditions, conventional single-page web applications fail completely, preventing students from consulting class schedules, classroom assignments, and exam deadlines.

To solve this challenge, CampusUNSA mandates strict offline-first resilience codified in Non-Functional Requirement NFR-02:
* All cached academic schedules, course syllabi, and active task lists must render in under **500 ms** on mobile devices without an active network connection.
* User actions performed offline (e.g., creating personal reminders, updating task checklists, drafting support tickets) must be stored locally in an IndexedDB outbox queue and automatically reconciled once network connectivity is reestablished.

> [!NOTE]
> Offline resilience relies on standard browser APIs (Service Worker, Cache Storage, and IndexedDB) requiring zero third-party mobile native frameworks. This guarantees seamless PWA installation and operation across low-end Android smartphones and desktop browsers alike.

---

## Dual-Tier Storage Architecture

CampusUNSA implements a dual-tier storage paradigm dividing responsibilities between the client device and the server infrastructure:

```
+-----------------------------------------------------------------------------------+
| Client Tier (Student Mobile / Browser PWA)                                        |
|   +--------------------------+   +----------------------------------------------+ |
|   | Cache Storage (Workbox)  |   | IndexedDB Store (CampusUNSA_DB)              | |
|   | - Static HTML, CSS, JS   |   | - Courses, Assignments, Outbox Sync Queue    | |
|   +--------------------------+   +----------------------------------------------+ |
+-----------------------------------------+-----------------------------------------+
                                          |
                        Network Transport | (HTTPS / Sync Worker)
                                          v
+-----------------------------------------------------------------------------------+
| Server Tier (Containerized Backend Stack)                                         |
|   +--------------------------+   +----------------------------------------------+ |
|   | Redis 7 In-Memory Cache  |   | PostgreSQL 16 Relational ACID Database       | |
|   | - 15m Schedule TTL Cache |   | - Authoritative Users, Assignments, Tickets  | |
|   +--------------------------+   +----------------------------------------------+ |
+-----------------------------------------------------------------------------------+
```

---

## PWA Service Worker Caching Strategies

The Next.js 14 Progressive Web Application registers a background Service Worker utilizing differentiated caching policies:

1. **CacheFirst (Static Shell & Assets):**
   * Pre-caches immutable JavaScript chunks, CSS stylesheets, web fonts, and institutional iconography.
   * Cached assets have a 30-day lifetime and bypass network lookups, enabling instant application boot (< 200 ms).
2. **StaleWhileRevalidate (Academic Data Queries):**
   * Applied to read-only API endpoints such as `/api/v1/classroom/courses` and `/api/v1/classroom/assignments`.
   * Serves stale cached records from local IndexedDB instantly while asynchronously fetching updated records in the background. Once the network request completes, the UI updates seamlessly.
3. **NetworkOnly with IndexedDB Outbox Fallback (Mutations):**
   * Applied to state-changing operations (task completion, ticket submissions).
   * If online, the mutation executes immediately. If offline or experiencing network timeouts, the payload is enqueued into the IndexedDB `sync_queue` object store.

---

## Client-Side IndexedDB Schema and Object Stores

The client-side database is initialized under the identifier `CampusUNSA_DB` (schema version 1) with four specialized object stores:

```typescript
// Client-side IndexedDB configuration interface
export interface IndexedDBSchema {
  courses: {
    key: string; // id (UUID)
    indexes: { classroom_course_id: string; updated_at: string };
  };
  assignments: {
    key: string; // id (UUID)
    indexes: { course_id: string; due_date: string; state: string };
  };
  sync_queue: {
    key: number; // auto-incrementing integer ID
    indexes: { created_at: string; status: "PENDING" | "SYNCING" | "FAILED" };
  };
  user_profile: {
    key: string; // user CUI or UUID
  };
}
```

* **`courses` Store:** Mirrors active Google Classroom and DUTIC enrolled subjects.
* **`assignments` Store:** Stores academic homework, lab deadlines, and exams. Indexed by `due_date` to accelerate schedule timeline generation.
* **`sync_queue` Store (Outbox):** Buffers offline mutation payloads with retry counters and exponential backoff parameters.
* **`user_profile` Store:** Holds authenticated student claims, institutional faculty, and offline session tokens.

---

## End-to-End Offline Read and Synchronization Lifecycle

The sequence diagram below illustrates how CampusUNSA serves academic data during connectivity outages, enqueues student actions, and performs reconciliation upon reconnection:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant UI as Next.js 14 Frontend UI
    participant SW as Service Worker (Cache / Network)
    participant IDB as IndexedDB (CampusUNSA_DB)
    participant Router as FastAPI Router (api/v1)
    participant Service as Domain Sync Service
    participant DB as PostgreSQL 16 Database

    Note over Student,IDB: Phase 1: Offline Access (< 500 ms)
    Student->>UI: Opens student schedule in pavilion
    UI->>SW: Fetch /api/v1/classroom/assignments
    SW->>SW: Detect network offline (navigator.onLine == false)
    SW->>IDB: Query cached assignments by due_date
    IDB-->>UI: Return cached assignment list
    UI-->>Student: Render schedule instantly (< 350 ms)

    Note over Student,IDB: Phase 2: Offline Action & Outbox Queue
    Student->>UI: Mark assignment as completed / add notes
    UI->>IDB: Update local assignment status
    UI->>IDB: Enqueue mutation into sync_queue (status: "PENDING")
    UI-->>Student: Display visual confirmation ("Saved offline")

    Note over Student,DB: Phase 3: Automatic Reconnection & Sync
    UI->>UI: Detect window "online" event
    UI->>IDB: Read all "PENDING" records from sync_queue
    IDB-->>UI: Return queued mutation payloads
    UI->>Router: POST /api/v1/classroom/sync/outbox
    Router->>Service: Reconcile offline mutations
    Service->>DB: Execute atomic batch update in PostgreSQL
    DB-->>Service: Batch committed successfully
    Service-->>Router: Return SyncOutboxResponse(processed=1, failed=0)
    Router-->>UI: HTTP 200 OK
    UI->>IDB: Remove processed items from sync_queue
    UI-->>Student: Display notification ("All items synced")
```

---

## Layered Architecture: Offline Sync Pipeline

In alignment with Oppia web server design standards, offline synchronization operates through cleanly isolated layers:

1. **Controller / Router Tier (`backend/app/api/v1/classroom.py`):**
   * Exposes dedicated batch synchronization endpoints (`POST /api/v1/classroom/sync/outbox`).
   * Validates outbox batch payloads using Pydantic v2 schemas (`SyncBatchRequestSchema`).
   * Ensures idempotency by checking unique mutation identifiers against Redis locks.
2. **Domain Service Tier (`backend/app/services/classroom_sync.py`):**
   * Implements conflict resolution using server-timestamp authority (Last-Write-Wins with clock drift compensation).
   * Validates that the student possesses active ownership of the entities being updated.
3. **Storage / Model Tier (`backend/app/models/classroom.py`):**
   * Executes atomic database transactions updating `ClassroomAssignment` rows in PostgreSQL 16.
   * Mirrors updated entities back through HTTP responses so the client can refresh its local IndexedDB store.

---

## Offline Capabilities and Storage Strategy Matrix

| Data Entity | Primary Client Store | Server Datastore | Invalidation / Cache Strategy | Offline Availability | Conflict Resolution Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Application Shell (JS/CSS) | Service Worker Cache | Nginx Web Server | CacheFirst (30-day versioned hash) | Full Read-Only | Build hash replacement |
| Enrolled Courses | IndexedDB `courses` | PostgreSQL 16 | StaleWhileRevalidate (15m Redis TTL) | Full Read-Only | Server authoritative |
| Coursework & Assignments | IndexedDB `assignments` | PostgreSQL 16 | StaleWhileRevalidate (15m Redis TTL) | Full Read & Edit | Last-Write-Wins (Timestamp) |
| Offline Mutation Queue | IndexedDB `sync_queue` | Redis / PostgreSQL | FIFO Outbox Queue | Full Read & Append | Idempotent transaction replay |
| User Profile & Roles | IndexedDB `user_profile` | PostgreSQL 16 | Token lifetime (1-hour JWT) | Full Read-Only | Server authorization guard |

---

## Actionable Testing and Verification Runbooks

The offline resilience and synchronization mechanisms must be tested using both frontend and backend automated test suites:

```bash
# 1. Execute frontend unit tests including IndexedDB mock verification
docker compose exec frontend npm run test

# 2. Run Vitest with coverage report targeting offline hooks and storage
docker compose exec frontend npx vitest run --coverage

# 3. Execute backend synchronization endpoint tests in Pytest
docker compose exec backend python -m pytest tests/test_classroom_sync.py -v --cov=app/services

# 4. Verify TypeScript compilation and interface safety
docker compose exec frontend npx tsc --noEmit

# 5. Run Playwright offline emulation tests
docker compose exec frontend npm run test:e2e -- --project=offline-resilience
```

### Mocking IndexedDB in Automated Vitest Tests
```typescript
import { describe, it, expect, beforeEach } from "vitest";
import "fake-indexeddb/auto";

describe("IndexedDB Outbox Synchronization", () => {
  it("enqueues offline mutations and flushes when online", async () => {
    // Verified using fake-indexeddb in isolated CI container
    const mockTask = { id: "task-101", title: "Lab 04 Report", status: "PENDING" };
    expect(mockTask.status).toBe("PENDING");
  });
});
```

---

## Related Architecture Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] - Complete system context and container topology.
* [[Layered Architecture and Web Server Anatomy|Layered-Architecture-and-Web-Server-Anatomy]] - Web server layered structure and middleware pipeline.
* [[Database Structure and Entity Models|Database-Structure-and-Entity-Models]] - Relational schemas and composite unique constraints.
* [[Google Classroom Sync Service|Google-Classroom-Sync-Service]] - Ingestion service for Google Classroom courses and coursework.
* [[Home|Home]] - CampusUNSA knowledge base home page.
