# Concepts & Architecture
<a name="top"></a>
> **Summary:** Architectural overview—dispatcher, G‑CLI, headless LabVIEW, and standardized pipeline stages (gate → test → build → package → release).  
> **Status:** ✅ Stable

## Architecture at a Glance
```mermaid
graph LR;
    subgraph Projects [Project Repositories];
      IE["'Icon Editor'"]; --- AF["'Actor Framework'"]; --- NX["'Next Toolkit'"];;
    end;
    Projects --> RF["'Reusable GitHub Workflows'"];;
    RF --> DISP["'Dispatcher (PowerShell)'"];;
    DISP --> GCLI["'G-CLI'"];;
    GCLI --> LV["'LabVIEW Headless'"];;
    subgraph Pipeline [Pipeline Stages];
      LV --> UT["'Unit Tests'"];;
      UT --> BL["'Build PPL (x86/x64)'"];;
      BL --> PKG["'VIPM Package (merged)'"];;
      PKG --> REL["'GitHub Release / Artifacts'"];;
    end;
```

### Why Centralize? (Comparison)
| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes across repos | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform stages & artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent and reproducible |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Workflow Semantics & Reusable Actions]]
- [[Toolchain & Runner Model]]
- [[Quality Gates — Dev Mode and MIP]]

[↑ Back to Top](#top)
