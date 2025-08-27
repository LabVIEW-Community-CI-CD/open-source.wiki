# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph LR;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)