<a name="top"></a>
# Figures & Architecture Diagrams

> **Summary:** Diagram index for architecture, pipeline, packaging, and LVAddons structure.

**Status:** ✅ Stable

## Inline Diagrams

```mermaid
graph LR;
Old["Per-Repo Scripts"] -->|duplication| Drift;
Drift --> Pain["Maintenance & Onboarding Pain"];
Old -->|migration| Central[Centralized Actions];
Central --> One[One Dispatcher];
One --> Many[Many Projects Benefit];
```

```mermaid
graph LR;
Root[LVAddons Root] --> Addon["Add-on Folder"];
Addon --> Ver[Version Folder];
Ver --> VIL["vi.lib/..."];
Ver --> T32["Targets/win32/..."];
Ver --> T64["Targets/win64/..."];
Ver --> RES["resource/..."];
Ver --> EX["examples/..."];
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Release Hygiene Checklist|← Previous: Release Hygiene Checklist]] • [[Home|Home]] • [[Glossary & Abbreviations|Next: Glossary & Abbreviations →]]
