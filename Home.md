<a name="top"></a>
# Home

> **Summary:** Central reference for the unified CI/CD system used across LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph LR;
A["Repo Event (PR / Push / Tag)"] --> B[Reusable Workflow];
B --> C["Dispatcher (PowerShell)"];
C --> D["G-CLI"];
D --> E["LabVIEW Headless Run VIs / Build / Test"];
E --> F["Artifacts PPL x86/x64, Test Results"];
F --> G["VIPM Package Merged x86/x64"];
G --> H["Draft/Published Release"];
```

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

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Home|Home]] • [[Concepts & Architecture|Next: Concepts & Architecture →]]
