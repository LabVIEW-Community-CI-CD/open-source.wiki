# Adoption & Fork Model
<a name="top"></a>
> **Summary:** How forks inherit the centralized pipeline and auto‑branding to ensure artifact provenance.  
> **Status:** ✅ Stable

## Fork Lifecycle

```mermaid
graph LR;
  F["'User Forks Repo'"]; --> EA["'Enable Actions'"];;
  EA --> SR["'Self-Hosted Runner Ready'"];;
  SR --> CI["'Run CI'"];;
  CI --> AB["'Auto-Brand Artifacts'"];;
  CI --> UI["'Update to latest actions'"];;
  UI --> CI;
```

```mermaid
graph LR;
  F["'User Forks Repo'"]; --> EA["'Enable Actions'"];;
  EA --> SR["'Self‑Hosted Runner ready'"];;
  SR --> CI["'Run CI (same actions)'"];;
  CI --> AB["'Auto‑Brand Artifacts'"];;
  CI --> UI["'Update to latest actions'"];;
  UI --> CI;
```

### Official vs Fork (At a Glance)
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | NI / project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Case Studies - Icon Editor & Actor Framework]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)
