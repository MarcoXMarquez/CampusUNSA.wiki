# Administrative Procedures and University Bureaucracy Guide

## Table of Contents

- [Overview and scope](#overview-and-scope)
- [Layered anatomy](#layered-anatomy)
- [Interactive flow](#interactive-flow)
- [JSON data contract](#json-data-contract)
- [Official sources](#official-sources)
- [Verification and maintenance](#verification-and-maintenance)

## Overview and scope

US-12 implements REQ-20 in the CampusUNSA PWA. Students open the guide from the
Hugo tab and browse four undergraduate procedures: course withdrawal, enrollment
rectification, enrollment fee waiver, and library access. Requirements, dates,
payment information, forms, and institutional sources appear at the step where
they are needed.

The guide is informational. Official registration, forms, individualized payment
codes, and submissions stay on UNSA systems. The PWA keeps the catalog readable
while offline once the app has loaded. Official links require a connection.
Student requests requiring a human response belong to
[[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]].

## Layered anatomy

| Layer | Location | Responsibility |
| --- | --- | --- |
| App entry | HugoAssistantView.tsx | Exposes the guide from the authenticated PWA shell and restores focus on exit. |
| Interactive view | ProcedureGuide.tsx | Shows the catalog, step content, sequence controls, focus changes, and official source links. |
| Localization | procedure-guide-messages.ts | Defines Spanish interface text and ordinal progress. |
| Content and schema | academic-procedures.es-PE.json and academic-procedures.schema.json | Store the documented procedures and their structured field contract. |
| External sources | UNSA official pages and resolutions | Own the academic calendar, payment codes, forms, and formal processing. |

## Interactive flow

```mermaid
sequenceDiagram
    actor Student
    participant Hugo as Hugo tab
    participant Guide as ProcedureGuide
    participant Data as Bundled catalog
    participant UNSA as Official UNSA site
    Student->>Hugo: Open the procedure guide
    Hugo->>Guide: Mount the catalog
    Guide->>Data: Read the four procedures
    Guide-->>Student: Show available guides
    Student->>Guide: Select course withdrawal
    Guide-->>Student: Focus the requirements step
    loop Step navigation
        Student->>Guide: Next, Previous, or select a step
        Guide-->>Student: Render and focus the selected step
    end
    Student->>UNSA: Open the calendar, payment site, or form
```

## JSON data contract

Each procedure has a stable ID, title, summary, prerequisites, form links,
source links, and an ordered list of steps. Each step has an ID, a heading,
instructions, and contextual links. The schema restricts links to official
UNSA HTTPS hosts. The first step lists prerequisites and the form step exposes
the corresponding downloadable format or institutional contact.

## Official sources

- **Withdrawal.** The DSA publishes the preceding enrollment certificate and
  receipt requirements, the modification charge, and the linked form.
  RCU 0999-2025 places the 2026-B school-level modification and withdrawal
  window on August 10–21, 2026.
- **Rectification.** The regular enrollment procedure identifies the school,
  enrollment form, enrollment certificate, and receipt. UNSAPay generates the
  code for the selected modification concept.
- **Enrollment fee waiver.** RCU 124-2018 covers eligible incoming undergraduates
  from national schools. RCU 0998-2025 sets the socioeconomic assessment
  directive. University Welfare supplies the current instructions for the case.
- **Library access.** Articles 16 and 17 of the UNSA library regulations
  describe the catalog and the ordinary user registration for databases.

The repository runbook links each source, explains the scope of the date and
fee information, and records the Stitch design decisions. The university may
publish updated calendars or requirements independently of a CampusUNSA release.

## Verification and maintenance

```bash
cd frontend
npm run test -- src/components/views/ProcedureGuide.test.tsx
npm run test:e2e -- e2e/procedure-guide.spec.ts
```

Verify a calendar revision against the signed resolution before updating the
catalog. Keep dates tied to their term, record the review date, and confirm
that links point to institutional pages. Check small viewports in light and
dark, keyboard focus on each step, and offline reading.

Tracking issue: [US-12](https://github.com/MarcoXMarquez/CampusUNSA/issues/12).
