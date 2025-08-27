# Troubleshooting Signals
<a id="top"></a>

> **Summary:** Symptom → cause → check → fix matrix and decision trees for rapid incident triage.

**Status:** ⚠️ Evolving (expanded as new signals emerge)

## Triage Matrix
<details><summary> Show triage matrix </summary>

| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing from PATH | Run `g-cli --help` on runner | Re‑apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Missing dependency on runner | Verify VIPM applied; compare VIPC | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP output lists missing | Add to `.lvproj`; re‑run gate |
| Only one bitness packaged | One build leg skipped/failed | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Check package metadata | Accept (by design) |
| Add‑on not recognized after install | Missing/wrong `lvaddoninfo.json` | Inspect descriptor & name | Fix descriptor; reinstall |
| PPLs not found at runtime | PPLs not under LVAddons `Targets` | Inspect package contents | Place under `Targets/win32` or `Targets/win64` |
| Version differences across LV | Folder naming/compatibility | Check min version & folder names | Adjust descriptor; normalize names |

</details>

## Decision Trees
<details><summary> Show decision trees </summary>

```mermaid
flowchart TD
 A[Gate failed] --> B{Message?}
 B -->|MissingInProject| C[Add missing files to .lvproj] --> Z[Re-run gate]
 B -->|g-cli not found| D[Apply VIPC; fix PATH] --> Z
 B -->|Dev Mode ON| E[Toggle Dev Mode OFF] --> Z
```
```mermaid
flowchart TD
 A[Tests failed] --> B{Type?}
 B -->|Assertion| C[Fix test or code] --> Z[Re-run tests]
 B -->|Environment| D[Runner deps mismatch] --> E[Apply VIPC; confirm versions] --> Z
 B -->|No tests discovered| F[Check paths & inputs] --> Z
```
```mermaid
flowchart TD
 A[Packaging/Release failed] --> B{Issue?}
 B -->|Missing x86/x64| C[Fix failing build leg] --> Z[Re-run packaging]
 B -->|Repack error| D[Verify VIPM installed/logs] --> Z
 B -->|Version mismatch| E[Align metadata; rebuild both legs] --> Z
```

</details>

**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[CI Log Snippets & Triage Examples|← Previous: CI Log Snippets & Triage Examples]] • [[Home|Home]] • [[Signals Catalog|Next: Signals Catalog →]]
