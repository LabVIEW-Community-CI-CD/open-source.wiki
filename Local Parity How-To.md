<a id="top"></a>

> **Summary** — Reproduce CI locally with the dispatcher; mirror gates, matrix legs, and artifact paths. **✅ Stable**

# Local Parity How‑To

## 1) Preflight (Environment Parity)
<details><summary>🔎 Checks</summary>

```powershell
# Contract validator + health
pwsh -NoProfile -File .\tools\Validate-ActionContract.ps1 -InputJsonPath .\inputs.json
g-cli --help
pwsh -v
node -v
```
</details>

## 2) Prepare Inputs (JSON)
```json
{ "action":"run-unit-tests","minimum_supported_lv_version":"2021","supported_bitness":"64","log_level":"DEBUG","dry_run":false }
```

## 3) Invoke the Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

**Matrix emulation:**
```powershell
foreach ($b in @("32","64")) { 
  $inp = @{ action="build-lvlibp"; supported_bitness=$b; log_level="INFO" } | ConvertTo-Json
  $tmp = "inputs.tmp.json"; $inp | Out-File -Encoding utf8 $tmp
  pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath $tmp
}
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.package.json
```

## 4) Integrity Gates (Dev Mode + MIP)
Ensure **Dev Mode ON → MIP → Tests → Build → Dev Mode OFF → Package**.

## 5) Artifacts & Logs
| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip` |

## 6) LVAddons Parity
Validate **lvaddoninfo.json**, `Targets/win32` & `win64` placement, and first‑load compile expectations.

**See also:** [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[Hello LV Addon — Sample Skeleton|Next: Hello LV Addon — Sample Skeleton →]]
