# Lost and Found

## Table of Contents

- [Overview and Architectural Context](#overview-and-architectural-context)
- [Anatomy of the Service](#anatomy-of-the-service)
- [Request and Data Lifecycle](#request-and-data-lifecycle)
- [Schemas and Models Reference](#schemas-and-models-reference)
- [Testing and Quality Verification](#testing-and-quality-verification)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Overview and Architectural Context

Hugo connects students who report found items with the people who recognize them. The public catalog displays item photographs and locations. Institutional students submit a private proof of ownership and receive the handoff details only when their claim is approved. [Issue #18](https://github.com/MarcoXMarquez/CampusUNSA/issues/18)

## Anatomy of the Service

- The PWA accepts a JPEG, PNG, or WebP photograph from the phone camera or file picker.
- FastAPI validates a report, normalizes the image orientation, strips metadata, and produces an optimized JPEG and a thumbnail.
- PostgreSQL stores the item and its claims. Production image objects live in a private Supabase Storage bucket. Development can use the persistent Compose volume.

## Request and Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Media as Photo Storage
    Student->>API: Publish a report with a photo
    API->>Media: Save the sanitized photo and thumbnail
    API->>DB: Commit the catalog report
    Student->>API: Submit an ownership detail
    API->>DB: Save a participant-only claim
    API-->>Student: Return the authorized claim status
```

## Schemas and Models Reference

| Model | Purpose or attributes |
| --- | --- |
| LostItem | Reporter, description, campus, date, report status |
| LostClaim | Claimant, private proof, decision, private pickup instructions |
| Photo object | Sanitized complete JPEG and thumbnail |

## Testing and Quality Verification

```bash
docker compose exec -T backend python -m pytest tests/test_lost_found.py -q
npm --prefix frontend run test -- src/components/views/LostFoundView.test.tsx
```

## Common Issues and Troubleshooting

> [!NOTE]
> Use the procedure for the deployed environment and check the documented integration scope.

- Configure the private bucket and the LOST_FOUND_STORAGE variables before enabling production photo uploads.
- The reporter and claimant are the authorized parties for proof and pickup instructions.
- An accepted claim reserves the report until the finder marks it returned.
