<a id="top"></a>

> **Summary** — Defines the runner **state** the pipeline expects (not a setup guide). **✅ Stable**

# Runner Provisioning Contract

## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; **VIPC** applied (e.g., installs **G‑CLI**)
- PowerShell 7+, Node 18+

## Determinism
- VIPC is the **source of truth** for add‑ons/toolkits
- Apply dependencies **on VIPC change**, not on every run

## Health Checks
| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher launches target version | Headless start succeeds |

**See also:** [[Toolchain & Runner Model]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Toolchain & Runner Model|← Previous: Toolchain & Runner Model]] • [[Home|Home]] • [[Workflow Semantics & Reusable Actions|Next: Workflow Semantics & Reusable Actions →]]
