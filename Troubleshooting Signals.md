<a id="top"></a>

> **Summary** — Symptom → Cause → Quick Check → Fix matrix, with decision trees for gate/tests/package failures. **✅ Stable**

# Troubleshooting Signals

## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing from PATH | `g-cli --help` | Re‑apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner missing dependency | Compare VIPC/apply logs | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP lists missing | Add to `.lvproj`; re‑run gate |
| Only one bitness packaged | One leg skipped/failed | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Check package metadata | Accept (by design) |
| Add‑on not recognized after install | Missing/wrong `lvaddoninfo.json` | Inspect descriptor | Fix descriptor; reinstall |
| PPLs not found at runtime | PPLs not under LVAddons `Targets` | Inspect package contents | Place PPLs under `Targets/win32` or `win64` |

## Decision Trees
<details><summary>🧭 Gate Failures</summary>

```mermaid
graph LR;
 A["''Gate failed''"] -- B{"Message?"};
 B --|MissingInProject| C["''Add missing files to .lvproj''"] -- Z["''Re-run gate''"];
 B --|g-cli not found| D["''Apply VIPC; fix PATH''"] -- Z;
 B --|Dev Mode ON| E["''Toggle Dev Mode OFF''"] -- Z;
```
</details>

<details><summary>🧪 Test Failures</summary>

```mermaid
graph LR;
 A["''Tests failed''"] -- B{"Type?"};
 B --|Assertion| C["''Fix test or code''"] -- Z["''Re-run tests''"];
 B --|Environment| D["''Runner deps mismatch''"] -- E["''Apply VIPC; confirm versions''"] -- Z;
 B --|No tests discovered| F["''Check paths & inputs''"] -- Z;
```
</details>

<details><summary>📦 Packaging/Release Failures</summary>

```mermaid
graph LR;
 A["''Packaging/Release failed''"] -- B{"Issue?"};
 B --|Missing x86/x64| C["''Fix failing build leg''"] -- Z["''Re-run packaging''"];
 B --|Repack error| D["''Verify VIPM installed/logs''"] -- Z;
 B --|Version mismatch| E["''Align metadata; rebuild both legs''"] -- Z;
```
</details>

**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]] • [[Quality Gates — Dev Mode and MIP|Quality Gates]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[CI Log Snippets & Triage Examples|← Previous: CI Log Snippets & Triage Examples]] • [[Home|Home]] • [[Signals Catalog|Next: Signals Catalog →]]
