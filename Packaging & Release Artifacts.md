# Packaging & Release Artifacts
<a id="top"></a>

> **Summary:** How artifacts are packaged via VIPM (merged x86/x64) and published across PR/main/tag events.

**Status:** ✅ Stable

## Packaging Flow
<details><summary> View packaging flow diagram </summary>

```mermaid
flowchart LR
  B64[PPL x64] --> M[Merge]
  B32[PPL x86] --> M
  M --> U[Unpack Template]
  U --> I[Insert Binaries]
  I --> R[Repack .vip]
  R --> A[Attach Artifacts / Release]
```
![Packaging Flow (PNG)](sandbox:/mnt/data/fig-packaging.png)
</details>

## Artifact Matrix
<details><summary> Show artifact matrix </summary>

| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

</details>

## LVAddons Packaging Map (VIPM)
<details><summary> Show LVAddons mapping </summary>

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

> Ensure the package installs `lvaddoninfo.json` into the version folder.

</details>

**See also:** [[Release Semantics & Versioning]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Quality Gates — Dev Mode and MIP|← Previous: Quality Gates — Dev Mode and MIP]] • [[Home|Home]] • [[LVAddons — System-level Installation|Next: LVAddons — System-level Installation →]]
