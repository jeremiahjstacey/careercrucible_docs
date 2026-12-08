<div align="right"><small>© 2026 Jeremiah Stacey. All rights reserved.</small></div>

# CareerCrucible System Foundation & Entry-Level Architecture

## Overview

Before any specific workflow runs—whether a job search, a hiring panel, or a post-hire promotion packet—every user passes through **CareerCrucible’s System Foundation (`UC-AU-01`–`06`)** to set up their plain-text profile, layer personal preferences, and enforce privacy or offline guardrails.

For early-career applicants without traditional full-time work history, the **Student / Entry-Level Entry Track (`UC-ST-01`–`04`)** acts as a bridge that translates coursework, labs, hackathons, and club leadership into verified, structured proof before entering the standard Candidate Workflow (`UC-CN-02`–`11`).

---

## Roadmap Status Legend

| Roadmap Status | Border Style | Meaning |
| :--- | :---: | :--- |
| **Available** | **Solid thick border** (`2.5px`) | Prompt workflow and template rules are ready to use today. |
| **In Progress** | **Dashed border** (`5 5`) | Core templates exist; dedicated step-by-step prompts are being refined. |
| **Planned** | **Dotted border** (`2 4`) | Planned workflow identified to close end-to-end gaps; not yet built. |

---

## System Foundation & Student Entry Diagram

```mermaid
flowchart TD
    %% ==========================================
    %% SYSTEM FOUNDATION & ORCHESTRATION LAYER
    %% ==========================================
    subgraph Foundation ["1. System Foundation & Guardrails (Application User)"]
        AU_Start(["Application User"])
        UC_AU_01["UC-AU-01: Start Session & Select Track"]
        UC_AU_02["UC-AU-02: Set Up Starter Plain-Text Templates"]
        UC_AU_03["UC-AU-03: Layer Custom Preferences & Target Roles"]
        UC_AU_04["UC-AU-04: Flag & Resolve Rule Conflicts"]
        UC_AU_05["UC-AU-05: Enforce Privacy / Offline Mode"]
        UC_AU_06["UC-AU-06: Save & Export Session Progress"]

        AU_Start --> UC_AU_01 --> UC_AU_02 --> UC_AU_03
        UC_AU_03 --> UC_AU_04
        UC_AU_03 --> UC_AU_05
    end

    %% ==========================================
    %% SHARED PLAIN-TEXT STATE LAYER
    %% ==========================================
    subgraph PlainTextCore ["2. Plain-Text Source of Truth"]
        PlainText_Files["Core Skills & History<br/>Leadership & STAR Stories<br/>Work Style & Personal Bio<br/>Team Operating Profile"]
    end

    %% ==========================================
    %% STUDENT / ENTRY-LEVEL TRANSLATION TRACK
    %% ==========================================
    subgraph StudentTrack ["3. Student / Entry-Level Translation Track"]
        ST_Start(["Student / Bootcamp Grad"])
        UC_ST_01["UC-ST-01: Translate School & Project Work into Proof"]
        UC_ST_02["UC-ST-02: Convert Coursework & Club Roles into STAR Stories"]
        UC_ST_03["UC-ST-03: Benchmark Skills Against Entry-Level Bars"]
        UC_ST_04["UC-ST-04: Scope Portfolio & Capstone Gap Projects"]

        ST_Start --> UC_ST_01 --> UC_ST_02 --> UC_ST_03
        UC_ST_03 -->|"Portfolio Gaps Found"| UC_ST_04
    end

    %% ==========================================
    %% DOMAIN WORKFLOW HANDOFFS
    %% ==========================================
    subgraph DomainHandoffs ["4. Downstream Workflows"]
        DH_Cand["Candidate Workflow<br/>(UC-CN-02 to UC-CN-11)"]
        DH_Hire["Employer Hiring Workflow<br/>(UC-HM-01 to UC-HM-12 & UC-IP-01 to 06)"]
        DH_Post["Post-Hire Growth Loop<br/>(UC-IC-01 to UC-IC-07 & UC-HM-03/07/08)"]
    end

    %% ==========================================
    %% CROSS-LAYER CONNECTIONS
    %% ==========================================
    UC_AU_02 <--> PlainText_Files
    UC_AU_04 --> DomainHandoffs
    UC_AU_05 --> DomainHandoffs
    DomainHandoffs -. "Updated Notes" .-> UC_AU_06
    UC_AU_06 --> PlainText_Files

    UC_ST_01 & UC_ST_02 --> PlainText_Files
    UC_ST_03 -->|"Ready to Apply"| DH_Cand
    UC_ST_04 --> DH_Cand

    %% ==========================================
    %% STYLING DEFINITIONS
    %% ==========================================
    classDef auAvailable fill:#edf2f7,stroke:#2d3748,stroke-width:2.5px,color:#1a202c
    classDef auInProgress fill:#edf2f7,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#1a202c
    classDef auPlanned fill:#edf2f7,stroke:#c53030,stroke-width:2px,stroke-dasharray: 2 4,color:#1a202c
    
    classDef stAvailable fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef stInProgress fill:#e8f1fb,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#1a365d
    
    classDef plaintextNode fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef handoffNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532
    classDef terminalNode fill:#ffffff,stroke:#718096,stroke-width:2px,color:#2d3748

    classDef auGroup fill:#f7fafc,stroke:#cbd5e0,stroke-width:2px,color:#2d3748
    classDef stGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0
    classDef plaintextGroup fill:#fffff0,stroke:#f6e05e,stroke-width:2px,color:#744210
    classDef handoffGroup fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a

    class UC_AU_03,UC_AU_04,UC_AU_05,UC_AU_06 auAvailable
    class UC_AU_01,UC_AU_02 auInProgress
    
    class UC_ST_01,UC_ST_02,UC_ST_03 stAvailable
    class UC_ST_04 stInProgress
    
    class PlainText_Files plaintextNode
    class DH_Cand,DH_Hire,DH_Post handoffNode
    class AU_Start,ST_Start terminalNode

    class Foundation auGroup
    class StudentTrack stGroup
    class PlainTextCore plaintextGroup
    class DomainHandoffs handoffGroup
```

---

## How the Foundation & Entry Layers Anchor the Ecosystem

* **Persistent Memory Across AI Chats (`UC-AU-02` ↔ `UC-AU-06`):** Because standard AI chat windows reset between sessions, CareerCrucible uses simple plain-text templates as a permanent memory bank—organizing raw notes at the start and saving updated wins or preferences when you wrap up.
* **Guardrails Before Generation (`UC-AU-04` & `UC-AU-05`):** Before any resume, benchmark, or interview guide is created, the system flags conflicting instructions for human approval (protecting page limits, bullet lengths, and job-title accuracy) and supports stripping personal details or running offline for sensitive HR or market research.
* **Evidence Translation Without Exaggeration (`UC-ST-01`–`04`):** Instead of forcing students into corporate resume molds, the entry-level track translates academic labs, open-source work, and capstone builds into the exact same structured proof templates used by experienced professionals—unlocking the full Candidate Workflow (`UC-CN-02`–`11`).

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
