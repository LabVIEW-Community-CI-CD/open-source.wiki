<a id="top"></a>

> **Summary** — Minimal LVAddons‑compliant add‑on skeleton for packaging & CI demonstration. **✅ Stable**

# Hello LV Addon — Sample Skeleton

## Recommended LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  resource\dialog\QuickDrop\plugins\*.vi      (LabVIEW 2025 Q1+)
  Targets\win32\acme\hello\*.lvlibp          (desktop 2023 Q3+)
  Targets\win64\acme\hello\*.lvlibp          (desktop 2023 Q3+)
  examples\acme\hello\*.vi
  help\acme\hello\*
```

## `lvaddoninfo.json` (example)
```json
{ "AddonName":"acme-hello-addon", "ApiVersion":"v1", "MinimumSupportedLVVersion":"22.3" }
```

### Artifact Naming (suggestion)
| Artifact | Pattern |
|---|---|
| PPL (x64) | `artifacts/ppl/x64/acme.hello.lvlibp` |
| PPL (x86) | `artifacts/ppl/x86/acme.hello.lvlibp` |
| VIPM | `artifacts/vip/acme-hello-addon_<semver>.vip` |

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Local Parity How-To|← Previous: Local Parity How-To]] • [[Home|Home]] • [[Case Studies - Icon Editor & Actor Framework|Next: Case Studies - Icon Editor & Actor Framework →]]
