# Mobile Task Detail and Assignment Links

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Interaction lifecycle](#interaction-lifecycle)
- [Data contracts](#data-contracts)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

## Overview

Issue #123 prevents long descriptions and URLs from widening the task detail sheet beyond the viewport. The scrollable body keeps the close action and direct assignment action available on small screens.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Presentation | TaskDetailSheet bounds the modal, handles keyboard focus, and displays the primary assignment action and labeled resources. |
| Client service | getTaskDetailLinks classifies provider links, reads Moodle numbered references and filters unsafe URL schemes or calendar export credentials. |
| Data | The React Query board and IndexedDB snapshot supply the existing assignment description and alternate link. No database migration is required. |

## Interaction lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant Board as Academic board
    participant Sheet as Task detail sheet
    participant Links as Task link resolver
    participant LMS as Moodle or Classroom
    Student->>Board: Select a task
    Board->>Sheet: Open with cached or current assignment
    Sheet->>Links: Resolve description and platform URL
    Links-->>Sheet: Instructions, optional direct URL, and labeled resources
    Student->>Sheet: Activate the assignment action
    Sheet->>LMS: Open the provider URL in a separate tab
```

## Data contracts

| Field | Purpose |
| --- | --- |
| origin | Selects the supported Moodle or Classroom provider. |
| alternate_link | Provider-supplied URL already present in an academic assignment. |
| description | Plain instructions and optional URLs, including Moodle iCalendar numbered references. |
| classroom_assignment_id | Identifier used by the academic data model. It may be an event identifier and is insufficient to construct a Moodle activity URL. |

A primary Moodle activity URL includes the institutional host, a module view path, and a positive module ID. Classroom uses the provider-supplied link when available. Ambiguous description links remain as individual resources. The PWA validates link syntax and origin, while provider login and authorization remain in the browser session.

## Testing

```bash
node scripts/verify-ui-directives.mjs
cd frontend
npm run test
npm run test:e2e -- task-board.spec.ts
```

The mobile regression uses a 320px viewport with long instructions and long URLs. It checks the viewport boundary, the persistent close and primary actions, and the ability to scroll an additional link into view. Both WebKit iPhone and Android Chromium profiles passed the detail regression.

## Troubleshooting

- When the direct action is absent, check the stored link and instructions for an unambiguous activity URL.
- A Moodle calendar event identifier differs from a course module identifier. Use the original module URL from the provider.
- When the app is offline, cached instructions remain readable. External navigation still requires connectivity and the provider session.
