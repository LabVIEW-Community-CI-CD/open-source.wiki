# Adoption & Fork Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)