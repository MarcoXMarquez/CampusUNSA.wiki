# Hybrid Onboarding and Sign-In

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Request & Data Lifecycle](#request--data-lifecycle)
* [Schemas & Models Reference](#schemas--models-reference)
* [Testing & Quality Verification](#testing--quality-verification)
* [Common Issues & Troubleshooting](#common-issues--troubleshooting)


---

## Overview & Architectural Context

The first-launch PWA shows the onboarding carousel followed by institutional sign-in. A student with verified Google identity and no application password completes the username and password step before entering the student workspace. Refer to [issue #138](https://github.com/MarcoXMarquez/CampusUNSA/issues/138) and [PR #139](https://github.com/MarcoXMarquez/CampusUNSA/pull/139).

---

## Anatomy of the Service (Layered Architecture)

The PWA orchestrates this sequence in `AuthFlow.tsx` and renders the credential form in `SetupCredentialsStep.tsx`. The typed API client calls the FastAPI router. The router verifies the session and email ownership, and persists the username and password hash in PostgreSQL.

---

## Request & Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant PWA
    participant Auth as FastAPI Auth
    participant DB as PostgreSQL
    Student->>PWA: Finish onboarding and sign in
    PWA->>Auth: Verify institutional identity
    Auth-->>PWA: Session and credential status
    opt Verified account has no password
        PWA->>Auth: POST /api/v1/auth/credentials
        Auth->>DB: Save username and password hash for account
        Auth-->>PWA: Updated account state
    end
    PWA-->>Student: Open the student workspace
```

---

## Schemas & Models Reference

The credential request contains the selected `username` and `password`. The response returns the public username and `has_password` status. Subsequent username sign-in uses `POST /api/v1/auth/login`.

---

## Testing & Quality Verification

The backend suite verifies credential creation, the persisted PBKDF2 work factor and subsequent sign-in. The load gate sends the credentials request for synthetic accounts. `AuthFlow.test.tsx` and `SetupCredentialsStep.test.tsx` cover navigation and credential form behavior. PR #139 includes light and dark screenshots.

---

## Common Issues & Troubleshooting

If the session expired, sign in again before selecting credentials. If a username is taken, choose another. Check the migration status and institutional Google configuration if an eligible account cannot advance.
