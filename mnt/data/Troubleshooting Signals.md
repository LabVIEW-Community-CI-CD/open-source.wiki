# Troubleshooting Signals
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph LR;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph LR;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph LR;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)