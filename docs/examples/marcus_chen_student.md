# Case Study: Early-Career / Student Applicant Walkthrough

**Track:** Candidate Track (`Student / Entry-Level Entry Bridge`)  
**Profile:** Marcus Chen — Graduating Computer Science Senior  
**Target Role:** Junior Software Engineer / Associate Backend Developer  
**Core Challenge:** Translating academic labs, a senior capstone project, and student-club leadership into verified capability proof without full-time corporate work history or inflated claims.

---

## 1. The Messy Starting Input

Marcus had no full-time industry internships and handed CareerCrucible a typical college resume filled with coursework lists and vague bullet points:

> **Marcus Chen**  
> **Education:** B.S. in Computer Science (Expected May 2026)  
> **Skills:** Python, Java, C++, SQL, Docker, Kubernetes, AWS, React, Machine Learning, Git, Agile  
> **Projects & Experience:**  
> * **Senior Capstone Project — Campus Ride-Share App:** Worked on a team of 4 to build a ride-sharing app for students using Python, Flask, and PostgreSQL. Deployed it to the cloud and presented it to faculty.  
> * **Teaching Assistant — Intro to Data Structures:** Graded homework and held office hours for 60 students.  
> * **Vice President — University Coding Club:** Organized weekly workshops and helped run our annual hackathon.  
> * **Part-Time Barista — Campus Coffee:** Worked 15 hours a week while taking a full course load.

---

## 2. How CareerCrucible Audited & Translated the Input

Instead of letting an AI pad his resume with buzzwords or invent enterprise scale, CareerCrucible applied its **Student Translation & Evidence-Over-Keywords** guardrails:

1. **Separated Real Project Proof from Lecture-Only Keywords:**
   * **Verified Core Skills (Project-Proven):** `Python`, `Flask`, `PostgreSQL`, `SQL`, and `Git` were backed by multi-week implementation in his capstone project and TA duties.
   * **Coursework-Level Skills (Academic / Lab-Proven):** `Java` and `C++` were supported by data structures coursework and TA grading.
   * **Flagged & Removed from Resume (Lecture-Only Exposure):** `Kubernetes`, `AWS`, and `Machine Learning` appeared in his skills header with zero backing projects or labs—preventing him from getting tripped up in technical interviews.
2. **Enforced 1-Page Early-Career Layout & Title Integrity:**
   * Kept his resume strictly to **1 page**, placed **Education** above projects/experience, and represented his capstone and club leadership honestly without calling them full-time engineering jobs.
3. **Extracted Behavioral STAR Proof from Non-Corporate Roles:**
   * Turned his TA debugging office hours and hackathon logistics into concrete behavioral stories covering communication, mentoring, and deadline ownership.

---

## 3. Dual-Axis Fit Check & Actionable Gap Roadmap

When scored against an **Associate Backend Developer** job description requiring REST APIs, relational databases, unit testing, and basic CI/CD pipelines:

* **Technical / Domain Fit:** **74%** *(Strong Python/Flask REST API and PostgreSQL capstone proof; missing automated unit tests and CI/CD pipeline experience).*
* **Work-Style / Cultural Alignment:** **86%** *(Proven peer mentoring as a TA, team collaboration on a 4-person capstone, and strong time management balancing work and school).*
* **Composite Match Rating:** **78% — Competitive Entry-Level Candidate (With 1 High-Leverage Portfolio Fix)**

### 2-Week Capstone Proof Plan (Closing the CI/CD & Testing Gap)
Instead of telling Marcus to passively watch tutorials, CareerCrucible scoped a concrete weekend/2-week build artifact on his existing capstone repo:
* Add a `pytest` unit and integration test suite covering his Flask API endpoints.
* Configure a free GitHub Actions workflow to run tests automatically on every pull request—turning `CI/CD` and `Automated Testing` from missing keywords into verifiable proof.

---

## 4. Resulting Tailored Resume Excerpt

> **EDUCATION**  
> **Bachelor of Science in Computer Science** | Expected May 2026  
>
> **TECHNICAL SKILLS**  
> **Core:** Python, SQL (PostgreSQL), REST APIs (Flask), Git, Automated Testing (pytest)  
> **Familiar:** Java, C++, Docker, Linux  
>
> **TECHNICAL PROJECTS & LEADERSHIP**  
> **Backend Developer — Campus Ride-Share Capstone Project**  
> * Engineered RESTful API endpoints and PostgreSQL schemas in Python/Flask for a 4-student ride-matching web application supporting real-time trip scheduling.  
> * Built automated `pytest` integration tests and a GitHub Actions CI workflow to validate pull requests and prevent database regression bugs.  
>
> **Teaching Assistant — Data Structures & Algorithms**  
> * Mentored 60+ undergraduate students during weekly office hours, debugging Java and C++ pointer, recursion, and algorithm complexity issues.  
>
> **Vice President — University Coding Club**  
> * Coordinated weekly technical workshops and logistics for an annual student hackathon, collaborating with student leads to keep event schedules on track.

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
