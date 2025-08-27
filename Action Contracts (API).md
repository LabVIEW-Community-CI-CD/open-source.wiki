<a name="top"></a>
# Action Contracts (API)

> **Summary:** API contracts for reusable actions, with failure modes and I/O schema examples.

**Status:** ✅ Stable

## Wrapper → Dispatcher → LabVIEW

```mermaid
sequenceDiagram
  participant WF as Reusable Action
  participant PS as Dispatcher (PowerShell)
  participant GC as G-CLI
  participant LV as LabVIEW
  WF->>PS: Inputs (bitness, min LV, dry_run, log_level)
  PS->>GC: Invoke target LabVIEW & VI
  GC->>LV: Headless VI execution
  LV-->>GC: Exit code + logs
  GC-->>PS: Propagate status
  PS-->>WF: Artifacts + status
```

### `run-unit-tests@v1`

| Input | Description |
|---|---|
| `minimum_supported_lv_version` | Minimum LabVIEW version expected |
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` | Simulate without writing artifacts |
| `log_level` | `INFO` or `DEBUG` |

**Behavior:** Runs tests headlessly; non‑zero fails the job.  
**Outputs:** Test logs + summary artifacts.

### `build-lvlibp@v1`

| Input | Description |
|---|---|
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness‑specific PPL artifact.

### `build-vi-package@v1`

| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact.

## Failure Modes (per Action)

### `run-unit-tests@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Non‑zero exit; “Test failed” | One or more unit tests failed | Inspect test summary artifact | Fix failing tests; re‑run |
| “Could not start LabVIEW” | LabVIEW version/bitness not available | Verify installed versions | Install required LabVIEW |
| “g-cli not found” | G‑CLI missing from PATH | `g-cli --help` | Apply VIPC; fix PATH |
| “No tests discovered” | Wrong test path/config | Review inputs & test locations | Correct paths; include tests in `.lvproj` |

### `build-lvlibp@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error/missing dep | Build locally with dispatcher | Fix source; apply VIPC |
| “Bitness mismatch” | Requested bitness not installed | Confirm installed LV bitness | Install missing bitness |
| “Project item missing” | `.lvproj` missing files | Run MIP gate output | Add files to `.lvproj` |

### `build-vi-package@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Missing x86/x64 artifact” | One build leg failed/skipped | Verify matrix results | Fix failing leg; re‑run packaging |
| “VIPM repack failed” | VIPM unavailable/script error | Check VIPM presence/logs | Install/repair VIPM |
| “Version conflict” | Metadata mismatch | Inspect labels/artifacts | Align metadata; rebuild legs |

## Example Input Payloads (YAML / JSON)

**YAML**
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

**JSON (local dispatcher)**
```json
{
  "action": "run-unit-tests",
  "minimum_supported_lv_version": "2021",
  "supported_bitness": "64",
  "dry_run": false,
  "log_level": "INFO"
}
```

## Contract Validator (PowerShell)
```powershell
Param([Parameter(Mandatory=$true)][string]$InputJsonPath)

if (!(Test-Path $InputJsonPath)) { Write-Error "Input not found"; exit 2 }
$inp = Get-Content $InputJsonPath | ConvertFrom-Json

$errors = @()
if (-not $inp.action) { $errors += "Missing: action" }
if ($inp.action -in @("run-unit-tests","build-lvlibp")) {
  if (-not $inp.supported_bitness -or $inp.supported_bitness -notin @("32","64")) {
    $errors += "Invalid supported_bitness ('32' or '64')"
  }
}
if ($inp.minimum_supported_lv_version -and $inp.minimum_supported_lv_version -notmatch '^(20\d{2})$') {
  $errors += "minimum_supported_lv_version like '2021'"
}
if (-not (Get-Command g-cli -ErrorAction SilentlyContinue)) { $errors += "g-cli not found on PATH" }

if ($errors.Count -gt 0) { Write-Host "Validator: FAIL"; $errors | % { " - $_" }; exit 1 } else { Write-Host "Validator: PASS"; exit 0 }
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Workflow Semantics & Reusable Actions|← Previous: Workflow Semantics & Reusable Actions]] • [[Home|Home]] • [[Quality Gates — Dev Mode and MIP|Next: Quality Gates — Dev Mode and MIP →]]
