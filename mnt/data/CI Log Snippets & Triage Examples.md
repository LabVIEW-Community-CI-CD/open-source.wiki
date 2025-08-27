# CI Log Snippets & Triage Examples
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)