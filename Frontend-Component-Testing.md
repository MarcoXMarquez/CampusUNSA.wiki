# Frontend Component Testing

## Table of Contents
* [Overview & Frontend Testing Philosophy](#overview--frontend-testing-philosophy)
* [Layered Architecture in the Frontend](#layered-architecture-in-the-frontend)
* [Component Test Execution Lifecycle](#component-test-execution-lifecycle)
* [Test Environment & Vitest Configuration](#test-environment--vitest-configuration)
* [Component Test Suite Taxonomy](#component-test-suite-taxonomy)
* [Testing Patterns & Mocking Strategies](#testing-patterns--mocking-strategies)
* [Actionable Testing Runbook](#actionable-testing-runbook)
* [Black-Box Browser Tests](#black-box-browser-tests)
* [Quality Gates & TypeScript Verification](#quality-gates--typescript-verification)
* [Troubleshooting & Common Failure Modes](#troubleshooting--common-failure-modes)
* [Related Documentation](#related-documentation)

---

## Overview & Frontend Testing Philosophy

The CampusUNSA Progressive Web Application (PWA) is engineered using Next.js 14 App Router, React 18, TypeScript, and Tailwind CSS. To guarantee offline reliability and resilient user experiences across university campus environments, the frontend employs a rigorous component testing strategy governed by Vitest and React Testing Library.

Our frontend testing approach prioritizes behavioral verification over implementation details:
1. **User-Centric Testing:** Components are tested according to how university students and professors interact with them (using ARIA roles, accessible labels, and visible text) rather than inspecting internal state variables.
2. **Deterministic Mocking:** Network requests to backend FastAPI endpoints, Google Identity Services, and browser IndexedDB caches are intercepted and mocked to avoid flaky network tests.
3. **Strict TypeScript Discipline:** Zero usage of the `any` keyword is permitted. All component props, API contracts, and test fixtures must strictly conform to shared TypeScript interfaces.

> [!IMPORTANT]
> All visual modifications and new user interface features must be validated using unit component tests. Pull Requests introducing UI changes must provide test evidence proving that components render, handle user events, and display fallback error states correctly.

---

## Layered Architecture in the Frontend

To ensure maintainability and clean separation of concerns, the frontend client mirrors the layered architecture of modern web applications:

```mermaid
flowchart TD
    subgraph Tier1["1. UI Presentation & Component Layer (React 18 / Tailwind CSS)"]
        direction TB
        T1["• App Router views (app/page.tsx, app/auth/page.tsx)<br/>• Reusable UI cards (GoogleAuthCard.tsx, AcademicHubCard.tsx)<br/>• Accessibility attributes (role, aria-label, tabIndex, focus management)"]
    end

    subgraph Tier2["2. Client Service & State Layer (Hooks / Domain Services)"]
        direction TB
        T2["• Custom React hooks (useAuth, useSchedule, useClassroomSync)<br/>• API client wrappers dispatching requests to FastAPI /api/v1/ endpoints<br/>• PWA service worker lifecycle and online/offline event synchronization"]
    end

    subgraph Tier3["3. Storage & Cache Layer (Browser Storage / Service Worker Cache)"]
        direction TB
        T3["• IndexedDB storage for offline course schedules and assignments<br/>• LocalStorage / SessionStorage for ephemeral user session metadata<br/>• Workbox CacheStorage for static asset and API response caching"]
    end

    Tier1 --> Tier2
    Tier2 --> Tier3
```

### Component Breakdown
* **Presentation Layer:** Renders atomic components and complex layouts with responsive Tailwind utility classes. Tested using React Testing Library to assert DOM structure and user feedback.
* **Service Layer:** Houses client-side business logic, data formatting, and HTTP transport abstractions. Tested with Vitest unit tests utilizing mocked fetch or Axios clients.
* **Storage Layer:** Handles local persistence for offline resilience. Mocked in tests using in-memory mock storage abstractions or mock service worker handlers.

---

## Component Test Execution Lifecycle

The following sequence diagram illustrates the lifecycle of a component test in Vitest, validating user interaction, mock service invocation, and accessible DOM rendering:

```mermaid
sequenceDiagram
    autonumber
    actor TestRunner as Vitest Runner
    participant RTL as React Testing Library
    participant Comp as React Component (GoogleAuthCard)
    participant Hook as Client Service Hook (useAuth)
    participant Storage as Mock Browser Storage (IndexedDB / LocalStorage)

    TestRunner->>RTL: render(<GoogleAuthCard />)
    RTL->>Comp: Mount component in jsdom environment
    Comp->>Hook: Initialize authentication state
    Hook->>Storage: Inspect stored institutional credentials
    Storage-->>Hook: Return null (unauthenticated)
    Comp-->>RTL: Render unauthenticated view with Google sign-in button
    TestRunner->>RTL: screen.getByRole("button", { name: /sign in with google/i })
    RTL-->>TestRunner: Assert button is present and accessible
    TestRunner->>RTL: fireEvent.click(button)
    RTL->>Comp: Trigger onLoginClick callback
    Comp->>Hook: Dispatch institutional auth request
    Hook->>Storage: Persist session token on success
    Comp-->>RTL: Transition UI to authenticated student state
    TestRunner->>RTL: screen.getByText(/bienvenido/i)
    RTL-->>TestRunner: Assert authenticated elements visible
```

---

## Test Environment & Vitest Configuration

Vitest is configured via `frontend/vitest.config.ts` to execute in a headless `jsdom` simulated browser environment with fast Hot Module Replacement (HMR) and native TypeScript compilation:

```typescript
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: [],
    cache: {
      dir: "/tmp/vitest",
    },
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

Key features of this configuration:
* **`environment: "jsdom"`:** Provides standard browser DOM APIs (`window`, `document`, `navigator`, `localStorage`) inside the Node.js test environment.
* **Path Aliases:** Maps `@/*` directly to `src/*`, preserving module resolution parity between Next.js and the test runner.
* **Global Test Functions:** Exposes `describe`, `it`, `expect`, `beforeEach`, and `vi` globally across test suites.

---

## Component Test Suite Taxonomy

The frontend test suite covers core application pages, shared layout components, and institutional interaction flows:

| Test File / Path | Component Under Test | Scope & Layer | Key Assertions & Behaviors |
| :--- | :--- | :--- | :--- |
| `src/app/page.test.tsx` | `HomePage` | Presentation & Layout | Application title, campus geography indicators, infrastructure cards |
| `src/components/GoogleAuthCard.test.tsx` | `GoogleAuthCard` | Presentation & Service | Google sign-in trigger, institutional `@unsa.edu.pe` prompt, error toast |
| `src/components/AcademicHubCard.test.tsx` | `AcademicHubCard` | Presentation & Storage | Course list rendering, offline schedule badge, task synchronization status |
| `src/app/schedule/page.test.tsx` | `ScheduleView` | Presentation & Service | Weekly timetable layout, classroom building locator, filter toggles |

---

## Testing Patterns & Mocking Strategies

### 1. Accessible Queries
Always prioritize querying elements by accessible role and label:
```typescript
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import HomePage from "./page";

describe("HomePage Component", () => {
  it("renders main CampusUNSA application heading", () => {
    render(<HomePage />);
    const heading = screen.getByRole("heading", { level: 1 });
    expect(heading).toBeDefined();
    expect(heading.textContent).toContain("CampusUNSA");
  });

  it("renders the 3 campus geographical locations", () => {
    render(<HomePage />);
    expect(screen.getByText("Campus Ingenierias")).toBeDefined();
    expect(screen.getByText("Campus Biomedicas")).toBeDefined();
    expect(screen.getByText("Campus Sociales")).toBeDefined();
  });
});
```

### 2. Mocking Asynchronous Services
When testing components that fetch data from the FastAPI backend, mock the underlying service or fetch API:
```typescript
import { vi } from "vitest";

// Mock global fetch for API endpoints
global.fetch = vi.fn().mockImplementation((url: string) => {
  if (url.includes("/api/v1/classroom/courses")) {
    return Promise.resolve({
      ok: true,
      json: () => Promise.resolve([
        { id: "cs101", name: "Software Architecture", section: "A" }
      ]),
    });
  }
  return Promise.reject(new Error("Unknown endpoint"));
});
```

---

## Actionable Testing Runbook

Execute frontend testing and type checks directly inside the containerized Docker environment:

### 1. Run Complete Component Test Suite
```bash
# Execute all Vitest component tests inside frontend container
docker compose exec frontend npm run test
```

### 2. Run Tests in Watch Mode for Local Development
```bash
# Interactive watch mode for rapid TDD feedback
docker compose exec frontend npx vitest
```

### 3. Generate Test Coverage Report
```bash
# Run tests with code coverage analysis
docker compose exec frontend npx vitest run --coverage
```

### 4. Strict TypeScript Type Check
```bash
# Enforce type safety and verify no compilation errors
docker compose exec frontend npx tsc --noEmit
```

---

## Black-Box Browser Tests

The Playwright black-box specs exercise student access, personal tasks, the weekly schedule, and offline recovery against a local CampusUNSA backend. The access checks for a new visitor can run without a configured student.

| Environment variable | Test prerequisite |
| --- | --- |
| CAMPUSUNSA_E2E_STUDENT | Username or institutional email of a provisioned QA student |
| CAMPUSUNSA_E2E_PASSWORD | Password for the QA student |
| CAMPUSUNSA_E2E_SCHEDULE_ROOM | Visible room name in that student's seeded weekly schedule |

Run the specs against a disposable backend. The task tests create records under the QA student, and the schedule test is skipped when its expected room is unset. Keep all test credentials out of Git.

```bash
npm --prefix frontend run test:e2e -- e2e/black-box-access.spec.ts e2e/black-box-academic.spec.ts
```

The default Playwright configuration checks 360 px and 768 px viewports in light and dark mode. Google OAuth and live Classroom and Moodle integrations require separate environments.

## Quality Gates & TypeScript Verification

Before any frontend modification is merged into `main`, it must clear the frontend verification gate:

```
[PASS] Zero Emojis: All UI strings, logs, and comments are clean of unicode emojis.
[PASS] Vitest Suite: 100% of component tests pass without warnings.
[PASS] TypeScript Typecheck: npx tsc --noEmit completes with exit code 0.
[PASS] No Any: No implicit or explicit any types introduced.
[PASS] Accessibility: ARIA roles and semantic HTML tags are maintained.
```

> [!NOTE]
> The verification oracle script (`./scripts/verify.sh`) automatically runs the frontend component test suite as step 5 of the verification pipeline.

---

## Troubleshooting & Common Failure Modes

### 1. `document is not defined` or `window is not defined`
* **Root Cause:** A test file is running under the default `node` environment rather than `jsdom`.
* **Resolution:** Ensure `frontend/vitest.config.ts` specifies `test: { environment: "jsdom" }`, or add the docblock `// @vitest-environment jsdom` at the top of the test file.

### 2. Missing DOM Matchers (`toBeInTheDocument`)
* **Root Cause:** `@testing-library/jest-dom` matchers are not imported.
* **Resolution:** Import `@testing-library/jest-dom` in the test file or configure a test setup file in `vitest.config.ts`. Alternatively, use Vitest built-in assertions such as `expect(screen.getByText(...)).toBeDefined()`.

### 3. TypeScript Compilation Errors on Vitest Globals
* **Root Cause:** Missing type definitions for Vitest globals.
* **Resolution:** Verify `frontend/tsconfig.json` includes `"types": ["vitest/globals"]` under `compilerOptions`.

---

## Related Documentation

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]]
* [[Verification Oracle and Quality Gates|Verification-Oracle-and-Quality-Gates]]
* [[Backend Tests Guide|Backend-Tests-Guide]]
* [[Docker Environment and Tooling|Docker-Environment-and-Tooling]]
* [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]
* [[Home|Home]]
