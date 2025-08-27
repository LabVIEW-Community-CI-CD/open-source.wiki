# Action Contracts (API)
<a id="top"></a>

> **Summary:** API‑like contracts for the actions: inputs, behavior, outputs, and common failure modes.

**Status:** ✅ Stable

## Wrapper → Dispatcher → LabVIEW
<details><summary> Show call sequence </summary>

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
</details>

### `run-unit-tests@v1`
<details><summary> Show test action contract </summary>

| Input | Description |
|---|---|
| `minimum_supported_lv_version` | Minimum LabVIEW version expected |
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` | Simulate without writing artifacts |
| `log_level` | `INFO` or `DEBUG` |

**Behavior:** Runs tests headlessly; non‑zero returns fail the job.  
**Outputs:** Test logs + summary artifacts.

</details>

### `build-lvlibp@v1`
<details><summary> Show build action contract </summary>

| Input | Description |
|---|---|
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness‑specific PPL artifact.

</details>

### `build-vi-package@v1`
<details><summary> Show package action contract </summary>

| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

</details>

## Failure Modes (per Action)
<details><summary> Show failure modes tables </summary>

### `run-unit-tests@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Non‑zero exit; message contains “Test failed” | One or more unit tests failed | Inspect test summary artifact | Fix failing tests; re‑run |
| “Could not start LabVIEW” | LabVIEW version/bitness not available | Verify installed versions on runner | Install required LabVIEW; rerun |
| “g-cli not found” / command not recognized | G‑CLI missing from PATH | `g-cli --help` on runner | Apply VIPC; ensure PATH is set for runner user |
| “No tests discovered” | Wrong test path or config | Review action inputs & project test locations | Correct paths; ensure tests are included in `.lvproj` |

### `build-lvlibp@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error or missing dependency | Build locally with same dispatcher | Fix source; apply VIPC for missing deps |
| “Bitness mismatch” | Requested bitness not installed | Confirm installed LV bitness | Install missing bitness; adjust inputs |
| “Project item missing” | `.lvproj` missing files | Run MIP gate output | Add files to `.lvproj`; re‑run |

### `build-vi-package@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Missing x86 (or x64) artifact” | One build leg failed or skipped | Verify matrix results | Fix failing leg; re‑run packaging |
| “VIPM repack failed” | VIPM unavailable or script error | Check VIPM presence/logs | Install/repair VIPM; review repack step |
| “Version conflict” | Metadata mismatch across legs | Inspect version labels/artifacts | Align metadata; rebuild both legs |

</details>

## Example Input Payloads (YAML / JSON)
<details><summary> Show example inputs </summary>

**YAML (workflow uses:)**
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

**JSON (local dispatcher input)**
```json
{
  "action": "run-unit-tests",
  "minimum_supported_lv_version": "2021",
  "supported_bitness": "64",
  "dry_run": false,
  "log_level": "INFO"
}
```

### Expected Artifacts

| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | `artifacts/tests/*.xml` | JUnit/summary logs (varies by test harness) |
| Build (x64) | `artifacts/ppl/x64/*.lvlibp` | Built PPL, 64-bit leg |
| Build (x86) | `artifacts/ppl/x86/*.lvlibp` | Built PPL, 32-bit leg |
| Package | `artifacts/vip/*.vip` | Merged `.vip` containing both bitness binaries |

</details>

## Contract Validator (PowerShell)
<details><summary> Show validator script </summary>

```powershell
Param(
  [Parameter(Mandatory=$true)]
  [string]$InputJsonPath
)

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

$lvPaths = @(
  "$Env:ProgramFiles\National Instruments\LabVIEW 2021\LabVIEW.exe",
  "$Env:ProgramFiles(x86)\National Instruments\LabVIEW 2021\LabVIEW.exe"
) | ? { Test-Path $_ }
if ($lvPaths.Count -eq 0) { Write-Warning "LabVIEW not detected at common paths. Ensure required versions are installed." }

if ($errors.Count -gt 0) {
  Write-Host "Validator: FAIL" -ForegroundColor Red
  $errors | ForEach-Object { Write-Host " - $_" -ForegroundColor Red }
  exit 1
} else {
  Write-Host "Validator: PASS" -ForegroundColor Green
  exit 0
}
```
</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Workflow Semantics & Reusable Actions|← Previous: Workflow Semantics & Reusable Actions]] • [[Home|Home]] • [[Quality Gates — Dev Mode and MIP|Next: Quality Gates — Dev Mode and MIP →]]
