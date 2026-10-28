# CampusUNSA Code of Conduct

## Table of Contents
* [Our Pledge](#our-pledge)
* [Our Standards and Community Health](#our-standards-and-community-health)
* [Enforcement Responsibilities and Layered Governance](#enforcement-responsibilities-and-layered-governance)
* [Scope and Academic Bounds](#scope-and-academic-bounds)
* [Enforcement Guidelines and Incident Runbooks](#enforcement-guidelines-and-incident-runbooks)
* [Testing and Automated Governance Gates](#testing-and-automated-governance-gates)

---

## Our Pledge

We as members, contributors, and leaders of the CampusUNSA project pledge to make participation in our community a harassment-free experience for everyone, regardless of age, body size, visible or invisible disability, ethnicity, sex characteristics, gender identity and expression, level of experience, education, socio-economic status, nationality, personal appearance, race, caste, color, religion, or sexual identity and orientation.

We pledge to act and interact in ways that contribute to an open, welcoming, diverse, inclusive, and healthy university community across the three campuses of Universidad Nacional de San Agustin de Arequipa (UNSA): Area de Ingenierias, Area de Biomedicas, and Area de Sociales.

> [!NOTE]
> This Code of Conduct is adapted from the Contributor Covenant, version 2.1, and aligned with UNSA institutional ethics regulations and Oppia community guidelines.

---

## Our Standards and Community Health

Examples of behavior that contributes to a positive environment for our community include:

* Demonstrating empathy and kindness toward other people.
* Being respectful of differing opinions, viewpoints, and experiences.
* Giving and gracefully accepting constructive feedback.
* Accepting responsibility and apologizing to those affected by our mistakes, and learning from the experience.
* Focusing on what is best not just for us as individuals, but for the overall academic community.

Examples of unacceptable behavior include:

* The use of sexualized language or imagery, and sexual attention or advances of any kind.
* Trolling, insulting or derogatory comments, and personal or political attacks.
* Public or private harassment.
* Publishing others' private information, such as a physical or email address, without their explicit permission.
* Other conduct which could reasonably be considered inappropriate in a professional university setting.

---

## Enforcement Responsibilities and Layered Governance

Community leaders and maintainers are responsible for clarifying and enforcing our standards of acceptable behavior:

```mermaid
---
title: Governance and Incident Escalation Flow
---
sequenceDiagram
    autonumber
    actor Reporter as Community Member
    participant Router as Community Lead / Maintainer
    participant Service as Investigation Committee
    participant Storage as Academic Tribunal / Institutional Log

    Reporter->>Router: Report code of conduct incident
    Router->>Service: Triage severity and verify evidence
    Service->>Storage: Record confidential audit report
    alt Level 1: Correction
        Service-->>Router: Issue private written warning
    else Level 2: Warning
        Service-->>Router: Apply temporary interaction ban
    else Level 3: Ban
        Service-->>Storage: Formal referral to university authorities
        Service-->>Router: Enforce permanent repository ban
    end
    Router-->>Reporter: Notify resolution within SLA
```

| Layer | Stakeholder | Primary Governance Responsibility |
| :--- | :--- | :--- |
| **Controller / Frontline** | Repository Maintainers | Review PR comments, issue interactions, and chat moderation |
| **Service / Mediation** | Lead Developers & Faculty Advisor | Investigate reports, conduct mediation, evaluate impact |
| **Storage / Records** | Project Steering Committee | Maintain private incident records and formal institutional escalation |

---

## Scope and Academic Bounds

This Code of Conduct applies within all project spaces (GitHub repositories, pull requests, issue trackers, discussions, and associated communication channels), and it also applies when an individual is representing the project in public spaces.

---

## Enforcement Guidelines and Incident Runbooks

Community leaders will follow these Community Impact Guidelines in determining the consequences for any action they deem in violation of this Code of Conduct:

1. **Correction:** A private, written warning, providing clarity around the nature of the violation.
2. **Warning:** A warning with consequences for continued behavior. No interaction with the people involved.
3. **Temporary Suspension:** A temporary ban from any sort of interaction or public communication with the community.
4. **Permanent Expulsion:** A permanent ban from any sort of public interaction within the project.

---

## Testing and Automated Governance Gates

Our community standards are reinforced through automated CI workflows and quality gates:

```bash
# Automated PR hygiene check verifying Zero-Emoji and conventional commits
docker compose exec backend ruff check app tests

# Run test oracle verifying no offensive terms or emoji violations
./scripts/verify.sh
```

Reports may be submitted confidentially to `mmarquezhe@unsa.edu.pe` or faculty steering contacts.
