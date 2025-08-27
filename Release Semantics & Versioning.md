<a name="top"></a>
# Release Semantics & Versioning

> **Summary:** Defines PR/main/tag behaviors and release outputs.

**Status:** ✅ Stable

## Event Semantics

| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph LR;
PR[PR] --> ART["Artifacts (preview)"];
MAIN[main merge] --> DRAFT["Draft Release + .vip"];
TAG[Tag] --> PUB[Published Release];
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Packaging & Release Artifacts]] • [[Matrix Strategy Patterns]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[LVAddons — System-level Installation|← Previous: LVAddons — System-level Installation]] • [[Home|Home]] • [[Matrix Strategy Patterns|Next: Matrix Strategy Patterns →]]
