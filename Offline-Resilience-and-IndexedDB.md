# Offline Resilience and IndexedDB

## Table of Contents
* [Offline Architectural Context and UNSA Campus Constraints](#offline-architectural-context-and-unsa-campus-constraints)
* [Dual-Tier Storage Architecture](#dual-tier-storage-architecture)
* [Native Service Worker Caching Strategies](#native-service-worker-caching-strategies)
* [Client-Side IndexedDB Schema and Sync Snapshots](#client-side-indexeddb-schema-and-sync-snapshots)
* [End-to-End Offline Read and Reconnection Lifecycle](#end-to-end-offline-read-and-reconnection-lifecycle)
* [Layered Architecture: Frontend Offline Orchestration](#layered-architecture-frontend-offline-orchestration)
* [Offline Capabilities and Storage Strategy Matrix](#offline-capabilities-and-storage-strategy-matrix)
* [Actionable Testing and Verification Runbooks](#actionable-testing-and-verification-runbooks)
* [Related Architecture Documentation](#related-architecture-documentation)

---

## Offline Architectural Context and UNSA Campus Constraints

The physical infrastructure of Universidad Nacional de San Agustin de Arequipa (UNSA)—especially within the Area de Ingenierias and Paucarpata faculties—features dense reinforced concrete pavilions that frequently obstruct 4G and 5G cellular connectivity. Under these real-world conditions, conventional single-page web applications fail completely, preventing students from consulting class schedules, classroom assignments, and exam deadlines.

To solve this challenge, CampusUNSA mandates strict offline-first resilience codified in SRS `REQ-06` and `REQ-37`:
* Cached academic schedules, enrolled course groups, and active task boards render immediately from local storage on reload without falling back to the initial onboarding wizard (`TareasSyncView`) or browser offline error screens (`~150 ms` verified render time in Chromium).
* Switching between `Hoy`, `Horario`, and course tabs works offline seamlessly via unified dual persistence (`localStorage` synchronous read + `IndexedDB` mirror + Service Worker `CacheStorage`).
* Transitioning back online automatically triggers TanStack Query `onlineManager` synchronization, Background Sync notifications, and background session re-validation.

> [!NOTE]
> Offline resilience in CampusUNSA is built exclusively on native Web Platform APIs (`Service Worker` at `frontend/public/sw.js`, `CacheStorage`, `IndexedDB`, and Web App Manifest icons under `frontend/public/icons/`) with zero third-party Workbox runtime dependencies, supporting both development (`next dev`) and standalone production (`next start`) builds cleanly.

---

## Dual-Tier Storage Architecture

CampusUNSA isolates student sessions by JWT subject (`sub`) across local browser persistence layers and backend PostgreSQL/Redis infrastructure:

```mermaid
flowchart TD
    subgraph ClientTier["Client Tier (Next.js 14 PWA)"]
        direction LR
        SW["<b>Native Service Worker (/sw.js)</b><br/>• campusunsa-shell-v1 (App Shell)<br/>• campusunsa-static-v1 (JS/CSS/Icons)<br/>• campusunsa-api-v1 (Scoped GET Fallback)"]
        DualStore["<b>Dual Persistence (offline-db.ts)</b><br/>• Sync localStorage snapshot (< 5 ms)<br/>• IndexedDB campusunsa_offline_v1"]
    end

    subgraph ServerTier["Server Tier (Containerized FastAPI Stack)"]
        direction LR
        RedisCache["<b>Redis 7 In-Memory Cache</b><br/>• Session & OTP State"]
        PostgresDB["<b>PostgreSQL 16 Relational ACID Database</b><br/>• CourseCatalog, Enrollments, ScheduleBlocks"]
    end

    ClientTier -->|"NetworkFirst API Sync (Bearer JWT)"| ServerTier
```

---

## Native Service Worker Caching Strategies

The Progressive Web Application registers `frontend/public/sw.js` at root scope `/` via `frontend/src/lib/pwa-sw.ts` with three differentiated cache buckets:

1. **Pre-Cached App Shell (`campusunsa-shell-v1`, NetworkFirst with 2000 ms timeout):**
   * Pre-caches `/`, `/manifest.webmanifest`, PNG icons (`/icons/icon-192.png`, `/icons/icon-512.png`, `/icons/icon-maskable-512.png`, `/icons/apple-touch-icon.png`), and `/images/onboarding/penguin-logo-minimal.svg`.
   * Navigation requests attempt network delivery with a 2-second abort guard and fall back deterministically to the cached `/` HTML shell offline or during campus "lie-fi" stalls.
2. **Static Assets (`campusunsa-static-v1`, Cache-First + Background Revalidation):**
   * Intercepts `/_next/static/*`, `/icons/*`, `/images/*`, `/manifest.webmanifest`, and fonts/stylesheets/scripts.
   * Serves cached bytes immediately while refreshing in the background when online, guaranteeing fast hydration in both dev and production servers.
3. **Academic & Auth Read Endpoints (`campusunsa-api-v1`, NetworkFirst with 2500 ms timeout + Subject Isolation):**
   * Covers read-only `GET` endpoints including `/api/v1/courses/enrolled`, `/api/v1/courses/assignments`, `/api/v1/courses/catalog`, `/api/v1/courses/pending-links`, `/api/v1/auth/me`, `/api/v1/auth/google/classroom/status`, `/api/v1/dutic/ical/status`, and `/api/v1/health`.
   * Authenticated responses are isolated in cache keys scoped by decoded JWT subject (`/__sw_api_cache/<sub_or_anon>/...`) to prevent cross-student cache leakage on shared devices, and cleared cleanly via `CLEAR_API_CACHE` messaging on logout or HTTP `401`.

---

## Client-Side IndexedDB Schema and Sync Snapshots

Client persistence in `frontend/src/lib/offline-db.ts` initializes IndexedDB database `campusunsa_offline_v1` (version 1) alongside synchronous `localStorage` mirrors (`campusunsa_board:<sub>` and `campusunsa_session:<sub>`):

```typescript
export interface OfflineSessionSnapshot {
  user: UserProfile | null;
  classroomConnected: boolean;
  classroomSyncStatus: string;
  moodleIcalConnected: boolean;
  moodleIcalSyncStatus: string;
}

// IndexedDB Database: "campusunsa_offline_v1" (v1)
// Object Stores keyed by JWT subject (`extractTokenSubject(token)`):
// - "academic_boards": AcademicBoardData (courses, schedule_blocks, assignments, moodleSessionExpired)
// - "session_snapshots": OfflineSessionSnapshot (user profile & platform connection flags)
```

* **Synchronous First-Frame Hydration:** Reading `campusunsa_session:<sub>` and `campusunsa_board:<sub>` synchronously prevents `MainNavigation.tsx` from flashing `TareasSyncView` (`0 de 2 sincronizadas`) during offline reloads before async IndexedDB or network checks settle.
* **Reachability-Aware Integration Statuses:** `fetchIntegrationStatuses()` in `frontend/src/lib/api-client.ts` exposes `classroomReachable` and `moodleReachable` booleans so `hydrateSession()` never overwrites verified cached connections with `false` when offline fetches fail or return cached/offline `503` responses.
* **Account Isolation & Logout Hygiene:** `clearOfflineAccountData(token)` deletes both `localStorage` snapshots and `IndexedDB` records scoped to the active student subject, while `clearSwApiCache()` drops SW API cache entries.

---

## End-to-End Offline Read and Reconnection Lifecycle

The sequence diagram below illustrates how CampusUNSA serves academic data on an offline reload and reconciles state when connectivity returns:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant UI as MainNavigation & useAcademicBoard
    participant IDB as offline-db (localStorage + IndexedDB)
    participant SW as Service Worker (/sw.js)
    participant API as FastAPI Backend (/api/v1)

    Note over Student,SW: Phase 1: Offline Reload (< 500 ms)
    Student->>SW: Navigate / (navigator.onLine == false)
    SW-->>UI: Serve cached shell & /_next/static/* chunks
    UI->>IDB: readSessionSnapshotSync() + readBoardSnapshotSync()
    IDB-->>UI: Cached profile, connection flags, courses, schedules & tasks
    UI-->>Student: Render HoyView / HorarioView + Offline Banner

    Note over Student,API: Phase 2: Reconnection & Automatic Re-Sync
    Student->>UI: Device regains signal (window "online" / SW Background Sync)
    UI->>UI: onlineManager.setOnline(true)
    UI->>SW: NetworkFirst GET /auth/me, statuses, /courses/enrolled, /courses/assignments
    SW->>API: Forward Bearer JWT requests
    API-->>SW: HTTP 200 OK (Fresh JSON)
    SW-->>IDB: Cache scoped response in API_CACHE + writeBoardSnapshot/writeSessionSnapshot
    UI-->>Student: Updated assignments & next-class widget without page reload
```

---

## Layered Architecture: Frontend Offline Orchestration

Offline resilience is organized cleanly across frontend architecture layers:

1. **Transport & Cache Proxy Tier (`frontend/public/sw.js` & `frontend/src/lib/pwa-sw.ts`):**
   * Manages browser Service Worker registration, `SKIP_WAITING`, `CLEAR_API_CACHE`, Background Sync (`campusunsa-academic-sync`), and `CAMPUSUNSA_BACKGROUND_SYNC` client messaging.
2. **Client Persistence Tier (`frontend/src/lib/offline-db.ts`):**
   * Implements subject-scoped persistence with graceful degradation when `indexedDB` or `localStorage` is unavailable in restricted browser environments.
3. **Query & Navigation Orchestration Tier (`frontend/src/hooks/useAcademicBoard.ts`, `frontend/src/lib/api-client.ts`, `frontend/src/components/MainNavigation.tsx`):**
   * Synchronizes TanStack Query `onlineManager`, triggers automatic session/board re-fetches upon reconnect, and safeguards cached connection states via reachability flags.

---

## Offline Capabilities and Storage Strategy Matrix

| Data Entity | Primary Client Store | Server Datastore | Cache / Fetch Strategy | Offline Availability | Cleanup Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Application Shell (`/`) | `campusunsa-shell-v1` | Next.js Standalone | NetworkFirst (2000 ms timeout) | Full Read-Only | Cache version rotation |
| Static Assets & Icons | `campusunsa-static-v1` | Next.js Static / Public | Cache-First + Background Revalidate | Full Read-Only | Cache version rotation |
| Enrolled Courses & Schedules | `localStorage` + `IndexedDB` (`academic_boards`) | PostgreSQL 16 | `NetworkFirst` API + Sync Snapshot | Full Read-Only (`HoyView`, `HorarioView`) | Per-`sub` logout purge |
| Academic Assignments | `localStorage` + `IndexedDB` (`academic_boards`) | PostgreSQL 16 | `NetworkFirst` API + Sync Snapshot | Full Read-Only | Per-`sub` logout purge |
| Session & Integration Flags | `localStorage` + `IndexedDB` (`session_snapshots`) | PostgreSQL 16 / Redis | Reachability-guarded `hydrateSession` | Full Read-Only (No onboarding flash) | Cleared on logout / HTTP 401 |

---

## Actionable Testing and Verification Runbooks

The offline Service Worker and client persistence mechanisms are verified through unit tests, UI compliance gates, and headless Chromium E2E runs:

```bash
# 1. Execute Vitest unit & integration suite (offline-db, pwa-sw, MainNavigation offline/reconnect)
docker compose exec -T frontend npm run test -- --run

# 2. Verify strict TypeScript typing and Next.js production lint
docker compose exec -T frontend npx tsc --noEmit
docker compose exec -T frontend npm run lint

# 3. Verify Stitch-First UI directives compliance
node scripts/verify-ui-directives.mjs

# 4. Run full deterministic verification oracle (Zero-Emoji, Ruff, Pytest, Vitest, Load Perf)
./scripts/verify.sh
```

### E2E Verification Coverage (`frontend/e2e/offline-pwa.spec.ts`)
* Verifies HTTP 200 delivery of `/manifest.webmanifest` and PNG PWA icons (`192x192`, `512x512`, `512x512` maskable, `180x180` apple-touch-icon).
* Confirms active Service Worker controller (`navigator.serviceWorker.controller`) and populated `campusunsa_offline_v1` IndexedDB stores.
* Validates 100% offline reload (`context.setOffline(true)` -> `page.reload()`) renders cached tasks and weekly schedule blocks (`150 ms` light / `152 ms` dark observed in Chromium CDP) without `TareasSyncView` flicker, and reconciles updates automatically upon `context.setOffline(false)`.

---

## Related Architecture Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] - Complete system context and container topology.
* [[Frontend Architecture and PWA|Frontend-Architecture-and-PWA]] - Next.js 14 App Router UI structure and Web App Manifest.
* [[Class Schedules and Campus Logistics|Class-Schedules-and-Campus-Logistics]] - Weekly class schedule matrix and next-class widget.
* [[Academic Task Board Architecture|Academic-Task-Board-Architecture]] - Unified task board synchronization and urgency state model.
* [[Home|Home]] - CampusUNSA knowledge base home page.
