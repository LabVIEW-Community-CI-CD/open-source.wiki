# LVAddons — System-level Installation
<a id="top"></a>

> **Summary:** Spec for LVAddons: system‑level install roots, symbolic path resolution, descriptor schema, and folder layout.

**Status:** ✅ Stable

## Overview
**LVAddons** is a system‑level installation location for LabVIEW drivers, toolkits, and other add‑ons. LabVIEW **2022 Q3+** can use add‑ons installed in LVAddons. Newer LabVIEW versions automatically use the add‑ons used by older versions, so you can upgrade LabVIEW without reinstalling add‑ons.

## Benefits
- Decouple LabVIEW upgrades from add‑on upgrades.  
- Upgrade add‑ons when you need new capabilities or fixes.  
- One copy can serve multiple LabVIEW versions (subject to compatibility).

## Location & Tokens
- Default root: `C:\Program Files\NI\LVAddons`  
- Custom root token: **`LVAddons.CustomLocation`**  
- Additional roots token: **`LVAddons.AdditionalLocations`** (semicolon‑separated)  
- Per‑target **LibraryPaths** tokens (semicolon‑separated):  
  - `LocalHost.LibraryPaths`  
  - `NI.RT.LINUX.PXI.LibraryPaths`  
  - `NI.RT.CDAQ.Linux.LibraryPaths`

## Using LVAddons
- First use may take longer because VIs must **separate compiled code**; LabVIEW compiles and caches code per version on first load.

## Creating an LVAddons Add‑on

### Folder Naming
- Use a short, unique **add‑on folder** under LVAddons (company prefix recommended).  
- Append `32` or `64` for bitness‑specific add‑ons.  
- Inside, create **version** subfolders (e.g., `1`, `2`, …). *Note:* selection may sort **alphabetically**; use zero‑padded folder names if ordering matters (`01`, `02`, …).

### Version Folder Layout
Supported subfolders (mirroring the LabVIEW folder):
- `examples`, `help`, `instr.lib`, `manuals`, `menus`, `project`, `ProjectTemplates`, `resource`  
  - `resource\dialog\QuickDrop\plugins` supported **2025 Q1+**  
- `Targets\NI\RT`  
- `Targets\win`, `Targets\win32`, `Targets\win64`, `Targets\linux` (**desktop targets 2023 Q3+**)  
- `templates`, `vi.lib`, `vi.lib\_probes`

### Descriptor — `lvaddoninfo.json` (required)
**Required fields:**  
- `AddonName` — must match the **add‑on folder name**  
- `ApiVersion` — recommended `"v" + <version folder>`  
- `MinimumSupportedLVVersion` — e.g., `"24.0"`; use `"22.3"` or later since LVAddons support starts **2022 Q3**

**Optional:**  
- `SupportedBitness` — `32` or `64` (omit = both). In **2023 Q3+**, desktop bitness can be expressed via `Targets` folders instead.

**Example**
```json
{ "AddonName": "viawin", "ApiVersion": "v1", "MinimumSupportedLVVersion": "24.0" }
```

### Symbolic Paths
- Symbolics (e.g., `<vi.lib>`) resolve to **lists** of locations. Resolution order: (1) LabVIEW folder, (2) LibraryPaths (first wins), (3) Active LVAddons (first wins).  
- Active LVAddons selection: highest compatible **version folder**; among roots, **last wins**.

```mermaid
flowchart TB
  SP[Symbolic Path (<vi.lib>)] --> LV[LabVIEW folder]
  SP --> LP[LibraryPaths (per-target)]
  SP --> LA[Active LVAddons]
  LA --> V[Highest compatible version]
  V --> R[Selected files]
```
![LVAddons Structure (PNG)](sandbox:/mnt/data/fig-lvaddons-structure.png)

### File Requirements
- Separate compiled code from source for VIs/libraries/classes.  
- Save version ≤ add‑on minimum supported version (2024 Q3+ makes down‑saving easier).

### PPL Considerations
- Enable **Allow future versions of LabVIEW to load this packed library**.  
- Place PPLs under `Targets\win32` and `Targets\win64` for desktop (**2023 Q3+**).

### Editor Tips
- Develop under source control (e.g., `C:\dev\MyAddon`), and configure LVAddons via tokens.  
- Launch LabVIEW with a project‑specific prefs file: `labview.exe -pref <path to config file>`.

**See also:** [[Packaging & Release Artifacts]] • [[Hello LV Addon — Sample Skeleton]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Packaging & Release Artifacts|← Previous: Packaging & Release Artifacts]] • [[Home|Home]] • [[Release Semantics & Versioning|Next: Release Semantics & Versioning →]]
