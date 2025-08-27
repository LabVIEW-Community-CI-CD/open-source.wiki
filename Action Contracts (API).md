# Action Contracts (API)
<a name="top"></a>
> **Summary:** API‑style specs for reusable actions (inputs, behavior, outputs) and failure modes for fast triage.  
> **Status:** ✅ Stable

## Wrapper → Dispatcher → LabVIEW

```mermaid
sequenceDiagram
  participant WF as Reusable Action
  participant PS as Dispatcher
  participant GC as G-CLI
  participant LV as LabVIEW
  WF->>PS: Inputs (bitness, min LV, dry_run, log_level)
  PS->>GC: Invoke target LabVIEW & VI
  GC->>LV: Headless VI execution
  LV-->>GC: Exit code and logs
  GC-->>PS: Propagate status
  PS-->>WF: Artifacts and status
```

```mermaid
sequenceDiagram
  participant WF as Reusable Action
  participant PS as Dispatcher (PowerShell)
  participant GC as G‑CLI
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
**Behavior:** Runs tests headlessly; non‑zero returns fail the job.  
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
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
### `run-unit-tests@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Non‑zero exit; “Test failed” | One or more unit tests failed | Inspect test summary artifact | Fix failing tests; re‑run |
| “Could not start LabVIEW” | LV version/bitness not available | Verify installed versions | Install required LV; rerun |
| “g-cli not found” | G‑CLI missing from PATH | `g-cli --help` on runner | Apply VIPC; ensure PATH |
| “No tests discovered” | Wrong test path/config | Review inputs & project layout | Correct paths; ensure inclusion in `.lvproj` |

### `build-lvlibp@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error or missing dependency | Build locally | Fix source; apply VIPC |
| “Bitness mismatch” | Requested bitness not installed | Confirm installed LV | Install missing bitness |
| “Project item missing” | `.lvproj` missing files | Run MIP gate | Add files; re‑run |

### `build-vi-package@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Missing x86/x64 artifact” | One leg failed/skipped | Verify matrix results | Fix failing leg; re‑run |
| “VIPM repack failed” | VIPM unavailable/script error | Check VIPM presence/logs | Install/repair VIPM |
| “Version conflict” | Metadata mismatch across legs | Inspect version labels | Align metadata; rebuild |

## Example Input Payloads (YAML / JSON)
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
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with: { log_level: "INFO" }
```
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
    $errors += "Invalid supported_bitness (expected '32' or '64')"
  }
}
if ($inp.minimum_supported_lv_version -and $inp.minimum_supported_lv_version -notmatch '^(20\d{2})$') {
  $errors += "minimum_supported_lv_version should be like '2021'"
}
if (-not (Get-Command g-cli -ErrorAction SilentlyContinue)) { $errors += "g-cli not found on PATH" }
if ($errors.Count -gt 0) { Write-Host "Validator: FAIL"; $errors | % { Write-Host " - $_" }; exit 1 } else { Write-Host "Validator: PASS"; exit 0 }
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Workflow Semantics & Reusable Actions]]
- [[Troubleshooting Signals]]

[↑ Back to Top](#top)
