# LVAddons — System-level Installation for LabVIEW Drivers, Toolkits, and Add‑ons
<a name="top"></a>
> **Summary:** System‑level add‑on deployment model for LabVIEW (2022 Q3+), with descriptor and layout rules.  
> **Status:** ✅ Stable

## Overview
LVAddons is a system‑level installation location for LabVIEW drivers, toolkits, and other add‑ons. LabVIEW (2022 Q3 and later) can load add‑ons from LVAddons.

## Benefits
- Upgrading LabVIEW does **not** require reinstalling add‑ons in LVAddons.
- Newer LabVIEW versions automatically use compatible add‑ons from LVAddons.
- Upgrade add‑ons on your schedule to adopt new capabilities or fixes.

## Location of LVAddons
- **Default root:** `C:\Program Files\NI\LVAddons`
- **Change root:** via `LVAddons.CustomLocation`
- **Additional roots:** `LVAddons.AdditionalLocations` (semicolon‑separated)
- **Per‑target `LibraryPaths`:** e.g., `LocalHost.LibraryPaths`, `NI.RT.LINUX.PXI.LibraryPaths`, `NI.RT.CDAQ.Linux.LibraryPaths`

## Using LVAddons
- Install and use add‑ons similar to LabVIEW folder add‑ons.
- **First use compiles** because LVAddons requires separated compiled code; LabVIEW caches compiled code per version.

## Creating LVAddons

### File Structure
- Use a **unique, short** add‑on folder name (consider company prefix; append `32` or `64` for bitness‑specific add‑ons).
- Inside, create a **version folder** (e.g., `1`). LabVIEW chooses the **highest compatible version**.
- *Note:* A bug may order version folder **names alphabetically**; consider `01`, `02`, …

Within the version folder, the following mirror LabVIEW’s layout:
1. `examples`  2. `help`  3. `instr.lib`  4. `manuals`  5. `menus`  6. `project`  7. `ProjectTemplates`
8. `resource` (*`resource\dialog\QuickDrop\plugins` supported in LabVIEW 2025 Q1+*)
9. `Targets\NI\RT`
10–13. Desktop targets: `Targets\win`, `win32`, `win64`, `linux` (supported in LabVIEW 2023 Q3+)
14. `templates`  15. `vi.lib`  16. `vi.lib\_probes`

### JSON Descriptor File — `lvaddoninfo.json`
Placed in the **version** folder; required to identify an add‑on and its minimum LV version.
- **AddonName** — must match the add‑on folder name.
- **ApiVersion** — required; NI recommends `"v" + <version folder>`.
- **MinimumSupportedLVVersion** — e.g., `"24.0"`; recommend **≥ `22.3`** because LVAddons support begins with **2022 Q3**.
- **Optional:** `SupportedBitness` = `32` or `64` (omit = both). For **2023 Q3+**, prefer desktop `Targets` folders over this flag.

**Example**
```json
{
    "AddonName": "viawin",
    "ApiVersion": "v1",
    "MinimumSupportedLVVersion": "24.0"
}
```

### Symbolic Paths

```mermaid
graph LR;
  SP["'Symbolic Path (vi.lib)'"]; --> LV["'LabVIEW folder'"];;
  SP --> LP["'LibraryPaths (per-target)'"];;
  SP --> LA["'Active LVAddons'"];;
  LA --> V["'Highest compatible version'"];;
  V --> R["'Selected files'"];;
```

Symbolic paths (e.g., `<vi.lib>`) resolve to **lists** (LabVIEW folder + LibraryPaths + active LVAddons). To inspect, use `vi.lib\Utility\Symbolic Paths\Build and Resolve Symbolic Path.vi`.

**Precedence**
1) LabVIEW folder → 2) LibraryPaths (**first wins**) → 3) Active LVAddons (**first wins**).
**Active selection**
1) Highest compatible version/bitness → 2) Among roots, **last wins**.

### File Requirements
- VIs, libraries, and classes in LVAddons must **separate compiled code**.
- Files must have a **save version ≤** the minimum supported version (LabVIEW 2024 Q3+ eases saving to older versions).

### Packed Library (PPL) Considerations
- Enable **“Allow future versions of LabVIEW to load this packed library”** (PPL Properties → Advanced).
- Place 32‑bit and 64‑bit PPL builds under their respective **Targets** folders (desktop Targets 2023 Q3+).

## Editor Tips When Developing for LVAddons
- Develop in a source‑controlled location (e.g., `C:\dev\MyAddon`) while LabVIEW loads from **LVAddons**.
- Use different config files per project: `labview.exe -pref <path to config file>`
- Keep the config file in source control; script the LabVIEW launch to use it.

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Packaging & Release Artifacts]]
- [[Hello LV Addon — Sample Skeleton]]

[↑ Back to Top](#top)
