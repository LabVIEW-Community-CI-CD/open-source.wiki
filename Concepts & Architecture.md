<a name="top"></a>
# Concepts & Architecture

> **Summary:** End‑to‑end view of the reusable actions architecture and the rationale for centralization.

**Status:** ✅ Stable

## Architecture at a Glance

```mermaid
graph TB;
subgraph Projects [Project Repositories];
IE[Icon Editor] --- AF[Actor Framework] --- NEXT[Next Toolkit];
end;
Projects --> RF[Reusable GitHub Workflows];
RF --> DISP["Dispatcher (PowerShell)"];
DISP --> GCLI["G-CLI"];
GCLI --> LV[LabVIEW Headless];
subgraph Pipeline [Stages];
LV --> UT[Unit Tests];
UT --> BL["Build PPL (x86/x64)"];
BL --> PKG["VIPM Package (merged)"];
PKG --> REL["GitHub Release / Artifacts"];
end;
```

### Why Centralize?

| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes across repos | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform stages & artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent & reproducible |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Figures & Architecture Diagrams]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Home|← Previous: Home]] • [[Home|Home]] • [[Toolchain & Runner Model|Next: Toolchain & Runner Model →]]
