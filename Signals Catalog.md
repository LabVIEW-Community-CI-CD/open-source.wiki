<a name="top"></a>
# Signals Catalog

> **Summary:** Canonical IDs for frequent CI signals with causes and next steps.

**Status:** ✅ Stable

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Files not added to `.lvproj` | Add to project; re‑run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in unit tests | Test regressions | Reproduce locally; fix tests |
| SIG-PKG-004 | Package | `Missing: PPL_x86` | One build leg failed/skipped | Fix matrix leg; re‑run packaging |
| SIG-DEV-005 | Gate/Package | `Dev Mode must be OFF for packaging` | Dev Mode left ON | Ensure OFF before package |
| SIG-LVADDONS-006 | Package | Add‑on not recognized | Missing `lvaddoninfo.json` | Ensure descriptor present & correct |
| SIG-LVADDONS-007 | Layout | PPLs not under LVAddons `Targets` | Misconfigured package map | Place under `Targets/win32` & `win64` |
| SIG-LVADDONS-008 | Compatibility | Visible in older LV, not newer | `MinimumSupportedLVVersion` too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First‑load very slow | Expected initial compile | Warm cache once |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Troubleshooting Signals|← Previous: Troubleshooting Signals]] • [[Home|Home]] • [[Release Hygiene Checklist|Next: Release Hygiene Checklist →]]
