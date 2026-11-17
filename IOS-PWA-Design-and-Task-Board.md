# iOS PWA Design and Task Board

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Data lifecycle](#data-lifecycle)
- [API contracts](#api-contracts)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

## Overview

The CampusUNSA PWA uses Next.js, React, Konsta UI, and semantic Tailwind tokens. The iOS design uses system fonts and adapts to light and dark themes. The floating dock has four destinations and a separate new-task button. Issue #121 consolidates the frontend design and task flow.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Presentation | MainNavigation requires both Classroom and Moodle before displaying the academic task board. HoyView groups assignments and opens TaskDetailSheet. |
| Client service | useAcademicBoard coordinates query cancellation, optimistic completion, undo, and cache refresh. api-client.ts owns HTTP requests and uses types generated from OpenAPI. |
| Storage | IndexedDB preserves the last academic snapshot for offline use. The existing FastAPI endpoints persist changes for the authenticated student. |

The [design guide](https://github.com/MarcoXMarquez/CampusUNSA/blob/main/docs/design/DESIGN.md) defines the visual tokens. The [elevation guide](https://github.com/MarcoXMarquez/CampusUNSA/blob/main/docs/design/surface-elevation-guideline.md) defines flat content, selected segments, temporary overlays, and floating navigation.

## Data lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant Board as Academic board
    participant Client as Typed API client
    participant API as FastAPI
    participant Cache as IndexedDB
    Student->>Board: Open Tareas with both platforms linked
    Board->>Client: Load courses, tasks, and Moodle status
    Client->>API: Request academic data with the session token
    alt Online response
        API-->>Client: Academic data
        Client-->>Board: Render grouped tasks
        Board->>Cache: Save the board snapshot
    else Offline
        Cache-->>Board: Restore the last saved snapshot
    end
    Student->>Board: Complete a task
    Board->>Client: Send the completion change
    Client->>API: PATCH assignment completion
    API-->>Board: Persisted assignment or error
```

## API contracts

| Endpoint | Model | Purpose |
| --- | --- | --- |
| GET /api/v1/courses/enrolled | AcademicCourseResponse[] | Academic course list |
| GET /api/v1/courses/assignments | AcademicAssignmentResponse[] | Assignment list |
| PATCH /api/v1/classroom/assignments/{id}/completion | AssignmentCompletionRequest | Update completion status |
| POST /api/v1/courses/assignments | CreateManualAssignmentRequest | Create a task with a course code or null |
| POST /api/v1/auth/login | EmailLoginRequest | Institutional credential sign-in |

## Testing

Run the UI gate from the repository root. Run the browser and component tests from the frontend directory.

```bash
node scripts/verify-ui-directives.mjs
cd frontend
npm run test
npm run lint
npm run test:e2e
```

Check both themes, keyboard focus restoration, and the space above the floating dock. Root-level verification also runs the backend and load checks when Docker is available.

## Troubleshooting

- If the task board shows connection setup, verify both platform links.
- If a student has no enrolled courses, use the dock action and leave the course unset.
- If completion fails while offline, reconnect and retry. A failed save rolls back the optimistic state.
