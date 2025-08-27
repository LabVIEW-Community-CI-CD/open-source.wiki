# Release Semantics & Versioning
<a name="top"></a>
> **Summary:** Event semantics for PRs, main merges, and tags; how artifacts and releases are produced.  
> **Status:** ✅ Stable

## Event Semantics

```mermaid
graph LR;
  PR["'PR'"]; --> ART["'Artifacts (preview)'"];;
  MAIN["'main merge'"]; --> DRAFT["'Draft Release + .vip'"];;
  TAG["'Tag'"]; --> PUB["'Published Release'"];;
```

| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph LR;
   PR["'PR'"]; --> ART["'Artifacts (preview)'"];;
   MAIN["'main merge'"]; --> DRAFT["'Draft Release + .vip'"];;
   TAG["'Tag'"]; --> PUB["'Published Release'"];;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Matrix Strategy Patterns]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)
