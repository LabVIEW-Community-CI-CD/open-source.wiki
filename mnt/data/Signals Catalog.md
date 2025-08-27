# Signals Catalog
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)