# Workflow Semantics & Reusable Actions
<a name="top"></a>
> **Summary:** Pipeline semantics and stage contracts; how reusable actions are orchestrated across matrix legs.  
> **Status:** ✅ Stable

## Pipeline Stages (Visual)

```mermaid
graph LR;
  A["'Repo Event'"]; --> G["'Integrity Gate (Dev Mode ON + MIP)'"];;
  G --> T["'Unit Tests'"];;
  T --> B1["'Build PPL x64'"];;
  T --> B2["'Build PPL x86'"];;
  B1 --> P["'VIPM Package (Merge)'"];;
  B2 --> P;
  P --> R["'Release / Artifacts'"];;
```

```mermaid
graph LR;
  A["'Repo Event'"]; --> G["'Integrity Gate (Dev Mode ON + MIP)'"];;
  G --> T["'Unit Tests'"];;
  T --> B1["'Build PPL x64'"];;
  T --> B2["'Build PPL x86'"];;
  B1 --> P["'VIPM Package Merge x86/x64'"];;
  B2 --> P;
  P --> R["'Release / Artifacts'"];;
```

### Stage Contracts (Summary)
| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project items; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged artifacts) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned or missing artifact blocks release |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Action Contracts (API)]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)
