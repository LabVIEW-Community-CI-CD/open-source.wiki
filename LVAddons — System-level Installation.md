<a id="top"></a>

> **Summary** — System‑level installation for LabVIEW drivers/toolkits/add‑ons; decouples LabVIEW upgrades from add‑on updates. **✅ Stable**

# LVAddons — System-level Installation for LabVIEW Drivers, Toolkits, and Add‑ons

## Overview
LVAddons is a system‑level installation location for LabVIEW drivers, toolkits, and other add‑ons. LabVIEW **2022 Q3 and later** can load add‑ons from LVAddons.

## Benefits
When upgrading LabVIEW, you do not need to reinstall drivers and other add‑ons in LVAddons. Newer versions of LabVIEW will automatically use add‑ons that were used by older versions. You can upgrade add‑ons when you want to take advantage of new capabilities or bug fixes.

## Location of LVAddons
- **Default root:** `C:\Program Files\NI\LVAddons`  
- **Custom root:** `LVAddons.CustomLocation`  
- **Additional roots:** `LVAddons.AdditionalLocations` (semicolon‑separated)

**Per‑target `LibraryPaths`** (semicolon‑separated lists), for example:
- `LocalHost.LibraryPaths`
- `NI.RT.LINUX.PXI.LibraryPaths`
- `NI.RT.CDAQ.Linux.LibraryPaths`

## Using LVAddons
Install and use add‑ons in LVAddons similarly to add‑ons in the LabVIEW folder. First use will take longer to load: LVAddons requires **separate compiled code**, so LabVIEW compiles on first load and stores compiled code in a version‑specific cache.

## Creating LVAddons

### File Structure
Use a **uniquely‑named add‑on folder** inside LVAddons. Recommended:
1. Short folder name (e.g., `nidaqmx`) to avoid path length issues.
2. Company prefix to avoid collisions.
3. Append `32` or `64` for bitness‑specific add‑ons.

Within your add‑on folder, create a **version folder** (e.g., `1`). LabVIEW uses the **highest version** of an add‑on that supports the current LabVIEW version. *Note:* there is a bug where version folders are ordered **alphabetically** instead of numerically when determining the highest version.

Within the **version** folder, you can include folders corresponding to LabVIEW’s structure:
1. `examples`
2. `help`
3. `instr.lib`
4. `manuals`
5. `menus`
6. `project`
7. `ProjectTemplates`
8. `resource`  
   - `resource\dialog\QuickDrop\plugins` is supported in **LabVIEW 2025 Q1+**
9. `Targets\NI\RT`
10. `Targets\win` (**2023 Q3+**)
11. `Targets\win32` (**2023 Q3+**)
12. `Targets\win64` (**2023 Q3+**)
13. `Targets\linux` (**2023 Q3+**)
14. `templates`
15. `vi.lib`
16. `vi.lib\_probes`

### JSON Descriptor File
Place **`lvaddoninfo.json`** in the **version** folder. LabVIEW uses this file to identify an add‑on and its minimum supported LabVIEW version.

**Required attributes:**
1. `AddonName` — must match the **add‑on folder name**
2. `ApiVersion` — required but not currently used; recommended `"v"` + version folder name
3. `MinimumSupportedLVVersion` — e.g., `"24.0"`. Use `"22.3"` or later since LVAddons is supported **2022 Q3+**.

**Optional attribute:**
- `SupportedBitness` — set to `32` or `64` (omit = both). For **2023 Q3+**, prefer `Targets` folders instead.

**Example (`VI Analyzer`):**
```json
{ "AddonName": "viawin", "ApiVersion": "v1", "MinimumSupportedLVVersion": "24.0" }
```

### Symbolic Paths
In newer LabVIEW versions, symbolic paths (e.g., `<vi.lib>`) resolve to **lists of locations**. LabVIEW virtually combines all the `vi.lib` folders under LVAddons with the `vi.lib` in the LabVIEW folder.

To see the resolved list, use **vi.lib\Utility\Symbolic Paths\Build and Resolve Symbolic Path.vi**.

**Resolution precedence:**
1. LabVIEW folder
2. `LibraryPaths` (first wins)
3. Active LVAddons (first wins)

**Selecting Active LVAddons (precedence):**
1. Highest **version folder** that supports the current LabVIEW version/bitness
2. Among LVAddons roots: **last wins**

### File Requirements
- VIs/libraries/classes **must separate compiled code** from source
- Save version **≤** add‑on minimum supported version (LabVIEW **2024 Q3+** eases saving to older versions)

### Packed Library (PPL) Considerations
- Enable **Allow future versions of LabVIEW to load this packed library** (PPL Properties → Advanced)
- Place **32‑bit** and **64‑bit** PPL builds in respective `Targets` folders (desktop Targets supported **2023 Q3+**)

## Editor Tips When Developing for LVAddons
Develop files under source control (e.g., `C:\dev\MyAddon`), but load add‑ons from LVAddons. Use configuration tokens to define alternative or additional LVAddons locations.

Use different configuration files per project by launching LabVIEW with a config:
```
labview.exe -pref <path to config file>
```
Keep your config file with your project and use a script to launch LabVIEW with it.

**See also:** [[Packaging & Release Artifacts]] • [[Hello LV Addon — Sample Skeleton]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Packaging & Release Artifacts|← Previous: Packaging & Release Artifacts]] • [[Home|Home]] • [[Release Semantics & Versioning|Next: Release Semantics & Versioning →]]


```mermaid
graph LR;
 SP["''Symbolic Path ('vi.lib')''"] -- LV["''LabVIEW folder''"];
 SP -- LP["''LibraryPaths ('per-target')''"];
 SP -- LA["''Active LVAddons''"];
 LA -- V["''Highest compatible version''"];
 V -- R["''Selected files''"];
```
