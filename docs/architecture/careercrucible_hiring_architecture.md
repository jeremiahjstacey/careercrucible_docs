<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# CareerCrucible Two-Sided Hiring Architecture

## Candidate Workflow

1. **Preparation & Positioning.** Defining your target roles, setting non-negotiables (pay, location, schedule), and organizing your core history, skills, and project stories.
2. **Sourcing & Discovery.** Identifying open roles on job boards, company career pages, and industry networks, while filtering out poor-fit or stale postings.
3. **Application & Outreach.** Tailoring your resume, submitting formal applications, and sending targeted networking messages or requesting referrals.
4. **Screening.** Completing initial recruiter phone screens, skills assessments, or one-way video interviews to verify basic fit and salary alignment.
5. **Core Interviews.** Going through deep-dive rounds with the hiring manager, potential teammates, and cross-functional partners (behavioral questions, case studies, or technical exercises).
6. **Final Vetting & Offer.** Completing final-round chats, background/reference checks, and receiving a formal verbal or written job offer.
7. **Negotiation & Acceptance.** Reviewing total compensation (base pay, benefits, PTO, start date), negotiating terms, signing the offer letter, and wrapping up other active interviews.

---

## Employer Hiring Workflow

1. **Intake & Calibration.** The recruiter and hiring manager align on "must-have" vs. "nice-to-have" skills, finalize the job description, build an interview scorecard, and assign who on the team will interview for what.
2. **Sourcing & Posting.** Publishing the role internally, posting to the company career site and external job boards, and reaching out to prospective candidates.
3. **Application Review & Screening.** Filtering incoming resumes and conducting 20-to-30-minute recruiter phone screens to verify baseline qualifications, work authorization, and salary expectations.
4. **Core Assessments & Interviews.** Conducting structured interviews with the hiring manager, peers, and cross-functional partners, often paired with technical tests, case studies, or work samples.
5. **Debrief & Selection.** The hiring team meets to review interview scorecards, compare finalists, check for bias, and reach consensus on a top choice.
6. **Offer Approval & Extension.** Securing final compensation sign-off, extending a verbal offer, negotiating terms if needed, and issuing the formal written offer letter.

---

## Roadmap Status Legend

To distinguish current capabilities from planned additions inside the diagrams below, each CareerCrucible step uses a **distinct border style**:

| Roadmap Status | Border Style | Meaning |
| :--- | :---: | :--- |
| **Available** | **Solid thick border** (`2.5px`) | Prompt workflow and template rules are ready to use today. |
| **In Progress** | **Dashed border** (`5 5`) | Core templates exist; dedicated step-by-step prompts are being refined. |
| **Planned** | **Dotted border** (`2 4`) | Planned workflow identified to close end-to-end gaps; not yet built. |

---

## CareerCrucible Value Injection Architecture

```mermaid
---
config:
  layout: elk
---
flowchart LR
    %% ==========================================
    %% CANDIDATE TRACK & TOOL INJECTIONS
    %% ==========================================
    subgraph CandidateSide ["Candidate Side (Job Seeker & Post-Hire)"]
        direction TD
        C1["1. Preparation & Positioning"]
        CC_Prep_A["UC-CN-01: Discover Target Roles<br/>UC-CN-05: Map STAR Stories to Competencies"]
        CC_Prep_P["UC-CN-11: Translate Career-Pivot Experience"]
        
        C2["2. Sourcing & Discovery"]
        CC_Eval_A["UC-CN-02: Company Culture Brief<br/>UC-CN-03: Two-Way Fit Scoring<br/>UC-CN-04: Skill-Gap Study Plan"]
        
        C3["3. Application & Outreach"]
        CC_App_A["UC-CN-06: Evidence-Backed .docx Resume"]
        CC_App_P["UC-CN-09: Evidence-Backed Outreach & Referral Notes"]
        
        C4["4. Screening"]
        C5["5. Core Interviews"]
        CC_Int_A["UC-CN-07: Gap-Targeted Interview Prep"]
        CC_Int_P["UC-CN-08: Post-Interview Debrief & Feedback"]
        
        C6["6. Final Vetting & Offer"]
        C7["7. Negotiation & Acceptance"]
        CC_Offer_P["UC-CN-10: Benchmark Offer & Negotiation Brief"]
        
        CC_Post_A["UC-IC-01: Personal 'How to Work With Me' Bio"]
        CC_Post_IP["UC-IC-02: Ongoing Win & STAR Logging"]

        C1 --- CC_Prep_A --- CC_Prep_P --> C2
        C2 --- CC_Eval_A --> C3
        C3 --- CC_App_A --- CC_App_P --> C4
        C4 --> C5
        C5 --- CC_Int_A --- CC_Int_P --> C6
        C6 --> C7
        C7 --- CC_Offer_P -. "Hired" .-> CC_Post_A --- CC_Post_IP
    end

    %% ==========================================
    %% EMPLOYER TRACK & TOOL INJECTIONS
    %% ==========================================
    subgraph EmployerSide ["Employer Side (Hiring Manager & Panel)"]
        direction TD
        E1["1. Intake & Calibration"]
        CC_Cal_A["UC-HM-01: Team Operating Profile<br/>UC-HM-02: Market Benchmark<br/>UC-HM-03: Role-Drift Audit<br/>UC-HM-12: Perception vs. Team Reality Brief"]
        
        E2["2. Sourcing & Posting"]
        CC_PostJob_IP["UC-HM-09: Compile Realistic JD & Screen Questions"]
        
        E3["3. Application Review & Screening"]
        CC_Screen_A["UC-IP-01: Blind Resume Normalization<br/>UC-HM-04: Side-by-Side Candidate Ranking"]
        CC_Screen_P["UC-IP-06: Review Structured Evidence Summary"]
        
        E4["4. Core Assessments & Interviews"]
        CC_Panel_A["UC-HM-05: 4-Tier Interview Guide<br/>UC-IP-02/03/04: Gap Probes & 1-5 Rubric"]
        
        E5["5. Debrief & Selection"]
        CC_Debrief_P["UC-IP-05: Audit Panelist Scores for Bias<br/>UC-HM-06: Synthesize Debrief & Hire Signal<br/>UC-HM-11: Constructive Candidate Feedback Digest"]
        
        E6["6. Offer Approval & Extension"]
        CC_Close_P["UC-HM-10: Candidate Closing & Role-Fit Brief"]
        
        CC_Team_A["UC-HM-08: 'How to Work With Me' Team Charter<br/>UC-HM-07: Team Skill-Bottleneck Audit"]

        E1 --- CC_Cal_A --> E2
        E2 --- CC_PostJob_IP --> E3
        E3 --- CC_Screen_A --- CC_Screen_P --> E4
        E4 --- CC_Panel_A --> E5
        E5 --- CC_Debrief_P --> E6
        E6 --- CC_Close_P -. "Hired" .-> CC_Team_A
    end

  %% ==========================================
  %% HORIZONTAL ROW ALIGNMENT ANCHORS
  %% ==========================================
  C1 ~~~ E1
  C2 ~~~ E2
  C4 ~~~ E3
  C5 ~~~ E4
  C6 ~~~ E5
  C7 ~~~ E6

    %% ==========================================
    %% CROSS-WORKFLOW CONVERSATION BRIDGES
    %% ==========================================
    CC_PostJob_IP -. "Calibrated JD Published" .-> C2
    CC_App_A & CC_App_P -. "Structured Evidence & Referral" .-> CC_Screen_A & CC_Screen_P
    E3 <--> |"Calibrated Screen"| C4
    CC_Panel_A <--> |"Calibrated 4-Tier Interview"| CC_Int_A
    CC_Debrief_P -. "Constructive Digest" .-> CC_Int_P
    CC_Close_P <--> |"Offer & Negotiation"| CC_Offer_P
    CC_Post_A <--> |"Shared Working Norms"| CC_Team_A

    %% ==========================================
    %% STYLING DEFINITIONS
    %% ==========================================
    classDef candidateNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d
    classDef employerNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532
    
    %% Status-Specific Tool Styles
    classDef toolAvailable fill:#fefcbf,stroke:#b7791f,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef toolInProgress fill:#feebc8,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#7b341e,font-weight:bold
    classDef toolPlanned fill:#fff5f5,stroke:#c53030,stroke-width:2px,stroke-dasharray: 2 4,color:#742a2a,font-weight:bold
    
    classDef candidateGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0
    classDef employerGroup fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a

    class C1,C2,C3,C4,C5,C6,C7 candidateNode
    class E1,E2,E3,E4,E5,E6 employerNode
    
    class CC_Prep_A,CC_Eval_A,CC_App_A,CC_Int_A,CC_Post_A,CC_Cal_A,CC_Screen_A,CC_Panel_A,CC_Team_A toolAvailable
    class CC_Post_IP,CC_PostJob_IP toolInProgress
    class CC_Prep_P,CC_App_P,CC_Int_P,CC_Offer_P,CC_Screen_P,CC_Debrief_P,CC_Close_P toolPlanned
    
    class CandidateSide candidateGroup
    class EmployerSide employerGroup
```

---

## How CareerCrucible Clarifies & Accelerates the Conversation

* **Shared Two-Way Evaluation (`UC-CN-03` ↔ `UC-HM-04`):** Both sides evaluate fit using the exact same two dimensions—**verified results** and **day-to-day working style**—eliminating keyword-stuffing noise.
* **Realistic Job Postings & Clear Proof (`UC-HM-09` & `UC-IP-06`):** Calibrated job descriptions and recruiter screen questions (`UC-HM-09`) ensure the job posting matches real team needs, while optional structured evidence summaries (`UC-IP-06`) prevent key details from getting lost in formatting.
* **Symmetric Interview Calibration (`UC-CN-07` ↔ `UC-HM-05` / `UC-IP-03`):** Candidates prep specifically for their weak spots while the interview panel probes those exact gaps using a structured `1–5` rubric.
* **Closed-Loop Feedback & Offer Alignment (`UC-HM-10`/`11` ↔ `UC-CN-08`/`10`):** Constructive rubric digests (`UC-HM-11`) inform post-interview retrospectives (`UC-CN-08`), while role-fit closing briefs (`UC-HM-10`) and market-grounded offer benchmarks (`UC-CN-10`) turn final negotiations into transparent conversations.
* **Post-Hire Continuity (`UC-IC-01` ↔ `UC-HM-08`):** Once an offer is accepted, the same plain-text profiles bridge hiring into onboarding via matching *"How to Work With Me"* charters.

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
