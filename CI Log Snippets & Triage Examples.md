# CI Log Snippets & Triage Examples
<a name="top"></a>
> **Summary:** Sanitized log excerpts mapped to known patterns; copy‑paste friendly triage steps.  
> **Status:** ⚠️ Evolving

## A) G‑CLI missing on runner
```
'g-cli' is not recognized as an internal or external command
```
**Triage:** Apply VIPC; ensure PATH includes G‑CLI.

## B) MIP failure (missing project membership)
```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage:** Add listed files to `.lvproj`; re‑run.

## C) Unit test failure
```
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```
**Triage:** Reproduce with dispatcher locally; fix; re‑run.

## D) Packaging: missing one architecture
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```
**Triage:** Fix failing bitness leg; re‑run package.

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Troubleshooting Signals]]
- [[Signals Catalog]]

[↑ Back to Top](#top)
