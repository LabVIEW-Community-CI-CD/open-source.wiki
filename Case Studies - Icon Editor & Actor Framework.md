<a id="top"></a>
# Case Studies – Icon Editor & Actor Framework

> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**. Centralized actions replaced per-repo scripts, improved determinism, and standardized release artifacts.

**Status:** ⚠️ Evolving

## Icon Editor (pilot)
- Public repo: **ni/labview-icon-editor** — used as the first adopter of the centralized CI approach.  
  Link: https://github.com/ni/labview-icon-editor
- **Before:** per-repo bespoke scripts, harder maintenance, non-uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

**Highlights**
- Faster triage (consistent logs & signals).
- Reproducible builds (VIPC + G-CLI + dispatcher).
- Channelized releases (PR artifacts vs tag releases).

<details>
<summary>📌 Outcome snapshot (table)</summary>

| Area | Before (per-repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions + dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged `.vip` |
| Release | Manual | Draft on `main`, publish on tag |
</details>

## Actor Framework (first consumer)
- Adopted the shared actions after the Icon Editor pilot.
- Benefited from: **uniform gates**, **shared packaging**, and **artifact naming**.
- Result: Less boilerplate in repo, quicker release readiness.

**Lessons learned**
- Centralize early gates (Dev Mode + MIP) to prevent false greens.
- Keep package layout aligned with **LVAddons** (descriptor + `Targets`).
- Use matrix builds to surface bitness/compatibility issues early.

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:41 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[CI Log Snippets & Triage Examples|Next: CI Log Snippets & Triage Examples →]]
