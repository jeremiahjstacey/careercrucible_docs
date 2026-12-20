# Running CareerCrucible in Air-Gapped & Intranet Environments

> **In Plain English:** *"Air-gapped"* simply means running AI tools inside a locked-down corporate or government network with no outside internet access. Because **CareerCrucible** runs entirely on plain-text files, HR teams and employees can use it on internal company AI tools without sending sensitive career or applicant data to public cloud servers.

**CareerCrucible** is designed with **zero external dependencies**—no cloud APIs, no Python or Node package installs, no LaTeX compilers, and no third-party SaaS plugins. Every workflow runs natively on plain text and Markdown inside local models (such as Ollama, vLLM, or LM Studio) or restricted corporate intranet chat interfaces.

---

## Offline Workspace Setup (3-Step Local Pattern)

1. **Copy Core Guardrails + Active Track:** Place the base orchestrator guardrails and your active workflow track playbook (*Candidate Career Track*, *Hiring Panel Calibration Track*, *Post-Hire Growth Track*, *Team Capability Audit Track*, or *Zero-PII Market Benchmarking Track*) into an approved internal folder or enterprise workspace.
2. **Keep Profile Modules Local:** Store your *Structured Experience Profile*, *Behavioral Proof & STAR Module*, *Work-Style & Narratives Module*, and *Team Operating Profile* exclusively on approved internal drives—never on public cloud pasteboards.
3. **Disable Live Link Generation:** Instruct the local model to follow CareerCrucible's offline portability rule—outputting skill topic names, official documentation titles, and internal training subjects instead of external URLs.

---

## What Works Natively vs. Offline Adjustments

| Workflow | Offline / Intranet Behavior | Recommended Adjustment |
| :--- | :--- | :--- |
| **Resume Normalization, Fit Scoring & Tailoring** | **100% Native** | Self-contained in chat context; works identically offline. |
| **Hiring Panel Normalization & Calibration** | **100% Native** | Ideal for HR, operations, and engineering teams prohibited from sending candidate personal data to public cloud tools. |
| **Skill Gap & Upskilling Discovery** | **Works from model knowledge (no live link checks)** | Without internet access, offline models cannot verify live URLs. Ask the model to output **skill topics, official documentation names, or internal training subjects** rather than clickable links. |
| **`.docx` Document Export** | **Depends on chat environment** | If your intranet chat UI lacks a file-generation sandbox, instruct the model to output **clean Markdown** and convert locally via Word or Pandoc. |
| **Smaller Local Models (7B–14B parameters)** | **High reliability via modular inputs** | Provide **only** the specific plain-text profile sections needed for the active step rather than pasting everything at once to keep context windows lean. |
| **Active-Work Overlays & Incremental Edits** | **Compact `<= 100`-line Named Mutation Cards** | Isolate volatile active-role updates inside a small optional active-work overlay and apply incremental edits via compact `<= 100`-line Named Mutation Cards while preserving all existing entry IDs intact (saving full-file consolidations for clean sessions). |
| **Market Demand & Calibration Heat Map** | **Graceful `N/A` telemetry fallback** | Live market supply and compensation percentiles default cleanly to `N/A` (never invented offline), while structural **Unrealistic Job Posting** friction still evaluates requirement density from pasted job descriptions. |

---

## Dual-Profile Pattern for Restricted Environments
If you work on proprietary, regulated, or classified programs:
1. **Internal Plain-Text Profile:** Maintain a private *Structured Experience Profile* on your approved intranet AI with full project context to generate internal promotion packets, transfer applications, and team onboarding charters.
2. **Sanitized External Profile:** Maintain a separate public-safe profile with generalized metrics and industry-standard terminology for external job applications.

---

© 2026 Jeremiah Stacey. All rights reserved.

<!--
Copyright (c) 2026 Jeremiah Stacey. All rights reserved.
This repository has no open-source license. You may view and fork this repository
on GitHub under GitHub's Terms of Service, but you may not copy, modify,
distribute, or use this content without explicit written permission.
See: https://github.com
-->
