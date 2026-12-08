# Actor: Candidate *(Active Job Seeker & Career Changer)*

* **Baseline Guide:** Public documentation (`README.md`, `docs/market-benchmarking.md`, `docs/examples/README.md`)
* **Role Scope:** An individual outside a target organization evaluating open roles, auditing skill gaps against market requirements, producing evidence-backed application artifacts, preparing for gap-targeted interviews, and negotiating offers.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Blue (`#e8f1fb`) = Candidate Workflow Step
> * **Status Borders:** **Solid** = Available | **Dashed** = In Progress | **Dotted** = Planned

```mermaid
flowchart TD
    CN(["Candidate"])

    subgraph SG_Discovery["1. Discovery & Triage"]
        direction TB
        UC01["UC-CN-01: Discover Target Roles"]
        UC11["UC-CN-11: Translate Cross-Domain Experience for Pivots"]
        UC02["UC-CN-02: Generate Pre-Application Company Brief"]
        UC03["UC-CN-03: Run Dual-Axis Fit Scoring"]
    end

    subgraph SG_Calibration["2. Gap Analysis & Readiness"]
        direction TB
        UC04["UC-CN-04: Generate Skill-Gap Upskilling Syllabus"]
        UC05["UC-CN-05: Map Project Stories to Competencies"]
    end

    subgraph SG_Execution["3. Application, Interview & Offer Execution"]
        direction TB
        UC06["UC-CN-06: Generate Evidence-Backed .docx Resume"]
        UC09["UC-CN-09: Generate Evidence-Backed Outreach & Referral Notes"]
        UC07["UC-CN-07: Run Gap-Targeted Interview Prep"]
        UC08["UC-CN-08: Capture Post-Interview Debrief & Feedback"]
        UC10["UC-CN-10: Benchmark Offer & Prepare Negotiation Brief"]
    end

    CN --> UC01
    UC01 -->|"Standard Track"| UC02
    UC01 -->|"Career Pivot"| UC11 --> UC02
    UC02 --> UC03
    UC03 -->|"Gaps Identified"| UC04 --> UC05
    UC03 -->|"Strong Fit"| UC05
    UC05 --> UC06 --> UC09 --> UC07 --> UC08 --> UC10

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef realizedNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef backlogNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,stroke-dasharray: 2 4,color:#1a365d
    classDef groupBox fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0

    class CN actorNode
    class UC01,UC02,UC03,UC04,UC05,UC06,UC07 realizedNode
    class UC08,UC09,UC10,UC11 backlogNode
    class SG_Discovery,SG_Calibration,SG_Execution groupBox
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Walkthrough Examples & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **UC-CN-01** | **Discover Target Roles:** Uses their core career profile and goals to identify aligned job titles, adjacent career pivots, and search criteria. | Expands job search beyond obvious title matches using verified strengths and career goals. | Available | Core Candidate Workflow |
| **UC-CN-02** | **Generate Pre-Application Company Brief:** Supplies a target company name and job description to analyze business context, team norms, and potential red flags. | Avoids wasting application effort on misaligned cultures and prepares informed questions before applying. | Available | Core Candidate Workflow |
| **UC-CN-03** | **Run Dual-Axis Fit Scoring:** Evaluates verified career evidence against a target job description across both **technical/domain capability** and **working-style/culture alignment**. | Produces an objective Go/No-Go decision score with candid blind-spot callouts instead of AI flattery. | Available | [Healthcare Ops (`elena_vance.md`)](../examples/elena_vance.md) • [No-Degree / Experience Gate (`devon_brooks_no_degree.md`)](../examples/devon_brooks_no_degree.md) • [Career Returnship (`priya_nair_returnship.md`)](../examples/priya_nair_returnship.md) |
| **UC-CN-04** | **Generate Skill-Gap Upskilling Syllabus:** Reviews missing core vs. complementary competencies surfaced during fit scoring to build a targeted learning plan. | Turns rejection risks or skill deficits into a prioritized, actionable study roadmap with free resources. | Available | [Healthcare Ops (`elena_vance.md`)](../examples/elena_vance.md) • [Student Capstone (`marcus_chen_student.md`)](../examples/marcus_chen_student.md) |
| **UC-CN-05** | **Map Project Stories to Competencies:** Links behavioral STAR stories and quantified achievements to target role requirements. | Ensures every high-priority skill claim is backed by verifiable proof rather than unsubstantiated buzzwords. | Available | [Healthcare Ops (`elena_vance.md`)](../examples/elena_vance.md) |
| **UC-CN-06** | **Generate Evidence-Backed `.docx` Resume:** Compiles filtered, role-relevant facts and metrics into a formatted Word document constrained by page and word limits. | Delivers a tailored, submission-ready resume without fabricating skills or manually reformatting Word files. | Available | [Healthcare Ops (`elena_vance.md`)](../examples/elena_vance.md) • [No-Degree Track (`devon_brooks_no_degree.md`)](../examples/devon_brooks_no_degree.md) • [Career Returnship (`priya_nair_returnship.md`)](../examples/priya_nair_returnship.md) |
| **UC-CN-07** | **Run Gap-Targeted Interview Prep:** Rehearses behavioral and technical questions specifically generated from weak spots or ambiguities in their fit score. | Prepares the candidate for the toughest questions a calibrated hiring panel is likely to probe. | Available | [Healthcare Ops (`elena_vance.md`)](../examples/elena_vance.md) |
| **UC-CN-08** | **Capture Post-Interview Debrief & Feedback:** Logs actual interview questions asked, panel reactions, and rejection/offer feedback back into their career profile. | Creates a continuous feedback loop that sharpens interview stories and calibrates future fit scoring. | Planned | Planned retrospective workflow |
| **UC-CN-09** | **Generate Evidence-Backed Outreach & Referral Notes:** Synthesizes top verified proof points and Dual-Axis Fit Score findings into concise recruiter messages or warm referral requests. | Replaces generic *"I'd love to connect"* outreach with high-signal, verified evidence that gets past the cold-application black hole. | Planned | Planned outreach workflow |
| **UC-CN-10** | **Benchmark Offer & Prepare Negotiation Brief:** Evaluates a formal offer (base, equity, scope, title level) against market benchmark data and verified career evidence to draft counter-offer talking points. | Grounds compensation and leveling negotiations in objective market benchmarks and proven impact rather than guesswork or anxiety. | Planned | Extends [`docs/market-benchmarking.md`](../market-benchmarking.md) |
| **UC-CN-11** | **Translate Cross-Domain Experience for Career Pivots:** Maps transferable systems, leadership, and problem-solving evidence from a prior industry or military role into target-domain vocabulary without altering formal titles or fabricating metrics. | Enables career switchers and veterans to pass domain-specific screening while strictly preserving title integrity. | Planned | Previewed in [Military Transition (`carlos_mendez_veteran.md`)](../examples/carlos_mendez_veteran.md) & [Teacher-to-Corporate Pivot (`hannah_okafor_pivot.md`)](../examples/hannah_okafor_pivot.md) |

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
