# Home
<a id="top"></a>

> **Summary:** NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
flowchart LR
  A[Repo Event (PR/Push/Tag)] --> B[Reusable Workflow]
  B --> C[Dispatcher (PowerShell)]
  C --> D[G-CLI]
  D --> E[LabVIEW Headless]
  E --> F[Artifacts (PPL, Tests)]
  F --> G[VIPM Package]
  G --> H[Draft Release / Assets]
```
![Overview Flow (PNG)](sandbox:/mnt/data/fig-overview.png)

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

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Home|Home]] • [[Concepts & Architecture|Next: Concepts & Architecture →]]
