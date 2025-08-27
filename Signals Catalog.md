<a id="top"></a>

> **Summary** — Canonical IDs for frequent CI signals to standardize triage and issues. **✅ Stable**

# Signals Catalog

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH; see [[CI Log Snippets & Triage Examples]] |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Files not added to `.lvproj` | Add items to project; re-run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in unit test summary | Test regressions | Reproduce locally; fix tests |
| SIG-PKG-004 | Package | `Missing: PPL_x86 -> NOT FOUND` | One build leg failed/skipped | Fix matrix leg; re-run packaging |
| SIG-DEV-005 | Gate/Package | `Dev Mode must be OFF for packaging` | Dev Mode left ON | Ensure OFF before package |
| SIG-LVADDONS-006 | Package | Add‑on not recognized post‑install | Missing `lvaddoninfo.json` or wrong `AddonName` | Ensure descriptor present and matches folder |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured package map | Map PPLs to `Targets/win32` & `Targets/win64` under LVAddons |
| SIG-LVADDONS-008 | Compatibility | Add‑on visible in older LV, not newer | Minimum version too high | Adjust descriptor minimum |
| SIG-LVADDONS-009 | Performance | First‑load very slow | Expected compile on first load | Warm cache by opening key VIs once |

**See also:** [[CI Log Snippets & Triage Examples]] • [[Troubleshooting Signals]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Troubleshooting Signals|← Previous: Troubleshooting Signals]] • [[Home|Home]] • [[Release Hygiene Checklist|Next: Release Hygiene Checklist →]]
