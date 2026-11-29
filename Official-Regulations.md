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

### Official reference evaluation

The isolated November 29, 2026 run exercised the integrated API at `a95fb57` with PostgreSQL pgvector, Ollama `embeddinggemma`, and `qwen2.5:3b`. The corpus was a searchable facsimile of [UNSA Resolution 0127-2020](https://transparencia.unsa.edu.pe/handle/123456789/456). The OCR was regenerated from the official scan, with the article 13 and 24 headings checked directly against the images. The API indexed 29 articles across the 8 physical pages. The scan SHA-256 was `b1fe2fa321bb4cf32a685834730570acbb4fa58ad5976faadef0b3c60340742f`.

| Case | Expected and verified result |
| --- | --- |
| Third and fourth failures of the same course | Article 14, page 4, for both questions |
| Minimum credits for regular status | Article 6, page 4 |
| Extra credits for a student without pending failed courses | Article 13, page 4 |
| Where to request an enrollment reservation and what it means | Article 24, page 5, for both questions |
| Who qualifies as a university student | Article 4, page 3 |
| Compulsory and elective courses | Article 8, page 4 |
| Seven questions outside the indexed policy | No citation and ticket escalation offered in every case |

All 15 cases matched the expected result, with zero incorrect citations. Maximum measured pgvector SQL time was 3.61 ms against the 1,500 ms vector-query requirement. Model response times are measured separately. The reviewed facsimile was indexed and activated in the disposable test database.

## Common Issues and Troubleshooting

> [!NOTE]
> Use the procedure for the deployed environment and check the documented integration scope.

- Enable pgvector and configure the embedding model and structured-output model in Ollama.
- Review a searchable copy before activating any scanned original. Confirm numbering and amendments against the official source.
