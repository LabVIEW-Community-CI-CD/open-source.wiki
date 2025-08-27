# Release Semantics & Versioning
<a id="top"></a>

> **Summary:** Event semantics for PR, main merges, and tags, including artifact and release outcomes.

**Status:** ✅ Stable

## Event Semantics
<details><summary> Show event table </summary>

| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

</details>

```mermaid
flowchart LR
  PR[PR] --> ART[Artifacts (preview)]
  MAIN[main merge] --> DRAFT[Draft Release + .vip]
  TAG[Tag] --> PUB[Published Release]
```

**See also:** [[Packaging & Release Artifacts]] • [[Matrix Strategy Patterns]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[LVAddons — System-level Installation|← Previous: LVAddons — System-level Installation]] • [[Home|Home]] • [[Matrix Strategy Patterns|Next: Matrix Strategy Patterns →]]
