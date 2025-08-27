# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_

[↑ Back to top](#top)
