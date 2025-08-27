# Packaging & Release Artifacts
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)