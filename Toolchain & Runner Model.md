<a name="top"></a>
# Toolchain & Runner Model

> **Summary:** Defines the expected state of self‑hosted runners and external tools.

**Status:** ✅ Stable

## Runner State Checklist

| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; `runner_dependencies.vipc` applied |
| G‑CLI | Installed and on PATH (`g-cli --version`) |
| PowerShell | 7+ (`pwsh`) |
| Node.js | 18+ |

## Provisioning Flow (Conceptual)

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant R as Runner
  M->>R: Install LabVIEW (versions/bitness)
  M->>R: Install VIPM
  M->>R: Apply runner_dependencies.vipc
  R->>M: G-CLI on PATH, toolkits installed
  M->>R: Register GitHub self-hosted runner
  Note over R: Ready for CI (tests/build/package)
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Runner Provisioning Contract]] • [[Troubleshooting Signals]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Concepts & Architecture|← Previous: Concepts & Architecture]] • [[Home|Home]] • [[Runner Provisioning Contract|Next: Runner Provisioning Contract →]]
