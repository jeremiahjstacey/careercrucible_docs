<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# CareerCrucible Two-Sided Hiring Architecture

## TL;DR: Why This Matters

* **The Problem:** Candidates stuff keywords into a resume black hole; hiring teams drown in generic applications and run uncalibrated, "gut-feel" interviews.
* **The Solution:** CareerCrucible acts as a **two-sided calibration engine**—aligning both sides around **verified outcomes** and **real day-to-day working norms** from job posting to Day-1 onboarding.
* **The Format:** Zero-install, plain-text workflows you own—no SaaS lock-in, no fabricated buzzwords.

---

## 1. The Problem: Hiring Without Calibration

Without a shared standard, every handoff creates friction, guesswork, and wasted time.

```mermaid
sequenceDiagram
    actor C as Candidate<br/>(7 Stages)
    actor E as Employer<br/>(6 Stages)

    rect rgb(255, 240, 240)
        Note over C,E: Prep, Discovery & Application Friction
        E-->>C: [E1–E2] Publishes vague "unicorn" JD<br/>(role drift & hidden team norms)
        C->>E: [C1–C3] Submits keyword-stuffed resume<br/>into the application black hole
        E->>C: [E3 → C4] Filters out practical talent<br/>via surface keyword screens
    end

    rect rgb(255, 240, 240)
        Note over C,E: Uncalibrated Interviews & Blind Offers
        C<<->>E: [C5 ↔ E4] Unstructured "gotcha" interviews<br/>& untested candidate blind spots
        E--xC: [E5 → C6] "Gut-feel" debriefs<br/>& weeks of radio silence
        C<<->>E: [C7 ↔ E6] Blind salary negotiation<br/>& chaotic Day-1 onboarding
    end
```

---

## 2. The Fix: CareerCrucible Value Injection

Placing CareerCrucible in the middle injects specific, evidence-backed workflows across all **7 Candidate stages (`C1–C7`)** and **6 Employer stages (`E1–E6`)**:

```mermaid
sequenceDiagram
    actor C as Candidate<br/>(C1–C7 & Post-Hire)
    participant CC as CareerCrucible<br/>(Calibration Engine)
    actor E as Employer<br/>(E1–E6 & Team)

    rect rgb(230, 244, 234)
        Note over C,E: Phase 1: Intake, Calibration & Positioning
        E->>CC: [E1] Intake & Calibration<br/>🟢 UC-HM-01 Team Operating Profile<br/>🟢 UC-HM-02 Market Benchmark<br/>🟢 UC-HM-03 Role-Drift Audit<br/>🟢 UC-HM-12 Perception vs. Reality Brief<br/>🟢 UC-HM-14 Recruiter Intake Calibration Brief
        C->>CC: [C1] Preparation & Positioning<br/>🟢 UC-CN-01 Discover Target Roles<br/>🟢 UC-CN-05 Map STAR Stories<br/>🟢 UC-CN-11 Translate Career-Pivot Experience<br/>🟢 UC-CN-12 Extract Proof from Project Artifacts<br/>🟢 UC-CN-13 Layoff / RIF Evidence Salvage
        E->>CC: [E2] Sourcing & Posting<br/>🟢 UC-HM-09 Compile Realistic JD & Screen Questions
        CC-->>C: Calibrated, Honest JD Published
    end

    rect rgb(232, 241, 251)
        Note over C,E: Phase 2: Discovery, Application & Screening
        C->>CC: [C2] Sourcing & Discovery<br/>🟢 UC-CN-02 Company Culture Brief<br/>🟢 UC-CN-03 Two-Way Fit Scoring<br/>🟢 UC-CN-04 Skill-Gap Study Plan
        C->>CC: [C3] Application & Outreach<br/>🟢 UC-CN-06 Evidence-Backed .docx Resume<br/>🟢 UC-CN-09 Outreach & Referral Notes
        CC-->>E: Structured Evidence & Referral Signals
        E->>CC: [E3] Application Review & Screening<br/>🟢 UC-IP-01 Blind Resume Normalization<br/>🟢 UC-HM-04 Side-by-Side Candidate Ranking<br/>🟢 UC-IP-06 Review Structured Evidence Summary
        C<<->>E: [C4 ↔ E3] Calibrated Screen<br/>(Verified Work > Keywords)
    end

    rect rgb(254, 252, 191)
        Note over C,E: Phase 3: Core Interviews & Debrief
        par Symmetric Prep & Rubric Design
            C->>CC: [C5] Core Interview Prep<br/>🟢 UC-CN-07 Gap-Targeted Interview Prep
        and
            E->>CC: [E4] Core Assessments & Interviews<br/>🟢 UC-HM-05 4-Tier Interview Guide<br/>🟢 UC-IP-02/03/04 Gap Probes & 1–5 Rubric
        end
        C<<->>E: [C5 ↔ E4] Calibrated 4-Tier Interview
        E->>CC: [E5] Debrief & Selection<br/>🟢 UC-IP-05 Audit Panelist Scores for Bias<br/>🟢 UC-HM-06 Live Panel Calibration Debrief<br/>🟢 UC-IP-07 Structured Reference Check Guide<br/>🟢 UC-HM-11 Post-Loop Hiring Summary
        CC-->>C: [C6] Constructive Rubric Digest<br/>🟢 UC-CN-08 Post-Interview Debrief
    end

    rect rgb(254, 235, 200)
        Note over C,E: Phase 4: Offer, Negotiation & Post-Hire Continuity
        E->>CC: [E6] Offer Approval & Extension<br/>🟢 UC-HM-11 Post-Loop Hiring Summary & Offer Memo
        C->>CC: [C7] Negotiation & Acceptance<br/>🟢 UC-CN-10 Benchmark Offer & Negotiation Brief
        C<<->>E: [C7 ↔ E6] Transparent Offer & Negotiation
        Note over C,E: Offer Accepted (Hired)
        par Shared Working Norms & Ramp-Up
            C->>CC: Post-Hire Candidate<br/>🟢 UC-IC-01 "How to Work With Me" Bio<br/>🟢 UC-IC-07 30-60-90 Day Ramp-Up Plan
        and
            E->>CC: Post-Hire Team<br/>🟢 UC-HM-08 Team Collaboration Charter<br/>🟢 UC-HM-13 30-60-90 Day Manager Onboarding<br/>🟢 UC-HM-07 Team Skill-Bottleneck Audit
        end
        C<<->>E: Frictionless Day-1 Working Norms & Ramp-Up
    end

```

> **Status Key:**
> * 🟢 **Available** — Prompt workflow and template rules are implemented and ready to use today.

---

## How It Accelerates the Conversation (At a Glance)

| Stage | Old Friction | CareerCrucible Fix | Key Workflows |
| :--- | :--- | :--- | :--- |
| **Role & Fit** | Vague "unicorn" JDs & binary keyword filters | Scores **verified results** (including adjacent-tool equivalents) + **working style** on both sides | `UC-CN-03` ↔ `UC-HM-04` |
| **Applications** | Resume black hole & AI buzzword bloat | Realistic JDs & recruiter briefs paired with blind-reviewed proof and honest capability bridges | `UC-HM-09/14` & `UC-IP-06` |
| **Interviews** | Unstructured "gotcha" & syntax-trivia questions | Candidates prep known gaps; panels probe with analogous questions, `1–5` rubrics & reference checks | `UC-CN-07` ↔ `UC-HM-05` / `UC-IP-07` |
| **Feedback & Offer** | Radio silence & blind negotiation | Calibrated debriefs & market-grounded offer briefs | `UC-HM-06/11` ↔ `UC-CN-08/10` |
| **Day-1 & 90-Day Ramp-Up** | Starting expectations from scratch | Matching *"How to Work With Me"* charters & gap-targeted 30–60–90 day plans | `UC-IC-01/07` ↔ `UC-HM-08/13` |

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
