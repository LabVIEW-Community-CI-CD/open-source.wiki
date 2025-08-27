# Local Parity How‑To
<a id="top"></a>

> **Summary:** Run the dispatcher locally with the same inputs and gates as CI to reproduce and fix issues quickly.

**Status:** ✅ Stable

## 1) Preflight (Environment Parity)
<details><summary> Show preflight checks </summary>

```powershell
pwsh -NoProfile -File .\tools\Validate-ActionContract.ps1 -InputJsonPath .\inputs.json
g-cli --help
pwsh -v
node -v
Test-Path "$Env:ProgramFiles\National Instruments\LabVIEW 2021\LabVIEW.exe"
```
</details>

## 2) Prepare Inputs (JSON)
<details><summary> Show input templates </summary>

```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```
```json
{ "action": "build-lvlibp", "supported_bitness": "32", "log_level": "INFO" }
```
```json
{ "action": "build-vi-package", "log_level": "INFO" }
```
</details>

## 3) Invoke the Dispatcher
<details><summary> Show dispatcher calls </summary>

```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
$bits = @("32","64")
foreach ($b in $bits) { 
  $inp = @{ action="build-lvlibp"; supported_bitness=$b; log_level="INFO" } | ConvertTo-Json
  $tmp = Join-Path $PWD "inputs.tmp.json"
  $inp | Out-File -Encoding utf8 $tmp
  pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath $tmp
  if ($LASTEXITCODE -ne 0) { throw "Build failed for bitness $b" }
}
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.package.json
```
</details>

## 4) Integrity Gates (Dev Mode + MIP)
<details><summary> Show gate sequence commands </summary>

```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```
</details>

## 5) Artifacts & Logs
<details><summary> Show artifacts table </summary>

| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml`, `artifacts/logs/tests/*.log` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip`, `artifacts/logs/package/*.log` |

</details>

## 6) LVAddons Parity (optional but recommended)
<details><summary> Show LVAddons parity checks </summary>

- `lvaddoninfo.json` exists and `AddonName` matches folder name.  
- PPLs under `Targets\win32` and `Targets\win64` (desktop, 2023 Q3+).  
- First load compiles into version‑specific cache (expected).

</details>

## 7) Common Local Pitfalls
<details><summary> Show common pitfalls </summary>

| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher can’t start LabVIEW | Version/bitness not installed | Verify paths / versions | Install required LV; retry |
| `g-cli` not found | PATH mismatch (user vs service) | `g-cli --help` | Apply VIPC; fix PATH for your user |
| Tests pass locally, fail in CI | Runner dependency mismatch | Compare VIPC/apply logs | Re‑apply VIPC; align versions |
| Package missing one bitness | Only one build leg ran | Check artifacts/pipeline order | Run both legs; then package |
| Add‑on not recognized post‑install | Missing/wrong `lvaddoninfo.json` | Inspect contents & name | Fix descriptor; reinstall |

</details>

## 8) Handy Scripts
<details><summary> Show handy scripts </summary>

```powershell
@(
  @{ name="inputs.tests.json";  obj=@{ action="run-unit-tests"; minimum_supported_lv_version="2021"; supported_bitness="64"; log_level="DEBUG" } }
  @{ name="inputs.build32.json"; obj=@{ action="build-lvlibp"; supported_bitness="32"; log_level="INFO" } }
  @{ name="inputs.build64.json"; obj=@{ action="build-lvlibp"; supported_bitness="64"; log_level="INFO" } }
  @{ name="inputs.package.json"; obj=@{ action="build-vi-package"; log_level="INFO" } }
) | ForEach-Object {
  $_.obj | ConvertTo-Json | Out-File -Encoding utf8 $_.name
  Write-Host "Wrote $($_.name)"
}
```
</details>

**See also:** [[Runner Provisioning Contract]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[Hello LV Addon — Sample Skeleton|Next: Hello LV Addon — Sample Skeleton →]]
