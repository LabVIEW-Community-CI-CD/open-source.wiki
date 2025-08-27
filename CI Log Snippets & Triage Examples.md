<a id="top"></a>

> **Summary** — Sanitized log snippets mapped to frequent failures with quick triage guidance. **✅ Stable**

# CI Log Snippets & Triage Examples

## A) G‑CLI missing on runner
```
'g-cli' is not recognized as an internal or external command
```
**Triage:** Apply VIPC; ensure PATH includes G‑CLI for the runner user.

## B) MIP failure (missing project membership)
```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage:** Add listed files to `.lvproj`; commit; re‑run the gate.

## C) Unit test failure
```
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
```
**Triage:** Reproduce locally with dispatcher using same inputs; fix; re‑run.

## D) Packaging merge missing one architecture
```
[Package] Missing: PPL_x86 -> NOT FOUND
```
**Triage:** Fix failing matrix leg; re‑run package.

## E) Dev Mode left ON during packaging
```
[Package] Abort: Dev Mode must be OFF for packaging
```
**Triage:** Ensure explicit Dev Mode OFF before packaging.

**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Case Studies - Icon Editor & Actor Framework|← Previous: Case Studies - Icon Editor & Actor Framework]] • [[Home|Home]] • [[Troubleshooting Signals|Next: Troubleshooting Signals →]]
