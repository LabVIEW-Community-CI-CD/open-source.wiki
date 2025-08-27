# Runner Provisioning Contract
<a id="top"></a>

> **Summary:** Formal runner state contract: VIPC as source of truth, apply‑on‑change, and early fail‑fast checks.

**Status:** ✅ Stable

## Health Checks
<details><summary> Show health checks table </summary>

| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help text prints (non‑zero exit indicates failure) |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |

</details>

**See also:** [[Toolchain & Runner Model]] • [[Local Parity How-To]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Toolchain & Runner Model|← Previous: Toolchain & Runner Model]] • [[Home|Home]] • [[Workflow Semantics & Reusable Actions|Next: Workflow Semantics & Reusable Actions →]]
