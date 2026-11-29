# Campus Map and School Directory

## Table of Contents

- [Overview and Architectural Context](#overview-and-architectural-context)
- [Anatomy of the Service](#anatomy-of-the-service)
- [Request and Data Lifecycle](#request-and-data-lifecycle)
- [Schemas and Models Reference](#schemas-and-models-reference)
- [Testing and Quality Verification](#testing-and-quality-verification)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Overview and Architectural Context

The CampusUNSA PWA provides a map and school directory for Ingenierias, Biomedicas, and Sociales. This increment covers campus and school locations. The search concerns the published school directory. [Issue #17](https://github.com/MarcoXMarquez/CampusUNSA/issues/17)

## Anatomy of the Service

- The Horario view links to the map entry. The Settings view keeps the campus location entry available where applicable.
- The directory module validates the bundled school and campus data and normalizes names for search.
- The map loads its basemap when connected. The directory and coordinates stay bundled for offline access.

## Request and Data Lifecycle

```mermaid
sequenceDiagram
    actor Student
    participant PWA
    participant Directory as Bundled Directory
    participant Map as Campus Map
    Student->>PWA: Open the campus map from Horario
    PWA->>Directory: Read school and campus coordinates
    Directory-->>PWA: Return searchable campus and school records
    Student->>PWA: Select a school
    PWA->>Map: Focus the published coordinates
```

## Schemas and Models Reference

| Model | Purpose or attributes |
| --- | --- |
| Campus | Campus code, label, map center |
| School | Name, campus, location, point when available |
| Map state | Selected campus and school, network state |

## Testing and Quality Verification

[Release PR #133](https://github.com/MarcoXMarquez/CampusUNSA/pull/133) shipped the three-campus map and school directory to `main`. [The merged release CI](https://github.com/MarcoXMarquez/CampusUNSA/actions/runs/46286184200) passed frontend tests, TypeScript and the browser checks.

```bash
npm --prefix frontend run test -- src/components/views/campus/CampusDirectory.test.tsx
node scripts/verify-ui-directives.mjs
```

## Common Issues and Troubleshooting

> [!NOTE]
> Use the procedure for the deployed environment and check the documented integration scope.

- Use the campus and school directory when the basemap is unavailable.
- Confirm a location against the recorded institutional reference before changing its marker.
- Classroom lookup and pedestrian routes remain outside this increment.
