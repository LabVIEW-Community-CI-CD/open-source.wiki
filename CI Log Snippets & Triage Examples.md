<a name="top"></a>
# CI Log Snippets & Triage Examples

> **Summary:** Sanitized example logs mapped to common failure patterns.

**Status:** ✅ Stable

## A) G‑CLI missing on runner
```
'g-cli' is not recognized as an internal or external command
```
**Triage**: Apply VIPC; ensure PATH for runner user.

## B) MIP failure (missing project membership)
```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage**: Add files to `.lvproj`; re‑run.

## C) Unit test failure
```
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
```
**Triage**: Reproduce locally via dispatcher; fix test.

## D) Packaging merge missing one architecture
```
[Package] Missing: PPL_x86 -> NOT FOUND
```
**Triage**: Fix failing build leg; re‑run packaging.

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Case Studies - Icon Editor & Actor Framework|← Previous: Case Studies - Icon Editor & Actor Framework]] • [[Home|Home]] • [[Troubleshooting Signals|Next: Troubleshooting Signals →]]
