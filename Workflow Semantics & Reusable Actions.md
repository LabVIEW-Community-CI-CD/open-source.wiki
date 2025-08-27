<a id="top"></a>

> **Summary** — Contractual stages: **Gate → Tests → Build → Package → Release**. **✅ Stable**

# Workflow Semantics & Reusable Actions

## Pipeline Stages (Visual)
<details><summary>📈 Show pipeline</summary>

```mermaid
graph LR;
 A["''Repo Event''"] -- G["''Integrity Gate ('Dev Mode ON + MIP')''"];
 G -- T["''Unit Tests''"];
 T -- B1["''Build PPL x64''"];
 T -- B2["''Build PPL x86''"];
 B1 -- P["''VIPM Package ('Merge')''"];
 B2 -- P;
 P -- R["''Release / Artifacts''"];
```
</details>

### Stage Contracts (Summary)
| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project membership; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged artifacts) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned or missing artifact |

**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP|Quality Gates]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Runner Provisioning Contract|← Previous: Runner Provisioning Contract]] • [[Home|Home]] • [[Action Contracts (API)|Next: Action Contracts (API) →]]
