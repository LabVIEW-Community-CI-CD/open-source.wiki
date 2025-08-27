<a name="top"></a>
# Release Hygiene Checklist

> **Summary:** Print‑friendly pre‑release verification list for maintainers.

**Status:** ✅ Stable

Use this checklist before publishing a tag.

| Check | Pass? | Notes |
|---|---|---|
| Gate passed (MIP + Dev Mode sequencing) | ☐ | |
| Unit tests green on all matrix legs | ☐ | |
| PPL artifacts present for x86 and x64 | ☐ | |
| `.vip` merged package present | ☐ | |
| Artifact metadata (branding/version) correct | ☐ | |
| Dev Mode OFF during packaging | ☐ | |
| `lvaddoninfo.json` present & valid | ☐ | |
| LVAddons layout correct (`vi.lib`, `Targets/win32`, `Targets/win64`) | ☐ | |
| PPL flag: “Allow future versions to load” | ☐ | |
| First‑load compile sanity checked | ☐ | |
| Release notes updated | ☐ | |
| Smoke tests on clean LV x86/x64 | ☐ | |
| Tag follows policy | ☐ | |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Signals Catalog|← Previous: Signals Catalog]] • [[Home|Home]] • [[Figures & Architecture Diagrams|Next: Figures & Architecture Diagrams →]]
