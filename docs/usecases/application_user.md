# Actor: Application User *(Session & Setup Role)*

* **Related Guides:** [`docs/market-benchmarking.md`](../market-benchmarking.md), [`docs/air-gapped-deployments.md`](../air-gapped-deployments.md)
* **Role Scope:** Any user starting a CareerCrucible session, selecting an active workflow track, building or customizing plain-text career or team profiles, and enforcing privacy or formatting rules across workflows.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Slate Gray (`#edf2f7`) = Session Setup & Guardrail Step
> * **Status Borders:** **Solid Border** = Available | **Dashed Border** (`5 5`) = In Progress | **Dotted Border** (`2 4`) = Planned

```mermaid
flowchart TD
    AU(["Application User"])

    subgraph SG_Entry["1. Session Entry"]
        direction TB
        UC01["UC-AU-01: Initialize Session & Select Track"]
        UC02["UC-AU-02: Bootstrap Baseline Plain-Text Profile"]
    end

    subgraph SG_Runtime["2. Session Rules & Guardrails"]
        direction TB
        UC03["UC-AU-03: Layer Custom Preferences & Target Context"]
        UC04["UC-AU-04: Resolve Formatting & Rule Conflicts"]
        UC05["UC-AU-05: Enforce Zero-PII / Offline Execution"]
    end

    subgraph SG_Exit["3. Persistence"]
        direction TB
        UC06["UC-AU-06: Export & Save Session Updates"]
    end

    AU --> UC01 --> UC02 --> UC03
    UC03 --> UC04 --> UC06
    UC03 --> UC05 --> UC06

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef availableNode fill:#edf2f7,stroke:#4a5568,stroke-width:2.5px,color:#1a202c
    classDef inProgressNode fill:#edf2f7,stroke:#4a5568,stroke-width:2px,stroke-dasharray: 5 5,color:#1a202c
    classDef plannedNode fill:#edf2f7,stroke:#4a5568,stroke-width:2px,stroke-dasharray: 2 4,color:#1a202c
    classDef groupBox fill:#f7fafc,stroke:#cbd5e0,stroke-width:2px,color:#2d3748

    class AU actorNode
    class UC03,UC04,UC05,UC06 availableNode
    class UC01,UC02 inProgressNode
    class SG_Entry,SG_Runtime,SG_Exit groupBox
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Roadmap Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-AU-01** | **Initialize Session & Select Track:** Starts a session and declares their active workflow (`Candidate`, `Hiring Panel`, or `Post-Hire Growth`). | Routes the AI assistant into the exact workflow rules and guardrails needed without manual setup. | `In Progress` | Streamlining interactive track selection at session start. |
| **UC-AU-02** | **Bootstrap Baseline Plain-Text Profile:** Provides raw career notes, an existing resume, or a rough job description to populate starter plain-text templates. | Eliminates blank-page friction and formatting headaches while organizing career or team facts cleanly. | `In Progress` | Candidate intake prompts are live; unifying team-profile starter prompts. |
| **UC-AU-03** | **Layer Custom Preferences & Target Context:** Combines base plain-text profiles with custom formatting preferences or target job descriptions. | Customizes tone, formatting, and targeting rules per session without overwriting core source-of-truth files. | `Available` | — |
| **UC-AU-04** | **Resolve Formatting & Rule Conflicts:** Reviews and approves or rejects conflict alerts when custom preferences collide with baseline rules (such as page limits, bullet word caps, or job-title accuracy). | Prevents silent AI rule-breaking and preserves full human control over hard guardrails before generating documents. | `Available` | — |
| **UC-AU-05** | **Enforce Zero-PII / Offline Execution:** Strips personally identifiable information or runs workflows inside a local/offline AI model (`Ollama`, `LM Studio`, `vLLM`). | Enables sensitive HR, compensation, or market analysis without exposing private data to external cloud services. | `Available` | — |
| **UC-AU-06** | **Export & Save Session Updates:** Saves updated preferences, handoff notes, or newly logged accomplishments back into plain-text files at session end. | Maintains continuity across separate AI chat sessions so progress and context are never lost. | `Available` | — |

---

© 2026 Jeremiah Stacey. All rights reserved.
