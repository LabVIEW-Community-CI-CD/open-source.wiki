# Open Source LabVIEW Actions — Reference Manual

> 🚀 **Start here:** New to this toolkit? Read [[Action YAML Snippets]] and [[Maintainer Print Checklists]], then try [[Local Parity How-To]] to run the dispatcher locally.
<a name="top"></a>
> **Summary:** Entry point to the unified, reusable CI/CD toolkit for LabVIEW open‑source projects—what it is, why it exists, and how the pieces fit together.  
> **Status:** ✅ Stable

## Visual Overview

```mermaid
graph LR;
  A["'Repo Event (PR/Push/Tag)'"]; --> B["'Reusable Workflow'"];;
  B --> C["'Dispatcher PowerShell'"];;
  C --> D["'G CLI'"];;
  D --> E["'LabVIEW Headless'"];;
  E --> F["'Artifacts (PPL and Tests)'"];;
  F --> G["'VIPM Package'"];;
  G --> H["'Draft Release and Assets'"];;
```

```mermaid
graph LR;
    A["'Repo Event (PR / Push / Tag)'"]; --> B["'Reusable Workflow'"];;
    B --> C["'Dispatcher (Invoke-OSAction.ps1)'"];;
    C --> D["'G-CLI'"];;
    D --> E["'LabVIEW Headless Run VIs / Build / Test'"];;
    E --> F["'Artifacts PPL x86/x64, Test Results'"];;
    F --> G["'VIPM Package Merged x86/x64'"];;
    G --> H["'Draft Release / Assets'"];;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>

## Table of Contents
- [[Concepts & Architecture]]
- [[Toolchain & Runner Model]]
- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]
- [[Quality Gates — Dev Mode and MIP|Quality Gates: Development Mode & “Missing‑In‑Project” (MIP)]]
- [[Packaging & Release Artifacts]]
- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]
- [[Matrix Strategy Patterns]]
- [[Adoption & Fork Model]]
- [[Local Parity How-To]]
- [[Hello LV Addon — Sample Skeleton]]
- [[Case Studies - Icon Editor & Actor Framework|Case Studies: Icon Editor & Actor Framework]]
- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]
- [[Signals Catalog]]
- [[Release Hygiene Checklist]]
- [[Figures & Architecture Diagrams]]
- [[Glossary & Abbreviations]]
- [[References]]

## See also

**Appendix**

- [[Open-Source-LabVIEW-Actions_Wiki_Consolidated_v4|Consolidated (V4) — Single Page]]


- [[Concepts & Architecture]]
- [[Workflow Semantics & Reusable Actions]]
- [[Action Contracts (API)]]

[↑ Back to Top](#top)

---

# Concepts & Architecture
<a name="top"></a>
> **Summary:** Architectural overview—dispatcher, G‑CLI, headless LabVIEW, and standardized pipeline stages (gate → test → build → package → release).  
> **Status:** ✅ Stable

## Architecture at a Glance
```mermaid
graph LR;
    subgraph Projects [Project Repositories];
      IE["'Icon Editor'"]; --- AF["'Actor Framework'"]; --- NX["'Next Toolkit'"];;
    end;
    Projects --> RF["'Reusable GitHub Workflows'"];;
    RF --> DISP["'Dispatcher (PowerShell)'"];;
    DISP --> GCLI["'G-CLI'"];;
    GCLI --> LV["'LabVIEW Headless'"];;
    subgraph Pipeline [Pipeline Stages];
      LV --> UT["'Unit Tests'"];;
      UT --> BL["'Build PPL (x86/x64)'"];;
      BL --> PKG["'VIPM Package (merged)'"];;
      PKG --> REL["'GitHub Release / Artifacts'"];;
    end;
```

### Why Centralize? (Comparison)
| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes across repos | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform stages & artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent and reproducible |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Workflow Semantics & Reusable Actions]]
- [[Toolchain & Runner Model]]
- [[Quality Gates — Dev Mode and MIP]]

[↑ Back to Top](#top)


---

# Toolchain & Runner Model
<a name="top"></a>
> **Summary:** Runner state contract for Windows self‑hosted machines: LabVIEW versions/bitness, VIPM+VIPC, G‑CLI, PowerShell 7+, Node 18+.  
> **Status:** ✅ Stable

## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; `runner_dependencies.vipc` applied |
| G‑CLI | Installed and on PATH (`g-cli --version` works) |
| PowerShell | 7+ available (`pwsh`) |
| Node.js | 18+ available |

## Provisioning Flow (Conceptual)

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant R as Runner
  M->>R: Install LabVIEW (versions/bitness)
  M->>R: Install VIPM and G-CLI
  M->>R: Apply runner_dependencies.vipc
  R-->>M: G-CLI on PATH
  M->>R: Register self-hosted runner
```

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant R as Runner
  M->>R: Install LabVIEW (versions/bitness)
  M->>R: Install VIPM
  M->>R: Apply runner_dependencies.vipc
  R->>M: G‑CLI on PATH, toolkits installed
  M->>R: Register GitHub self‑hosted runner
  Note over R: Ready for CI (tests/build/package)
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Runner Provisioning Contract]]
- [[Workflow Semantics & Reusable Actions]]

[↑ Back to Top](#top)


---

# Runner Provisioning Contract
<a name="top"></a>
> **Summary:** Explicit runner preconditions and health checks; ensures builds are reproducible across projects.  
> **Status:** ✅ Stable

## Required State
- LabVIEW installed for required versions/bitness.
- VIPM present; apply `runner_dependencies.vipc` so add‑ons (e.g., G‑CLI) are installed and on PATH.
- PowerShell 7+ and Node.js 18+ installed.

## Determinism
- **VIPC = source of truth**. Re‑applying the VIPC yields a consistent environment.
- **Apply‑on‑change**. CI job applies dependencies when the VIPC changes; initial provisioning is manual.

## Health Checks
| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Toolchain & Runner Model]]
- [[Quality Gates — Dev Mode and MIP]]

[↑ Back to Top](#top)


---

# Workflow Semantics & Reusable Actions
<a name="top"></a>
> **Summary:** Pipeline semantics and stage contracts; how reusable actions are orchestrated across matrix legs.  
> **Status:** ✅ Stable

## Pipeline Stages (Visual)

```mermaid
graph LR;
  A["'Repo Event'"]; --> G["'Integrity Gate (Dev Mode ON + MIP)'"];;
  G --> T["'Unit Tests'"];;
  T --> B1["'Build PPL x64'"];;
  T --> B2["'Build PPL x86'"];;
  B1 --> P["'VIPM Package (Merge)'"];;
  B2 --> P;
  P --> R["'Release / Artifacts'"];;
```

```mermaid
graph LR;
  A["'Repo Event'"]; --> G["'Integrity Gate (Dev Mode ON + MIP)'"];;
  G --> T["'Unit Tests'"];;
  T --> B1["'Build PPL x64'"];;
  T --> B2["'Build PPL x86'"];;
  B1 --> P["'VIPM Package Merge x86/x64'"];;
  B2 --> P;
  P --> R["'Release / Artifacts'"];;
```

### Stage Contracts (Summary)
| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project items; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged artifacts) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned or missing artifact blocks release |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Action Contracts (API)]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)


---

# Action Contracts (API)
<a name="top"></a>
> **Summary:** API‑style specs for reusable actions (inputs, behavior, outputs) and failure modes for fast triage.  
> **Status:** ✅ Stable

## Wrapper → Dispatcher → LabVIEW

```mermaid
sequenceDiagram
  participant WF as Reusable Action
  participant PS as Dispatcher
  participant GC as G-CLI
  participant LV as LabVIEW
  WF->>PS: Inputs (bitness, min LV, dry_run, log_level)
  PS->>GC: Invoke target LabVIEW & VI
  GC->>LV: Headless VI execution
  LV-->>GC: Exit code and logs
  GC-->>PS: Propagate status
  PS-->>WF: Artifacts and status
```

```mermaid
sequenceDiagram
  participant WF as Reusable Action
  participant PS as Dispatcher (PowerShell)
  participant GC as G‑CLI
  participant LV as LabVIEW
  WF->>PS: Inputs (bitness, min LV, dry_run, log_level)
  PS->>GC: Invoke target LabVIEW & VI
  GC->>LV: Headless VI execution
  LV-->>GC: Exit code + logs
  GC-->>PS: Propagate status
  PS-->>WF: Artifacts + status
```

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| `minimum_supported_lv_version` | Minimum LabVIEW version expected |
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` | Simulate without writing artifacts |
| `log_level` | `INFO` or `DEBUG` |
**Behavior:** Runs tests headlessly; non‑zero returns fail the job.  
**Outputs:** Test logs + summary artifacts.

### `build-lvlibp@v1`
| Input | Description |
|---|---|
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` / `log_level` | Optional diagnostics |
**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness‑specific PPL artifact.

### `build-vi-package@v1`
| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| `dry_run` / `log_level` | Optional diagnostics |
**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

## Failure Modes (per Action)
### `run-unit-tests@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Non‑zero exit; “Test failed” | One or more unit tests failed | Inspect test summary artifact | Fix failing tests; re‑run |
| “Could not start LabVIEW” | LV version/bitness not available | Verify installed versions | Install required LV; rerun |
| “g-cli not found” | G‑CLI missing from PATH | `g-cli --help` on runner | Apply VIPC; ensure PATH |
| “No tests discovered” | Wrong test path/config | Review inputs & project layout | Correct paths; ensure inclusion in `.lvproj` |

### `build-lvlibp@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error or missing dependency | Build locally | Fix source; apply VIPC |
| “Bitness mismatch” | Requested bitness not installed | Confirm installed LV | Install missing bitness |
| “Project item missing” | `.lvproj` missing files | Run MIP gate | Add files; re‑run |

### `build-vi-package@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Missing x86/x64 artifact” | One leg failed/skipped | Verify matrix results | Fix failing leg; re‑run |
| “VIPM repack failed” | VIPM unavailable/script error | Check VIPM presence/logs | Install/repair VIPM |
| “Version conflict” | Metadata mismatch across legs | Inspect version labels | Align metadata; rebuild |

## Example Input Payloads (YAML / JSON)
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
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
        with: { log_level: "INFO" }
```
```json
{
  "action": "run-unit-tests",
  "minimum_supported_lv_version": "2021",
  "supported_bitness": "64",
  "dry_run": false,
  "log_level": "INFO"
}
```

## Contract Validator (PowerShell)
```powershell
Param([Parameter(Mandatory=$true)][string]$InputJsonPath)
if (!(Test-Path $InputJsonPath)) { Write-Error "Input not found"; exit 2 }
$inp = Get-Content $InputJsonPath | ConvertFrom-Json
$errors = @()
if (-not $inp.action) { $errors += "Missing: action" }
if ($inp.action -in @("run-unit-tests","build-lvlibp")) {
  if (-not $inp.supported_bitness -or $inp.supported_bitness -notin @("32","64")) {
    $errors += "Invalid supported_bitness (expected '32' or '64')"
  }
}
if ($inp.minimum_supported_lv_version -and $inp.minimum_supported_lv_version -notmatch '^(20\d{2})$') {
  $errors += "minimum_supported_lv_version should be like '2021'"
}
if (-not (Get-Command g-cli -ErrorAction SilentlyContinue)) { $errors += "g-cli not found on PATH" }
if ($errors.Count -gt 0) { Write-Host "Validator: FAIL"; $errors | % { Write-Host " - $_" }; exit 1 } else { Write-Host "Validator: PASS"; exit 0 }
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Workflow Semantics & Reusable Actions]]
- [[Troubleshooting Signals]]

[↑ Back to Top](#top)


---

# Quality Gates — Dev Mode and MIP

> **Status:** ✅ Stable  
> **Summary:** Defines the early pipeline gate that prevents “false green” builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests/builds.

<a id="top"></a>

### Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies—this exposes missing project membership and path mistakes.
- **MIP** verifies the `.lvproj` contains everything the build/test expects.

### Gate contract
- Dev Mode is **ON** before running MIP and tests.  
- MIP **must pass** or the job fails **fast**.  
- Tests and builds run **only** after Dev Mode + MIP are green.  
- Dev Mode is **OFF** before packaging.

<details>
<summary>📈 Gate sequence (Mermaid)</summary>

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

### Stage contracts
| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

### CLI & scripts
```powershell
# Dev Mode ON to ensure repo code is used
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1

# Run MIP via dispatcher (example inputs)
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# After tests/builds:
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```

### Pitfalls & fixes
| Pitfall | Symptom | Fix |
|---|---|---|
| Dev Mode left ON during packaging | Packaging step warns or fails | Ensure explicit OFF before packaging |
| MIP skipped | “False green” tests | Always run Dev Mode ON + MIP before tests |
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re‑run gate |

### Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output  
- **SIG-DEV-005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)


---

# Packaging & Release Artifacts
<a name="top"></a>
> **Summary:** Artifact expectations by event and VIPM packaging, including merged x86/x64 packages and LVAddons mapping.  
> **Status:** ✅ Stable

## Packaging Flow

```mermaid
graph LR;
  B64["'PPL x64'"]; --> M["'Merge'"];;
  B32["'PPL x86'"]; --> M;
  M --> U["'Unpack Template'"];;
  U --> I["'Insert Binaries'"];;
  I --> R["'Repack .vip'"];;
  R --> A["'Attach Artifacts / Release'"];;
```

```mermaid
graph LR;
  B64["'PPL x64'"]; --> M["'Merge'"];;
  B32["'PPL x32'"]; --> M;
  M --> U["'Unpack VIPM Template'"];;
  U --> I["'Insert x86 & x64 binaries'"];;
  I --> R["'Repack as single .vip'"];;
  R --> A["'Attach to Release / Artifacts'"];;
```

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
**Goal:** Package build outputs into a `.vip` that deploys under **LVAddons** (not the LabVIEW folder). The payload layout mirrors the LVAddons tree.

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/...` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/...` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[LVAddons — System-level Installation]]
- [[Release Semantics & Versioning]]

[↑ Back to Top](#top)


---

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


---

# Release Semantics & Versioning
<a name="top"></a>
> **Summary:** Event semantics for PRs, main merges, and tags; how artifacts and releases are produced.  
> **Status:** ✅ Stable

## Event Semantics

```mermaid
graph LR;
  PR["'PR'"]; --> ART["'Artifacts (preview)'"];;
  MAIN["'main merge'"]; --> DRAFT["'Draft Release + .vip'"];;
  TAG["'Tag'"]; --> PUB["'Published Release'"];;
```

| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph LR;
   PR["'PR'"]; --> ART["'Artifacts (preview)'"];;
   MAIN["'main merge'"]; --> DRAFT["'Draft Release + .vip'"];;
   TAG["'Tag'"]; --> PUB["'Published Release'"];;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Matrix Strategy Patterns]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)


---

# Matrix Strategy Patterns
<a name="top"></a>
> **Summary:** Recommended build matrices (bitness, versions, schedules) with YAML sketches and trade‑offs.  
> **Status:** ✅ Stable

## Patterns (At a Glance)
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version, dual-bitness | Toolkits supporting x86/x64 | Fast feedback, one `.vip` | Longer packaging step |
| Multi-version, single-bitness | Validate across LV 2021/2023 | Cross-version assurance | Longer CI wall time |
| Multi-version, dual-bitness | Broad support | Maximum coverage | Highest runtime |
| Nightly matrix (schedule) | Heavy builds/tests | Keeps PRs fast | Needs infra capacity |

## YAML Sketch — Single-version, dual-bitness
```yaml
strategy:
  matrix: { bitness: [32, 64] }
steps:
  - name: Build
    uses: .../build-lvlibp@v1
    with: { supported_bitness: ${{ matrix.bitness }} }
```

## YAML Sketch — Multi-version, dual-bitness
```yaml
strategy:
  matrix: { lv: [2021, 2023], bitness: [32, 64] }
steps:
  - name: Run tests
    uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Scheduled Nightly
```yaml
on:
  schedule:
    - cron: "0 3 * * *"  # 03:00 UTC nightly
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Release Semantics & Versioning]]
- [[Action Contracts (API)]]

[↑ Back to Top](#top)


---

# Adoption & Fork Model
<a name="top"></a>
> **Summary:** How forks inherit the centralized pipeline and auto‑branding to ensure artifact provenance.  
> **Status:** ✅ Stable

## Fork Lifecycle

```mermaid
graph LR;
  F["'User Forks Repo'"]; --> EA["'Enable Actions'"];;
  EA --> SR["'Self-Hosted Runner Ready'"];;
  SR --> CI["'Run CI'"];;
  CI --> AB["'Auto-Brand Artifacts'"];;
  CI --> UI["'Update to latest actions'"];;
  UI --> CI;
```

```mermaid
graph LR;
  F["'User Forks Repo'"]; --> EA["'Enable Actions'"];;
  EA --> SR["'Self‑Hosted Runner ready'"];;
  SR --> CI["'Run CI (same actions)'"];;
  CI --> AB["'Auto‑Brand Artifacts'"];;
  CI --> UI["'Update to latest actions'"];;
  UI --> CI;
```

### Official vs Fork (At a Glance)
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | NI / project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Case Studies - Icon Editor & Actor Framework]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)


---

# Local Parity How‑To
<a name="top"></a>
> **Summary:** Reproduce CI locally with the same dispatcher, inputs, and gate sequencing; validate LVAddons layout.  
> **Status:** ✅ Stable

## Preflight (Environment Parity)
```powershell
g-cli --help
pwsh -v
node -v
```

## Prepare Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```
```json
{ "action": "build-lvlibp", "supported_bitness": "32", "log_level": "INFO" }
```
```json
{ "action": "build-vi-package", "log_level": "INFO" }
```

## Invoke the Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## Integrity Gates (Dev Mode + MIP)
- Dev Mode ON → MIP → Tests → Build → Dev Mode OFF → Package

## Artifacts & Logs
| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip` |

## LVAddons Parity
- Ensure `lvaddoninfo.json` present; PPLs under `Targets\\win32` and `Targets\\win64`.

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[CI Log Snippets & Triage Examples]]
- [[Troubleshooting Signals]]

[↑ Back to Top](#top)


---

# Action YAML Snippets
> **Status:** ✅ Stable  
> **Summary:** Copy/paste‑ready GitHub Actions workflow snippets for PR CI, release on tag, nightly, and a reusable workflow.

> These examples follow GitHub Actions syntax (triggers, matrix, reusable workflows). See GitHub docs for **workflow syntax**, **schedule/cron**, and **reusable workflows via `workflow_call`**.
>
> - Workflow syntax: triggers, jobs, steps (`on:`, `jobs:`)  
> - Schedule/cron examples  
> - Reusable workflow `workflow_call` and `uses`

## 1) Pull Request CI (matrix x86/x64)
```yaml
name: PR CI
on:
  pull_request:
    branches: [ main ]
jobs:
  build-test:
    runs-on: [self-hosted, windows]
    strategy:
      matrix:
        bitness: [32, 64]
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests
        uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with:
          minimum_supported_lv_version: "2021"
          supported_bitness: ${{ matrix.bitness }}
          log_level: INFO
      - name: Build PPL
        uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ matrix.bitness }}
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: ppl-${{ matrix.bitness }}
          path: artifacts/ppl/${{ matrix.bitness == '64' && 'x64' || 'x86' }}/*.lvlibp
```

## 2) Release on tag (merge x86/x64; attach .vip)
```yaml
name: Release
on:
  push:
    tags: [ "v*.*.*" ]
jobs:
  package:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - name: Build x86
        uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - name: Build x64
        uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - name: Package VIP
        uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Upload Release Asset
        uses: softprops/action-gh-release@v2
        with:
          files: artifacts/vip/*.vip
```

## 3) Nightly (03:00 UTC)
```yaml
name: Nightly
on:
  schedule:
    - cron: "0 3 * * *"
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests (x64)
        uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## 4) Reusable workflow (called by others)
```yaml
name: LV Build Reusable
on:
  workflow_call:
    inputs:
      lv_version:
        required: true
        type: string
      bitness:
        required: true
        type: string
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - name: Build PPL
        uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          minimum_supported_lv_version: ${{ inputs.lv_version }}
          supported_bitness: ${{ inputs.bitness }}
```
**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]] • [[Matrix Strategy Patterns]] • [[Local Parity How-To]]

---
_Last updated: 2025-08-27 06:27 UTC_


---

# Maintainer Print Checklists
> **Status:** ✅ Stable  
> **Summary:** One-page checklists you can print or paste into PRs/releases.

## Release Readiness (Tag or Main)
- [ ] Integrity Gate green: **Dev Mode ON + MIP** passed
- [ ] Unit tests green on all matrix legs (x86/x64, LV versions)
- [ ] Build artifacts present: `artifacts/ppl/x86/*.lvlibp`, `artifacts/ppl/x64/*.lvlibp`
- [ ] VIP package present: `artifacts/vip/*.vip` (merged x86/x64)
- [ ] Versioning set (semver): `vMAJOR.MINOR.PATCH`
- [ ] Release notes updated (changes, known issues)
- [ ] Dev Mode **OFF** before packaging
- [ ] Smoke tests on clean LV x86/x64
- [ ] LVAddons layout: `lvaddoninfo.json` present; PPLs under `Targets/win32` and `Targets/win64`

## Runner Provisioning
- [ ] Windows self-hosted runner online
- [ ] LabVIEW versions/bitness installed (e.g., 2021 32/64)
- [ ] VIPM installed and VIPC applied
- [ ] G-CLI on PATH for the runner service account
- [ ] PowerShell 7+ and Node 18+ available
- [ ] Workspace has read/write to project and artifacts

## CI Triage (First 5 Minutes)
- [ ] Identify **Signals ID** (e.g., SIG-MIP-002, SIG-GCLI-001)
- [ ] Capture failing **matrix leg** (OS, LV version, bitness)
- [ ] Link **logs/artifacts** in issue using CI Triage template
- [ ] Check **Dev Mode** state around packaging
- [ ] Look for MIP “missing project items” lines

**See also:** [[Release Hygiene Checklist]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[LVAddons — System-level Installation]]

---
_Last updated: 2025-08-27 06:27 UTC_


---

# Hello LV Addon — Sample Skeleton (LVAddons‑ready)
<a name="top"></a>
> **Summary:** Minimal LVAddons‑ready sample layout and packaging/CI alignment for a simple add‑on.  
> **Status:** ✅ Stable

## LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  resource\dialog\QuickDrop\plugins\*.vi
  Targets\win32\acme\hello\*.lvlibp
  Targets\win64\acme\hello\*.lvlibp
  examples\acme\hello\*.vi
  help\acme\hello\*
```

## `lvaddoninfo.json`
```json
{ "AddonName": "acme-hello-addon", "ApiVersion": "v1", "MinimumSupportedLVVersion": "22.3" }
```

## CI Alignment
- Build per bitness → package to LVAddons layout → release merged `.vip`.

## Artifact Naming
| Artifact | Pattern |
|---|---|
| PPL (x64) | `artifacts/ppl/x64/acme.hello.lvlibp` |
| PPL (x86) | `artifacts/ppl/x86/acme.hello.lvlibp` |
| VIPM | `artifacts/vip/acme-hello-addon_<semver>.vip` |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[LVAddons — System-level Installation]]
- [[Packaging & Release Artifacts]]

[↑ Back to Top](#top)


---

# Case Studies - Icon Editor & Actor Framework

> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**. Centralized actions replaced per‑repo scripts, improved determinism, and standardized release artifacts.

<a id="top"></a>

### Icon Editor (pilot)
- Public repo: **ni/labview-icon-editor** — first adopter of the centralized CI approach.  
  Link: https://github.com/ni/labview-icon-editor
- **Before:** per‑repo bespoke scripts, harder maintenance, non‑uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

**Highlights**
- Faster triage (consistent logs & signals).  
- Reproducible builds (VIPC + G‑CLI + dispatcher).  
- Channelized releases (PR artifacts vs tag releases).

<details>
<summary>📌 Outcome snapshot (table)</summary>

| Area | Before (per‑repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions + dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad‑hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged `.vip` |
| Release | Manual | Draft on `main`, publish on tag |
</details>

### Actor Framework (first consumer)
- Adopted the shared actions after the Icon Editor pilot.  
- Benefited from: **uniform gates**, **shared packaging**, and **artifact naming**.  
- Result: Less boilerplate in repo, quicker release readiness.

**Lessons learned**
- Centralize early gates (Dev Mode + MIP) to prevent false greens.  
- Keep package layout aligned with **LVAddons** (descriptor + `Targets`).  
- Use matrix builds to surface bitness/compatibility issues early.

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

# CI Log Snippets & Triage Examples
<a name="top"></a>
> **Summary:** Sanitized log excerpts mapped to known patterns; copy‑paste friendly triage steps.  
> **Status:** ⚠️ Evolving

## A) G‑CLI missing on runner
```
'g-cli' is not recognized as an internal or external command
```
**Triage:** Apply VIPC; ensure PATH includes G‑CLI.

## B) MIP failure (missing project membership)
```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage:** Add listed files to `.lvproj`; re‑run.

## C) Unit test failure
```
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
Result: FAIL (exit code non-zero)
```
**Triage:** Reproduce with dispatcher locally; fix; re‑run.

## D) Packaging: missing one architecture
```
[Package] Missing: PPL_x86 -> NOT FOUND
Abort: cannot produce merged .vip
```
**Triage:** Fix failing bitness leg; re‑run package.

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Troubleshooting Signals]]
- [[Signals Catalog]]

[↑ Back to Top](#top)


---

# Troubleshooting Signals
<a name="top"></a>
> **Summary:** Symptom → cause → check → fix tables and decision trees for fast diagnosis.  
> **Status:** ⚠️ Evolving

## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner missing dependency | Verify VIPC; compare | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP output | Add to `.lvproj`; re‑run gate |
| Only one bitness packaged | One leg failed/skipped | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Package metadata | Accept (by design) |

## Decision Trees
### Gate Failures
```mermaid
graph LR;
  A["'Gate failed'"]; --> B{{Message?}};
  B -->|MissingInProject| C["'Add missing files to .lvproj'"]; --> Z["'Re-run gate'"];;
  B -->|g-cli not found| D["'Apply VIPC; fix PATH'"]; --> Z;
  B -->|Dev Mode ON| E["'Toggle Dev Mode OFF'"]; --> Z;
```
### Test Failures
```mermaid
graph LR;
  A["'Tests failed'"]; --> B{{Type?}};
  B -->|Assertion| C["'Fix test or code'"]; --> Z["'Re-run tests'"];;
  B -->|Environment| D["'Runner deps mismatch'"]; --> E["'Apply VIPC; confirm versions'"]; --> Z;
  B -->|No tests discovered| F["'Check paths & inputs'"]; --> Z;
```
### Packaging/Release Failures
```mermaid
graph LR;
  A["'Packaging/Release failed'"]; --> B{{Issue?}};
  B -->|Missing x86/x64| C["'Fix failing build leg'"]; --> Z["'Re-run packaging'"];;
  B -->|Repack error| D["'Verify VIPM installed/logs'"]; --> Z;
  B -->|Version mismatch| E["'Align metadata; rebuild both legs'"]; --> Z;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[CI Log Snippets & Triage Examples]]
- [[Signals Catalog]]

[↑ Back to Top](#top)


---

# Signals Catalog
<a name="top"></a>
> **Summary:** Canonical IDs for frequent CI signals with pattern and next‑step guidance.  
> **Status:** ⚠️ Evolving

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Items not in `.lvproj` | Add to project; re‑run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in summary | Test regressions | Reproduce via dispatcher; fix |
| SIG-PKG-004 | Package | `Missing: PPL_x86 -> NOT FOUND` | One build leg failed | Fix matrix leg; re‑package |
| SIG-DEV-005 | Gate | `Dev Mode must be OFF` | Dev Mode left ON | Toggle OFF before packaging |
| SIG-LVADDONS-006 | Package | Add‑on not recognized post‑install | Missing `lvaddoninfo.json` | Ensure descriptor matches folder |
| SIG-LVADDONS-007 | Layout | PPLs in LabVIEW folder | Misconfigured map | Map to LVAddons `Targets/{win32,win64}` |
| SIG-LVADDONS-008 | Compatibility | Visible in older LV only | Min LV too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First‑load slow | Expected compile | Warm cache once |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Troubleshooting Signals]]

[↑ Back to Top](#top)


---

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


---

# Figures & Architecture Diagrams
<a name="top"></a>
> **Summary:** Key diagrams and PNG thumbnails summarizing pipeline and LVAddons layout.  
> **Status:** ✅ Stable

## Inline Diagrams (for quick reference)

```mermaid
graph LR;
  Old["'Per-Repo Scripts'"]; --> Drift["'Drift'"];;
  Drift --> Pain["'Maintenance and Onboarding Pain'"];;
  Old --> Central["'Centralized Actions'"];;
  Central --> One["'One Dispatcher'"];;
  One --> Many["'Many Projects Benefit'"];;
```

```mermaid
graph LR;
  Old["'Per‑Repo Scripts'"]; --> Drift;
  Drift --> Pain["'Maintenance & Onboarding Pain'"];;
  Old --> Central["'Centralized Actions'"];;
  Central --> One["'One Dispatcher'"];;
  One --> Many["'Many Projects Benefit'"];;
```

## LVAddons Structure

```mermaid
graph LR;
  Root["'LVAddons Root'"]; --> Addon["'Add-on Folder'"];;
  Addon --> Ver["'Version Folder'"];;
  Ver --> VIL["'vi.lib/...'"];;
  Ver --> T32["'Targets/win32/...'"];;
  Ver --> T64["'Targets/win64/...'"];;
  Ver --> RES["'resource/...'"];;
  Ver --> EX["'examples/...'"];;
```

```mermaid
graph LR;
  Root["'LVAddons Root'"]; --> Addon["'Add-on Folder'"];;
  Addon --> Ver["'Version Folder'"];;
  Ver --> VIL["'vi.lib/...'"];;
  Ver --> T32["'Targets/win32/...'"];;
  Ver --> T64["'Targets/win64/...'"];;
  Ver --> RES["'resource/...'"];;
  Ver --> EX["'examples/...'"];;
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Concepts & Architecture]]
- [[Workflow Semantics & Reusable Actions]]

[↑ Back to Top](#top)


---

# Glossary & Abbreviations
<a name="top"></a>
> **Summary:** Quick reference for terms (dispatcher, G‑CLI, VIPM/VIPC, Dev Mode, MIP, PPL, LVAddons).  
> **Status:** ✅ Stable

## Terms (Quick Reference)
| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G‑CLI |
| G‑CLI | Community CLI to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load repository VIs instead of installed tools |
| MIP | Missing‑In‑Project check for `.lvproj` parity |
| PPL | Packed Project Library |
| LVAddons | System‑level add‑on root(s) discoverable by LabVIEW |
| `lvaddoninfo.json` | Descriptor declaring add‑on identity & minimum LV |
| LibraryPaths | Per‑target lists of additional library paths |

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Home]]

[↑ Back to Top](#top)


---

# References
<a name="top"></a>
> **Summary:** Brief provenance note pointing to internal briefs and public examples.  
> **Status:** ✅ Stable

This wiki distills internal briefs, slide decks, and executive summaries for the Open Source LabVIEW Actions. For public examples of these CI practices, see the **ni/labview-icon-editor** repository.

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Home]]

[↑ Back to Top](#top)
