# Figures & Architecture Diagrams
<a id="top"></a>

> **Summary:** Inline mermaid and PNG schematics summarizing the pipeline and LVAddons structure.

**Status:** ✅ Stable

## Inline Diagrams (for quick reference)
<details><summary> Show diagrams </summary>

```mermaid
flowchart LR
  Root[LVAddons Root] --> Addon[Add-on Folder]
  Addon --> Ver[Version Folder]
  Ver --> VIL[vi.lib/...]
  Ver --> T32[Targets/win32/...]
  Ver --> T64[Targets/win64/...]
  Ver --> RES[resource/...]
  Ver --> EX[examples/...]
```
![Overview Flow (PNG)](sandbox:/mnt/data/fig-overview.png)
![Pipeline Stages (PNG)](sandbox:/mnt/data/fig-pipeline.png)
![Packaging Flow (PNG)](sandbox:/mnt/data/fig-packaging.png)
</details>

## LVAddons Structure
<details><summary> Show LVAddons structure </summary>

```mermaid
flowchart LR
 Root[LVAddons Root] --> Addon[Add-on Folder]
 Addon --> Ver[Version Folder]
 Ver --> VIL[vi.lib/...]
 Ver --> T32[Targets/win32/...]
 Ver --> T64[Targets/win64/...]
 Ver --> RES[resource/...]
 Ver --> EX[examples/...]
```
![LVAddons Structure (PNG)](sandbox:/mnt/data/fig-lvaddons-structure.png)
</details>

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Release Hygiene Checklist|← Previous: Release Hygiene Checklist]] • [[Home|Home]] • [[Glossary & Abbreviations|Next: Glossary & Abbreviations →]]
