# Concepts & Architecture
<a id="top"></a>

> **Summary:** Architecture of the unified pipeline: reusable workflows, dispatcher → G‑CLI → headless LabVIEW, and stage orchestration.

**Status:** ✅ Stable

## Architecture at a Glance

```mermaid
flowchart TB
 subgraph Projects [Project Repositories]
 IE[Icon Editor] --- AF[Actor Framework] --- NX[Next Toolkit]
 end
 Projects --> RF[Reusable GitHub Workflows]
 RF --> DISP[Dispatcher (PowerShell)]
 DISP --> GCLI[G‑CLI]
 GCLI --> LV[LabVIEW Headless]
 subgraph Pipeline [Pipeline Stages]
 LV --> UT[Unit Tests]
 UT --> BL[Build PPL (x86/x64)]
 BL --> PKG[VIPM Package (merged)]
 PKG --> REL[GitHub Release / Artifacts]
 end
```

<details><summary> Why Centralize? (Comparison) </summary>

| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes across repos | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform stages & artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent and reproducible |

</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Figures & Architecture Diagrams]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Home|← Previous: Home]] • [[Home|Home]] • [[Toolchain & Runner Model|Next: Toolchain & Runner Model →]]
