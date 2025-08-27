# Runner Provisioning Contract
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)