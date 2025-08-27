# Quality Gates — Dev Mode and MIP
<a id="top"></a>
**Status:** ✅ Stable  
**Summary:** Early pipeline gate that prevents false-green builds by pairing Dev Mode ON with Missing-In-Project (MIP) before tests and builds.

## Why Dev Mode + MIP?
- Dev Mode ON forces LabVIEW to load VIs from the repository, not globally installed copies. This exposes missing project membership and path mistakes.
- MIP verifies the .lvproj contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is ON before running MIP and tests.
- MIP must pass (no missing items) or the job fails fast.
- Tests and builds run only after Dev Mode + MIP are green.
- Dev Mode is OFF before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one .vip | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify g-cli --help on the runner |
| Project vs filesystem mismatch | MIP lists missing .vi / .ctl | Add items to .lvproj; re-run gate |

## Signals mapping
- SIG-MIP-002 — Missing items detected in MIP output  
- SIG-DEV-005 — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Case Studies - Icon Editor & Actor Framework
<a id="top"></a>
**Status:** ⚠️ Evolving  
**Summary:** What we learned by piloting on NI LabVIEW Icon Editor and rolling out to Actor Framework.

## Icon Editor (pilot)
- Public repo: ni/labview-icon-editor
- Before: per-repo bespoke scripts; non-uniform artifacts.
- After: reusable GitHub Actions + dispatcher; Dev Mode + MIP gate; matrix builds; merged .vip.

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
| Package | Inconsistent | Single merged .vip |
| Release | Manual | Draft on main, publish on tag |
</details>

## Actor Framework (first consumer)
- Adopted the shared actions after the Icon Editor pilot.
- Benefited from: uniform gates, shared packaging, and artifact naming.
- Result: Less boilerplate in repo, quicker release readiness.

### Lessons learned
- Centralize early gates (Dev Mode + MIP) to prevent false greens.
- Keep package layout aligned with LVAddons (descriptor + Targets).
- Use matrix builds to surface bitness/compatibility issues early.

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Action Contracts (API)
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```

[↑ Back to top](#top)


---

# Adoption & Fork Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# CI Log Snippets & Triage Examples
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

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


---

# Concepts & Architecture
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Figures & Architecture Diagrams
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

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

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_

[↑ Back to top](#top)


---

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

---

# Local Parity How-To
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)

[↑ Back to top](#top)


---

# Matrix Strategy Patterns
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions: Reference Manual
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Centralized GitHub Actions for LabVIEW projects: one dispatcher, consistent gates, reproducible builds, unified packaging and releases.

<a id="top"></a>


## Visual Overview
```mermaid
graph TD;
 A["'Repo Event ('PR/Push/Tag')'"] --> B["'Reusable Workflow'"];
 B --> C["'Dispatcher PowerShell'"];
 C --> D["'G CLI'"];
 D --> E["'LabVIEW Headless'"];
 E --> F["'Artifacts ('PPL and Tests')'"];
 F --> G["'VIPM Package'"];
 G --> H["'Draft Release and Assets'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP|Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework|Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]


**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP

> **Status:** ✅ Stable
> **Summary:** Early gate pairs Dev Mode ON with MIP to prevent false-green builds, then disables Dev Mode for packaging.

<a id="top"></a>


## Why Dev Mode + MIP
- Dev Mode ON forces repo code to load instead of globally installed VIs.
- MIP verifies `.lvproj` includes everything the tests/build expect.

## Gate Sequence
```mermaid
sequenceDiagram
 participant WF as Workflow
 participant LV as LabVIEW
 WF->>WF: Dev Mode ON
 WF->>LV: Run MIP check
 WF->>LV: Run unit tests
 WF->>LV: Build PPLs
 WF->>WF: Dev Mode OFF
 WF->>WF: Package VIP
```

## Pitfalls and Fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging warns or fails | Ensure explicit OFF |
| MIP skipped | Tests pass by using installed copies | Always run Dev Mode ON + MIP before tests |
| G-CLI missing | Dispatcher fails early | Apply VIPC; verify `g-cli --help` |

## Signals
- SIG-MIP-002 — Missing items detected by MIP
- SIG-DEV-005 — Dev Mode must be OFF for packaging

## Snippets
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework

> **Status:** ⚠️ Evolving
> **Summary:** Lessons from piloting on LabVIEW Icon Editor and adopting in Actor Framework: gates, reproducibility, releases.

<a id="top"></a>


## Icon Editor (pilot)
- Public repo: https://github.com/ni/labview-icon-editor
- Before: bespoke scripts, inconsistent artifacts
- After: reusable actions + dispatcher; Dev Mode + MIP; matrix builds; merged .vip

### Outcome Snapshot
| Area | Before | After |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged .vip |
| Release | Manual | Draft on main, publish on tag |

## Actor Framework (first consumer)
- Adopted shared actions; benefited from uniform gates and packaging.
- Less boilerplate in repo, faster release readiness.


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_

---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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

---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Hello LV Addon — Sample Skeleton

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

---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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

---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Release Hygiene Checklist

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

---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>
> Summary: NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.
**Status:** ✅ Stable

<a id="top"></a>

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

---
_Last updated: 2025-08-27 06:34 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["''Icon Editor''"] --- AF["''Actor Framework''"] --- NX["''Next Toolkit''"];
 end;
 Projects --> RF["''Reusable GitHub Workflows''"];
 RF --> DISP["''Dispatcher ('PowerShell')''"];
 DISP --> GCLI["''G-CLI''"];
 GCLI --> LV["''LabVIEW Headless''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["''Unit Tests''"];
 UT --> BL["''Build PPL ('x86 x64')''"];
 BL --> PKG["''VIPM Package ('merged')''"];
 PKG --> REL["''GitHub Release and Artifacts''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["''Repo Event''"] --> G["''Integrity Gate ('Dev Mode ON and MIP')''"];
 G --> T["''Unit Tests''"];
 T --> B1["''Build PPL x64''"];
 T --> B2["''Build PPL x86''"];
 B1 --> P["''VIPM Package ('Merge')''"];
 B2 --> P;
 P --> R["''Release and Artifacts''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["''PPL x64''"] --> M["''Merge''"];
 B32["''PPL x86''"] --> M;
 M --> U["''Unpack Template''"];
 U --> I["''Insert Binaries''"];
 I --> R["''Repack .vip''"];
 R --> A["''Attach Artifacts and Release''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["''Symbolic Path ('')''"] --> LV["''LabVIEW folder''"];
 SP --> LP["''LibraryPaths ('per-target')''"];
 SP --> LA["''Active LVAddons''"];
 LA --> V["''Highest compatible version''"];
 V --> R["''Selected files''"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["''PR''"] --> ART["''Artifacts ('preview')''"];
 MAIN["''main merge''"] --> DRAFT["''Draft Release and .vip''"];
 TAG["''Tag''"] --> PUB["''Published Release''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["''User Forks Repo''"] --> EA["''Enable Actions''"];
 EA --> SR["''Self-Hosted Runner Ready''"];
 SR --> CI["''Run CI''"];
 CI --> AB["''Auto-Brand Artifacts''"];
 CI --> UI["''Update to latest actions''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["''Gate failed''"] --> B{"Message"};
 B -->|MissingInProject| C["''Add missing files to project''"];
 B -->|g-cli not found| D["''Apply VIPC and fix PATH''"];
 B -->|Dev Mode ON| E["''Toggle Dev Mode OFF''"];
```

```mermaid
graph TD;
 A["''Tests failed''"] --> B{"Type"};
 B -->|Assertion| C["''Fix test or code''"];
 B -->|Environment| D["''Apply VIPC; confirm versions''"];
 B -->|No tests discovered| F["''Check paths and inputs''"];
```

```mermaid
graph TD;
 A["''Package or Release failed''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["''Fix failing build leg''"];
 B -->|Repack error| D["''Verify VIPM''"];
 B -->|Version mismatch| E["''Align metadata; rebuild both legs''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)


---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```


---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)


---

# Packaging & Release Artifacts
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# References
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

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

---

# Release Semantics & Versioning
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Signals Catalog
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Troubleshooting Signals
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions — Wiki
<a id="top"></a>

## Overview
- [[Home]]
- [[Concepts & Architecture]]

## Setup
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]

## Usage
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Local Parity How-To]]
- [[LVAddons — System-level Installation]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Action YAML Snippets]]

## Troubleshooting
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Maintainer Print Checklists]]

## Reference
- [[Adoption & Fork Model]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
**Status:** ✅ Stable  
**Summary:** Early pipeline gate that prevents false-green builds by pairing Dev Mode ON with Missing-In-Project (MIP) before tests and builds.

## Why Dev Mode + MIP?
- Dev Mode ON forces LabVIEW to load VIs from the repository, not globally installed copies. This exposes missing project membership and path mistakes.
- MIP verifies the .lvproj contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is ON before running MIP and tests.
- MIP must pass (no missing items) or the job fails fast.
- Tests and builds run only after Dev Mode + MIP are green.
- Dev Mode is OFF before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one .vip | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify g-cli --help on the runner |
| Project vs filesystem mismatch | MIP lists missing .vi / .ctl | Add items to .lvproj; re-run gate |

## Signals mapping
- SIG-MIP-002 — Missing items detected in MIP output  
- SIG-DEV-005 — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Case Studies - Icon Editor & Actor Framework
<a id="top"></a>
**Status:** ⚠️ Evolving  
**Summary:** What we learned by piloting on NI LabVIEW Icon Editor and rolling out to Actor Framework.

## Icon Editor (pilot)
- Public repo: ni/labview-icon-editor
- Before: per-repo bespoke scripts; non-uniform artifacts.
- After: reusable GitHub Actions + dispatcher; Dev Mode + MIP gate; matrix builds; merged .vip.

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
| Package | Inconsistent | Single merged .vip |
| Release | Manual | Draft on main, publish on tag |
</details>

## Actor Framework (first consumer)
- Adopted the shared actions after the Icon Editor pilot.
- Benefited from: uniform gates, shared packaging, and artifact naming.
- Result: Less boilerplate in repo, quicker release readiness.

### Lessons learned
- Centralize early gates (Dev Mode + MIP) to prevent false greens.
- Keep package layout aligned with LVAddons (descriptor + Targets).
- Use matrix builds to surface bitness/compatibility issues early.

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Action Contracts (API)
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```

[↑ Back to top](#top)


---

# Adoption & Fork Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# CI Log Snippets & Triage Examples
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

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


---

# Concepts & Architecture
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Figures & Architecture Diagrams
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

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

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_

[↑ Back to top](#top)


---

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

---

# Local Parity How-To
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)

[↑ Back to top](#top)


---

# Matrix Strategy Patterns
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions: Reference Manual
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Centralized GitHub Actions for LabVIEW projects: one dispatcher, consistent gates, reproducible builds, unified packaging and releases.

<a id="top"></a>


## Visual Overview
```mermaid
graph TD;
 A["'Repo Event ('PR/Push/Tag')'"] --> B["'Reusable Workflow'"];
 B --> C["'Dispatcher PowerShell'"];
 C --> D["'G CLI'"];
 D --> E["'LabVIEW Headless'"];
 E --> F["'Artifacts ('PPL and Tests')'"];
 F --> G["'VIPM Package'"];
 G --> H["'Draft Release and Assets'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP|Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework|Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]


**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP

> **Status:** ✅ Stable
> **Summary:** Early gate pairs Dev Mode ON with MIP to prevent false-green builds, then disables Dev Mode for packaging.

<a id="top"></a>


## Why Dev Mode + MIP
- Dev Mode ON forces repo code to load instead of globally installed VIs.
- MIP verifies `.lvproj` includes everything the tests/build expect.

## Gate Sequence
```mermaid
sequenceDiagram
 participant WF as Workflow
 participant LV as LabVIEW
 WF->>WF: Dev Mode ON
 WF->>LV: Run MIP check
 WF->>LV: Run unit tests
 WF->>LV: Build PPLs
 WF->>WF: Dev Mode OFF
 WF->>WF: Package VIP
```

## Pitfalls and Fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging warns or fails | Ensure explicit OFF |
| MIP skipped | Tests pass by using installed copies | Always run Dev Mode ON + MIP before tests |
| G-CLI missing | Dispatcher fails early | Apply VIPC; verify `g-cli --help` |

## Signals
- SIG-MIP-002 — Missing items detected by MIP
- SIG-DEV-005 — Dev Mode must be OFF for packaging

## Snippets
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework

> **Status:** ⚠️ Evolving
> **Summary:** Lessons from piloting on LabVIEW Icon Editor and adopting in Actor Framework: gates, reproducibility, releases.

<a id="top"></a>


## Icon Editor (pilot)
- Public repo: https://github.com/ni/labview-icon-editor
- Before: bespoke scripts, inconsistent artifacts
- After: reusable actions + dispatcher; Dev Mode + MIP; matrix builds; merged .vip

### Outcome Snapshot
| Area | Before | After |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged .vip |
| Release | Manual | Draft on main, publish on tag |

## Actor Framework (first consumer)
- Adopted shared actions; benefited from uniform gates and packaging.
- Less boilerplate in repo, faster release readiness.


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_

---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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

---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Hello LV Addon — Sample Skeleton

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

---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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

---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Release Hygiene Checklist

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

---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>
> Summary: NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.
**Status:** ✅ Stable

<a id="top"></a>

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

---
_Last updated: 2025-08-27 06:34 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["''Icon Editor''"] --- AF["''Actor Framework''"] --- NX["''Next Toolkit''"];
 end;
 Projects --> RF["''Reusable GitHub Workflows''"];
 RF --> DISP["''Dispatcher ('PowerShell')''"];
 DISP --> GCLI["''G-CLI''"];
 GCLI --> LV["''LabVIEW Headless''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["''Unit Tests''"];
 UT --> BL["''Build PPL ('x86 x64')''"];
 BL --> PKG["''VIPM Package ('merged')''"];
 PKG --> REL["''GitHub Release and Artifacts''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["''Repo Event''"] --> G["''Integrity Gate ('Dev Mode ON and MIP')''"];
 G --> T["''Unit Tests''"];
 T --> B1["''Build PPL x64''"];
 T --> B2["''Build PPL x86''"];
 B1 --> P["''VIPM Package ('Merge')''"];
 B2 --> P;
 P --> R["''Release and Artifacts''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["''PPL x64''"] --> M["''Merge''"];
 B32["''PPL x86''"] --> M;
 M --> U["''Unpack Template''"];
 U --> I["''Insert Binaries''"];
 I --> R["''Repack .vip''"];
 R --> A["''Attach Artifacts and Release''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["''Symbolic Path ('')''"] --> LV["''LabVIEW folder''"];
 SP --> LP["''LibraryPaths ('per-target')''"];
 SP --> LA["''Active LVAddons''"];
 LA --> V["''Highest compatible version''"];
 V --> R["''Selected files''"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["''PR''"] --> ART["''Artifacts ('preview')''"];
 MAIN["''main merge''"] --> DRAFT["''Draft Release and .vip''"];
 TAG["''Tag''"] --> PUB["''Published Release''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["''User Forks Repo''"] --> EA["''Enable Actions''"];
 EA --> SR["''Self-Hosted Runner Ready''"];
 SR --> CI["''Run CI''"];
 CI --> AB["''Auto-Brand Artifacts''"];
 CI --> UI["''Update to latest actions''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["''Gate failed''"] --> B{"Message"};
 B -->|MissingInProject| C["''Add missing files to project''"];
 B -->|g-cli not found| D["''Apply VIPC and fix PATH''"];
 B -->|Dev Mode ON| E["''Toggle Dev Mode OFF''"];
```

```mermaid
graph TD;
 A["''Tests failed''"] --> B{"Type"};
 B -->|Assertion| C["''Fix test or code''"];
 B -->|Environment| D["''Apply VIPC; confirm versions''"];
 B -->|No tests discovered| F["''Check paths and inputs''"];
```

```mermaid
graph TD;
 A["''Package or Release failed''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["''Fix failing build leg''"];
 B -->|Repack error| D["''Verify VIPM''"];
 B -->|Version mismatch| E["''Align metadata; rebuild both legs''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)


---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```


---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)


---

# Packaging & Release Artifacts
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# References
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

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

---

# Release Semantics & Versioning
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Signals Catalog
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Troubleshooting Signals
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions — Wiki
<a id="top"></a>

## Overview
- [[Home]]
- [[Concepts & Architecture]]

## Setup
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]

## Usage
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Local Parity How-To]]
- [[LVAddons — System-level Installation]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Action YAML Snippets]]

## Troubleshooting
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Maintainer Print Checklists]]

## Reference
- [[Adoption & Fork Model]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

[↑ Back to top](#top)


---

# Action Contracts (API)
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```

[↑ Back to top](#top)


---

# Adoption & Fork Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# CI Log Snippets & Triage Examples
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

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


---

# Concepts & Architecture
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Figures & Architecture Diagrams
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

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

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_

[↑ Back to top](#top)


---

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

---

# Local Parity How-To
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)

[↑ Back to top](#top)


---

# Matrix Strategy Patterns
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions: Reference Manual
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Centralized GitHub Actions for LabVIEW projects: one dispatcher, consistent gates, reproducible builds, unified packaging and releases.

<a id="top"></a>


## Visual Overview
```mermaid
graph TD;
 A["'Repo Event ('PR/Push/Tag')'"] --> B["'Reusable Workflow'"];
 B --> C["'Dispatcher PowerShell'"];
 C --> D["'G CLI'"];
 D --> E["'LabVIEW Headless'"];
 E --> F["'Artifacts ('PPL and Tests')'"];
 F --> G["'VIPM Package'"];
 G --> H["'Draft Release and Assets'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP|Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework|Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]


**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP

> **Status:** ✅ Stable
> **Summary:** Early gate pairs Dev Mode ON with MIP to prevent false-green builds, then disables Dev Mode for packaging.

<a id="top"></a>


## Why Dev Mode + MIP
- Dev Mode ON forces repo code to load instead of globally installed VIs.
- MIP verifies `.lvproj` includes everything the tests/build expect.

## Gate Sequence
```mermaid
sequenceDiagram
 participant WF as Workflow
 participant LV as LabVIEW
 WF->>WF: Dev Mode ON
 WF->>LV: Run MIP check
 WF->>LV: Run unit tests
 WF->>LV: Build PPLs
 WF->>WF: Dev Mode OFF
 WF->>WF: Package VIP
```

## Pitfalls and Fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging warns or fails | Ensure explicit OFF |
| MIP skipped | Tests pass by using installed copies | Always run Dev Mode ON + MIP before tests |
| G-CLI missing | Dispatcher fails early | Apply VIPC; verify `g-cli --help` |

## Signals
- SIG-MIP-002 — Missing items detected by MIP
- SIG-DEV-005 — Dev Mode must be OFF for packaging

## Snippets
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework

> **Status:** ⚠️ Evolving
> **Summary:** Lessons from piloting on LabVIEW Icon Editor and adopting in Actor Framework: gates, reproducibility, releases.

<a id="top"></a>


## Icon Editor (pilot)
- Public repo: https://github.com/ni/labview-icon-editor
- Before: bespoke scripts, inconsistent artifacts
- After: reusable actions + dispatcher; Dev Mode + MIP; matrix builds; merged .vip

### Outcome Snapshot
| Area | Before | After |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged .vip |
| Release | Manual | Draft on main, publish on tag |

## Actor Framework (first consumer)
- Adopted shared actions; benefited from uniform gates and packaging.
- Less boilerplate in repo, faster release readiness.


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_

---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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

---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Hello LV Addon — Sample Skeleton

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

---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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

---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Release Hygiene Checklist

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

---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>
> Summary: NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.
**Status:** ✅ Stable

<a id="top"></a>

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

---
_Last updated: 2025-08-27 06:34 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["''Icon Editor''"] --- AF["''Actor Framework''"] --- NX["''Next Toolkit''"];
 end;
 Projects --> RF["''Reusable GitHub Workflows''"];
 RF --> DISP["''Dispatcher ('PowerShell')''"];
 DISP --> GCLI["''G-CLI''"];
 GCLI --> LV["''LabVIEW Headless''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["''Unit Tests''"];
 UT --> BL["''Build PPL ('x86 x64')''"];
 BL --> PKG["''VIPM Package ('merged')''"];
 PKG --> REL["''GitHub Release and Artifacts''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["''Repo Event''"] --> G["''Integrity Gate ('Dev Mode ON and MIP')''"];
 G --> T["''Unit Tests''"];
 T --> B1["''Build PPL x64''"];
 T --> B2["''Build PPL x86''"];
 B1 --> P["''VIPM Package ('Merge')''"];
 B2 --> P;
 P --> R["''Release and Artifacts''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["''PPL x64''"] --> M["''Merge''"];
 B32["''PPL x86''"] --> M;
 M --> U["''Unpack Template''"];
 U --> I["''Insert Binaries''"];
 I --> R["''Repack .vip''"];
 R --> A["''Attach Artifacts and Release''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["''Symbolic Path ('')''"] --> LV["''LabVIEW folder''"];
 SP --> LP["''LibraryPaths ('per-target')''"];
 SP --> LA["''Active LVAddons''"];
 LA --> V["''Highest compatible version''"];
 V --> R["''Selected files''"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["''PR''"] --> ART["''Artifacts ('preview')''"];
 MAIN["''main merge''"] --> DRAFT["''Draft Release and .vip''"];
 TAG["''Tag''"] --> PUB["''Published Release''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["''User Forks Repo''"] --> EA["''Enable Actions''"];
 EA --> SR["''Self-Hosted Runner Ready''"];
 SR --> CI["''Run CI''"];
 CI --> AB["''Auto-Brand Artifacts''"];
 CI --> UI["''Update to latest actions''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["''Gate failed''"] --> B{"Message"};
 B -->|MissingInProject| C["''Add missing files to project''"];
 B -->|g-cli not found| D["''Apply VIPC and fix PATH''"];
 B -->|Dev Mode ON| E["''Toggle Dev Mode OFF''"];
```

```mermaid
graph TD;
 A["''Tests failed''"] --> B{"Type"};
 B -->|Assertion| C["''Fix test or code''"];
 B -->|Environment| D["''Apply VIPC; confirm versions''"];
 B -->|No tests discovered| F["''Check paths and inputs''"];
```

```mermaid
graph TD;
 A["''Package or Release failed''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["''Fix failing build leg''"];
 B -->|Repack error| D["''Verify VIPM''"];
 B -->|Version mismatch| E["''Align metadata; rebuild both legs''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)


---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```


---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)


---

# Packaging & Release Artifacts
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# References
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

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

---

# Release Semantics & Versioning
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Signals Catalog
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Troubleshooting Signals
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions — Wiki
<a id="top"></a>

## Overview
- [[Home]]
- [[Concepts & Architecture]]

## Setup
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]

## Usage
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Local Parity How-To]]
- [[LVAddons — System-level Installation]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Action YAML Snippets]]

## Troubleshooting
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Maintainer Print Checklists]]

## Reference
- [[Adoption & Fork Model]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

[↑ Back to top](#top)


---



---

# Action Contracts (API)
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```

[↑ Back to top](#top)


---

# Adoption & Fork Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# CI Log Snippets & Triage Examples
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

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


---

# Concepts & Architecture
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Figures & Architecture Diagrams
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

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

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_

[↑ Back to top](#top)


---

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

---

# Local Parity How-To
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)

[↑ Back to top](#top)


---

# Matrix Strategy Patterns
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions: Reference Manual
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Centralized GitHub Actions for LabVIEW projects: one dispatcher, consistent gates, reproducible builds, unified packaging and releases.

<a id="top"></a>


## Visual Overview
```mermaid
graph TD;
 A["'Repo Event ('PR/Push/Tag')'"] --> B["'Reusable Workflow'"];
 B --> C["'Dispatcher PowerShell'"];
 C --> D["'G CLI'"];
 D --> E["'LabVIEW Headless'"];
 E --> F["'Artifacts ('PPL and Tests')'"];
 F --> G["'VIPM Package'"];
 G --> H["'Draft Release and Assets'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP|Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework|Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]


**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP

> **Status:** ✅ Stable
> **Summary:** Early gate pairs Dev Mode ON with MIP to prevent false-green builds, then disables Dev Mode for packaging.

<a id="top"></a>


## Why Dev Mode + MIP
- Dev Mode ON forces repo code to load instead of globally installed VIs.
- MIP verifies `.lvproj` includes everything the tests/build expect.

## Gate Sequence
```mermaid
sequenceDiagram
 participant WF as Workflow
 participant LV as LabVIEW
 WF->>WF: Dev Mode ON
 WF->>LV: Run MIP check
 WF->>LV: Run unit tests
 WF->>LV: Build PPLs
 WF->>WF: Dev Mode OFF
 WF->>WF: Package VIP
```

## Pitfalls and Fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging warns or fails | Ensure explicit OFF |
| MIP skipped | Tests pass by using installed copies | Always run Dev Mode ON + MIP before tests |
| G-CLI missing | Dispatcher fails early | Apply VIPC; verify `g-cli --help` |

## Signals
- SIG-MIP-002 — Missing items detected by MIP
- SIG-DEV-005 — Dev Mode must be OFF for packaging

## Snippets
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework

> **Status:** ⚠️ Evolving
> **Summary:** Lessons from piloting on LabVIEW Icon Editor and adopting in Actor Framework: gates, reproducibility, releases.

<a id="top"></a>


## Icon Editor (pilot)
- Public repo: https://github.com/ni/labview-icon-editor
- Before: bespoke scripts, inconsistent artifacts
- After: reusable actions + dispatcher; Dev Mode + MIP; matrix builds; merged .vip

### Outcome Snapshot
| Area | Before | After |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged .vip |
| Release | Manual | Draft on main, publish on tag |

## Actor Framework (first consumer)
- Adopted shared actions; benefited from uniform gates and packaging.
- Less boilerplate in repo, faster release readiness.


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> Summary: NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents

- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---

_Last updated: 2025-08-27 06:16 UTC_

---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'Icon Editor'"] --- AF["'Actor Framework'"] --- NX["'Next Toolkit'"];
 end;
 Projects --> RF["'Reusable GitHub Workflows'"];
 RF --> DISP["'Dispatcher ('PowerShell')'"];
 DISP --> GCLI["'G-CLI'"];
 GCLI --> LV["'LabVIEW Headless'"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'Unit Tests'"];
 UT --> BL["'Build PPL ('x86 x64')'"];
 BL --> PKG["'VIPM Package ('merged')'"];
 PKG --> REL["'GitHub Release and Artifacts'"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'Repo Event'"] --> G["'Integrity Gate ('Dev Mode ON and MIP')'"];
 G --> T["'Unit Tests'"];
 T --> B1["'Build PPL x64'"];
 T --> B2["'Build PPL x86'"];
 B1 --> P["'VIPM Package ('Merge')'"];
 B2 --> P;
 P --> R["'Release and Artifacts'"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'PPL x64'"] --> M["'Merge'"];
 B32["'PPL x86'"] --> M;
 M --> U["'Unpack Template'"];
 U --> I["'Insert Binaries'"];
 I --> R["'Repack .vip'"];
 R --> A["'Attach Artifacts and Release'"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# LVAddons — System-level Installation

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
 SP["'Symbolic Path ('')'"] --> LV["'LabVIEW folder'"];
 SP --> LP["'LibraryPaths ('per-target')'"];
 SP --> LA["'Active LVAddons'"];
 LA --> V["'Highest compatible version'"];
 V --> R["'Selected files'"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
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

---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'PR'"] --> ART["'Artifacts ('preview')'"];
 MAIN["'main merge'"] --> DRAFT["'Draft Release and .vip'"];
 TAG["'Tag'"] --> PUB["'Published Release'"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'User Forks Repo'"] --> EA["'Enable Actions'"];
 EA --> SR["'Self-Hosted Runner Ready'"];
 SR --> CI["'Run CI'"];
 CI --> AB["'Auto-Brand Artifacts'"];
 CI --> UI["'Update to latest actions'"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---

# Hello LV Addon — Sample Skeleton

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

---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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

---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'Gate failed'"] --> B{"Message"};
 B -->|MissingInProject| C["'Add missing files to project'"];
 B -->|g-cli not found| D["'Apply VIPC and fix PATH'"];
 B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"];
```

```mermaid
graph TD;
 A["'Tests failed'"] --> B{"Type"};
 B -->|Assertion| C["'Fix test or code'"];
 B -->|Environment| D["'Apply VIPC; confirm versions'"];
 B -->|No tests discovered| F["'Check paths and inputs'"];
```

```mermaid
graph TD;
 A["'Package or Release failed'"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'Fix failing build leg'"];
 B -->|Repack error| D["'Verify VIPM'"];
 B -->|Version mismatch| E["'Align metadata; rebuild both legs'"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Release Hygiene Checklist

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

---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["'LVAddons Root'"] --> Addon["'Add-on Folder'"];
 Addon --> Ver["'Version Folder'"];
 Ver --> VIL["'vi.lib/...'"];
 Ver --> T32["'Targets/win32/...'"];
 Ver --> T64["'Targets/win64/...'"];
 Ver --> RES["'resource/...'"];
 Ver --> EX["'examples/...'"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>
> Summary: NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.
**Status:** ✅ Stable

<a id="top"></a>

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher (PowerShell)'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL x86/x64, Tests)'"];
  F --> G["'VIPM Package (Merged)'"];
  G --> H["'Draft / Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

See also: [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

---
_Last updated: 2025-08-27 06:34 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["''Icon Editor''"] --- AF["''Actor Framework''"] --- NX["''Next Toolkit''"];
 end;
 Projects --> RF["''Reusable GitHub Workflows''"];
 RF --> DISP["''Dispatcher ('PowerShell')''"];
 DISP --> GCLI["''G-CLI''"];
 GCLI --> LV["''LabVIEW Headless''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["''Unit Tests''"];
 UT --> BL["''Build PPL ('x86 x64')''"];
 BL --> PKG["''VIPM Package ('merged')''"];
 PKG --> REL["''GitHub Release and Artifacts''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["''Repo Event''"] --> G["''Integrity Gate ('Dev Mode ON and MIP')''"];
 G --> T["''Unit Tests''"];
 T --> B1["''Build PPL x64''"];
 T --> B2["''Build PPL x86''"];
 B1 --> P["''VIPM Package ('Merge')''"];
 B2 --> P;
 P --> R["''Release and Artifacts''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false‑green builds by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?

- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.  
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)

- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** (no missing items) or the job **fails fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G‑CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)

```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes

| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G‑CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

## Signals mapping

- **SIG‑MIP‑002** — Missing items detected in MIP output  
- **SIG‑DEV‑005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["''PPL x64''"] --> M["''Merge''"];
 B32["''PPL x86''"] --> M;
 M --> U["''Unpack Template''"];
 U --> I["''Insert Binaries''"];
 I --> R["''Repack .vip''"];
 R --> A["''Attach Artifacts and Release''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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
 SP["''Symbolic Path ('')''"] --> LV["''LabVIEW folder''"];
 SP --> LP["''LibraryPaths ('per-target')''"];
 SP --> LA["''Active LVAddons''"];
 LA --> V["''Highest compatible version''"];
 V --> R["''Selected files''"];
```

## Structure Inside an Add-on
- Unique add-on folder under LVAddons (short name, company prefix, append 32/64 if bitness-specific)
- Versioned subfolders (e.g., 1, 2; consider zero padding)
- Subfolders mirror LabVIEW: examples, help, instr.lib, manuals, menus, project, ProjectTemplates, resource, Targets, templates, vi.lib, vi.lib\_probes
- Desktop Targets support 2023 Q3+; QuickDrop plugins under resource supported 2025 Q1+

```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["''PR''"] --> ART["''Artifacts ('preview')''"];
 MAIN["''main merge''"] --> DRAFT["''Draft Release and .vip''"];
 TAG["''Tag''"] --> PUB["''Published Release''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["''User Forks Repo''"] --> EA["''Enable Actions''"];
 EA --> SR["''Self-Hosted Runner Ready''"];
 SR --> CI["''Run CI''"];
 CI --> AB["''Auto-Brand Artifacts''"];
 CI --> UI["''Update to latest actions''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**.

## Icon Editor (pilot)

- Public repo: **ni/labview-icon-editor**  
- **Before:** per‑repo bespoke scripts; non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details><summary>Outcome snapshot</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions and dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["''Gate failed''"] --> B{"Message"};
 B -->|MissingInProject| C["''Add missing files to project''"];
 B -->|g-cli not found| D["''Apply VIPC and fix PATH''"];
 B -->|Dev Mode ON| E["''Toggle Dev Mode OFF''"];
```

```mermaid
graph TD;
 A["''Tests failed''"] --> B{"Type"};
 B -->|Assertion| C["''Fix test or code''"];
 B -->|Environment| D["''Apply VIPC; confirm versions''"];
 B -->|No tests discovered| F["''Check paths and inputs''"];
```

```mermaid
graph TD;
 A["''Package or Release failed''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["''Fix failing build leg''"];
 B -->|Repack error| D["''Verify VIPM''"];
 B -->|Version mismatch| E["''Align metadata; rebuild both legs''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```

## LVAddons Structure
```mermaid
graph TD;
 Root["''LVAddons Root''"] --> Addon["''Add-on Folder''"];
 Addon --> Ver["''Version Folder''"];
 Ver --> VIL["''vi.lib/...''"];
 Ver --> T32["''Targets/win32/...''"];
 Ver --> T64["''Targets/win64/...''"];
 Ver --> RES["''resource/...''"];
 Ver --> EX["''examples/...''"];
```


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

# Home
<a id="top"></a>

> **Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
> **Status:** ✅ Stable

## Start here
- **Action YAML Snippets** – copy/paste workflows for PRs, tags, nightly, and reusable calls.  
- **Maintainer Print Checklists** – release/runner/triage one-pagers.  
- **Local Parity How-To** – run dispatcher locally with the same inputs as CI.

## Visual Overview
```mermaid
graph TD;
  A["'Repo Event (PR / Push / Tag)'"] --> B["'Reusable Workflow'"];
  B --> C["'Dispatcher PowerShell'"];
  C --> D["'G-CLI'"];
  D --> E["'LabVIEW Headless'"];
  E --> F["'Artifacts (PPL and Tests)'"];
  F --> G["'VIPM Package'"];
  G --> H["'Draft or Published Release'"];
```

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]
- [[Action YAML Snippets]]
- [[Maintainer Print Checklists]]

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

---

_Last updated: 2025-08-27 06:36 UTC_


---

# Concepts & Architecture

> **Status:** ✅ Stable
> **Summary:** Why centralize CI for LabVIEW and how the dispatcher + reusable workflows orchestrate builds, tests, packaging and release.

<a id="top"></a>


## Architecture at a Glance
```mermaid
graph TD;
subgraph "Projects ["Project Repositories"];"
 IE["'''Icon Editor'''"] --- AF["'''Actor Framework'''"] --- NX["'''Next Toolkit'''"];
 end;
 Projects --> RF["'''Reusable GitHub Workflows'''"];
 RF --> DISP["'''Dispatcher ('PowerShell')'''"];
 DISP --> GCLI["'''G-CLI'''"];
 GCLI --> LV["'''LabVIEW Headless'''"];
subgraph "Pipeline ["Pipeline Stages"];"
 LV --> UT["'''Unit Tests'''"];
 UT --> BL["'''Build PPL ('x86 x64')'''"];
 BL --> PKG["'''VIPM Package ('merged')'''"];
 PKG --> REL["'''GitHub Release and Artifacts'''"];
 end;
```

### Why Centralize?
| Topic | Per-repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform gates and artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent, reproducible |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Toolchain & Runner Model

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)


---

# Runner Provisioning Contract

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Workflow Semantics & Reusable Actions

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)


---

# Action Contracts (API)

> **Status:** ✅ Stable
> **Summary:** API-like definitions of reusable actions, inputs, behavior, outputs; wrapper-to-dispatcher call flow.

<a id="top"></a>


## Wrapper to Dispatcher to LabVIEW
```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF->>PS: Inputs ("bitness, min LV, dry_run, log_level")
 PS->>GC: Invoke target LabVIEW and VI
 GC->>LV: Headless VI execution
 LV-->>GC: Exit code and logs
 GC-->>PS: Propagate status
 PS-->>WF: Artifacts and status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| minimum_supported_lv_version | Minimum LabVIEW version expected |
| supported_bitness | "32" or "64" |
| dry_run | Simulate without writes |
| log_level | INFO or DEBUG |
**Behavior:** Runs tests headlessly; non-zero fails job.  
**Outputs:** Test logs and summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| supported_bitness | "32" or "64" |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness-specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| dry_run / log_level | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
| Action | Symptom | Likely Cause | Quick Check | Resolution |
|---|---|---|---|---|
| run-unit-tests | Non-zero; contains 'Test failed' | Failing unit tests | Inspect test summary | Fix tests; re-run |
| run-unit-tests | Could not start LabVIEW | Version/bitness not available | Verify installs | Install required LV |
| run-unit-tests | g-cli not found | PATH missing G-CLI | `g-cli --help` | Apply VIPC; fix PATH |
| build-lvlibp | Compilation failed | Source error or dependency | Build locally | Fix source; apply VIPC |
| build-lvlibp | Bitness mismatch | Requested bitness not installed | Confirm LV bitness | Install or adjust inputs |
| build-vi-package | Missing x86/x64 artifact | One build leg failed | Matrix results | Fix failing leg; re-run |
| build-vi-package | VIPM repack failed | VIPM missing or script error | Check VIPM | Install/repair VIPM |

## Example Input Payloads
```yaml
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: "64"
          log_level: "INFO"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "64"
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: "32"
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with:
          log_level: "INFO"
```

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | artifacts/tests/*.xml | JUnit or summary logs |
| Build (x64) | artifacts/ppl/x64/*.lvlibp | Built PPL 64-bit |
| Build (x86) | artifacts/ppl/x86/*.lvlibp | Built PPL 32-bit |
| Package | artifacts/vip/*.vip | Merged `.vip` |


**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)


---

# LVAddons — System-level Installation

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


---

# Release Semantics & Versioning

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Matrix Strategy Patterns

> **Status:** ✅ Stable
> **Summary:** Choose a matrix that matches support policy: dual-bitness, multi-version, nightly schedules.

<a id="top"></a>


## Patterns
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version dual-bitness | Toolkits for x86 and x64 | One .vip, decent coverage | Packaging step longer |
| Multi-version single-bitness | Validate across 2021/2023 | Cross-version assurance | Longer wall time |
| Multi-version dual-bitness | Broad coverage | Max assurance | Highest runtime |
| Nightly matrix | Heavy builds/tests | Keep PR fast | Needs infra capacity |

## YAML Sketch (dual-bitness)
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with:
      supported_bitness: ${{ matrix.bitness }}
```

## YAML Sketch (multi-version dual-bitness)
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
steps:
  - uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Nightly Schedule
```yaml
on:
  schedule:
    - cron: "0 3 * * *"
```


**See also:** [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# Adoption & Fork Model

> **Status:** ✅ Stable
> **Summary:** Forks inherit the same actions and auto-brand artifacts; keep updating to latest reusable workflows.

<a id="top"></a>


## Fork Lifecycle
```mermaid
graph TD;
 F["'''User Forks Repo'''"] --> EA["'''Enable Actions'''"];
 EA --> SR["'''Self-Hosted Runner Ready'''"];
 SR --> CI["'''Run CI'''"];
 CI --> AB["'''Auto-Brand Artifacts'''"];
 CI --> UI["'''Update to latest actions'''"];
 UI --> CI;
```

### Official vs Fork
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner and repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline | Pull/retag actions to inherit |


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)


---

# Local Parity How-To

> **Status:** ✅ Stable
> **Summary:** Reproduce CI locally with dispatcher inputs, gate sequencing, artifacts, and LVAddons parity checks.

<a id="top"></a>


## Preflight
```powershell
g-cli --help
pwsh -v
node -v
```

## Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Gate Sequencing
```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
# ... tests/builds ...
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Artifacts
| Stage | Example Outputs |
|---|---|
| Tests | artifacts/tests/*.xml |
| Build x64 | artifacts/ppl/x64/*.lvlibp |
| Build x86 | artifacts/ppl/x86/*.lvlibp |
| Package | artifacts/vip/*.vip |


**See also:** [[Action Contracts (API)]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)


---

# Hello LV Addon — Sample Skeleton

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


---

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


---

# CI Log Snippets & Triage Examples

> **Status:** ✅ Stable
> **Summary:** Sanitized logs mapped to failure patterns; use with the CI Triage issue template.

<a id="top"></a>


## G-CLI missing
```
'g-cli' is not recognized as an internal or external command
```

## MIP failure
```
[MissingInProjectCLI] Missing items detected:
  /src/.../NewGlyph.ctl
  /src/.../IconPreview.vi
Result: FAIL
```

## Unit test failure
```
[UnitTest] FAIL: Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```

## Packaging leg missing
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```


**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Troubleshooting Signals

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)


---

# Signals Catalog

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)


---

# Release Hygiene Checklist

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


---

# Figures & Architecture Diagrams

> **Status:** ✅ Stable
> **Summary:** Quick-reference diagrams for migration to centralized actions and LVAddons structure.

<a id="top"></a>


## Migration to Centralized Actions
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

## LVAddons Structure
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


**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# Glossary & Abbreviations

> **Status:** ✅ Stable
> **Summary:** Quick definitions of terms and acronyms used throughout the wiki.

<a id="top"></a>


| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G-CLI |
| G-CLI | Command-line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tool |
| MIP | Missing-In-Project check for .lvproj parity |
| PPL | Packed Project Library |
| LVAddons | System-level add-on root(s) discoverable by LabVIEW |
| lvaddoninfo.json | Descriptor for add-on identity and minimum LV |
| LibraryPaths | Per-target additional path lists (first wins) |


**See also:** [[LVAddons — System-level Installation]]

[↑ Back to top](#top)


---

# References

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)


---

# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```


---

# Maintainer Print Checklists
<a id="top"></a>

## Release readiness
- [ ] Dev Mode ON + MIP passed
- [ ] Unit tests green (all legs)
- [ ] PPLs built x86 and x64
- [ ] VIP merged and attached
- [ ] LVAddons layout verified (descriptor + Targets)
- [ ] Release notes updated

## Runner provisioning
- [ ] LabVIEW 2021+ installed (bitness needed)
- [ ] VIPM and G-CLI installed
- [ ] runner_dependencies.vipc applied
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Self-hosted runner online

## CI triage (first 5 minutes)
- [ ] Signals IDs included
- [ ] Matrix leg & step specified
- [ ] Log links pasted
- [ ] Dev Mode/MIP checked
- [ ] Issue template used (CI Triage)


---

# Packaging & Release Artifacts
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Produce one VIPM package merged from x86 and x64 PPLs; attach to draft/tag releases.

<a id="top"></a>


## Packaging Flow
```mermaid
graph TD;
 B64["'''PPL x64'''"] --> M["'''Merge'''"];
 B32["'''PPL x86'''"] --> M;
 M --> U["'''Unpack Template'''"];
 U --> I["'''Insert Binaries'''"];
 I --> R["'''Repack .vip'''"];
 R --> A["'''Attach Artifacts and Release'''"];
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip merged | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| main merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
| VIPM Payload | LVAddons Destination |
|---|---|
| vi.lib/acme/hello/... | LVAddons/<addon>/<version>/vi.lib/acme/hello/... |
| examples/acme/hello/... | LVAddons/<addon>/<version>/examples/... |
| Targets/win32/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp |
| Targets/win64/acme/hello/*.lvlibp | LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp |
| resource/dialog/QuickDrop/plugins/*.vi | LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi |


**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
> **Status:** ✅ Stable  
> **Summary:** Early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job **fails fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details><summary>Gate sequence</summary>

```mermaid
sequenceDiagram
  participant WF as Workflow
  participant LV as LabVIEW
  WF->>WF: Dev Mode ON
  WF->>LV: Run MIP check
  WF->>LV: Run unit tests
  WF->>LV: Build PPLs
  WF->>WF: Dev Mode OFF
  WF->>WF: Package VIP
```
</details>

## Stage contracts (at a glance)
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

## CLI & scripts (examples)
```powershell
# Turn Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

## Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | "False green" tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

## Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output
- **SIG-DEV-005** — Dev Mode must be OFF for packaging

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# References
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Minimal references; wiki is designed to be self-contained.

<a id="top"></a>


- Internal briefs and decks on Open Source LabVIEW Actions
- Public repo: ni/labview-icon-editor (pilot)

[↑ Back to top](#top)

---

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

---

# Release Semantics & Versioning
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** How PR builds, main merges, and tags map to artifacts and releases.

<a id="top"></a>


## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate -> Tests -> Builds | Review artifacts |
| main merge | Gate -> Tests -> Builds -> Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph TD;
 PR["'''PR'''"] --> ART["'''Artifacts ('preview')'''"];
 MAIN["'''main merge'''"] --> DRAFT["'''Draft Release and .vip'''"];
 TAG["'''Tag'''"] --> PUB["'''Published Release'''"];
```


**See also:** [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---

# Runner Provisioning Contract
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Defines runner state required for the pipeline to function; not a step-by-step setup guide.

<a id="top"></a>


## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; apply `runner_dependencies.vipc`
- G-CLI on PATH; PowerShell 7+; Node.js 18+

## Determinism
- VIPC is the source of truth; re-apply for identical environment
- Apply-on-change: dependency job triggers only when VIPC file changes

## Health Checks
| Check | Command or Evidence | Expectation |
|---|---|---|
| G-CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |


**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Signals Catalog
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Canonical IDs and next steps for frequent CI signals across runner, gate, tests, package.

<a id="top"></a>


| ID | Scope | Pattern | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | 'g-cli' is not recognized | G-CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | MissingInProjectCLI output | Files not added to .lvproj | Add items; re-run gate |
| SIG-TEST-003 | Tests | FAIL lines in summary | Test regressions | Reproduce; fix |
| SIG-PKG-004 | Package | Missing PPL_x86 | One build leg failed | Fix leg; re-run package |
| SIG-DEV-005 | Gate/Package | Dev Mode must be OFF | Dev Mode left ON | Toggle OFF before package |
| SIG-LVADDONS-006 | Package | Add-on not recognized | Missing lvaddoninfo.json | Ensure descriptor present |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured map | Map to LVAddons Targets |
| SIG-LVADDONS-008 | Compatibility | Not visible in newer LV | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First-load slow | Expected compile | Warm cache once |


**See also:** [[Troubleshooting Signals]]

[↑ Back to top](#top)

---

# Toolchain & Runner Model
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** The expected state of a Windows self-hosted runner and how we provision it deterministically.

<a id="top"></a>


## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows self-hosted runner |
| LabVIEW | Required versions and bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G-CLI | On PATH (`g-cli --help`) |
| PowerShell | 7+ available |
| Node.js | 18+ available |

## Provisioning Flow
```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M->>R: Install LabVIEW ("versions/bitness")
 M->>R: Install VIPM and G-CLI
 M->>R: Apply runner_dependencies.vipc
 R-->>M: G-CLI on PATH
 M->>R: Register self-hosted runner
```


**See also:** [[Runner Provisioning Contract]]

[↑ Back to top](#top)

---

# Troubleshooting Signals
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Triage matrix and decision trees for common pipeline failures.

<a id="top"></a>


## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails early | g-cli not on PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dependencies mismatch | Compare/apply VIPC | Re-apply VIPC; re-run |
| Build artifacts missing VIs | Project vs filesystem mismatch | MIP output | Add to .lvproj; re-run |
| Only one bitness packaged | One leg failed or skipped | Matrix logs | Fix failing leg; re-package |
| Unexpected branding | Fork auto-branding | Package metadata | Accept by design |

## Decision Trees
```mermaid
graph TD;
 A["'''Gate failed'''"] --> B{"Message"};
 B -->|MissingInProject| C["'''Add missing files to project'''"];
 B -->|g-cli not found| D["'''Apply VIPC and fix PATH'''"];
 B -->|Dev Mode ON| E["'''Toggle Dev Mode OFF'''"];
```

```mermaid
graph TD;
 A["'''Tests failed'''"] --> B{"Type"};
 B -->|Assertion| C["'''Fix test or code'''"];
 B -->|Environment| D["'''Apply VIPC; confirm versions'''"];
 B -->|No tests discovered| F["'''Check paths and inputs'''"];
```

```mermaid
graph TD;
 A["'''Package or Release failed'''"] --> B{"Issue"};
 B -->|Missing x86 or x64| C["'''Fix failing build leg'''"];
 B -->|Repack error| D["'''Verify VIPM'''"];
 B -->|Version mismatch| E["'''Align metadata; rebuild both legs'''"];
```


**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---

# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Status:** ✅ Stable
> **Summary:** Event semantics and stage contracts from gate to test to build to package to release.

<a id="top"></a>


## Pipeline Stages
```mermaid
graph TD;
 A["'''Repo Event'''"] --> G["'''Integrity Gate ('Dev Mode ON and MIP')'''"];
 G --> T["'''Unit Tests'''"];
 T --> B1["'''Build PPL x64'''"];
 T --> B2["'''Build PPL x86'''"];
 B1 --> P["'''VIPM Package ('Merge')'''"];
 B2 --> P;
 P --> R["'''Release and Artifacts'''"];
```

### Stage Contracts
| Stage | Contract | Fail-Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |


**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---

# Open Source LabVIEW Actions — Wiki
<a id="top"></a>

## Overview
- [[Home]]
- [[Concepts & Architecture]]

## Setup
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]

## Usage
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP]]
- [[Packaging & Release Artifacts]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Local Parity How-To]]
- [[LVAddons — System-level Installation]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Action YAML Snippets]]

## Troubleshooting
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Maintainer Print Checklists]]

## Reference
- [[Adoption & Fork Model]]
- [[Case Studies - Icon Editor & Actor Framework]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

[↑ Back to top](#top)


---

