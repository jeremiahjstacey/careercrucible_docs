# Actor Catalog: Hiring Manager & Team Lead (`UC-HM-*`)

**Role:** Engineering managers, operations leaders, team leads, and department heads building job requisitions, evaluating candidate fit against real team norms, and running internal skill-matrix or role-evolution audits.

---

## Use Case Index (14 Workflows)

| ID | Use Case | Workflow Summary | Status | Anchor / Example |
| :--- | :--- | :--- | :--- | :--- |
| **`UC-HM-01`** | Capture Team Operating Profile | Answer 6 structured questions on communication, ambiguity, feedback, and prerequisites to save a reusable Team Operating Profile. | Available | [`hiring_panel_calibration.md`](../examples/hiring_panel_calibration.md) |
| **`UC-HM-02`** | Benchmark Role & Calibration Heat Map | Benchmark 5–15 public postings (or pasted descriptions offline) via a **Market Demand & Calibration Heat Map** comparing Skill Demand, Talent Supply, Compensation Calibration, and **Unrealistic Job Posting** friction (with graceful `N/A` telemetry fallback) to trim wish-list bloat before publishing a req. | Available | [`market-benchmarking.md`](../market-benchmarking.md) |
| **`UC-HM-03`** | Audit Role Evolution & Generate Ground-Truth JD | Compare an employee's verified scope against their original hiring JD to surface scope drift and generate a bottom-up job description. | Available | [`samir_patel_releveling.md`](../examples/samir_patel_releveling.md) |
| **`UC-HM-04`** | Rank Shortlisted Candidates (Dual-Axis Matrix) | Score normalized candidates on Technical/Domain Fit (0–100%, crediting accepted adjacent-tool equivalents) and Work-Style Alignment (0–100%) against your Team Operating Profile. | Available | [`hiring_panel_calibration.md`](../examples/hiring_panel_calibration.md) |
| **`UC-HM-05`** | Generate Role-Specific 4-Tier Interview Guide | Build a 45-minute panel guide probing verified strengths, unverified buzzwords, domain/scale gaps (with analogous probes and "Listen For" checklists), and team culture norms. | Available | [`hiring_panel_calibration.md`](../examples/hiring_panel_calibration.md), [`elena_vance.md`](../examples/elena_vance.md) |
| **`UC-HM-06`** | Run Live Panel Calibration Debrief | Compare panel scoring weights against an industry-standard role baseline at session wrap-up and draft a reusable Team Operating Profile. | Available | [`hiring_panel_calibration.md`](../examples/hiring_panel_calibration.md) |
| **`UC-HM-07`** | Audit Team Skill Matrix & Bus-Factor Risks | Aggregate anonymized team skill blocks to spot single-point-of-failure risks and match peer mentors with upskilling learners. | Available | [`beyond-job-hunting.md`](../beyond-job-hunting.md) |
| **`UC-HM-08`** | Synthesize Team Charter & Onboarding Matrix | Combine individual "How to Work With Me" narratives across a squad into a unified team collaboration charter. | Available | [`beyond-job-hunting.md`](../beyond-job-hunting.md) |
| **`UC-HM-09`** | Compile Calibrated JD & Screen Questions | Combine role requirements, market benchmarks, and team operating norms into a realistic job posting and recruiter screen guide. | Available | [`beyond-job-hunting.md`](../beyond-job-hunting.md) |
| **`UC-HM-10`** | Generate Promotion & Re-Leveling Justification Packet | Compile verified metrics, scope-evolution deltas, and rubric mapping into a formal promotion packet for leadership review. | Available | [`samir_patel_releveling.md`](../examples/samir_patel_releveling.md) |
| **`UC-HM-11`** | Generate Post-Loop Hiring Summary & Offer Memo | Synthesize panel scorecards, verified strengths, and onboarding ramp-up plans into a structured hiring justification memo. | Available | [`hiring_panel_calibration.md`](../examples/hiring_panel_calibration.md) |
| **`UC-HM-12`** | Audit External Employer Perception vs. Team Reality | Triangulate public review themes and JD language against your Team Operating Profile to prep panels for candid candidate Q&A. | Available | [`hiring_panel_calibration.md`](../examples/hiring_panel_calibration.md) |
| **`UC-HM-13`** | Generate 30-60-90 Day Manager Onboarding Plan | Synthesize a finalist's interview scorecard gaps and your Team Operating Profile into a structured 30-60-90 day ramp-up and peer-mentor plan before Day 1. | Available | [`beyond-job-hunting.md`](../beyond-job-hunting.md) |
| **`UC-HM-14`** | Generate Recruiter / Sourcer Intake Calibration Brief | Combine your Team Operating Profile and Market Benchmark into a 1-page recruiter alignment brief highlighting must-have proof signals, false-positive buzzwords, and knockout screen questions. | Available | [`beyond-job-hunting.md`](../beyond-job-hunting.md) |

---

## Workflow Map

```mermaid
flowchart LR
    classDef available fill:#e8f5e9,stroke:#2e7d32,stroke-width:2.5px,color:#1b5e20

    HM(["Hiring Manager"])
    HM -->|"Pre-Req"| HM1["UC-HM-01/02/09: Team Profile,<br/>Market Benchmark & Calibrated JD"]:::available
    HM -->|"Recruiter Sync"| HM5["UC-HM-14: Recruiter<br/>Calibration Brief"]:::available
    HM -->|"Active Loop"| HM2["UC-HM-04/05/06/11/12: Rank,<br/>Rubric, Perception, Debrief & Memo"]:::available
    HM -->|"Post-Offer"| HM4["UC-HM-08/13: Team Charter &<br/>30-60-90 Day Onboarding Plan"]:::available
    HM -->|"Team Health"| HM3["UC-HM-03/07/10: Scope Audits,<br/>Bus-Factor Matrix & Promo Packet"]:::available
```

*Border Legend: **Solid** = Available*

---

## Related Documentation
* **[Hiring Architecture](../architecture/careercrucible_hiring_architecture.md)** — Two-sided normalization, blind screening, and panel calibration diagrams.
* **[Post-Hire Architecture](../architecture/careercrucible_post_hire_architecture.md)** — Bus-factor skill matrices, role-evolution audits, and promotion workflows.
* **[Beyond Job Hunting](../beyond-job-hunting.md)** — Organizational workflows for team charters, skill audits, and ground-truth JDs.
* **[Zero-PII Market Benchmarking](../market-benchmarking.md)** — Step-by-step guide to synthesizing market demand, compensation calibration, and Unrealistic Job Posting friction from 5–15 public postings.

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
