<a id="top"></a>

> **Summary** — Quick visual references for architecture, pipeline, packaging, and LVAddons structure. **✅ Stable**

# Figures & Architecture Diagrams

## Centralization (Concept)
```mermaid
flowchart LR
  Old[Per‑Repo Scripts] -->|duplication| Drift
  Drift --> Pain[Maintenance & Onboarding Pain]
  Old -->|migration| Central[Centralized Actions]
  Central --> One[One Dispatcher]
  One --> Many[Many Projects Benefit]
```

## Pipeline Stages
```mermaid
flowchart LR
  A[Repo Event] --> G[Gate]
  G --> T[Tests]
  T --> B1[Build x64]
  T --> B2[Build x86]
  B1 --> P[Package]
  B2 --> P
  P --> R[Release]
```

## Packaging Flow
```mermaid
flowchart LR
  X64[PPL x64] --> M[Merge]
  X86[PPL x86] --> M
  M --> VIP[.vip]
```

## LVAddons Structure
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

**See also:** [[Concepts & Architecture]] • [[Packaging & Release Artifacts]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Release Hygiene Checklist|← Previous: Release Hygiene Checklist]] • [[Home|Home]] • [[Glossary & Abbreviations|Next: Glossary & Abbreviations →]]
