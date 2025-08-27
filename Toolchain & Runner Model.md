# Toolchain & Runner Model
<a id="top"></a>

> **Summary:** Defines the expected runner state and toolchain components required for deterministic builds and tests.

**Status:** ✅ Stable

## Runner State Checklist
<details><summary> Show runner state checklist </summary>

| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; `runner_dependencies.vipc` applied |
| G‑CLI | Installed and on PATH (`g-cli --version` works) |
| PowerShell | 7+ available (`pwsh`) |
| Node.js | 18+ available |

</details>

## Provisioning Flow (Conceptual)
<details><summary> Show provisioning flow diagram </summary>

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
</details>

**See also:** [[Runner Provisioning Contract]] • [[Troubleshooting Signals]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Concepts & Architecture|← Previous: Concepts & Architecture]] • [[Home|Home]] • [[Runner Provisioning Contract|Next: Runner Provisioning Contract →]]
