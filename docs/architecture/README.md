<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# CareerCrucible System Architecture

> **Core Thesis:** Hiring, career growth, and team calibration work best when both sides of the conversation operate from the same underlying plain-text evidence and real day-to-day operating norms rather than keyword-stuffed resumes or gut-feel interviews.

---

## Visual Conventions & Legend

All architecture diagrams and workflow catalogs share a consistent visual style so ownership and status are scannable at a glance:

### Actor & Layer Color Coding
* **Slate Gray (`#edf2f7`):** System Foundation, Session Setup, and Guardrails (`UC-AU`)
* **Gold / Amber (`#fefcbf`):** Plain-Text Profile & Team Templates (*Structured Experience Profile*, *Behavioral Proof & STAR Module*, *Work-Style & Narratives Module*, and *Team Operating Profile*)
* **Blue (`#e8f1fb`):** Candidate, Student / Entry-Level, and Employee Growth Tracks (`UC-ST`, `UC-CN`, `UC-IC`)
* **Green (`#e6f4ea`):** Hiring Manager & Calibrated Interview Panel Tracks (`UC-HM`, `UC-IP`)

### Workflow Status Borders
* **Available (`52` workflows):** **Solid border** (`2.5px`) — Fully implemented and ready to use today.

---

## High-Level System Map

CareerCrucible is structured as a **closed-loop career flywheel** built on simple plain-text files. Rather than acting as a one-off resume generator, the system carries structured career proof from early-career translation through two-sided hiring and into post-hire promotion and team resilience.

```mermaid
flowchart LR
    subgraph Core ["Plain-Text Source of Truth (Application User)"]
        direction LR
        Init["1. Session & Guardrails<br/>(UC-AU-01 to 06)<br/>6 Available"]
        PlainText[("Plain-Text Templates<br/>Experience | STAR Proof | Work Style | Team Norms")]
        Persist["Save Progress<br/>(UC-AU-06)<br/>Available"]
    end

    subgraph Entry ["Entry Bridge"]
        Student["2. Student / Entry-Level<br/>(UC-ST-01 to 04)<br/>4 Available"]
    end

    subgraph Hiring ["Two-Sided Hiring Arena"]
        direction TB
        Cand["3A. Candidate Track<br/>(UC-CN-01 to 13)<br/>13 Available"]
        Emp["3B. Employer Track (HM & Panel)<br/>(UC-HM-01 to 06, 09-12, 14 & UC-IP-01 to 07)<br/>18 Available"]
        Cand <-->|"Calibrated Evidence, JDs & Rubrics"| Emp
    end

    subgraph Growth ["Post-Hire Flywheel"]
        direction TB
        IC["4A. Employee Growth<br/>(UC-IC-01 to 08)<br/>8 Available"]
        Mgr["4B. Team Resilience & Onboarding<br/>(UC-HM-03, 07, 08, 13)<br/>4 Available"]
        IC <-->|"Scope, Ramp-Up & Norms"| Mgr
    end

    %% Macro Flow
    Init <--> PlainText
    Init --> Student & Hiring
    Student --> Cand
    Hiring ==>|"Hired"| Growth
    Hiring & Growth -. "Log New Wins" .-> Persist --> PlainText

    %% Styling
    classDef foundation fill:#edf2f7,stroke:#4a5568,stroke-width:2.5px,color:#1a202c
    classDef plaintext fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef cand fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef emp fill:#e6f4ea,stroke:#2f855a,stroke-width:2.5px,color:#1c4532

    class Init,Persist foundation
    class PlainText plaintext
    class Student,Cand,IC cand
    class Emp,Mgr emp
```

---

## Detailed Domain Architecture Index

To keep diagrams readable and easy to follow, each phase is broken out into its own architecture guide mapping all **52 workflows (`52 Available`)**:

| Architecture Guide | Scope & Actors Covered | Workflow Count | Key Focus |
| :--- | :--- | :---: | :--- |
| **[`careercrucible_macro_architecture.md`](careercrucible_macro_architecture.md)** | **All 6 Roles** (`UC-AU`, `UC-ST`, `UC-CN`, `UC-HM`, `UC-IP`, `UC-IC`) | **52** (`52` Available) | End-to-end career flywheel connecting plain-text profiles across entry, two-sided hiring, and post-hire growth. |
| **[`careercrucible_foundation_architecture.md`](careercrucible_foundation_architecture.md)** | **Application User** (`UC-AU-01`–`06`) & **Student / Entry-Level** (`UC-ST-01`–`04`) | **10** (`10` Available) | Plain-text session persistence, human-approved conflict checks, privacy/offline execution, and translating school projects into job proof. |
| **[`careercrucible_hiring_architecture.md`](careercrucible_hiring_architecture.md)** | **Candidate** (`UC-CN-01`–`13`), **Hiring Manager** (`UC-HM-01`–`06`, `09`–`12`, `14`), & **Interview Panel** (`UC-IP-01`–`07`) | **31** (`31` Available) | Two-sided hiring alignment: realistic job postings, recruiter intake calibration, dual-axis fit & ranking, 4-tier interviews, structured reference checks, and offer closing. |
| **[`careercrucible_post_hire_architecture.md`](careercrucible_post_hire_architecture.md)** | **Employee / IC** (`UC-IC-01`–`08`) & **Hiring Manager** (`UC-HM-01`, `03`, `07`, `08`, `13`) | **11 unique** (`11` Available; `13` shown) | Day-1 working-style alignment, 30–60–90 day ramp-up plans, 1:1 win digests, single-person skill-bottleneck checks, and promotion packets. |

*(Note: `UC-HM-01` and `UC-HM-03` appear in both the Hiring and Post-Hire diagrams because team operating profiles and role-drift checks govern both external hiring and internal promotions, summing to **52 unique workflows**.)*

---

## Core Architectural Principles

1. **Plain-Text Source of Truth:** All candidate proof and team working norms live in simple, portable text files that you own—rather than locked inside proprietary software.
2. **Symmetric Two-Way Evaluation:** Both job seekers (`UC-CN-03`) and hiring teams (`UC-HM-04`) evaluate alignment across the exact same two dimensions: **verified results** and **day-to-day working style**.
3. **Human-in-the-Loop Guardrails (`UC-AU-04`):** Hard rules—such as resume page limits, bullet word caps, and strict job-title accuracy—cannot be silently overridden by AI generation.
4. **Privacy-First & Offline Ready (`UC-AU-05`):** Sensitive compensation benchmarking and HR calibration workflows support stripping personal details and running on offline local AI models (see [`docs/air-gapped-deployments.md`](../air-gapped-deployments.md)).

---

## Related Role & Workflow Catalogs
* [`docs/usecases/README.md`](../usecases/README.md) — Master catalog index and 52-workflow coverage summary
* [`application_user.md`](../usecases/application_user.md) — Session setup, custom preferences, and guardrails (`UC-AU-01`–`06`)
* [`student_applicant.md`](../usecases/student_applicant.md) — Early-career and academic project translation (`UC-ST-01`–`04`)
* [`candidate.md`](../usecases/candidate.md) — Active job search, project proof extraction, layoff triage, resume building, interview prep, and offer negotiation (`UC-CN-01`–`13`)
* [`hiring_manager.md`](../usecases/hiring_manager.md) — Team calibration, recruiter intake briefs, candidate ranking, 30–60–90 day onboarding, and team health (`UC-HM-01`–`14`)
* [`interview_panel.md`](../usecases/interview_panel.md) — Blind resume review, structured interviews, reference checks, and calibrated `1–5` scoring (`UC-IP-01`–`07`)
* [`employee.md`](../usecases/employee.md) — Post-hire 1:1 win digests, 30–60–90 day ramp-up plans, reviews, and promotion packets (`UC-IC-01`–`08`)

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
