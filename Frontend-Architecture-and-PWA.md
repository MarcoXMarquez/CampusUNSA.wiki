# Frontend Architecture and Progressive Web App (PWA)

## Table of Contents
* [Overview & Stitch-First Authority](#overview--stitch-first-authority)
* [Application Shell & 5-Tab Navigation Lifecycle](#application-shell--5-tab-navigation-lifecycle)
* [Layered Frontend Implementation](#layered-frontend-implementation)
  * [Presentation Layer: Konsta UI v4 & View Components](#presentation-layer-konsta-ui-v4--view-components)
  * [Hook & State Layer: useAcademicBoard & Optimistic Updates](#hook--state-layer-useacademicboard--optimistic-updates)
  * [Transport & Contract Layer: Centralized API Client & OpenAPI Types](#transport--contract-layer-centralized-api-client--openapi-types)
* [Inviolable Section 3.2 UI Directives](#inviolable-section-32-ui-directives)
* [Six Mandatory Functional States](#six-mandatory-functional-states)
* [Automated Testing Runbook & Verification Gates](#automated-testing-runbook--verification-gates)
* [Cross-References & Related Documentation](#cross-references--related-documentation)

---

## Overview & Stitch-First Authority

The CampusUNSA web client is an offline-resilient Progressive Web Application built with **Next.js 14 (App Router)**, **React 18**, **TypeScript** in strict mode (`no any`), **Tailwind CSS 3.4**, **Konsta UI v4**, **Phosphor Icons**, and **date-fns** (`es` locale). Every screen renders Spanish (`es-PE`) user-facing copy loaded from centralized message catalogs while keeping source code, identifiers, tests, and documentation strictly in technical English.

> [!IMPORTANT]
> Google Stitch (project `4575327637306768444`) and `DESIGN.md` serve as the authoritative visual specification for all screens under `frontend/`. Agents and engineers must preserve Stitch surface colors, spacing tokens, card borders, and typography rather than substituting generic UI templates.

Core UI specifications shipped through November 2026 include:
1. **Onboarding & Authentication (`AuthFlow.tsx`):** 4-slide Stitch welcome carousel paired with institutional `@unsa.edu.pe` Google OAuth and email/password authentication.
2. **First-Time Sync Onboarding (`TareasSyncView.tsx`):** Guided Classroom OAuth + DUTIC Moodle iCal connection banner (`0/2`, `1/2`, `2/2` sources) when a student has no synced courses yet.
3. **Urgency Task Board (`HoyView.tsx` & `TaskDetailSheet.tsx`):** Deadlines grouped into `<24h`, `24-72h`, `>72h`, and completed buckets with optimistic server completion toggles.
4. **Live Class Schedule (`HorarioView.tsx`):** OLED black `#000000` timetable view anchored to `America/Lima` countdowns, shared `A-F` group schedules, and `PENDING_LINK` source resolution.

---

## Application Shell & 5-Tab Navigation Lifecycle

`MainNavigation.tsx` renders the root PWA shell, orchestrating authentication state, active bottom tab selection (`Tareas`, `Horario`, center `+`, `Hugo`, `Ajustes`), theme adaptation (`useDarkBottomBar` for Stitch dark screens), and modal sheets:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant Shell as MainNavigation.tsx
    participant Hook as useAcademicBoard
    participant ApiClient as api-client.ts
    participant FastAPI as Backend (/api/v1/)

    Student->>Shell: Launch PWA at /
    Shell->>ApiClient: Read JWT from campusunsa_token & fetch /auth/me
    alt Unauthenticated
        Shell-->>Student: Render AuthFlow (4-slide onboarding + UNSA login)
    else Authenticated
        Shell->>Hook: Hydrate courses, assignments, and sync statuses
        Hook->>ApiClient: GET /courses/enrolled & GET /courses/assignments
        ApiClient->>FastAPI: HTTP GET with Bearer JWT
        FastAPI-->>ApiClient: AcademicCourse[] & AcademicAssignment[]
        alt No courses synced yet
            Shell-->>Student: Render TareasSyncView (Classroom + DUTIC setup)
        else Active courses synced
            Shell-->>Student: Render HoyView ("Tareas") with 5-tab bottom bar
        end
        Student->>Shell: Tap "Horario" tab
        Shell-->>Student: Switch to HorarioView with dark bottom bar styling
    end
```

---

## Layered Frontend Implementation

Following the architectural modularity rules of the CampusUNSA repository, UI code isolates rendering, state hooks, and network contracts cleanly:

### Presentation Layer: Konsta UI v4 & View Components

Located in `frontend/src/components/`, view modules wrap Konsta UI primitives (`KonstaProvider.tsx`) with accessible touch targets (`>= 44px`), semantic roles (`role="alert"`, `role="status"`), and centralized `es-PE` strings:

* **`AuthFlow.tsx` & `LoginModal.tsx`:** Institutional `@unsa.edu.pe` sign-in views backed by `frontend/src/lib/auth-messages.ts` and local Retina WebP assets in `frontend/public/images/onboarding/`.
* **`TareasSyncView.tsx`:** Displays onboarding sync status cards for Google Classroom and DUTIC Moodle iCal, plus tutorial and iCal subscription modals backed by `taskSyncMessages`.
* **`HoyView.tsx` & `TaskDetailSheet.tsx`:** Renders urgency buckets (`Menos de 24 h`, `De 24 a 72 h`, `Más de 72 h`, `Completadas`) and deep links (`Abrir en Moodle`, `Abrir en Classroom`) inside the detail sheet without fake upload inputs.
* **`HorarioView.tsx`:** Renders the `"Siguiente"` hero card, `"MIS CURSOS"` section with per-course schedule blocks and submission counters, collaborative schedule editor modal, and `PENDING_LINK` catalog linker.
* **`AjustesView.tsx` & `WhatsAppSheet.tsx`:** Centralizes Google Classroom OAuth consent, DUTIC Moodle iCal subscription, WhatsApp 6-digit OTP pairing, and manual refresh actions.

### Hook & State Layer: useAcademicBoard & Optimistic Updates

`frontend/src/hooks/useAcademicBoard.ts` fetches unified enrollments (`/api/v1/courses/enrolled`), assignments (`/api/v1/courses/assignments`), Classroom status, and DUTIC iCal status concurrently, exposing deterministic error/offline flags and optimistic toggles (`PATCH /api/v1/classroom/assignments/{assignment_id}/completion`).

```typescript
// Centralized HTTP wrapper contract in frontend/src/lib/api-client.ts
export function getApiBaseUrl(): string {
  return process.env.NEXT_PUBLIC_API_URL || "/api/v1";
}
```

### Transport & Contract Layer: Centralized API Client & OpenAPI Types

All HTTP transport, Bearer token headers, and error normalization pass exclusively through `frontend/src/lib/api-client.ts`, typed strictly against OpenAPI schemas generated into `frontend/src/types/api.ts`. Direct `fetch` calls using raw `process.env.NEXT_PUBLIC_*` inside component modules are disallowed.

| Module Path | Architectural Responsibility | Governance Constraint |
| :--- | :--- | :--- |
| `frontend/src/lib/api-client.ts` | HTTP calls, env getters (`getApiBaseUrl`, `getGoogleClientId`), schedule/catalog helpers | Only module allowed to read `NEXT_PUBLIC_*` |
| `frontend/src/types/api.ts` | Generated OpenAPI interfaces and route contracts | Zero `any` permitted |
| `frontend/src/lib/auth-messages.ts` | `es-PE` localization catalog for `AuthFlow` | English identifiers, `es-PE` UI copy |
| `frontend/src/lib/task-board-messages.ts` | `es-PE` catalog for `HoyView`, `TareasSyncView`, `HorarioView` | Centralized UI strings |

---

## Inviolable Section 3.2 UI Directives

Static compliance is enforced on every commit and Pull Request via `node scripts/verify-ui-directives.mjs`:

1. **`Rule-3.2.3.1` (No Direct Env Reads in Components):** Components must import `getApiBaseUrl()` and `getGoogleClientId()` from `frontend/src/lib/api-client.ts`.
2. **`Rule-3.2.3.2` (No Fake Status Bars):** Components must never render synthetic `9:41` clock or battery/signal chrome; layouts rely on native `safe-areas` and `viewportFit: "cover"`.
3. **`Rule-3.2.3.3` (No External Web Fonts):** Importing Google Fonts (`next/font/google`, `fonts.googleapis.com`) is banned so offline PWAs paint immediately without network stalls.
4. **No Fake Upload Controls:** Assignment detail sheets expose verified external deep links (`Abrir en Moodle`, `Abrir en Classroom`) instead of unbacked `<input type="file">`.

---

## Six Mandatory Functional States

Every data-driven screen under `frontend/src/components/` (`HoyView`, `HorarioView`) explicitly implements and tests all six operational states:

1. **Loading:** Structural row skeletons (no blocking full-screen spinners).
2. **Empty:** Clear `es-PE` guidance (`"Nada pendiente. Disfruta tu día."` / empty schedule hint).
3. **Offline:** Non-blocking top notice preserving cached data (`"Sin conexión · mostrando datos guardados"`).
4. **Expired Session:** Actionable banner (`"Sesión de Moodle vencida · Reconectar"`) leaving Google Classroom coursework interactive.
5. **Sync Error:** Non-destructive error alert with `"Reintentar"` preserving currently visible records.
6. **Long Content:** Deterministic `line-clamp-2` / ellipsis truncation preventing `390x844` horizontal overflow.

---

## Automated Testing Runbook & Verification Gates

```bash
# Execute Vitest component test suite inside frontend container (7 files, 55 tests passing)
docker compose exec frontend npm run test

# Verify strict TypeScript type checks
docker compose exec frontend npx tsc --noEmit

# Verify Next.js ESLint rules
docker compose exec frontend npm run lint

# Execute Section 3.2 static UI directives gate
node scripts/verify-ui-directives.mjs
```

---

## Cross-References & Related Documentation

* [[Auth and Institutional SSO|Auth-and-Institutional-SSO]] — Onboarding UI flow and institutional authentication.
* [[Academic Task Board Architecture|Academic-Task-Board-Architecture]] — Unified courses, urgency buckets, and `TareasSyncView`.
* [[Class Schedules and Campus Logistics|Class-Schedules-and-Campus-Logistics]] — Stitch `Horario` view and collaborative `course_schedule_blocks`.
* [[Frontend Component Testing|Frontend-Component-Testing]] — Vitest, React Testing Library, and Playwright verification patterns.
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]] — Full 6-gate repository oracle including UI evidence requirements.
* [[Home|Home]] — CampusUNSA knowledge base index.
