# Signals Catalog
<a id="top"></a>

> **Summary:** Canonical IDs for frequent CI signals with patterns, causes, and next steps.

**Status:** ⚠️ Evolving (IDs grow over time)

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH; see [[CI Log Snippets & Triage Examples]] |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Files not added to `.lvproj` | Add items; re-run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in unit test summary | Test regressions | Reproduce locally with dispatcher; fix tests |
| SIG-PKG-004 | Package | `Missing: PPL_x86 -> NOT FOUND` | One build leg failed/skipped | Fix matrix leg; re-run packaging |
| SIG-DEV-005 | Gate/Package | `Dev Mode must be OFF for packaging` | Dev Mode left ON | Ensure OFF before package |
| SIG-LVADDONS-006 | Package | Add‑on not recognized post‑install | Missing `lvaddoninfo.json` or wrong `AddonName` | Ensure descriptor present and matches folder |
| SIG-LVADDONS-007 | Layout | PPLs in LabVIEW folder (not LVAddons `Targets`) | Misconfigured package map | Map PPLs to `Targets/win32` & `Targets/win64` |
| SIG-LVADDONS-008 | Compat | Visible in older LV, not newer | Min version too high | Adjust descriptor |
| SIG-LVADDONS-009 | Perf | First‑load very slow | Expected compile/cache | Warm cache once |

**See also:** [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Troubleshooting Signals|← Previous: Troubleshooting Signals]] • [[Home|Home]] • [[Release Hygiene Checklist|Next: Release Hygiene Checklist →]]
