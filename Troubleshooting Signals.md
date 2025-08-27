# Troubleshooting Signals
<a name="top"></a>
> **Summary:** Symptom → cause → check → fix tables and decision trees for fast diagnosis.  
> **Status:** ⚠️ Evolving

## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner missing dependency | Verify VIPC; compare | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP output | Add to `.lvproj`; re‑run gate |
| Only one bitness packaged | One leg failed/skipped | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Package metadata | Accept (by design) |

## Decision Trees
### Gate Failures
```mermaid
graph LR;
  A["'Gate failed'"]; --> B{{Message?}};
  B -->|MissingInProject| C["'Add missing files to .lvproj'"]; --> Z["'Re-run gate'"];;
  B -->|g-cli not found| D["'Apply VIPC; fix PATH'"]; --> Z;
  B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"]; --> Z;
```
### Test Failures
```mermaid
graph LR;
  A["'Tests failed'"]; --> B{{Type?}};
  B -->|Assertion| C["'Fix test or code'"]; --> Z["'Re-run tests'"];;
  B -->|Environment| D["'Runner deps mismatch'"]; --> E["'Apply VIPC; confirm versions'"]; --> Z;
  B -->|No tests discovered| F["'Check paths & inputs'"]; --> Z;
```
### Packaging/Release Failures
```mermaid
graph LR;
  A["'Packaging/Release failed'"]; --> B{{Issue?}};
  B -->|Missing x86/x64| C["'Fix failing build leg'"]; --> Z["'Re-run packaging'"];;
  B -->|Repack error| D["'Verify VIPM installed/logs'"]; --> Z;
  B -->|Version mismatch| E["'Align metadata; rebuild both legs'"]; --> Z;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[CI Log Snippets & Triage Examples]]
- [[Signals Catalog]]

[↑ Back to Top](#top)
