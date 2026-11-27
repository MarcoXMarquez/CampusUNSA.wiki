# Official Regulations

## Table of Contents

- [Overview and Architectural Context](#overview-and-architectural-context)
- [Anatomy of the Service](#anatomy-of-the-service)
- [Request and Data Lifecycle](#request-and-data-lifecycle)
- [Schemas and Models Reference](#schemas-and-models-reference)
- [Testing and Quality Verification](#testing-and-quality-verification)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Overview and Architectural Context

Hugo presents evidence-backed extracts from active UNSA regulations. Each answer carries the stored resolution, article, physical PDF page, and official link. A question without sufficient evidence offers access to the existing secretarial ticket flow. [Issue #14](https://github.com/MarcoXMarquez/CampusUNSA/issues/14)

## Anatomy of the Service

- Institutional students submit questions. Secretaries and administrators upload, classify, activate, or retire publications.
- FastAPI extracts numbered articles from a text-searchable PDF and stores a hash and the institutional source URL. Uploaded documents begin inactive.
- PostgreSQL pgvector ranks article vectors. The angular similarity cutoff is 0.70. Ollama selects a numbered candidate, and the API assembles the quotation and citation from persisted evidence.

## Request and Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant API as FastAPI
    participant DB as PostgreSQL and pgvector
    participant Model as Ollama
    Student->>API: Ask a question about a regulation
    API->>Model: Embed the question
    API->>DB: Rank excerpts from active publications
    API->>Model: Select an eligible excerpt or abstain
    API-->>Student: Return verified citation or offer secretarial escalation
```

## Schemas and Models Reference

| Model | Purpose or attributes |
| --- | --- |
| OfficialRegulation | Resolution number, category, source URL, active state, checksum |
| RegulationArticle | Article number, page, text, embedding |
| RegulationAnswer | Excerpt and exact citation, or no-evidence status |

## Testing and Quality Verification

```bash
docker compose exec -T backend python -m pytest tests/test_regulations.py -q
npm --prefix frontend run test -- src/components/views/RegulationsView.test.tsx
```

## Common Issues and Troubleshooting

> [!NOTE]
> Use the procedure for the deployed environment and check the documented integration scope.

- Enable pgvector and configure the embedding model and structured-output model in Ollama.
- Review a searchable copy before activating any scanned original. Confirm numbering and amendments against the official source.
- The local reference exercise verified the repeat-course citation. Four expected answers remain unavailable in its unreviewed OCR copy.
