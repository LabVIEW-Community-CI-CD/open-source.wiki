<a name="top"></a>
# Local Parity How‑To

> **Summary:** Run the same dispatcher code paths locally to reproduce CI behavior and iterate quickly.

**Status:** ✅ Stable

## 1) Preflight (Environment Parity)
```powershell
pwsh -NoProfile -File .\tools\Validate-ActionContract.ps1 -InputJsonPath .\inputs.json
g-cli --help
pwsh -v
node -v
```

## 2) Prepare Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## 3) Invoke the Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## 4) Integrity Gates (Dev Mode + MIP)
Dev Mode ON → MIP → Tests → Build → Dev Mode OFF → Package.

## 5) Artifacts & Logs
| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip` |

## 6) LVAddons Parity
Validate `lvaddoninfo.json`, `Targets/win32` & `Targets/win64` PPL placement; first‑load compile is expected.

## 7) Common Local Pitfalls
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher can’t start LV | Version/bitness not installed | Verify paths/versions | Install required LV |
| `g-cli` not found | PATH mismatch | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dep mismatch | Compare VIPC/apply logs | Re‑apply VIPC |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[CI Log Snippets & Triage Examples]] • [[Troubleshooting Signals]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[Hello LV Addon — Sample Skeleton|Next: Hello LV Addon — Sample Skeleton →]]
