# Figures & Architecture Diagrams
<a name="top"></a>
> **Summary:** Key diagrams and PNG thumbnails summarizing pipeline and LVAddons layout.  
> **Status:** ✅ Stable

## Inline Diagrams (for quick reference)

```mermaid
graph LR;
  Old["'Per-Repo Scripts'"]; --> Drift["'Drift'"];;
  Drift --> Pain["'Maintenance and Onboarding Pain'"];;
  Old --> Central["'Centralized Actions'"];;
  Central --> One["'One Dispatcher'"];;
  One --> Many["'Many Projects Benefit'"];;
```

```mermaid
graph LR;
  Old["'Per‑Repo Scripts'"]; --> Drift;
  Drift --> Pain["'Maintenance & Onboarding Pain'"];;
  Old --> Central["'Centralized Actions'"];;
  Central --> One["'One Dispatcher'"];;
  One --> Many["'Many Projects Benefit'"];;
```

## LVAddons Structure

```mermaid
graph LR;
  Root["'LVAddons Root'"]; --> Addon["'Add-on Folder'"];;
  Addon --> Ver["'Version Folder'"];;
  Ver --> VIL["'vi.lib/...'"];;
  Ver --> T32["'Targets/win32/...'"];;
  Ver --> T64["'Targets/win64/...'"];;
  Ver --> RES["'resource/...'"];;
  Ver --> EX["'examples/...'"];;
```

```mermaid
graph LR;
  Root["'LVAddons Root'"]; --> Addon["'Add-on Folder'"];;
  Addon --> Ver["'Version Folder'"];;
  Ver --> VIL["'vi.lib/...'"];;
  Ver --> T32["'Targets/win32/...'"];;
  Ver --> T64["'Targets/win64/...'"];;
  Ver --> RES["'resource/...'"];;
  Ver --> EX["'examples/...'"];;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Concepts & Architecture]]
- [[Workflow Semantics & Reusable Actions]]

[↑ Back to Top](#top)
