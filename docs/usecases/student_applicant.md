# Actor: Student / Entry-Level Applicant

* **Baseline Anchor:** Candidate Quick-Start Guide, Student Example Profile, Individual Career Profile, Leadership & STAR Stories
* **Role Scope:** An early-career applicant (college student, bootcamp graduate, or internship seeker) translating academic coursework, capstone projects, club leadership, and part-time work into verifiable evidence without formal full-time career history.
* **Inherited Behaviors:** Once baseline evidence is organized, this actor also executes standard job-search behaviors from [`candidate.md`](candidate.md) (`UC-CN-02` through `UC-CN-10`).
* **Illustrative Walkthrough:** See [`marcus_chen_student.md`](../examples/marcus_chen_student.md) for an end-to-end example translating coursework, a capstone project, and club leadership into verified capability proof.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Blue (`#e8f1fb`) = Student / Entry-Level Workflow Step
> * **Status Borders:** Solid Border = Available | Dashed Border (`5 5`) = In Progress | Dotted Border (`2 4`) = Planned

```mermaid
flowchart TD
    ST(["Student / Entry-Level Applicant"])

    subgraph SG_Translation["1. Non-Traditional Evidence Translation"]
        direction TB
        UC01["UC-ST-01: Translate Academic & Project Work into Structured Profile"]
        UC02["UC-ST-02: Convert Coursework & Club Roles into STAR Stories"]
    end

    subgraph SG_Targeting["2. Early-Career Calibration"]
        direction TB
        UC03["UC-ST-03: Benchmark Skills Against Entry-Level / Internship Bars"]
        UC04["UC-ST-04: Identify Portfolio & Capstone Gap Projects"]
    end

    subgraph SG_HandOff["3. Standard Application Execution"]
        direction TB
        CN["Execute Candidate Track<br/>(UC-CN-02 to UC-CN-10)"]
    end

    ST --> UC01 --> UC02 --> UC03
    UC03 -->|"Portfolio Gaps Found"| UC04 --> CN
    UC03 -->|"Ready to Apply"| CN

    %% Styling Definitions
    classDef terminalNode fill:#ffffff,stroke:#2b6cb0,stroke-width:2px,color:#1a365d,font-weight:bold
    classDef stNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d
    classDef handoffNode fill:#fefcbf,stroke:#d69e2e,stroke-width:2px,color:#744210
    classDef stGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0

    class ST terminalNode
    class UC01,UC02,UC03,UC04 stNode
    class CN handoffNode
    class SG_Translation,SG_Targeting,SG_HandOff stGroup

    %% Status Border Qualifiers
    style UC01 stroke-width:2.5px
    style UC02 stroke-width:2.5px
    style UC03 stroke-width:2.5px
    style UC04 stroke-dasharray: 5 5
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Example / Roadmap Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-ST-01** | **Translate Academic & Project Work into Structured Profile:** Maps class labs, hackathons, open-source contributions, and part-time jobs using student quick-start rules. | Turns non-corporate experience into structured, metric-backed capability evidence without inflating titles or inventing production scale. | Available | [`marcus_chen_student.md`](../examples/marcus_chen_student.md) |
| **UC-ST-02** | **Convert Coursework & Club Roles into STAR Stories:** Extracts team conflict, debugging breakthroughs, and student-org leadership into structured behavioral stories. | Gives entry-level applicants concrete behavioral proof points when interviewers ask *"Tell me about a time you handled ambiguity or failure."* | Available | [`marcus_chen_student.md`](../examples/marcus_chen_student.md) |
| **UC-ST-03** | **Benchmark Skills Against Entry-Level / Internship Bars:** Evaluates student profiles against internship or junior role descriptions using adjusted experience expectations. | Prevents false-negative self-rejection by separating true entry-level requirements from "wish-list" senior buzzwords. | Available | [`marcus_chen_student.md`](../examples/marcus_chen_student.md) |
| **UC-ST-04** | **Identify Portfolio & Capstone Gap Projects:** Uses skill-gap outputs (`UC-CN-04`) to scope a concrete weekend/semester build project that proves a missing core skill. | Replaces passive tutorial consumption with a tangible, verifiable artifact that satisfies evidence-over-keywords rules. | In Progress | [`marcus_chen_student.md`](../examples/marcus_chen_student.md) (Dedicated project-scoping prompt in progress) |

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
