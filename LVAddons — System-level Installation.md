<a name="top"></a>
# LVAddons — System-level Installation for LabVIEW Drivers, Toolkits, and Add‑ons

> **Summary:** Source‑of‑truth for LVAddons: layout, descriptor, tokens, symbolic paths, file and PPL requirements.

**Status:** ✅ Stable

## Overview
LVAddons is a system‑level installation location for LabVIEW drivers, toolkits, and other add‑ons. LabVIEW **2022 Q3 and later** can load add‑ons from LVAddons. Newer LabVIEW versions automatically use compatible add‑ons installed in LVAddons, so you do **not** need to reinstall add‑ons after upgrading LabVIEW.

## Benefits
- Upgrading LabVIEW does not require re‑installing drivers/add‑ons that are in LVAddons.  
- Newer LabVIEW versions will use add‑ons previously installed for older versions (when compatible).  
- Upgrade add‑ons only when you want new capabilities or bug fixes.

## Location of LVAddons
- **Default root**: `C:\Program Files\NI\LVAddons`  
- **Custom root**: set via `LVAddons.CustomLocation` (LabVIEW pref token)  
- **Additional roots** (semicolon‑separated): `LVAddons.AdditionalLocations`  
- **Per‑target LibraryPaths** (semicolon‑separated):  
  - `LocalHost.LibraryPaths`  
  - `NI.RT.LINUX.PXI.LibraryPaths`  
  - `NI.RT.CDAQ.Linux.LibraryPaths`

## Using LVAddons
Install and use add‑ons similarly to those under the LabVIEW folder. On **first use**, VIs will compile and cache (compiled code must be separated from source), so initial load may take longer. Compiled code is cached per LabVIEW version.

## Creating LVAddons

### File Structure
Create a uniquely named add‑on folder under LVAddons. NI recommends:
1. Short folder name (e.g., `nidaqmx`) to avoid long paths.  
2. Company prefix to avoid name collisions.  
3. Append `32` or `64` for bitness‑specific add‑ons.

Inside the add‑on folder, create a **version folder** (e.g., `1`). LabVIEW uses the **highest** version that supports the running LabVIEW. *Note:* Currently version folders may be ordered **alphabetically** rather than numerically when selecting the highest version.

Within the version folder, you may include directories mirroring LabVIEW’s layout:
1. `examples`  
2. `help`  
3. `instr.lib`  
4. `manuals`  
5. `menus`  
6. `project`  
7. `ProjectTemplates`  
8. `resource`  
   - `resource\dialog\QuickDrop\plugins` supported in **LabVIEW 2025 Q1+**  
9. `Targets\NI\RT`  
10. `Targets\win` (**2023 Q3+**)  
11. `Targets\win32` (**2023 Q3+**)  
12. `Targets\win64` (**2023 Q3+**)  
13. `Targets\linux` (**2023 Q3+**)  
14. `templates`  
15. `vi.lib`  
16. `vi.lib\_probes`  

### JSON Descriptor File (`lvaddoninfo.json`)
Placed in the **version** folder. LabVIEW uses it to identify the add‑on and the minimum supported LV version.

**Required**  
1. `AddonName`: must match the add‑on folder name.  
2. `ApiVersion`: required but not currently used. NI recommends `"v"` + version folder name.  
3. `MinimumSupportedLVVersion`: e.g., `"24.0"`. Use `"22.3"` or later since LVAddons is supported only from **2022 Q3**.

**Optional**  
- `SupportedBitness`: `32` or `64`. Omit means both. For **2023 Q3+**, prefer desktop `Targets` folders instead of this attribute.

**Example (`VI Analyzer`)**
```json
{
  "AddonName": "viawin",
  "ApiVersion": "v1",
  "MinimumSupportedLVVersion": "24.0"
}
```

### Symbolic Paths
Older LabVIEW resolved symbolic paths (like `<vi.lib>`) to a single folder. Newer versions resolve to a **list** of locations. LabVIEW virtually combines all `vi.lib` folders under LVAddons with the LabVIEW folder.

To inspect, use: `vi.lib\Utility\Symbolic Paths\Build and Resolve Symbolic Path.vi`.

**Precedence (resolution):**
1. LabVIEW folder  
2. LibraryPaths (first wins)  
3. Active LVAddons (first wins)

**Active LVAddons selection:**
1. Highest version folder compatible with the current LV version/bitness  
2. Across roots: **last wins**

### File Requirements
- VIs/libraries/classes must **separate compiled code** from source files.  
- Save versions must be ≤ the add‑on’s minimum supported version. LabVIEW **2024 Q3+** can save back to older versions more easily.

### Packed Library (PPL) Considerations
- Enable **“Allow future versions of LabVIEW to load this packed library”** (PPL Properties → Advanced).  
- Place 32‑bit and 64‑bit PPLs under their respective `Targets` folders (desktop **2023 Q3+**).

## Editor Tips When Developing for LVAddons
Develop in a source‑controlled path (e.g., `C:\dev\MyAddon`) while LabVIEW loads from LVAddons. Use pref tokens for alternative/additional LVAddons locations. Use different config files per project by launching LabVIEW with:  
`labview.exe -pref <path to config file>`  
Keep the config file in source control and use a script to launch LabVIEW with it.

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Packaging & Release Artifacts]] • [[Hello LV Addon — Sample Skeleton]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Packaging & Release Artifacts|← Previous: Packaging & Release Artifacts]] • [[Home|Home]] • [[Release Semantics & Versioning|Next: Release Semantics & Versioning →]]
