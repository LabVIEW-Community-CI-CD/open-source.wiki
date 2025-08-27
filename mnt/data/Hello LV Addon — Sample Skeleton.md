# Hello LV Addon — Sample Skeleton
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Minimal LVAddons-compliant layout and metadata to bootstrap a new add-on.

<a id="top"></a>


## Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  Targets\win32\acme\hello\*.lvlibp
  Targets\win64\acme\hello\*.lvlibp
  resource\dialog\QuickDrop\plugins\*.vi
  examples\acme\hello\*.vi
```

## lvaddoninfo.json
```json
{ "AddonName": "acme-hello-addon", "ApiVersion": "v1", "MinimumSupportedLVVersion": "22.3" }
```

## CI Alignment
- Build PPLs per bitness -> artifacts/ppl/{x86|x64}
- Merge into one .vip -> artifacts/vip/*.vip


**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)