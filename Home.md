# Open Source LabVIEW Actions — Reference Manual

> 🚀 **Start here:** New to this toolkit? Read [[Action YAML Snippets]] and [[Maintainer Print Checklists]], then try [[Local Parity How-To]] to run the dispatcher locally.
<a name="top"></a>
> **Summary:** Entry point to the unified, reusable CI/CD toolkit for LabVIEW open‑source projects—what it is, why it exists, and how the pieces fit together.  
> **Status:** ✅ Stable

## Visual Overview

```mermaid
graph LR;
  A["'Repo Event (PR/Push/Tag)'"]; --> B["'Reusable Workflow'"];;
  B --> C["'Dispatcher PowerShell'"];;
  C --> D["'G CLI'"];;
  D --> E["'LabVIEW Headless'"];;
  E --> F["'Artifacts (PPL and Tests)'"];;
  F --> G["'VIPM Package'"];;
  G --> H["'Draft Release and Assets'"];;
```

```mermaid
graph LR;
    A["'Repo Event (PR / Push / Tag)'"]; --> B["'Reusable Workflow'"];;
    B --> C["'Dispatcher (Invoke-OSAction.ps1)'"];;
    C --> D["'G-CLI'"];;
    D --> E["'LabVIEW Headless Run VIs / Build / Test'"];;
    E --> F["'Artifacts PPL x86/x64, Test Results'"];;
    F --> G["'VIPM Package Merged x86/x64'"];;
    G --> H["'Draft Release / Assets'"];;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>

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

## See also

**Appendix**

- [[Open-Source-LabVIEW-Actions_Wiki_Consolidated_v4|Consolidated (V4) — Single Page]]


- [[Concepts & Architecture]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]

[↑ Back to Top](#top)