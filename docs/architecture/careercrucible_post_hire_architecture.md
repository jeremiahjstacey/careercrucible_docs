# CareerCrucible — Post-Hire & Internal Growth Architecture

> **Scope:** Deep-dive architecture covering on-the-job growth, Day-1 team onboarding, 30-60-90 day gap-driven ramp-up plans, 1:1 win digests, performance reviews, role-evolution audits, and team skill-health checks (`UC-HM-03`, `UC-HM-07`–`14`, and `UC-IC-01`–`08`).  
> **Parent Blueprint:** [`careercrucible_macro_architecture.md`](careercrucible_macro_architecture.md)

---

## 1. Post-Hire Career & Team Lifecycle

Rather than discarding career profiles and interview gap insights once an offer is signed, **CareerCrucible** carries the exact same plain-text source of truth into the workplace—connecting hiring gap diagnostics to 30-60-90 day onboarding, continuous achievement logging, promotion packets, and team skill-matrix audits.

```mermaid
flowchart TB
    subgraph Profiles["Shared Plain-Text Source of Truth"]
        direction LR
        P_Indiv[("Individual Career Profile<br/>Experience, Wins & Work Style")]
        P_Team[("Team Operating Profile<br/>Team Norms & Role Baseline")]
    end

    subgraph Onboarding["1. Day-1 & 30-60-90 Day Ramp-Up"]
        direction TB
        OB1["UC-IC-01 & UC-HM-08: Day-1<br/>'How to Work With Me' & Team Charters"]
        OB2["UC-IC-07 & UC-HM-13: 30-60-90 Day<br/>Gap-Driven Ramp-Up & Mentor Plans"]
    end

    subgraph Growth["2. Continuous Growth & Reviews"]
        direction TB
        GR1["UC-IC-02, UC-IC-06 & UC-IC-08: 1:1 Win Digests,<br/>Self-Reviews & Promotion Packets"]
        GR2["UC-IC-03, UC-IC-04, UC-HM-03 & UC-HM-10: Scope Drift,<br/>Role Evolution Audits & 90-Day Stretch Plans"]
    end

    subgraph Squad["3. Team Health & Role Calibration"]
        direction TB
        SQ1["UC-HM-07: Team Capability<br/>Matrix, Single-Point Risk & Mentoring Pairs"]
        SQ2["UC-HM-09, UC-HM-12 & UC-HM-14: Calibrated Job Specs,<br/>Recruiter Briefs & Perception Calibration"]
    end

    P_Indiv --> OB1 & OB2
    P_Team --> OB1 & OB2
    OB2 --> GR1 & GR2
    GR1 -. "Feed Verified Wins Back" .-> P_Indiv
    P_Indiv & P_Team --> SQ1 & SQ2

    classDef store fill:#fefcbf,stroke:#d69e2e,stroke-width:2px,color:#744210,font-weight:bold
    classDef done fill:#e6f4ea,stroke:#2f855a,stroke-width:2.5px,color:#1c4532

    class P_Indiv,P_Team store
    class OB1,OB2,GR1,GR2,SQ1,SQ2 done
```

---

## 2. Two-Sided Onboarding & Growth Loop (`UC-IC-01`–`08` & `UC-HM-03`, `UC-HM-07`–`14`)

| Lifecycle Stage | Individual / Employee Workflow | Hiring Manager / Lead Workflow | Shared Value |
| :--- | :--- | :--- | :--- |
| **Day-1 Alignment** | `UC-IC-01` (*Available*): Generate *"How to Work With Me"* bio & LinkedIn copy | `UC-HM-08` (*Available*): Synthesize unified Team Collaboration Charter | Eliminates unspoken communication friction on Day 1 |
| **30-60-90 Day Ramp-Up** | `UC-IC-07` (*Available*): Self-directed 90-day learning & quick-win roadmap from active upskilling goals | `UC-HM-13` (*Available*): Manager 90-day onboarding & peer-mentor plan from finalist interview gaps | Turns pre-hire interview diagnostics into structured early momentum |
| **Reviews & Promotions** | `UC-IC-02`, `UC-IC-06` & `UC-IC-08` (*Available*): 1:1 win digests, peer feedback synthesis & promotion packets | `UC-IC-04` & `UC-HM-10` (*Available*): 90-day stretch plan with sponsor calibration gates & manager approval memo | Replaces year-end scrambling with verifiable proof |
| **Role Evolution & Re-Leveling** | `UC-IC-03` (*Available*): Scope Evolution Brief comparing actual work against original hiring JD | `UC-HM-03` (*Available*): Generate ground-truth Job Description reflecting real performed scope | Surfaces invisible scope growth fairly for both sides |
| **Team Health & Hiring Prep** | `UC-IC-05` (*Available*): Anonymized skill contribution to team capability matrix | `UC-HM-07` & `UC-HM-14` (*Available*): Single-point-of-failure audit & recruiter calibration briefs | Protects team resilience while keeping individual data private |

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
