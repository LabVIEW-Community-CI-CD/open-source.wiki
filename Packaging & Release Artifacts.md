<a name="top"></a>
# Packaging & Release Artifacts

> **Summary:** Artifact strategy and merged VIP packaging mapped to LVAddons layout.

**Status:** ✅ Stable

## Packaging Flow

```mermaid
graph LR;
B64[PPL x64] --> M[Merge];
B32[PPL x32] --> M;
M --> U[Unpack VIPM Template];
U --> I["Insert x86 & x64 binaries"];
I --> R["Repack as single .vip"];
R --> A["Attach to Release / Artifacts"];
```

### Artifact Matrix

| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

> Ensure `lvaddoninfo.json` is installed into the version folder.

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Quality Gates — Dev Mode and MIP|← Previous: Quality Gates — Dev Mode and MIP]] • [[Home|Home]] • [[LVAddons — System-level Installation|Next: LVAddons — System-level Installation →]]
