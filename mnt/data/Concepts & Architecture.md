# Concepts & Architecture
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)