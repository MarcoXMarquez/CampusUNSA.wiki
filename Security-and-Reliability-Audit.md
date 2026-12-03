# Security and Reliability Audit

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Request & Data Lifecycle](#request--data-lifecycle)
* [Schemas & Models Reference](#schemas--models-reference)
* [Testing & Quality Verification](#testing--quality-verification)
* [Common Issues & Troubleshooting](#common-issues--troubleshooting)


---

## Overview & Architectural Context

The changes tracked in [issue #137](https://github.com/MarcoXMarquez/CampusUNSA/issues/137) and [PR #139](https://github.com/MarcoXMarquez/CampusUNSA/pull/139) strengthen institutional authentication, messaging, integration data handling, database scoping and frontend recovery.

---

## Anatomy of the Service (Layered Architecture)

The auth router establishes institutional identity and checks account ownership. The security layer enforces credential policy. Messaging ingress authenticates providers and uses Redis for queue admission and OTP state. PostgreSQL persists identity and integration state.

---

## Request & Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant PWA
    participant Auth as FastAPI Auth
    participant Cache as Redis
    participant DB as PostgreSQL
    Student->>PWA: Start channel pairing
    PWA->>Auth: Request a code for the active account
    Auth->>Cache: Store short-lived pairing state
    Student->>Auth: Submit code through the messaging bot
    Auth->>Cache: Verify expiry, attempts and ownership
    Auth->>DB: Link the authorized channel identifier
    Auth-->>PWA: Return updated pairing status
```

---

## Schemas & Models Reference

Channel pairing uses the `OtpChannel` discriminator and Redis state with a 300-second lifetime. The user record holds normalized account identifiers and protected integration state. Webhook acknowledgements support provider retries when Redis admission is unavailable.

---

## Testing & Quality Verification

Capacity acquisition stays in the request task. Academic writes reuse already loaded identity and catalog records, and course cleanup checks remaining enrollments in PostgreSQL to avoid redundant database round trips.

Run the verification oracle. Targeted suites include `test_security.py`, `test_rbac.py`, `test_messaging_otp.py`, `test_classroom_oauth.py` and `test_dutic_ical.py`. The independent authorization gate requires 90 percent coverage.

---

## Common Issues & Troubleshooting

Request a fresh code in CampusUNSA if pairing expires. Investigate integration failures through sanitized logs and provider status. Verify migration status before operating a new deployment.
