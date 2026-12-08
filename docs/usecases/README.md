# CareerCrucible — Use Case Catalog & Roadmap

This directory catalogs every user workflow supported by **CareerCrucible**—from quick-start resume setup to two-sided hiring calibration, zero-PII market benchmarking, and internal team growth—organized by the role you play when using the tool.

---

## Use Case Overview by Role

| Actor / Role | Core Focus | Workflows | Status Breakdown |
| :--- | :--- | :---: | :--- |
| **[Application User](application_user.md)** | Session setup, rule precedence, privacy boundaries, and continuous improvement | **8** | 7 Available • 1 Planned |
| **[Student / Early-Career Applicant](student_applicant.md)** | Translating coursework and campus clubs into capability proof, scoping portfolio builds, and 1-page resumes | **5** | 4 Available • 1 Planned |
| **[Job Candidate](candidate.md)** | Dual-axis job-fit scoring, company culture research, gap-targeted upskilling, tailored applications, and interview prep | **11** | 9 Available • 2 Planned |
| **[Hiring Manager / Team Lead](hiring_manager.md)** | Team operating baselines, market benchmarking, blind resume review, 4-tier interview guides, and 30-60-90 day onboarding | **13** | 8 Available • 5 Planned |
| **[Interview Panelist](interview_panel.md)** | Blind resume review, evidence-validated interview guides, `1–5` scoring rubrics, and post-loop calibration | **4** | 4 Available |
| **[Employee / Internal Contributor](employee.md)** | Day-1 onboarding charters, 30-60-90 day ramp-up roadmaps, promotion packets, and role-evolution audits | **7** | 4 Available • 3 Planned |
| **Total Across All Roles** | **Complete Two-Sided Career & Hiring Lifecycle** | **48** | **36 Available • 12 Planned** |

---

## How the Two Sides Intersect

CareerCrucible applies the **same structured evidence rules** on both sides of the hiring table so candidates and hiring teams evaluate capability consistently:

```mermaid
flowchart LR
    subgraph Candidate ["Candidate Side (Individual Profile)"]
        C1["Verified Career Evidence<br/>(Measurable Outcomes & Proof)"]
        C2["Leadership & Work Style<br/>(STAR Stories & Norms)"]
    end

    subgraph Shared ["Shared Evidence & Guardrail Layer"]
        S1["Evidence-Over-Keywords<br/>(Real Proof Required)"]
        S2["Title & Credential Honesty<br/>(No Inflated Claims)"]
        S3["Honest Calibration<br/>(Strengths + Real Gaps)"]
    end

    subgraph Hiring ["Hiring Side (Team Operating Profile)"]
        H1["Blind Resume Review<br/>(Verified Metrics vs. Claims)"]
        H2["Calibrated 4-Tier Rubrics<br/>(1-5 Scoring Anchors)"]
    end

    C1 & C2 --> S1 & S2 & S3
    S1 & S2 & S3 --> H1 & H2

    style Candidate fill:#f0f7ff,stroke:#4a90e2,stroke-width:2px
    style Shared fill:#f4fbf4,stroke:#2e7d32,stroke-width:2px
    style Hiring fill:#fff8f0,stroke:#e67e22,stroke-width:2px
```

---

## Reading the Roadmap Status Labels

Throughout each actor catalog, workflow status is shown using plain-text labels and Mermaid border styles:

* **Available** *(Solid border)* — Ready to use today with existing templates and guides.
* **In Progress** *(Dashed border)* — Actively being refined for upcoming releases.
* **Planned** *(Dotted border)* — Scoped on the product roadmap for future releases.

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
