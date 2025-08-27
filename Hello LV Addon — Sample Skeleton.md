<a name="top"></a>
# hello‑LV‑addon — Sample Skeleton (LVAddons‑ready)

> **Summary:** Minimal, LVAddons‑compliant example you can adapt for packaging and CI.

**Status:** ✅ Stable

## Recommended LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  resource\dialog\QuickDrop\plugins\*.vi      (LabVIEW 2025 Q1+)
  Targets\win32\acme\hello\*.lvlibp          (Desktop targets 2023 Q3+)
  Targets\win64\acme\hello\*.lvlibp          (Desktop targets 2023 Q3+)
  examples\acme\hello\*.vi
  help\acme\hello\*
```

## `lvaddoninfo.json` (example)
```json
{ "AddonName": "acme-hello-addon", "ApiVersion": "v1", "MinimumSupportedLVVersion": "22.3" }
```

### CI Alignment
- Build PPL per bitness → `artifacts/ppl/{x86|x64}`  
- Package as merged `.vip` that installs to LVAddons layout  
- Release attaches the `.vip`

### Artifact Naming
| Artifact | Pattern |
|---|---|
| PPL (x64) | `artifacts/ppl/x64/acme.hello.lvlibp` |
| PPL (x86) | `artifacts/ppl/x86/acme.hello.lvlibp` |
| VIPM | `artifacts/vip/acme-hello-addon_<semver>.vip` |

### Version Folder Caveat
If alphabetical ordering applies, prefer zero‑padded names (`01`, `02`, `10`).

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Local Parity How-To|← Previous: Local Parity How-To]] • [[Home|Home]] • [[Case Studies - Icon Editor & Actor Framework|Next: Case Studies - Icon Editor & Actor Framework →]]
