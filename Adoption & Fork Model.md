# Adoption & Fork Model
<a id="top"></a>

> **Summary:** Standard fork adoption patterns and artifact branding conventions across repositories.

**Status:** ✅ Stable

## Fork Lifecycle
```mermaid
flowchart TB
  F[User Forks Repo] --> EA[Enable Actions]
  EA --> SR[Self-Hosted Runner Ready]
  SR --> CI[Run CI]
  CI --> AB[Auto-Brand Artifacts]
  CI --> UI[Update to latest actions]
  UI --> CI
```

### Official vs Fork (At a Glance)
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | NI / project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

**See also:** [[Packaging & Release Artifacts]] • [[Case Studies - Icon Editor & Actor Framework]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Matrix Strategy Patterns|← Previous: Matrix Strategy Patterns]] • [[Home|Home]] • [[Local Parity How-To|Next: Local Parity How-To →]]
