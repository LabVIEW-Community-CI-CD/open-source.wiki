# Runner Provisioning Contract
<a name="top"></a>
> **Summary:** Explicit runner preconditions and health checks; ensures builds are reproducible across projects.  
> **Status:** ✅ Stable

## Required State
- LabVIEW installed for required versions/bitness.
- VIPM present; apply `runner_dependencies.vipc` so add‑ons (e.g., G‑CLI) are installed and on PATH.
- PowerShell 7+ and Node.js 18+ installed.

## Determinism
- **VIPC = source of truth**. Re‑applying the VIPC yields a consistent environment.
- **Apply‑on‑change**. CI job applies dependencies when the VIPC changes; initial provisioning is manual.

## Health Checks
| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Toolchain & Runner Model]]
- [[Quality Gates — Dev Mode and MIP]]

[↑ Back to Top](#top)
