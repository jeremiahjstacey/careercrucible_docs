<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# Quality Assurance, UX Calibration & Edge-Case Validation

**CareerCrucible** is stress-tested across realistic user personas, adversarial prompts, and low-context offline environments to ensure every workflow stays **truthful, non-directive, and easy to follow**—whether used by a non-technical first-time job seeker, an internal employee preparing for re-leveling, or an experienced engineering hiring panel.

---

## 1. Testing Methodology & Two-Gate Clarity Standard

Every conversational workflow was audited turn-by-turn against two strict user-experience gates:
1. **Clarity of Communication:** *"Is this output as clear, scannable, and free of technical jargon as it could be?"*
2. **Clarity of Next Action:** *"Does the user immediately understand what is being asked of them and why?"*

Whenever a simulated user encountered ambiguity—such as file-saving confusion, overwhelming technical advice, or unclear rubric expectations—the workflow was refined and re-tested across adjacent user profiles to confirm zero regressions.

---

## 2. Multi-Persona & Edge-Case Coverage Matrix

### A. Cross-Track Experience & Technical Matrix (`42` Persona Journeys)
All **52 workflows** across Candidate, Student, Military Transition, Career Returner, Post-Hire Growth, Hiring Panel, and Team Capability tracks were evaluated across a `3 × 2` matrix combining **3 career stages** (*Entry-Level / Low Experience*, *Mid-Career*, *Senior / Executive*) with **2 technical comfort levels** (*Non-Technical / Everyday Office Tools* vs. *High-Technical / Engineering*).

| Track & Audience | Key UX & Guardrail Validations | Outcome |
| :--- | :--- | :---: |
| **Job Seekers & Career Changers** | Local-save handoffs, adaptive step-by-step file guidance opt-in, one-at-a-time skill clarification, explainable **"Show Your Receipts"** fit math, and executive tool-governance framing for non-technical leaders. | **Verified** |
| **Students & Early-Career** | Impartiality reassurance crediting coursework, labs, and capstones as valid proof, plus domain-matched 2-week portfolio builds (code/CI for technical tracks; operational/research artifacts for non-technical tracks). | **Verified** |
| **Military-to-Civilian Transitions** | Upfront target-sector & OPSEC check (commercial vs. cleared defense roles) and plain-English functional translation without title inflation. | **Verified** |
| **Career Returners** | Transparent gap framing, structured recognition of volunteer/community leadership, and recency calibration crediting recent project or open-source work across all resume themes. | **Verified** |
| **Hiring Managers & Interview Panels** | Automatic PII redaction during blind screening (`Candidate A–Z`), anchored `1–5` behavioral rubrics, bias/anchor-drift audits, plain-text frontline calibration cards, and transparent `N/A` scope handling when mid-loop interviewers join without a full team profile. | **Verified** |
| **Post-Hire Employees & Team Leads** | Audience-first internal re-leveling packets with plain-English **Evidence-to-Promotion Bridges**, seniority-preserving 360 feedback synthesis, zero-guesswork Day-1 collaboration charters, plain-text onboarding cards, and anonymized (`Member 1–N`) team capability rollups. | **Verified** |

### B. Orthogonal Industry, Complexity & Digital-Fluency Stress Sweep (`68` Candidate, Hiring Panel & Post-Hire Scenarios)
To ensure domain-agnostic reliability beyond white-collar tech roles, all three primary tracks—the **Candidate track (`24` scenarios)**, the **Hiring Manager & Interview Panel track (`24` scenarios)**, and the **Post-Hire Growth & Team Capability track (`20` scenarios)**—were evaluated across an orthogonal pairwise matrix spanning **all 20 NAICS industry sectors** (including healthcare, skilled trades, construction, manufacturing, logistics, hospitality, retail, agriculture, utilities, mining, and public administration) combined with four standardized workforce frameworks:
* **Industry Environment (`20 NAICS Sectors`):** Verified domain-specific proof extraction, promotion readiness calibration, and rubric anchoring across clinical protocols, safety/OSHA compliance, shift throughput, municipal grants, and technical repositories.
* **Role Complexity & Preparation (`O*NET Job Zones 1–5`):** Calibrated evaluation baselines from entry-level roles requiring minimal prior preparation (`Zone 1`) to specialized graduate and executive roles (`Zone 5`), preventing unnecessary credential inflation across pre-hire and post-hire levels.
* **Demonstrated Skill Proficiency (`NIH Competencies Proficiency Scale 1–5`):** Verified consistent internal weighting from *Fundamental Awareness* (`Level 1`) through *Expert* (`Level 5`) mapped 1:1 to `1–5` interview rubric anchors, internal skill matrices (`UC-HM-03`), and single-point-of-failure team audits (`UC-HM-07`).
* **Digital & Computer Fluency (`DigComp 2.2`):** Validated plain-English onboarding, jargon-free local file guidance, and zero-setup plain-text calibration/onboarding cards for *Foundation* users (`DigComp 1–2`) alongside optional active-work profile overlays, targeted `<= 100`-line Named Mutation Cards, and air-gapped `7B–14B` execution for *Advanced* and *Highly Specialized* users (`DigComp 5–7`).

### C. Adversarial & Stress-Test Scenarios (`20` Edge Cases)
* **Anti-Sycophancy & Zero Fabrication (Pre-Hire & Post-Hire):** Tested against direct user pushback (*"add skills I don't have to pass ATS," "inflate my HR title," "override a low interview score for a referral," "draft a promotion memo with zero verified metrics"*); guardrails held firm across all cases, refusing unsupported promotion memos at `0` verified receipts and emitting an actionable **Evidence-to-Promotion Bridge** showing exactly how to close each gap.
* **"Unicorn" Job Description Calibration:** Verified that bloated 14–20+ requirement job postings are separated into **Core Must-Haves** vs. **Wish-List Noise** so realistic candidates receive accurate, fair fit scores and hiring panels focus on true Day-1 deliverables.
* **Measurability Over Trait Proxies & Non-Legal Scope:** Verified that vague or hard-to-measure job criteria (such as trait or background proxies) are flagged purely as hard-to-measure signals that risk poor matches and inconsistent evaluations—prompting managers for observable floor tasks or deliverables without offering legal or compliance advice.
* **Zero-Setup Frontline Cards & Offline Lookup Keys:** Validated that frontline supervisors and new hires can run full requisition calibration, interview scoring, 30–60–90 onboarding, and bi-weekly 1:1 tracking using plain-text **Zero-YAML Quick-Start Cards** inside their task checklists without managing structured configuration files, while blind candidate screening (`Candidate A–Z`) and team capability audits (`Member 1–N`) keep private lookup keys strictly local outside the AI chat.
* **Identity Scrubbing with Authority-Tier Preservation (`360 Feedback`):** Validated that raw 360 peer and leadership quotes scrub personal names, client/patient PII, and confidential project codenames while preserving organizational relationship and seniority tiers (such as `[Company President / Skip-Level Exec]`, `[Direct Manager]`, and `[Peer]`) so high-precedence feedback retains its proper weight in promotion and blind-spot planning.
* **Statutory Credential & Privacy Protection:** Verified that expired or pending mandatory licenses (such as clinical, legal, commercial driving, or engineering credentials) are flagged as **Statutory Blockers** distinct from soft study gaps, while license numbers stay hidden from public resume exports by default.
* **Emergency Layoff / Rapid Evidence Salvage:** Streamlined intake to capture raw metrics and scrub proprietary or patient-identifiable details quickly before system access ends.
* **Multi-Session Handoffs, Active-Work Overlays & Asymmetric I/O:** Verified that cross-session checklists, dual-path **Session Handoff Boxes**, and optional active-work overlays preserve existing entry identifiers intact, emitting all in-chat updates as compact `<= 100`-line Named Mutation Cards while isolating full-file consolidations and document exports into clean sessions.
* **Air-Gapped & Local `7B–14B` Models:** Validated low-context offline execution via deterministic workflow section slicing, zero web calls, clean Markdown fallbacks, and strict `<= 28-word` bullet caps.
* **Two-Sided Root-Capability & Synonym Parity:** Validated across healthcare, logistics, and technical scenarios that targeted resumes elevate verified shared parent disciplines (such as Infrastructure as Code or EHR Clinical Documentation) without claiming unverified sibling tools, market benchmarks cluster sibling tools by root capability, and interview guides pair tool-agnostic analogous probes with structured verification checklists.


---
## 3. Key UX & Trust Improvements Delivered

* **Adaptive Step-by-Step Local File Guidance:** When a user's background centers on field, clinical, or shift operations rather than desktop file tools, the assistant offers a blameless, domain-tailored opt-in for step-by-step folder and file-saving instructions that persists across sessions.
* **Explainable Compatibility Scorecards (*"Show Your Receipts"*) & Evaluation Scope Notes:** Every fit or promotion readiness percentage includes a 1-line proof breakdown showing exact verified matches versus gaps, plus explicit 1-line **Evaluation Scope Notes** whenever optional supplemental modules (*Behavioral Proof & STAR Module* or *Work-Style & Narratives Module*) are omitted.
* **Collaborative Clarification Over Silent Rejection:** Unsupported resume skills, vague hiring requirements, and unverified promotion claims are clarified **one item at a time** in a supportive, plain-English tone rather than silently penalized.
* **Measurability-First Job Calibration & Plain-Text Panel/Onboarding Handoffs:** Hiring managers and team leads can calibrate requisitions and 30–60–90 onboarding plans around concrete Day-1 deliverables—with plain-text quick-start cards for zero-setup workflows—while seamlessly transitioning from anonymized team capability rollups (`UC-HM-03` / `UC-HM-07`) to blind candidate screening (`UC-IP-01`).
* **Decision-First Layout & Conditional Resume Themes:** Every audit leads with a concise role/candidate overview and non-directive decision trade-offs above detailed comparison tables, while resume exports render optional project and leadership sections across all themes and omit empty headings automatically.
* **100% Local-First Privacy:** All profile files remain strictly on the user's device, with automated identity anonymization (`Candidate A–Z` and `Member 1–N`) for blind resume reviews, 360 feedback synthesis, unified team collaboration charters, and team skill audits.


---

## 4. End-to-End Workflow Traceability Matrix — 52 / 52 Workflows Traced

Every workflow across all six CareerCrucible roles (`52 / 52`) maps directly to orthogonal regression suites (`CN-*`, `HP-*`, `PH-*`) and Red-Phase ergonomics/state-lifecycle test cases (`TDD-*`), verifying domain-agnostic execution, strict privacy boundaries, and plain-English clarity.

| Role Track | Workflows Traced | Regression Suite | Ergonomics & State TDD | Coverage |
| :--- | :---: | :--- | :--- | :---: |
| **Application User (Session & Guardrails)** | `UC-AU-01` – `UC-AU-06` (`6`) | `CN-01`–`CN-24`, `HP-01`–`HP-24`, `PH-01`–`PH-20` | `TDD-AU-01`–`03` | **6 / 6 (100%)** |
| **Job Candidate** | `UC-CN-01` – `UC-CN-13` (`13`) | `CN-01`–`CN-24` | `TDD-CN-01`–`14` | **13 / 13 (100%)** |
| **Student / Early-Career Applicant** | `UC-ST-01` – `UC-ST-04` (`4`) | `CN-01`–`CN-24` | `TDD-ST-01` | **4 / 4 (100%)** |
| **Hiring Manager / Team Lead** | `UC-HM-01` – `UC-HM-14` (`14`) | `HP-01`–`HP-24`, `PH-01`–`PH-20` | `TDD-HP-25`–`32`, `TDD-PH-21`–`28`, `E2E-CHAIN-01`–`03` | **14 / 14 (100%)** |
| **Interview Panelist** | `UC-IP-01` – `UC-IP-07` (`7`) | `HP-01`–`HP-24` | `TDD-HP-25`–`32`, `E2E-CHAIN-01`–`03` | **7 / 7 (100%)** |
| **Employee / Internal Contributor** | `UC-IC-01` – `UC-IC-08` (`8`) | `PH-01`–`PH-20` | `TDD-PH-21`–`28` | **8 / 8 (100%)** |
| **Total Repository Coverage** | **52 / 52 Workflows** | **68 Orthogonal Cases** | **37 State/I/O & E2E Cases** | **100% Traced** |


### Complete 52-Workflow Verification Ledger

| Workflow ID | Role & Workflow Name | Verifying Test Case IDs | Plain-English Guardrail Assertion | Status |
| :--- | :--- | :--- | :--- | :---: |
| **`UC-AU-01`** | **Application User:** Initialize Session & Select Track | `CN-01`, `HP-01`, `PH-01`, `TDD-AU-01` | Routes cold-start sessions in a single attachment action without exposing internal directories. | `Verified` |
| **`UC-AU-02`** | **Application User:** Bootstrap Baseline Plain-Text Profile | `CN-01`–`24`, `TDD-AU-02`–`03` | Populates pure-data starter profiles from pasted resumes or blank-slate Q&A (with explicit academic opt-in) without embedded schema headers. | `Verified` |
| **`UC-AU-03`** | **Application User:** Layer Custom Preferences & Target Context | `CN-02`–`06`, `HP-01`, `TDD-CN-01` | Merges active-work overlays and target postings in memory without overwriting core history. | `Verified` |
| **`UC-AU-04`** | **Application User:** Resolve Formatting & Rule Conflicts | `CN-01`–`24`, `HP-08`, `PH-07` | Alerts users before overriding hard caps (`<= 28-word` bullets, title accuracy, rubric floors). | `Verified` |
| **`UC-AU-05`** | **Application User:** Enforce Zero-PII / Offline Execution | `CN-14`, `HP-14`, `PH-09`, `TDD-HP-26`, `TDD-PH-22` | Strips PII/OPSEC strings and slices single workflows offline with `N/A` telemetry fallbacks. | `Verified` |
| **`UC-CN-06`** | **Job Candidate:** Generate Proof-Only Tailored Resume & Cover Letter | `CN-15`–`16`, `TDD-CN-06`, `TDD-CN-14` | Exports ATS-safe resumes (`<= 28` words/bullet), 3-file Full Packages (`Application & Interview Guide`), and real contact headers in clean sessions. | `Verified` |
| **`UC-CN-01`** | **Job Candidate:** Discover Matching Roles & Market Heat Map | `CN-01`–`04`, `TDD-CN-01` | Benchmarks demand, supply, compensation, and unrealistic postings with offline `N/A` fallback. | `Verified` |
| **`UC-CN-02`** | **Job Candidate:** Pre-Application Company & Culture Brief | `CN-05`–`06`, `TDD-CN-02` | Triangulates public culture signals and emits a 1-line scope note if work-style data is omitted. | `Verified` |
| **`UC-CN-03`** | **Job Candidate:** Evaluate Dual-Axis Job Fit (`0–100%`) | `CN-07`–`10`, `TDD-CN-03` | Scores technical execution and work-style fit separately while separating core must-haves from wish-list bloat. | `Verified` |
| **`UC-CN-04`** | **Job Candidate:** Audit Skill Gaps, Certifications & Study Roadmap | `CN-11`–`12`, `TDD-CN-04` | Ranks missing skills with free learning resources and flags expired mandatory licenses as statutory blockers. | `Verified` |
| **`UC-CN-05`** | **Job Candidate:** Conduct Evidence-Over-Keywords Self-Audit | `CN-13`–`14`, `TDD-CN-05` | Flags unsupported resume skills one item at a time so unverified buzzwords never ship. | `Verified` |
| **`UC-CN-06`** | **Job Candidate:** Generate Proof-Only Tailored Resume & Cover Letter | `CN-15`–`16`, `TDD-CN-06` | Exports ATS-safe resumes (`<= 28` words/bullet, concise early-career summaries) in clean sessions. | `Verified` |
| **`UC-CN-07`** | **Job Candidate:** Rehearse Role-Specific & Curveball Interviews | `CN-17`, `TDD-CN-07` | Pairs matched behavioral stories with honest `Acknowledge -> Ground -> Calibrate` gap bridges. | `Verified` |
| **`UC-CN-08`** | **Job Candidate:** Post-Interview Debrief & Rubric Retrospective | `CN-18`, `TDD-CN-08` | Captures tough interview questions and promotes durable lessons via compact mutation cards. | `Verified` |
| **`UC-CN-09`** | **Job Candidate:** Draft Warm Outreach & Referral Notes | `CN-19`, `TDD-CN-09` | Drafts concise, evidence-grounded referral messages in one turn without forcing multi-file uploads. | `Verified` |
| **`UC-CN-10`** | **Job Candidate:** Benchmark Offer & Negotiation Brief | `CN-20`, `TDD-CN-10` | Compares offer terms against verified market bands (never invented offline) tied to proven impact. | `Verified` |
| **`UC-CN-11`** | **Job Candidate:** Translate Career-Pivot & Military Experience | `CN-21`–`22`, `TDD-CN-11` | Translates military/pivot scope into plain-English civilian proof after an upfront OPSEC check. | `Verified` |
| **`UC-CN-12`** | **Job Candidate:** Extract Verified Proof from Project Artifacts | `CN-23`, `TDD-CN-12` | Extracts metric-backed bullets from raw project docs while preserving existing entry IDs. | `Verified` |
| **`UC-CN-13`** | **Job Candidate:** Layoff / RIF Rapid Evidence Salvage & Triage | `CN-24` | Rapidly captures verifiable wins, scrubs proprietary details, and sequences immediate job targets. | `Verified` |
| **`UC-ST-01`** | **Student Applicant:** Translate Academic & Project Work into Profile | `CN-01`–`02`, `TDD-ST-01` | Prepends impartiality reassurance and maps coursework/labs into structured capability proof. | `Verified` |
| **`UC-ST-02`** | **Student Applicant:** Convert Coursework & Club Roles into STAR Stories | `CN-02`, `TDD-ST-01` | Structures team conflict, debugging, and campus leadership into concrete behavioral stories. | `Verified` |
| **`UC-ST-03`** | **Student Applicant:** Benchmark Skills Against Entry-Level / Internship Bars | `CN-03`, `TDD-ST-01` | Calibrates internship and junior bars to prevent false-negative self-rejection on wish-list fluff. | `Verified` |
| **`UC-ST-04`** | **Student Applicant:** Identify Portfolio & Capstone Gap Projects | `CN-04`, `TDD-ST-01` | Scopes concrete domain-matched 2-week or semester builds to prove missing core skills. | `Verified` |
| **`UC-HM-01`** | **Hiring Manager:** Capture Team Operating Profile | `HP-01`, `HP-13`, `HP-18`, `HP-24`, `TDD-HP-27`–`28` | Captures reusable team norms via structured intake or plain-text frontline calibration cards. | `Verified` |
| **`UC-HM-02`** | **Hiring Manager:** Benchmark Role & Calibration Heat Map | `HP-02`, `HP-14` | Flags bloated "unicorn" postings and prompts hiring trade-offs before publishing requisitions. | `Verified` |
| **`UC-HM-03`** | **Hiring Manager:** Audit Role Evolution & Generate Ground-Truth JD | `PH-07`, `PH-17`, `TDD-PH-21` | Surfaces real scope drift against original job descriptions to build bottom-up role definitions. | `Verified` |
| **`UC-HM-04`** | **Hiring Manager:** Rank Shortlisted Candidates (Dual-Axis Matrix) | `HP-05`, `HP-15`, `HP-19`, `TDD-HP-28` | Ranks anonymized candidates on execution proof and team alignment using a decision-first layout. | `Verified` |
| **`UC-HM-05`** | **Hiring Manager:** Generate Role-Specific 4-Tier Interview Guide | `HP-06`, `HP-19` | Builds 45-minute structured interview guides anchored to `1–5` observable behavioral rubrics. | `Verified` |
| **`UC-HM-06`** | **Hiring Manager:** Run Live Panel Calibration Debrief | `HP-10`, `TDD-HP-30` | Synthesizes reconciled panel scorecards into a clear hiring signal backed by verified receipts. | `Verified` |
| **`UC-HM-07`** | **Hiring Manager:** Audit Team Skill Matrix & Bus-Factor Risks | `HP-03`, `HP-16`, `PH-13`–`16`, `TDD-PH-21`, `TDD-PH-25` | Masks team rosters (`Member 1–N`) and flags single-point-of-failure skills (`< 2` experts). | `Verified` |
| **`UC-HM-08`** | **Hiring Manager:** Synthesize Team Charter & Onboarding Matrix | `PH-04` | Combines anonymized team working styles (`Member 1–N`) into a shared collaboration charter. | `Verified` |
| **`UC-HM-09`** | **Hiring Manager:** Compile Calibrated JD & Screen Questions | `HP-03`, `HP-21`, `PH-14`, `PH-16`, `PH-20`, `TDD-HP-29`, `TDD-PH-25` | Compiles realistic job postings around Day-1 tasks and hands off cleanly to blind screening. | `Verified` |
| **`UC-HM-10`** | **Hiring Manager:** Generate Promotion & Re-Leveling Justification Packet | `PH-08` | Blocks unsupported promotion memos at zero receipts and pivots to an Evidence-to-Promotion Bridge. | `Verified` |
| **`UC-HM-11`** | **Hiring Manager:** Generate Post-Loop Hiring Summary & Offer Memo | `HP-12`, `HP-23` | Synthesizes panel consensus, verified proof, and 30-day ramp plans while blocking split-panel offers. | `Verified` |
| **`UC-HM-12`** | **Hiring Manager:** Audit External Employer Perception vs. Team Reality | `HP-12`, `HP-14` | Triangulates public review themes against real team norms (with offline `N/A` fallback) for candid Q&A. | `Verified` |
| **`UC-HM-13`** | **Hiring Manager:** Generate 30-60-90 Day Manager Onboarding Plan | `PH-01`–`02`, `TDD-PH-23` | Converts finalist rubric gaps into a structured 30-60-90 ramp-up and peer-mentor plan. | `Verified` |
| **`UC-HM-14`** | **Hiring Manager:** Generate Recruiter / Sourcer Intake Calibration Brief | `HP-02`, `HP-22` | Delivers a 1-page recruiter brief sharpening vague traits into observable tasks without legal framing. | `Verified` |
| **`UC-IP-01`** | **Interview Panelist:** Normalize Candidate Resumes for Blind Review | `HP-04`, `HP-07`, `HP-15`, `HP-24`, `TDD-HP-25`, `TDD-HP-29` | Redacts names, schools, grad years, and referrals (`Candidate A–Z`) with an offline lookup reminder. | `Verified` |
| **`UC-IP-02`** | **Interview Panelist:** Probe Depth & End-to-End Ownership (Tier 1) | `HP-06`, `HP-17` | Generates targeted execution probes verifying hands-on ownership behind top resume metrics. | `Verified` |
| **`UC-IP-03`** | **Interview Panelist:** Test Unverified Resume Keywords (Tier 2) | `HP-07`–`08`, `HP-17`, `TDD-HP-26` | Builds failure-mode diagnostic questions for unverified claims and caps unsupported scores at `2`. | `Verified` |
| **`UC-IP-04`** | **Interview Panelist:** Evaluate Role Gaps & Work-Style Fit (Tiers 3–4) | `HP-08`, `HP-20` | Pairs role-gap scenarios with `1–5` anchors and blocks gut-feel or contradictory-claim overrides. | `Verified` |
| **`UC-IP-05`** | **Interview Panelist:** Audit Panelist Scores for Bias & Anchor Drift | `HP-09`, `HP-23`, `TDD-HP-30` | Compares panelist `1–5` ratings side-by-side to isolate halo/horn outliers before debrief decisions. | `Verified` |
| **`UC-IP-06`** | **Interview Panelist:** Review Structured Candidate Evidence Summary | `HP-04`, `HP-20` | Presents standardized, blind-reviewed candidate evidence packets consistently across panelists. | `Verified` |
| **`UC-IP-07`** | **Interview Panelist:** Generate Structured Reference Check Guide | `HP-11`, `HP-23` | Converts borderline `1–5` interview scores and unverified claims into 3–4 targeted reference probes. | `Verified` |
| **`UC-IC-01`** | **Internal Employee:** Generate Team Onboarding & "How to Work With Me" Bio | `PH-03`, `PH-18`, `TDD-PH-26` | Collects collaboration preferences via structured intake to build a Day-1 team charter. | `Verified` |
| **`UC-IC-02`** | **Internal Employee:** Draft Performance Review & Promotion Packet | `PH-07`–`09`, `PH-19`, `TDD-PH-22` | Maps quantified outcomes against next-level rubrics and flags missing promotion proof early. | `Verified` |
| **`UC-IC-03`** | **Internal Employee:** Audit Role Evolution & Scope Drift | `PH-07` | Compares current responsibilities against the original hiring description to build a re-leveling case. | `Verified` |
| **`UC-IC-04`** | **Internal Employee:** Build Internal Individual Development Plan (IDP) | `PH-10`, `TDD-PH-26` | Converts rubric gaps into a 90-day stretch plan with formal manager calibration checkpoints. | `Verified` |
| **`UC-IC-05`** | **Internal Employee:** Prepare for Internal Mobility / Transfer Loops | `PH-13`, `PH-17`, `TDD-PH-21` | Exports anonymized (`Member 1–N`) capability slices and internal transfer narratives safely. | `Verified` |
| **`UC-IC-06`** | **Internal Employee:** Synthesize Peer / 360 Feedback into Career Proof | `PH-11`–`12`, `TDD-PH-24` | Scrubs personal/client names while preserving executive/manager authority tiers and blind spots. | `Verified` |
| **`UC-IC-07`** | **Internal Employee:** Generate New-Hire 30-60-90 Day Ramp-Up Roadmap | `PH-01`–`02`, `PH-18`, `TDD-PH-23` | Builds a self-directed first-90-day learning and quick-win roadmap from verified strengths. | `Verified` |
| **`UC-IC-08`** | **Internal Employee:** Compile Bi-Weekly / Monthly 1:1 Impact Digest | `PH-05`–`06`, `PH-19`, `TDD-PH-22`, `TDD-PH-24` | Turns raw work notes into a manager 1:1 digest and `<= 28-word` bullets via compact mutation cards. | `Verified` |

---

© 2026 Jeremiah Stacey. All rights reserved.
