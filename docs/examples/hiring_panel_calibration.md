# Walkthrough: Tech Lead & Engineering Hiring Loop

**Role:** Engineering Manager / Hiring Panel  
**Target Opening:** Senior Platform Engineer (Mid-Sized SaaS Team)  
**Demonstrated Capabilities:** Team Operating Profile intake, blind resume normalization, buzzword vs. proof separation, 4-tier gap-targeted interview rubrics, and external perception calibration.

---

## 1. The Starting Input (Team Reality + 3 Competing Resumes)

Instead of kicking off interviews with a generic job description and "gut-feel" resume screening, the Engineering Manager first answers 6 quick questions about how the squad actually works—and feeds three incoming resumes into **CareerCrucible** in **Blind Review Mode**:

> **Team Operating Reality (Captured Before Screening):**
> * **Environment:** 8-person platform squad owning CI/CD, Kubernetes clusters, and internal developer tooling.
> * **Collaboration Norm:** High autonomy; engineers write short design RFCs before major infrastructure changes and rotate on-call support.
> * **Biggest Need:** Someone who has actually hardened production deployment pipelines and can mentor mid-level engineers—not just an architect who draws diagrams without shipping.

---

## 2. Step 1: Blind Resume Normalization (Separating Proof from Buzzwords)

CareerCrucible strips all candidate names, locations, graduation years, and profile links, then splits every resume into **Verified Metrics** vs. **Unverified Claims**:

| Blind ID | Background Summary | Verified Metrics (Proven Evidence) | Unverified Claims (Buzzwords / Gaps) |
| :--- | :--- | :--- | :--- |
| **Candidate #201** *(The Pragmatic Builder)* | • Senior DevOps Engineer (5 yrs)<br>• Systems Engineer (3 yrs) | • Cut deployment lead time from **3 days to 25 minutes** across 14 microservices.<br>• Built automated container vulnerability scanning blocking **100%** of critical CVEs before production.<br>• Mentored **4 junior engineers** through on-call onboarding. | • Limited multi-region Kubernetes failover proof (single-region cluster experience only). |
| **Candidate #202** *(The Buzzword Artist)* | • Cloud Solutions Architect (4 yrs)<br>• Platform Consultant (3 yrs) | • Supported cloud migration workshops for enterprise clients. | • *"Spearheaded global Kubernetes & Terraform transformation"* (no cluster scale, team size, or before/after metric).<br>• *"Expert in DevSecOps, GitOps, and Chaos Engineering"* (zero concrete incidents or pipelines cited). |
| **Candidate #203** *(The Enterprise Specialist)* | • Staff Infrastructure Engineer (6 yrs) | • Managed **200+ node** multi-region Kubernetes clusters with **99.99% uptime**.<br>• Authored reusable Terraform modules adopted by **12 product teams**. | • Worked inside a rigid, ticket-driven enterprise where a separate security team handled compliance and product teams never interacted directly with platform engineers. |

---

## 3. Step 2: Dual-Axis Candidate Ranking Matrix

Rather than ranking candidates solely on keyword density, CareerCrucible scores every applicant across two independent axes—**Technical Proof** and **Team Operating Fit**:

| Rank & Blind ID | Technical Proof | Team Operating Fit | Panel Recommendation |
| :--- | :---: | :---: | :--- |
| **#1 — Candidate #201** *(Pragmatic Builder)* | **86%** | **92%** | **Advance to Final Panel — Probe Multi-Region Scale** *(Strongest overall match: proven CI/CD speedups, security gates, and active mentoring align directly with squad norms).* |
| **#2 — Candidate #203** *(Enterprise Specialist)* | **91%** | **68%** | **Advance to Panel — Probe Autonomy & Cross-Team Collaboration** *(Highest raw Kubernetes scale, but requires probing whether they can thrive in a fast-moving, non-ticketed 8-person squad).* |
| **#3 — Candidate #202** *(Buzzword Artist)* | **41%** | **55%** | **Do Not Advance** *(Fails Evidence-Over-Keywords standard; nearly all flagship claims lack measurable outcomes).* |

---

## 4. Step 3: 4-Tier Calibrated Interview Guide & `1–5` Rubric

CareerCrucible generates a structured 45-minute interview guide so every panelist probes specific evidence gaps rather than asking random trivia:

* **Tier 1 — Depth & Ownership Probe (Candidate #201):** *"Walk us through how you cut deployment lead time from 3 days to 25 minutes—what broke during the rollout, and how did you get product teams to trust automated gates?"*
* **Tier 2 — Unverified / Scale Gap Probe (Candidate #201):** *"Your production clusters have been single-region so far. How would you design state synchronization and failover if we expanded to active-active multi-region next year?"*
* **Tier 3 — Team Operating Fit Probe (Candidate #203):** *"In our 8-person squad, developers ping us directly in chat and co-author RFCs rather than filing formal tickets. Tell us about a time you adapted when structured handoffs weren't available."*
* **Calibrated `1–5` Scoring Anchors (Shared Across All Panelists):**
  * **`1` (Red Flag):** Relies on vague buzzwords (*"we used best practices"*) or blames other teams for bottlenecks.
  * **`3` (Solid Practitioner):** Explains concrete implementation steps and trade-offs clearly.
  * **`5` (Strong Multiplier):** Demonstrates end-to-end ownership, quantifies operational impact, and shows how they raised the bar for surrounding teammates.

---

## 5. Step 4: External Perception vs. Local Team Reality Check

Before live interviews begin, the manager runs a quick **Perception Calibration Brief** comparing public Glassdoor reviews against their actual squad norms:
* **Public Review Theme:** Former employees noted slow release approvals in the company's legacy enterprise division.
* **Local Team Reality:** The Platform squad operates on modern trunk-based deployments (`<30 min` cycle time), though cross-team RFC sign-offs still take 2–3 days.
* **Panel Prep:** Interviewers are equipped with a candid, non-defensive answer explaining where legacy bureaucracy still exists versus how the Platform team ships daily—building immediate trust with senior candidates.

---

© 2026 Jeremiah Stacey. All rights reserved.
