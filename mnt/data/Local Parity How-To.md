# Local Parity How-To
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)