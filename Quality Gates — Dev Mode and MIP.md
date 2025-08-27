<a id="top"></a>

> **Summary** — Enforce **Dev Mode ON + MIP** before tests/build; **Dev Mode OFF** before package. **✅ Stable**

# Quality Gates — Dev Mode and MIP

## Gate Placement
<details><summary>🔒 Show sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Toggle Dev Mode = ON
  WF->>LV: Run MIP check
  alt MIP fails
    WF-->>WF: Fail fast; list missing items
  else MIP passes
    WF->>LV: Run unit tests
    WF->>LV: Build PPLs
    WF->>WF: Toggle Dev Mode = OFF
  end
```
</details>

### Common Pitfalls
| Pitfall | Symptom | Resolution |
|---|---|---|
| Dev Mode left ON | Packaging includes dev state | Explicit OFF before package |
| MIP skipped | False‑green tests | Always pair Dev Mode ON + MIP |
| G‑CLI missing | Dispatcher fails early | Apply VIPC; verify PATH |

**See also:** [[Troubleshooting Signals]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Action Contracts (API)|← Previous: Action Contracts (API)]] • [[Home|Home]] • [[Packaging & Release Artifacts|Next: Packaging & Release Artifacts →]]
