# Case Studies - Icon Editor & Actor Framework
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)
- Public repo: https://github.com/ni/labview-icon-editor
- **Before:** per-repo bespoke scripts; non-uniform artifacts.
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).
- Reproducible builds (VIPC + G-CLI + dispatcher).
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per-repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged `.vip` |
| Release | Manual | Draft on `main`, publish on tag |
</details>

## Actor Framework (first consumer)
- Adopted the shared actions after the Icon Editor pilot.
- Benefited from: **uniform gates**, **shared packaging**, and **artifact naming**.
- Result: Less boilerplate in repo, quicker release readiness.

### Lessons learned
- Centralize early gates (Dev Mode + MIP) to prevent false greens.
- Keep package layout aligned with **LVAddons** (descriptor + `Targets`).
- Use matrix builds to surface bitness/compatibility issues early.

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)
