<a id="top"></a>

> **Summary** — Merge x86/x64 PPLs into a **single .vip** and attach to releases; LVAddons layout aware. **✅ Stable**

# Packaging & Release Artifacts

## Packaging Flow
<details><summary>📦 Show flow</summary>

```mermaid
graph LR;
 B64["''PPL x64''"] -- M["''Merge''"];
 B32["''PPL x86''"] -- M;
 M -- U["''Unpack Template''"];
 U -- I["''Insert Binaries''"];
 I -- R["''Repack .vip''"];
 R -- A["''Attach Artifacts / Release''"];
```
</details>

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
**Goal:** Package outputs into a `.vip` that deploys under **LVAddons** (not the LabVIEW folder).

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

> Prefer `Targets\win32`/`win64` for desktop PPLs (2023 Q3+). Ensure the package installs **`lvaddoninfo.json`** into the **version** folder.

**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Quality Gates — Dev Mode and MIP|← Previous: Quality Gates — Dev Mode and MIP]] • [[Home|Home]] • [[LVAddons — System-level Installation|Next: LVAddons — System-level Installation →]]
