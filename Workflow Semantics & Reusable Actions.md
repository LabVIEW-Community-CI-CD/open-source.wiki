<a name="top"></a>
# Workflow Semantics & Reusable Actions

> **Summary:** Defines stage semantics and how reusable actions implement them.

**Status:** ✅ Stable

## Pipeline Stages (Visual)

```mermaid
graph LR;
A[Repo Event] --> G["Integrity Gate (Dev Mode ON + MIP)"];
G --> T[Unit Tests];
T --> B1[Build PPL x64];
T --> B2[Build PPL x86];
B1 --> P["VIPM Package Merge x86/x64"];
B2 --> P;
P --> R["Release / Artifacts"];
```

### Stage Contracts (Summary)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project membership; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned/missing artifact blocks release |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Runner Provisioning Contract|← Previous: Runner Provisioning Contract]] • [[Home|Home]] • [[Action Contracts (API)|Next: Action Contracts (API) →]]
