<a name="top"></a>
# Troubleshooting Signals

> **Summary:** Decision trees and triage matrices for the most common CI failures.

**Status:** ✅ Stable

## Decision Trees

### Gate Failures
```mermaid
graph TD;
A[Gate failed] --> B{Message?};
B -->|MissingInProject| C["Add missing files to .lvproj"] --> Z["Re-run gate"];
B -->|g-cli not found| D["Apply VIPC; fix PATH"] --> Z;
B -->|Dev Mode ON| E[Toggle Dev Mode OFF] --> Z;
```

### Test Failures
```mermaid
graph TD;
A[Tests failed] --> B{Type?};
B -->|Assertion| C[Fix test or code] --> Z["Re-run tests"];
B -->|Environment| D[Runner deps mismatch] --> E["Apply VIPC; confirm versions"] --> Z;
B -->|No tests discovered| F["Check paths & inputs"] --> Z;
```

### Packaging/Release Failures
```mermaid
graph TD;
A["Packaging/Release failed"] --> B{Issue?};
B -->|Missing x86/x64| C[Fix failing build leg] --> Z["Re-run packaging"];
B -->|Repack error| D["Verify VIPM installed/logs"] --> Z;
B -->|Version mismatch| E["Align metadata; rebuild both legs"] --> Z;
```

## Triage Matrix

| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing from PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Missing dependency on runner | VIPC applied? | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP output lists missing | Add to `.lvproj` |
| Only one bitness packaged | One build leg skipped/failed | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Check package metadata | Accept (by design) |
| Add‑on not recognized after install | Missing `lvaddoninfo.json` | Check descriptor/name | Fix descriptor; reinstall |
| PPLs not found at runtime | Not under LVAddons `Targets` | Inspect package | Place PPLs under `Targets` |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[CI Log Snippets & Triage Examples|← Previous: CI Log Snippets & Triage Examples]] • [[Home|Home]] • [[Signals Catalog|Next: Signals Catalog →]]
