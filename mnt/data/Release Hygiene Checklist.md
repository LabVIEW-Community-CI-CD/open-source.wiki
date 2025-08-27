# Release Hygiene Checklist
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Print-friendly checks before publishing a tag: gates, artifacts, metadata, LVAddons layout.

<a id="top"></a>


| Check | Pass? | Notes |
|---|---|---|
| Gate passed (Dev Mode + MIP) | ☐ | |
| Tests green on all matrix legs | ☐ | |
| PPL artifacts present for x86 and x64 | ☐ | |
| .vip merged package present | ☐ | |
| Metadata correct (branding, version) | ☐ | |
| Dev Mode OFF during packaging | ☐ | |
| lvaddoninfo.json present and valid | ☐ | |
| LVAddons layout correct (vi.lib, Targets) | ☐ | |
| PPL flag 'Allow future versions to load' set | ☐ | |
| First-load compile sanity checked | ☐ | |


**See also:** [[Packaging & Release Artifacts]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)