# Signals Catalog
<a name="top"></a>
> **Summary:** Canonical IDs for frequent CI signals with pattern and next‑step guidance.  
> **Status:** ⚠️ Evolving

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Items not in `.lvproj` | Add to project; re‑run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in summary | Test regressions | Reproduce via dispatcher; fix |
| SIG-PKG-004 | Package | `Missing: PPL_x86 -> NOT FOUND` | One build leg failed | Fix matrix leg; re‑package |
| SIG-DEV-005 | Gate | `Dev Mode must be OFF` | Dev Mode left ON | Toggle OFF before packaging |
| SIG-LVADDONS-006 | Package | Add‑on not recognized post‑install | Missing `lvaddoninfo.json` | Ensure descriptor matches folder |
| SIG-LVADDONS-007 | Layout | PPLs in LabVIEW folder | Misconfigured map | Map to LVAddons `Targets/{win32,win64}` |
| SIG-LVADDONS-008 | Compatibility | Visible in older LV only | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First‑load slow | Expected compile | Warm cache once |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Troubleshooting Signals]]

[↑ Back to Top](#top)
