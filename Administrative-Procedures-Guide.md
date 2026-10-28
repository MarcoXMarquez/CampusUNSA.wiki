# Administrative Procedures and University Bureaucracy Guide

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Anatomy of the Service (Layered Architecture)](#anatomy-of-the-service-layered-architecture)
* [Interactive Procedure Execution Flow](#interactive-procedure-execution-flow)
* [JSON Procedure Manifest Specification](#json-procedure-manifest-specification)
* [Core UNSA Procedures Catalog](#core-unsa-procedures-catalog)
* [Testing & Quality Verification](#testing--quality-verification)
* [Escalation to Secretarial Helpdesk](#escalation-to-secretarial-helpdesk)

---

## Overview & Architectural Context

University administration across the three campuses of Universidad Nacional de San Agustin de Arequipa (UNSA) involves rigorous regulatory compliance, institutional deadlines, and strict prerequisite validation. Implemented to fulfill **REQ-20** and **US-12**, the Administrative Procedures and University Bureaucracy Guide provides students with an interactive, offline-resilient, step-by-step decision tree engine.

Rather than navigating static, fragmented PDF decrees or outdated bulletin boards, students receive:
1. **Interactive Step-by-Step Guidance:** Visual roadmap progression detailing required documents, payment vouchers, and official forms (such as the standard *Formulario Unico de Tramite* - FUT).
2. **Deterministic Prerequisite Validation:** Automated checks verifying academic standing, credit limits, and enrollment status before initiating a request.
3. **Automated Escalation:** Direct handoff to the [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]] system when manual administrative intervention or departmental approval is required.

* **Target Functional Domain:** Student Guidance, Bureaucracy Navigation & Form Workflows
* **Primary Source Files:**
  * Frontend Component: `frontend/src/components/procedures/ProcedureGuide.tsx`
  * Frontend Manifests: `frontend/src/data/procedures/`
  * Backend API Controller: `backend/app/api/v1/endpoints/procedures.py`
* **Related Specifications:** [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]], [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]], [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]]

> [!IMPORTANT]
> Administrative deadlines (such as course withdrawal windows or tuition waivers) strictly follow the official UNSA Academic Calendar published by the Direccion Universitaria de Desarrollo Academico (DUDA). Out-of-window requests are blocked by client and server validation unless accompanied by an authorized rectoral resolution.

---

## Anatomy of the Service (Layered Architecture)

The Administrative Procedures Guide is designed with clear layer boundaries between user presentation, business logic validation, and persistent storage:

```
+-----------------------------------------------------------------------------------+
| 1. Controller Layer (Next.js 14 App Router & FastAPI Endpoints)                   |
|    - Frontend: Interactive client components rendering flowchart step nodes       |
|    - Backend: REST endpoints validating student eligibility and prerequisites     |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Domain Service Layer (Procedure Engine & Eligibility Evaluator)                |
|    - Graph traversal engine computing valid next steps based on user choices      |
|    - Prerequisite validator (credit caps, prerequisite courses, debt checks)      |
|    - Document assembly engine (pre-filling FUT PDF forms with student metadata)   |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. Storage Layer (Static JSON Manifests, PostgreSQL 16 & IndexedDB)               |
|    - Static JSON: Version-controlled procedure definitions and flowchart graphs   |
|    - IndexedDB: Offline cache of student procedure draft states in the PWA        |
|    - PostgreSQL 16: Audit records of completed submissions and escalation tickets |
+-----------------------------------------------------------------------------------+
```

### 1. Controller Layer
The frontend controller in Next.js renders responsive graph visualizations that guide the student through sequential gates. On the backend, FastAPI routers validate submitted document payloads and verify institutional eligibility via JWT claims.

### 2. Domain Service Layer
The procedure engine navigates directed acyclic graphs (DAGs) representing university regulations. Each step checks whether prerequisite inputs (e.g., proof of payment, digital signatures, academic records) are satisfied before unlocking subsequent steps.

### 3. Storage Layer
Definitions are maintained as declarative JSON manifests version-controlled in the repository. Active draft submissions are cached locally in the student's browser IndexedDB for full offline resilience, while final submissions and staff escalations are stored in PostgreSQL.

---

## Interactive Procedure Execution Flow

The following sequence diagram models how a student interacts with a procedural guide (such as course withdrawal or academic leave):

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student (PWA)
    participant UI as ProcedureGuide UI (Next.js)
    participant Engine as Procedure Engine (Client/Server)
    participant API as Procedures API (FastAPI)
    participant Ticket as Tickets Service (PostgreSQL)

    Student->>UI: Selects procedure (e.g. "Retiro de Asignatura")
    UI->>Engine: Load procedure manifest graph
    Engine->>UI: Render Step 1 (Verify Calendar Window)
    
    Student->>UI: Submits academic justification
    UI->>API: POST /api/v1/procedures/validate-eligibility
    API-->>UI: Eligibility confirmed (Within 4-week window, credit cap OK)
    
    UI->>Engine: Advance to Step 2 (Assemble FUT Form)
    Engine->>UI: Prompt for course code and faculty secretary
    Student->>UI: Inputs course data
    UI->>Engine: Render downloadable pre-filled FUT document
    
    alt Standard Procedure Completed Successfully
        UI->>API: POST /api/v1/procedures/submit
        API-->>UI: Submission confirmed (Procedure Reference #PRO-2026-901)
        UI-->>Student: Display receipt and estimated resolution timeline
    else Discrepancy or Special Exception Encountered
        Student->>UI: Request human assistance ("Conflicting schedule with lab")
        UI->>Ticket: POST /api/v1/tickets (Auto-attach procedure draft)
        Ticket-->>UI: Ticket created (Tracking Code: CUNSA-TICK-...)
        UI-->>Student: Display tracking number & Secretarial queue handoff
    end
```

---

## JSON Procedure Manifest Specification

Each university procedure is modeled declaratively as a JSON graph containing metadata, eligibility rules, and actionable steps:

```json
{
  "id": "proc-course-withdrawal-2026",
  "title": "Course Withdrawal (Retiro de Asignatura)",
  "faculty": "Ingenieria de Produccion y Servicios",
  "applicable_calendar_period": "2026-A",
  "max_deadline_weeks": 4,
  "steps": [
    {
      "step_id": 1,
      "title": "Review Eligibility and Regulations",
      "description": "Verify that your total enrolled credits do not fall below the legal minimum of 12 credits.",
      "prerequisites": ["enrolled_student", "no_institutional_debt"],
      "action_type": "acknowledgment"
    },
    {
      "step_id": 2,
      "title": "Payment Voucher Validation",
      "description": "Deposit procedure fee at Banco de la Nacion (Concept: 00122).",
      "action_type": "voucher_upload",
      "required_fields": ["voucher_operation_number", "deposit_date"]
    },
    {
      "step_id": 3,
      "title": "Generate and Sign FUT Document",
      "description": "Download pre-filled Formulario Unico de Tramite and sign digitally.",
      "action_type": "document_download"
    }
  ]
}
```

---

## Core UNSA Procedures Catalog

The following table summarizes primary administrative workflows codified in CampusUNSA:

| Procedure Name | Target Office | Calendar Window | Required Documents & Fees | Escalation Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **Retiro de Asignatura** (Course Withdrawal) | Direccion de Escuela | Weeks 1 to 4 of semester | Signed FUT, Banco de la Nacion voucher | Dropping below 12-credit minimum cap |
| **Reserva de Matricula** (Academic Leave) | Secretaria Academica | Prior to semester start | Solicitud formal, medical or work evidence | Retrospective leave due to health emergency |
| **Convalidacion de Cursos** (Credit Transfer) | Comision Curricular | Pre-semester intake | Official transcript, course syllabi (*visados*) | Disputed equivalency percentage (< 80%) |
| **Bachiller Automatico** (Bachelor Degree) | Unidad de Grados y Titulos | Rolling submission | Academic audit report, English certificate B2 | Missing non-curricular elective credits |
| **Constancia de Matricula** (Enrollment Certificate) | DUA Central | Immediate / automated | Zero fee for active students | Mismatched institutional CUI records |

---

## Testing & Quality Verification

Procedures logic is tested on both the frontend (Vitest / React Testing Library) and backend (Pytest):

### Frontend Component Tests
```bash
# Run procedure flowchart and navigation tests
docker compose exec frontend npm run test -- ProcedureGuide.test.tsx

# Validate TypeScript type safety
docker compose exec frontend npx tsc --noEmit
```

### Backend Validation Tests
```bash
# Run procedure eligibility and validation tests
docker compose exec backend python -m pytest tests/test_rbac.py -v

# Run full quality gate check
./scripts/verify.sh
```

### Unit Test Sample (Step Progression)
```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { ProcedureGuide } from '@/components/procedures/ProcedureGuide';

test('renders initial eligibility step and advances on confirmation', async () => {
  render(<ProcedureGuide procedureId="proc-course-withdrawal-2026" />);
  expect(screen.getByText(/Review Eligibility and Regulations/i)).toBeInTheDocument();
  
  const acknowledgeButton = screen.getByRole('button', { name: /Proceed/i });
  fireEvent.click(acknowledgeButton);
  
  expect(await screen.findByText(/Payment Voucher Validation/i)).toBeInTheDocument();
});
```

---

## Escalation to Secretarial Helpdesk

When a student's situation exceeds automated rules (e.g. documented medical emergencies, departmental committee appeals, or system discrepancies), the procedure guide initiates a seamless handoff:
1. The client captures current form inputs, attached vouchers, and validation logs into an escalation payload.
2. The payload is submitted to `POST /api/v1/tickets` via the [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]] API.
3. The student receives an immediate tracking code, and the case enters the departmental secretary's triage queue (`/api/v1/tickets/all`) for human review.

Related documentation: [[Home|Home]], [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]], [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]], [[Contributing to CampusUNSA|Contributing-to-CampusUNSA]].
