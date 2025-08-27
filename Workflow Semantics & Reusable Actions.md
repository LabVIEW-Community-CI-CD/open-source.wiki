# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Summary:** Semantics of each pipeline stage and how reusable actions compose a full build‑test‑package flow.

**Status:** ✅ Stable

## Pipeline Stages (Visual)
<details><summary> View stage diagram </summary>

```mermaid
flowchart LR
  A[Repo Event] --> G[Integrity Gate (Dev Mode ON + MIP)]
  G --> T[Unit Tests]
  T --> B1[Build PPL x64]
  T --> B2[Build PPL x86]
  B1 --> P[VIPM Package (Merge)]
  B2 --> P
  P --> R[Release / Artifacts]
```
![Pipeline Stages (PNG)](sandbox:/mnt/data/fig-pipeline.png)
</details>

## Stage Contracts (Summary)
<details><summary> View stage contracts table </summary>

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project membership; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged artifacts) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned or missing artifact blocks release |

</details>

**See also:** [[Action Contracts (API)]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Runner Provisioning Contract|← Previous: Runner Provisioning Contract]] • [[Home|Home]] • [[Action Contracts (API)|Next: Action Contracts (API) →]]
