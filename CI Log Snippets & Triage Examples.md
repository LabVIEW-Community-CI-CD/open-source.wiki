# CI Log Snippets & Triage Examples
<a id="top"></a>

> **Summary:** Sanitized logs mapped to triage actions for common failures across gates, tests, packaging.

**Status:** ✅ Stable

## A) G‑CLI missing on runner
<details><summary> Show missing G‑CLI snippet </summary>

```
PS> g-cli --help
'g-cli' is not recognized as an internal or external command,
operable program or batch file.
```
**Triage:** Install/apply VIPC; ensure PATH includes G‑CLI for the runner user.

</details>

## B) MIP failure (missing project membership)
<details><summary> Show MIP failure snippet </summary>

```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage:** Add listed files to `.lvproj`; commit; re‑run the gate.

</details>

## C) Unit test failure
<details><summary> Show test failure snippet </summary>

```
[UnitTest] Executing 124 tests...
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
[UnitTest] PASS: 123
[UnitTest] FAIL: 1
Result: FAIL (exit code non-zero)
```
**Triage:** Reproduce locally with dispatcher inputs; fix; re‑run.

</details>

## D) Packaging merge missing one architecture
<details><summary> Show packaging failure snippet </summary>

```
[Package] Collecting artifacts...
[Package] Found: PPL_x64 -> OK
[Package] Missing: PPL_x86 -> NOT FOUND
[Package] Abort: cannot produce merged .vip
```
**Triage:** Fix failing bitness build; re‑run package.

</details>

## E) Dev Mode left ON during packaging
<details><summary> Show dev-mode packaging snippet </summary>

```
[DevMode] State: ON
[Package] Warning: dev-mode artifacts detected in build path
[Package] Abort: Dev Mode must be OFF for packaging
```
**Triage:** Ensure explicit Dev Mode OFF before packaging.

</details>

**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Case Studies - Icon Editor & Actor Framework|← Previous: Case Studies - Icon Editor & Actor Framework]] • [[Home|Home]] • [[Troubleshooting Signals|Next: Troubleshooting Signals →]]
