<a id="top"></a>

> **Summary** — Single dispatcher + reusable workflows replace per‑repo scripts, ensuring consistent gates, builds, packaging and releases. **✅ Stable**

# Concepts & Architecture

## Architecture at a Glance
<details><summary>📐 Show architecture</summary>

```mermaid
graph LR;
 subgraph Projects ["Project Repositories"];
 IE["''Icon Editor''"] --- AF["''Actor Framework''"] --- NX["''Next Toolkit''"];
 end;
 Projects -- RF["''Reusable GitHub Workflows''"];
 RF -- DISP["''Dispatcher ('PowerShell')''"];
 DISP -- GCLI["''G-CLI''"];
 GCLI -- LV["''LabVIEW Headless''"];
 subgraph Pipeline ["Pipeline Stages"];
 LV -- UT["''Unit Tests''"];
 UT -- BL["''Build PPL ('x86/x64')''"];
 BL -- PKG["''VIPM Package ('merged')''"];
 PKG -- REL["''GitHub Release / Artifacts''"];
 end;
```
</details>

### Why Centralize?
| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes everywhere | Fix once, benefit everywhere |
| Consistency | Drift between repos | Uniform gates, artifacts, releases |
| Onboarding | Varies wildly | Learn once, apply broadly |
| Community | Hard to replicate | Transparent & reproducible

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Home|← Previous: Home]] • [[Home|Home]] • [[Toolchain & Runner Model|Next: Toolchain & Runner Model →]]
