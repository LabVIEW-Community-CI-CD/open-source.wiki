# LVAddons — System-level Installation
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Source-of-truth: system-level root(s) for LabVIEW add-ons; layout, tokens, descriptor, targets, and editor tips.

<a id="top"></a>


## Overview and Benefits
- System-level location for drivers, toolkits, add-ons.
- LabVIEW 2022 Q3+ can load add-ons from LVAddons.
- Upgrade LabVIEW without reinstalling add-ons; upgrade add-ons on your schedule.

## Root and Tokens
- Default root: C:\\Program Files\\NI\\LVAddons
- Custom root: LVAddons.CustomLocation
- Additional roots: LVAddons.AdditionalLocations (semicolon-separated)
- Per-target LibraryPaths: LocalHost.LibraryPaths, NI.RT.LINUX.PXI.LibraryPaths, NI.RT.CDAQ.Linux.LibraryPaths

## Symbolic Path Resolution
```mermaid
graph TD;
 SP["'''Symbolic Path ('')'''"] --> LV["'''LabVIEW folder'''"];
 SP --> LP["'''LibraryPaths ('per-target')'''"];
 SP --> LA["'''Active LVAddons'''"];
 LA --> V["'''Highest compatible version'''"];
 V --> R["'''Selected files'''"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'''LVAddons Root'''"] --> Addon["'''Add-on Folder'''"];
 Addon --> Ver["'''Version Folder'''"];
 Ver --> VIL["'''vi.lib/...'''"];
 Ver --> T32["'''Targets/win32/...'''"];
 Ver --> T64["'''Targets/win64/...'''"];
 Ver --> RES["'''resource/...'''"];
 Ver --> EX["'''examples/...'''"];
```

## Descriptor (lvaddoninfo.json)
- Required: AddonName (matches folder), ApiVersion (e.g., v1), MinimumSupportedLVVersion (e.g., 22.3 or later)
- Optional: SupportedBitness (32 or 64); prefer Targets folders on desktop (2023 Q3+)

```json
{
  "AddonName": "viawin",
  "ApiVersion": "v1",
  "MinimumSupportedLVVersion": "24.0"
}
```

## File Requirements and PPL
- Separate compiled code from source
- Save version <= minimum supported version
- PPL setting: Allow future versions to load (Advanced)
- Place PPLs under Targets/win32 and Targets/win64


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)