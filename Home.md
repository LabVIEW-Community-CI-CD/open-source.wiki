<a id="top"></a>

> **Summary** — Centralized, reusable CI/CD actions for LabVIEW projects (tests → build → package → release), with deterministic runners and LVAddons‑aware packaging. **✅ Stable**

# Open Source LabVIEW Actions — Reference Wiki

This wiki is the technical, white‑paper style reference for the unified CI/CD toolkit for LabVIEW open source projects.

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP|Quality Gates: Development Mode & “Missing‑In‑Project” (MIP)]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework|Case Studies: Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

## Visual Overview
<details><summary>📈 Show diagram</summary>

```mermaid
flowchart LR
    A[Repo Event<br/>(PR / Push / Tag)] --> B[Reusable Workflow]
    B --> C[Dispatcher<br/>(PowerShell)]
    C --> D[G-CLI]
    D --> E[LabVIEW Headless<br/>Run VIs / Build / Test]
    E --> F[Artifacts<br/>PPL x86/x64, Test Results]
    F --> G[VIPM Package<br/>Merged x86/x64]
    G --> H[Draft/Published Release]
```
</details>

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Home|Home]] • [[Concepts & Architecture|Next: Concepts & Architecture →]]
