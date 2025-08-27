<a id="top"></a>

> **Summary** — PRs produce preview artifacts; `main` merges draft releases; **tags publish** full releases. **✅ Stable**

# Release Semantics & Versioning

## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

<details><summary>🗓️ Show timeline</summary>

```mermaid
graph LR;
 PR["''PR''"] -- ART["''Artifacts ('preview')''"];
 MAIN["''main merge''"] -- DRAFT["''Draft Release + .vip''"];
 TAG["''Tag''"] -- PUB["''Published Release''"];
```
</details>

**See also:** [[Packaging & Release Artifacts]] • [[Matrix Strategy Patterns]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[LVAddons — System-level Installation|← Previous: LVAddons — System-level Installation]] • [[Home|Home]] • [[Matrix Strategy Patterns|Next: Matrix Strategy Patterns →]]
