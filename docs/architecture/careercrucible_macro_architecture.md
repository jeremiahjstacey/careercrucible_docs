<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# CareerCrucible High-Level Macro Architecture

## Overview

This high-level map provides an executive navigation view of **CareerCrucible’s end-to-end architecture** across all **46 workflows** (`30` Available, `5` In Progress, `11` Planned). Rather than rendering every individual step in a single crowded graph, it shows how your **Plain-Text Source of Truth** connects the **Entry Bridge**, **Two-Sided Hiring Arena**, and **Post-Hire Growth Flywheel**, linking out to the detailed domain diagrams.

### Roadmap Status Legend
* **Available (`30`):** Solid border — Ready to use today.
* **In Progress (`5`):** Dashed border — Core templates exist; dedicated prompts are being refined.
* **Planned (`11`):** Dotted border — Planned roadmap additions to close end-to-end workflow gaps.

---

## High-Level System Map

```mermaid
flowchart LR
    subgraph Core ["Plain-Text Source of Truth (Application User)"]
        direction LR
        Init["1. Session & Guardrails<br/>UC-AU-01, 02 (In Progress)<br/>UC-AU-03 to 05 (Available)"]
        PlainText[("Plain-Text Templates<br/>Skills | STAR Proof | Work Style | Team Norms")]
        Persist["Save Progress<br/>UC-AU-06 (Available)"]
    end

    subgraph Entry ["Entry Bridge"]
        Student["2. Student / Entry-Level<br/>UC-ST-01 to 03 (Available)<br/>UC-ST-04 (In Progress)"]
    end

    subgraph Hiring ["Two-Sided Hiring Arena"]
        direction TB
        Cand["3A. Candidate Track<br/>UC-CN-01 to 07 (Available)<br/>UC-CN-08 to 11 (Planned)"]
        Emp["3B. Employer Track (HM & Panel)<br/>UC-HM-01 to 05, 12 & UC-IP-01 to 04 (Available)<br/>UC-HM-09 (In Progress) | UC-HM-06, 10–11 & UC-IP-05, 06 (Planned)"]
        Cand <-->|"Calibrated Evidence, Rubrics & Feedback"| Emp
    end

    subgraph Growth ["Post-Hire Flywheel"]
        direction TB
        IC["4A. Employee Growth<br/>UC-IC-01, 03, 05, 06 (Available)<br/>UC-IC-02 (In Progress) | UC-IC-04, 07 (Planned)"]
        Mgr["4B. Team Resilience<br/>UC-HM-03, 07, 08 (Available)"]
        IC <-->|"Scope, Mobility & Norms"| Mgr
    end

    %% Macro Flow
    Init <--> PlainText
    Init --> Student & Hiring
    Student --> Cand
    Hiring ==>|"Hired"| Growth
    Hiring & Growth -. "Log New Wins" .-> Persist --> PlainText

    %% Styling
    classDef foundation fill:#edf2f7,stroke:#4a5568,stroke-width:2px,color:#1a202c
    classDef plaintext fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef cand fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d
    classDef emp fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532

    class Init,Persist foundation
    class PlainText plaintext
    class Student,Cand,IC cand
    class Emp,Mgr emp
```

---

## Detailed Domain Diagrams

1. **[System Foundation & Student Entry (`careercrucible_foundation_architecture.md`)](careercrucible_foundation_architecture.md)** — Session setup (`UC-AU-01`–`06`), human-in-the-loop rule conflict checks, privacy/offline execution, and translating school projects into job proof (`UC-ST-01`–`04`).
2. **[Two-Sided Hiring Architecture (`careercrucible_hiring_architecture.md`)](careercrucible_hiring_architecture.md)** — Parallel mapping of Candidate (`UC-CN-01`–`11`), Hiring Manager (`UC-HM-01`–`12`), and Interview Panel (`UC-IP-01`–`06`) workflows across screening, interviews, feedback digests, and offer negotiation.
3. **[Post-Hire Growth & Internal Promotion Loop (`careercrucible_post_hire_architecture.md`)](careercrucible_post_hire_architecture.md)** — Ongoing win tracking (`UC-IC-01`–`07`) interlocked with team skill-bottleneck audits, internal transfers, role-drift checks, and promotion packets (`UC-HM-03`/`07`/`08`).

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
