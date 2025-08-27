# Local Parity How‑To
<a name="top"></a>
> **Summary:** Reproduce CI locally with the same dispatcher, inputs, and gate sequencing; validate LVAddons layout.  
> **Status:** ✅ Stable

## Preflight (Environment Parity)
```powershell
g-cli --help
pwsh -v
node -v
```

## Prepare Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```
```json
{ "action": "build-lvlibp", "supported_bitness": "32", "log_level": "INFO" }
```
```json
{ "action": "build-vi-package", "log_level": "INFO" }
```

## Invoke the Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Integrity Gates (Dev Mode + MIP)
- Dev Mode ON → MIP → Tests → Build → Dev Mode OFF → Package

## Artifacts & Logs
| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip` |

## LVAddons Parity
- Ensure `lvaddoninfo.json` present; PPLs under `Targets\\win32` and `Targets\\win64`.

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]

[↑ Back to Top](#top)
