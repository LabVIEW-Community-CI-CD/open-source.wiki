# Release Hygiene Checklist
<a name="top"></a>
> **Summary:** Pre‑tag checklist for maintainers—gates, artifacts, metadata, LVAddons, and smoke tests.  
> **Status:** ✅ Stable

| Check | Pass? | Notes |
|---|---|---|
| Gate passed (MIP + Dev Mode sequencing) | ☐ | |
| Unit tests green on all matrix legs | ☐ | |
| PPL artifacts present for x86 and x64 | ☐ | |
| `.vip` merged package present | ☐ | |
| Artifact metadata (branding/version) correct | ☐ | |
| Dev Mode OFF during packaging | ☐ | |
| Release notes updated (changes, known issues) | ☐ | |
| Smoke tests executed on clean LV x86 and x64 | ☐ | |
| Tag follows semver/policy | ☐ | |
| `lvaddoninfo.json` valid (AddonName/ApiVersion/MinimumSupportedLVVersion) | ☐ | |
| LVAddons layout correct (`vi.lib`, `Targets/win32`, `Targets/win64`) | ☐ | |
| PPL “allow future versions to load” enabled | ☐ | |
| First‑load compile sanity (separate compiled code) | ☐ | |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Release Semantics & Versioning]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)
