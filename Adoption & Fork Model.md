<a name="top"></a>
# Adoption & Fork Model

> **Summary:** How forks inherit the pipeline safely with auto‑branding for release identity.

**Status:** ✅ Stable

## Fork Lifecycle

```mermaid
graph TB;
F[User Forks Repo] --> EA[Enable Actions];
EA --> SR["Self-Hosted Runner ready"];
SR --> CI["Run CI (same actions)"];
CI --> AB["Auto-Brand Artifacts"];
CI --> UI[Update to latest actions];
UI --> CI;
```

### Official vs Fork (At a Glance)

| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Case Studies - Icon Editor & Actor Framework]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Matrix Strategy Patterns|← Previous: Matrix Strategy Patterns]] • [[Home|Home]] • [[Local Parity How-To|Next: Local Parity How-To →]]
