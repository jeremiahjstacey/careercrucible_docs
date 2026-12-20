<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# Walkthrough: Tech Lead & Engineering Hiring Loop

**Role:** Engineering Manager / Hiring Panel  
**Target Opening:** Senior Platform Engineer (Mid-Sized SaaS Team)  
**Demonstrated Capabilities:** Team Operating Profile intake, blind resume normalization, buzzword vs. proof separation, decision-first candidate ranking, calibrated gap-targeted interview rubrics, and external perception calibration.

---

## 1. The Starting Input (Team Reality + 3 Competing Resumes)

Instead of kicking off interviews with a generic job description and "gut-feel" resume screening, the Engineering Manager first shares their squad's real day-to-day operating norms (using **Paste What You Have** or 6 quick questions)—and feeds three incoming resumes into **CareerCrucible** in **Blind Review Mode**:

> **Team Operating Reality (Captured Before Screening):**
> * **Environment:** 8-person platform squad owning CI/CD, Kubernetes clusters, and internal developer tooling.
> * **Collaboration Norm:** High autonomy; engineers write short design RFCs before major infrastructure changes and rotate on-call support.
> * **Biggest Need:** Someone who has actually hardened production deployment pipelines and can mentor mid-level engineers—not just an architect who draws diagrams without shipping.

---

## 2. Step 1: Blind Resume Normalization (Separating Proof from Buzzwords)

CareerCrucible strips all candidate names, locations, graduation years, and profile links, then splits every resume into **Verified Metrics** vs. **Unverified Claims**:

| Blind ID | Background Summary | Verified Metrics (Proven Evidence) | Unverified Claims (Buzzwords / Gaps) |
| :--- | :--- | :--- | :--- |
| **Candidate A** *(The Pragmatic Builder)* | • Senior DevOps Engineer (5 yrs)<br>• Systems Engineer (3 yrs) | • Cut deployment lead time from **3 days to 25 minutes** across 14 microservices.<br>• Built automated container vulnerability scanning blocking **100%** of critical CVEs before production.<br>• Mentored **4 junior engineers** through on-call onboarding. | • Limited multi-region Kubernetes failover proof (single-region cluster experience only). |
| **Candidate B** *(The Buzzword Artist)* | • Cloud Solutions Architect (4 yrs)<br>• Platform Consultant (3 yrs) | • Supported cloud migration workshops for enterprise clients. | • *"Spearheaded global Kubernetes & Terraform transformation"* (no cluster scale, team size, or before/after metric).<br>• *"Expert in DevSecOps, GitOps, and Chaos Engineering"* (zero concrete incidents or pipelines cited). |
| **Candidate C** *(The Enterprise Specialist)* | • Staff Infrastructure Engineer (6 yrs) | • Managed **200+ node** multi-region Kubernetes clusters with **99.99% uptime**.<br>• Authored reusable Terraform modules adopted by **12 product teams**. | • Worked inside a rigid, ticket-driven enterprise where a separate security team handled compliance and product teams never interacted directly with platform engineers. |

---

## 3. Step 2: Decision-First Dual-Axis Candidate Ranking

Rather than ranking candidates solely on keyword density, CareerCrucible evaluates every applicant across two independent axes—**Skill Execution Fit** and **Operating-Style Fit**—leading with what the panel needs to weigh before advancing:

### **What to Weigh Before Advancing**
* **Candidate A (`Skill Execution Fit: ~86%` | `Operating-Style Fit: ~92%`):** *5 of 6 Day-1 must-haves verified; 1 multi-region scale gap to probe. 4 of 4 squad norms aligned.* — Strongest overall match; proven CI/CD speedups, automated security gates, and active mentoring align directly with squad norms.
* **Candidate C (`Skill Execution Fit: ~91%` | `Operating-Style Fit: ~68%`):** *6 of 6 Day-1 must-haves verified; 2 operating-style gaps around ticketless collaboration and direct security ownership.* — Highest raw Kubernetes scale, requiring targeted behavioral probes to verify adaptability inside a fast-moving 8-person squad.
* **Candidate B (`Skill Execution Fit: ~41%` | `Operating-Style Fit: ~55%`):** *1 of 6 Day-1 must-haves verified; 5 unquantified buzzword claims.* — Fails the Evidence-Over-Keywords standard; flagship claims lack measurable production outcomes.

| Rank & Blind ID | Skill Execution Fit | Operating-Style Fit | Panel Calibration Signal |
| :--- | :---: | :---: | :--- |
| **#1 — Candidate A** *(Pragmatic Builder)* | **~86%** | **~92%** | **Advance to Final Panel** *(Probe multi-region failover design)* |
| **#2 — Candidate C** *(Enterprise Specialist)* | **~91%** | **~68%** | **Advance to Panel** *(Probe ticketless autonomy & cross-team RFC norms)* |
| **#3 — Candidate B** *(Buzzword Artist)* | **~41%** | **~55%** | **Hold / Do Not Advance** *(Lacks verified production metrics)* |

---

## 4. Step 3: Calibrated Interview Guide & `1–5` Rubric

CareerCrucible generates a structured 45-minute interview guide so every panelist probes specific evidence gaps rather than asking random trivia:

* **Depth & Ownership Probe (Candidate A):** *"Walk us through how you cut deployment lead time from 3 days to 25 minutes—what broke during the rollout, and how did you get product teams to trust automated gates?"*
* **Unverified / Scale Gap Probe (Candidate A):** *"Your production clusters have been single-region so far. How would you design state synchronization and failover if we expanded to active-active multi-region next year?"*
  * **Listen For (Quick Verification Checklist):**
    * [ ] **Data Consistency & Replication Lag:** Explains how stateful databases/queues replicate across regions and what happens during split-brain or network partitions.
    * [ ] **Traffic Routing & Health Checks:** Describes DNS/load-balancer failover triggers without relying on manual engineer intervention.
    * [ ] **Blast-Radius Containment:** Identifies rollback or circuit-breaker guardrails so a bad deploy doesn't cascade across both regions simultaneously.
* **Operating-Style Fit Probe (Candidate C):** *"In our 8-person squad, developers ping us directly in chat and co-author RFCs rather than filing formal tickets. Tell us about a time you adapted when structured handoffs weren't available."*
* **Calibrated `1–5` Scoring Anchors (Shared Across All Panelists):**
  * **`1` (Red Flag):** Relies on vague buzzwords (*"we used best practices"*) or blames other teams for bottlenecks.
  * **`3` (Solid Practitioner):** Explains concrete implementation steps and trade-offs clearly.
  * **`5` (Strong Multiplier):** Demonstrates end-to-end ownership, quantifies operational impact, and shows how they raised the bar for surrounding teammates.

---

## 5. Step 4: External Perception vs. Local Team Reality Check

Before live interviews begin, the manager runs a quick **Perception Calibration Brief** comparing public Glassdoor reviews against their actual squad norms:
* **Workplace Sentiment:** **Neutral** *(Employees praise engineering autonomy and peer quality, while noting slow release approvals in legacy enterprise divisions.)*
* **Local Team Reality:** The Platform squad operates on modern trunk-based deployments (`<30 min` cycle time), though cross-team RFC sign-offs still take 2–3 days.
* **Panel Prep:** Interviewers are equipped with a candid, non-defensive answer explaining where legacy bureaucracy still exists versus how the Platform team ships daily—building immediate trust with senior candidates.

---

© 2026 Jeremiah Stacey. All rights reserved.
