# Packaging & Release Artifacts
<a name="top"></a>
> **Summary:** Artifact expectations by event and VIPM packaging, including merged x86/x64 packages and LVAddons mapping.  
> **Status:** ✅ Stable

## Packaging Flow

```mermaid
graph LR;
  B64["'PPL x64'"]; --> M["'Merge'"];;
  B32["'PPL x86'"]; --> M;
  M --> U["'Unpack Template'"];;
  U --> I["'Insert Binaries'"];;
  I --> R["'Repack .vip'"];;
  R --> A["'Attach Artifacts / Release'"];;
```

```mermaid
graph LR;
  B64["'PPL x64'"]; --> M["'Merge'"];;
  B32["'PPL x32'"]; --> M;
  M --> U["'Unpack VIPM Template'"];;
  U --> I["'Insert x86 & x64 binaries'"];;
  I --> R["'Repack as single .vip'"];;
  R --> A["'Attach to Release / Artifacts'"];;
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
**Goal:** Package build outputs into a `.vip` that deploys under **LVAddons** (not the LabVIEW folder). The payload layout mirrors the LVAddons tree.

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/...` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/...` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]

[↑ Back to Top](#top)
