# Hugo Knowledge Assistant

## Table of Contents

- [Overview and Architectural Context](#overview-and-architectural-context)
- [Anatomy of the Service](#anatomy-of-the-service)
- [Request and Data Lifecycle](#request-and-data-lifecycle)
- [Schemas and Models Reference](#schemas-and-models-reference)
- [Testing and Quality Verification](#testing-and-quality-verification)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Overview and Architectural Context

The in-app Hugo conversation brings procedure guidance and answers backed by official regulations into one view. A student sees the procedure steps or supported answer directly in the conversation, with links to official documents and forms. The [implementation is tracked in issue #135](https://github.com/MarcoXMarquez/CampusUNSA/issues/135).

## Anatomy of the Service

- The Hugo PWA view owns the composer and renders a session-local, bounded transcript. The public procedure guide can open at the matching procedure while the conversation stays mounted.
- The procedure resolver uses the same bundled Spanish catalog as [[Administrative Procedures Guide|Administrative-Procedures-Guide]]. It uses the immediately preceding procedure for a short follow-up about payment, dates, or a form.
- Authenticated regulation questions call the existing FastAPI API through the typed API client. [[Official Regulations|Official-Regulations]] describes the activation workflow, vector index, and evidence selection.
- Reviewed enrollment summaries provide an offline and online fallback to the cited article of UNSA Resolution 0127-2020. Other unsupported questions produce a no-evidence response. The conversation is transient and no database migration is required.
- Authorized users can manage the regulation sources. The secretarial desk and its existing notification links are accessible through Settings.

## Request and Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant Chat as Hugo PWA
    participant Guide as Reviewed Catalog
    participant API as Regulations API
    Student->>Chat: Ask a question
    Chat->>Guide: Resolve a procedure or reviewed article
    alt Procedure match
        Guide-->>Chat: Return official steps and sources
    else Regulation question with an online session
        Chat->>API: Request indexed evidence
        API-->>Chat: Return a cited excerpt or abstention
    end
    Chat-->>Student: Show evidence and official links or explain no match
```

## Schemas and Models Reference

| Model | Purpose |
| --- | --- |
| AcademicProcedure | Shared guide with steps, prerequisites, forms, and sources |
| HugoEvidence | Text paragraphs and official links, with a procedure identifier for guide navigation |
| RegulationAnswer | Existing typed API result with documented excerpt, resolution, article, and page |
| Chat turn | Question, answer state, and evidence held in the active user session |

## Testing and Quality Verification

```bash
npm --prefix frontend run test -- src/lib/hugo-evidence.test.ts src/components/views/HugoChat.test.tsx
npm --prefix frontend run test:e2e -- e2e/hugo-chat.spec.ts e2e/procedure-guide.spec.ts e2e/secretarial-tickets.spec.ts
node scripts/verify-ui-directives.mjs
./scripts/verify.sh
```

The browser suite verifies light and dark layouts, narrow viewports, source links, returning from the interactive guide, and the absence of the secretary entry in Hugo. Component tests exercise local answers, active indexed evidence, expiration, offline reading, retry, and unsupported questions.

## Common Issues and Troubleshooting

> [!NOTE]
> View the linked official document and any amendments when the applicability of an article depends on a specific term.

- If the active index has no answer, check the publication's activation status and provider configuration before publishing additional institutional sources.
- If the published calendar in a procedure guide is historical, confirm the current deadline with the referenced UNSA office.
- The conversational changes for external messaging are a separate increment.
