# Study Tools and Calendar

## Table of Contents

- [Overview and Architectural Context](#overview-and-architectural-context)
- [Anatomy of the Service](#anatomy-of-the-service)
- [Request and Data Lifecycle](#request-and-data-lifecycle)
- [Schemas and Models Reference](#schemas-and-models-reference)
- [Testing and Quality Verification](#testing-and-quality-verification)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Overview and Architectural Context

[Issue #19](https://github.com/MarcoXMarquez/CampusUNSA/issues/19) adds a focus timer, academic calendar subscriptions, and read-only Telegram task queries. The PWA uses **Horario** as the entry point for the timer and calendar.

## Anatomy of the Service

- **Controller layer.** The PWA runs the focus timer. FastAPI validates subscription changes and accepts the Telegram webhook authenticated by a provider secret.
- **Service layer.** The focus session derives remaining time from an absolute deadline. The calendar service renders RFC 5545 and stable event IDs. The Telegram service resolves the linked account and returns up to ten incomplete tasks from a private chat.
- **Storage layer.** The browser stores the timer state locally. PostgreSQL stores only the calendar credential digest and the link expiration. Redis supplies the existing five-minute pairing code.

## Request and Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant PWA
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Calendar as Calendar Client
    Student->>PWA: Select the end of classes and request a link
    PWA->>API: POST /api/v1/courses/calendar/subscription
    API->>DB: Store the new credential digest and end date
    API-->>PWA: Return the private subscription path
    Calendar->>API: GET the private .ics feed
    API->>DB: Resolve an active digest and read the weekly schedule
    API-->>Calendar: Return the RFC 5545 schedule
    Student->>PWA: Revoke or regenerate the link
    PWA->>API: DELETE or POST the subscription
    API->>DB: Clear or rotate the digest
```

## Schemas and Models Reference

| Interface | Purpose | Key values |
| --- | --- | --- |
| Focus session | Resume on navigation and page reload | Duration, state, deadline, remaining time |
| Calendar subscription | Limit the feed to the active term | End date, generated path, SHA-256 credential digest |
| Telegram update | Resolve a linked student in a private chat | Chat ID, message text, provider secret |

## Testing and Quality Verification

```bash
docker compose exec -T backend python -m pytest tests/test_calendar_feed.py tests/test_study_tools_api.py tests/test_telegram_queries.py -q
npm --prefix frontend run test -- src/lib/focus-timer.test.ts
./scripts/verify.sh
```

Verify timer recovery across navigation, rotation and revocation of the calendar link, and refusal of unofficial or unlinked Telegram requests.

## Common Issues and Troubleshooting

- Configure the backend with TELEGRAM_BOT_USERNAME and TELEGRAM_WEBHOOK_SECRET before registering the HTTPS webhook. Verify delivery in a linked private chat.
- Calendar clients choose their own refresh interval and may retain previously imported events. Restrict access to the link and redact its credential in reverse-proxy logs.
- Browser and operating-system policies govern notifications when the PWA is suspended or closed.
