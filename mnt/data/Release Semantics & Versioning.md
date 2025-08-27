# Release Semantics & Versioning
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph LR;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)