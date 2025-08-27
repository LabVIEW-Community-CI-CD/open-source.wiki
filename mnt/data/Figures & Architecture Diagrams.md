# Figures & Architecture Diagrams
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph LR;
 Root["'''LVAddons Root'''"] --> Addon["'''Add-on Folder'''"];
 Addon --> Ver["'''Version Folder'''"];
 Ver --> VIL["'''vi.lib/...'''"];
 Ver --> T32["'''Targets/win32/...'''"];
 Ver --> T64["'''Targets/win64/...'''"];
 Ver --> RES["'''resource/...'''"];
 Ver --> EX["'''examples/...'''"];
```

## LVAddons Structure
```mermaid
graph LR;
 Root["'''LVAddons Root'''"] --> Addon["'''Add-on Folder'''"];
 Addon --> Ver["'''Version Folder'''"];
 Ver --> VIL["'''vi.lib/...'''"];
 Ver --> T32["'''Targets/win32/...'''"];
 Ver --> T64["'''Targets/win64/...'''"];
 Ver --> RES["'''resource/...'''"];
 Ver --> EX["'''examples/...'''"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)