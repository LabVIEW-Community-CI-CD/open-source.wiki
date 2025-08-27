# Hello LV Addon — Sample Skeleton (LVAddons‑ready)
<a name="top"></a>
> **Summary:** Minimal LVAddons‑ready sample layout and packaging/CI alignment for a simple add‑on.  
> **Status:** ✅ Stable

## LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  resource\dialog\QuickDrop\plugins\*.vi
  Targets\win32\acme\hello\*.lvlibp
  Targets\win64\acme\hello\*.lvlibp
  examples\acme\hello\*.vi
  help\acme\hello\*
```

## `lvaddoninfo.json`
```json
{ "AddonName": "acme-hello-addon", "ApiVersion": "v1", "MinimumSupportedLVVersion": "22.3" }
```

## CI Alignment
- Build per bitness → package to LVAddons layout → release merged `.vip`.

## Artifact Naming
| Artifact | Pattern |
|---|---|
| PPL (x64) | `artifacts/ppl/x64/acme.hello.lvlibp` |
| PPL (x86) | `artifacts/ppl/x86/acme.hello.lvlibp` |
| VIPM | `artifacts/vip/acme-hello-addon_<semver>.vip` |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[LVAddons — System-level Installation]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)
