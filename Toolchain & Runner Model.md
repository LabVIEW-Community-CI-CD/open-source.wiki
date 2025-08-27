<a id="top"></a>

> **Summary** — Deterministic, self‑hosted Windows runners with LabVIEW, VIPM, G‑CLI, PowerShell 7+, Node 18+. **✅ Stable**

# Toolchain & Runner Model

## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G‑CLI | On PATH (`g-cli --version`) |
| PowerShell | 7+ (`pwsh`) |
| Node.js | 18+ |

## Provisioning Flow (Conceptual)
<details><summary>🧭 Show sequence</summary>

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
</details>

**See also:** [[Runner Provisioning Contract]] • [[Quality Gates — Dev Mode and MIP|Quality Gates: Dev Mode & MIP]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Concepts & Architecture|← Previous: Concepts & Architecture]] • [[Home|Home]] • [[Runner Provisioning Contract|Next: Runner Provisioning Contract →]]
