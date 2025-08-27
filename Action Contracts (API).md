<a id="top"></a>

> **Summary** — API‑style docs for reusable actions: inputs, behavior, outputs, and failure modes. **✅ Stable**

# Action Contracts (API)

## Wrapper → Dispatcher → LabVIEW
<details><summary>🔌 Show sequence</summary>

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
</details>

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| `minimum_supported_lv_version` | Minimum LabVIEW version |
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
| (implicit) | Consumes both bitness PPL artifacts |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact.

## Example Input Payloads (YAML / JSON)
<details><summary>🧾 Show examples</summary>

**YAML (workflow uses:)**
```yaml
- uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
  with: { minimum_supported_lv_version: "2021", supported_bitness: "64", log_level: "INFO" }
- uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
  with: { supported_bitness: "64" }
- uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
  with: { supported_bitness: "32" }
- uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
  with: { log_level: "INFO" }
```

**JSON (local dispatcher input)**
```json
{ "action":"run-unit-tests", "minimum_supported_lv_version":"2021", "supported_bitness":"64", "dry_run":false, "log_level":"INFO" }
```
</details>

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | `artifacts/tests/*.xml` | JUnit/summary logs |
| Build (x64) | `artifacts/ppl/x64/*.lvlibp` | 64‑bit leg |
| Build (x86) | `artifacts/ppl/x86/*.lvlibp` | 32‑bit leg |
| Package | `artifacts/vip/*.vip` | Merged `.vip` |

## Failure Modes (per Action)
<details><summary>🛑 Show tables</summary>

### `run-unit-tests@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Test failed” non‑zero | Failing unit tests | Check summary | Fix tests |
| “Could not start LabVIEW” | Version/bitness unavailable | Verify installed versions | Install required LV |
| “g-cli not found” | PATH missing G‑CLI | `g-cli --help` | Apply VIPC / fix PATH |
| “No tests discovered” | Wrong path/config | Check inputs and `.lvproj` | Fix test discovery |

### `build-lvlibp@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error/missing dep | Build locally | Fix source/apply VIPC |
| “Bitness mismatch” | Requested bitness missing | Confirm installed bitness | Install correct LV |
| “Project item missing” | `.lvproj` missing files | Run MIP gate | Add to project |

### `build-vi-package@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Missing x86/x64 artifact | One leg failed/skipped | Verify matrix | Fix leg; re‑run |
| VIPM repack failed | VIPM unavailable/error | Check logs | Install/repair VIPM |
| Version conflict | Metadata mismatch | Compare artifacts | Align metadata; rebuild |
</details>

## Contract Validator (PowerShell)
<details><summary>🧪 Show script</summary>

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
$gcli = (Get-Command g-cli -ErrorAction SilentlyContinue)
if (-not $gcli) { $errors += "g-cli not found on PATH" }
if ($errors.Count -gt 0) { Write-Host "Validator: FAIL"; $errors | % {" - $_"}; exit 1 } else { Write-Host "Validator: PASS"; exit 0 }
```
</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Workflow Semantics & Reusable Actions|← Previous: Workflow Semantics & Reusable Actions]] • [[Home|Home]] • [[Quality Gates — Dev Mode and MIP|Next: Quality Gates — Dev Mode and MIP →]]
