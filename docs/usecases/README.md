# CareerCrucible — Use Case Catalog & Roadmap

This directory catalogs every user workflow supported by **CareerCrucible**—from quick-start resume setup to two-sided hiring calibration, zero-PII market benchmarking, and internal team growth—organized by the role you play when using the tool.

---

## Use Case Overview by Role

| Actor / Role | Core Focus | Workflows | Status Breakdown |
| :--- | :--- | :---: | :--- |
| **[Application User](application_user.md)** | Session setup, rule precedence, privacy boundaries, and continuous improvement | **6** | **6 Available** |
| **[Student / Early-Career Applicant](student_applicant.md)** | Translating coursework and campus clubs into capability proof, scoping portfolio builds, and 1-page resumes | **4** | **4 Available** |
| **[Job Candidate](candidate.md)** | Market demand heat maps, dual-axis job-fit scoring, company culture research, project artifact extraction, gap-targeted upskilling, layoff triage, and interview prep | **13** | **13 Available** |
| **[Hiring Manager / Team Lead](hiring_manager.md)** | Team operating baselines, market & unrealistic-posting calibration heat maps, recruiter intake briefs, blind resume review, 4-tier interview guides, and 30-60-90 day onboarding | **14** | **14 Available** |
| **[Interview Panelist](interview_panel.md)** | Blind resume review, evidence-validated interview guides, `1–5` scoring rubrics, structured reference checks, and post-loop calibration | **7** | **7 Available** |
| **[Employee / Internal Contributor](employee.md)** | Day-1 onboarding charters, 30-60-90 day ramp-up roadmaps, 1:1 win digests, promotion packets, and role-evolution audits | **8** | **8 Available** |
| **Total Across All Roles** | **Complete Two-Sided Career & Hiring Lifecycle** | **52** | **52 Available** |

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
        S3["Two-Sided Root Parity<br/>(Shared Capabilities + Analogous Probes)"]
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

## Reading the Status Labels

Throughout each actor catalog, workflow status is shown using plain-text labels and Mermaid border styles:

* **Available** *(Solid border)* — Ready to use today with existing templates and guides.

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
