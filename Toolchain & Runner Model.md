# Toolchain & Runner Model
<a name="top"></a>
> **Summary:** Runner state contract for Windows self‑hosted machines: LabVIEW versions/bitness, VIPM+VIPC, G‑CLI, PowerShell 7+, Node 18+.  
> **Status:** ✅ Stable

## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; `runner_dependencies.vipc` applied |
| G‑CLI | Installed and on PATH (`g-cli --version` works) |
| PowerShell | 7+ available (`pwsh`) |
| Node.js | 18+ available |

## Provisioning Flow (Conceptual)

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant R as Runner
  M->>R: Install LabVIEW (versions/bitness)
  M->>R: Install VIPM and G-CLI
  M->>R: Apply runner_dependencies.vipc
  R-->>M: G-CLI on PATH
  M->>R: Register self-hosted runner
```

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant R as Runner
  M->>R: Install LabVIEW (versions/bitness)
  M->>R: Install VIPM
  M->>R: Apply runner_dependencies.vipc
  R->>M: G‑CLI on PATH, toolkits installed
  M->>R: Register GitHub self‑hosted runner
  Note over R: Ready for CI (tests/build/package)
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]

[↑ Back to Top](#top)
