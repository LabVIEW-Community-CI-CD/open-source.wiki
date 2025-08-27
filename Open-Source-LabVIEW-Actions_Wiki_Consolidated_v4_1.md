<a name="top"></a>
# Home

> **Summary:** Central reference for the unified CI/CD system used across LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
graph LR;
A["Repo Event (PR / Push / Tag)"] --> B[Reusable Workflow];
B --> C["Dispatcher (PowerShell)"];
C --> D["G-CLI"];
D --> E["LabVIEW Headless Run VIs / Build / Test"];
E --> F["Artifacts PPL x86/x64, Test Results"];
F --> G["VIPM Package Merged x86/x64"];
G --> H["Draft/Published Release"];
```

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

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Home|Home]] • [[Concepts & Architecture|Next: Concepts & Architecture →]]


---

<a name="top"></a>
# Concepts & Architecture

> **Summary:** End‑to‑end view of the reusable actions architecture and the rationale for centralization.

**Status:** ✅ Stable

## Architecture at a Glance

```mermaid
graph TB;
subgraph Projects [Project Repositories];
IE[Icon Editor] --- AF[Actor Framework] --- NEXT[Next Toolkit];
end;
Projects --> RF[Reusable GitHub Workflows];
RF --> DISP["Dispatcher (PowerShell)"];
DISP --> GCLI["G-CLI"];
GCLI --> LV[LabVIEW Headless];
subgraph Pipeline [Stages];
LV --> UT[Unit Tests];
UT --> BL["Build PPL (x86/x64)"];
BL --> PKG["VIPM Package (merged)"];
PKG --> REL["GitHub Release / Artifacts"];
end;
```

### Why Centralize?

| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes across repos | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform stages & artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent & reproducible |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Figures & Architecture Diagrams]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Home|← Previous: Home]] • [[Home|Home]] • [[Toolchain & Runner Model|Next: Toolchain & Runner Model →]]


---

<a name="top"></a>
# Toolchain & Runner Model

> **Summary:** Defines the expected state of self‑hosted runners and external tools.

**Status:** ✅ Stable

## Runner State Checklist

| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; `runner_dependencies.vipc` applied |
| G‑CLI | Installed and on PATH (`g-cli --version`) |
| PowerShell | 7+ (`pwsh`) |
| Node.js | 18+ |

## Provisioning Flow (Conceptual)

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant R as Runner
  M->>R: Install LabVIEW (versions/bitness)
  M->>R: Install VIPM
  M->>R: Apply runner_dependencies.vipc
  R->>M: G-CLI on PATH, toolkits installed
  M->>R: Register GitHub self-hosted runner
  Note over R: Ready for CI (tests/build/package)
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Runner Provisioning Contract]] • [[Troubleshooting Signals]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Concepts & Architecture|← Previous: Concepts & Architecture]] • [[Home|Home]] • [[Runner Provisioning Contract|Next: Runner Provisioning Contract →]]


---

<a name="top"></a>
# Runner Provisioning Contract

> **Summary:** Formal contract for runner readiness and deterministic behavior.

**Status:** ✅ Stable

## Required State

- LabVIEW installed for required versions/bitness.
- VIPM present; apply `runner_dependencies.vipc` so toolkits (incl. G‑CLI) are installed and on PATH.
- PowerShell 7+ and Node.js 18+ installed for orchestration helpers.

## Determinism

- VIPC is the source of truth. Re‑applying yields identical environments.
- Apply‑on‑change: CI job that applies VIPC triggers **only when the VIPC file changes**.

## Health Checks

| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help prints (non‑zero exit indicates failure) |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Toolchain & Runner Model]] • [[Quality Gates — Dev Mode and MIP]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Toolchain & Runner Model|← Previous: Toolchain & Runner Model]] • [[Home|Home]] • [[Workflow Semantics & Reusable Actions|Next: Workflow Semantics & Reusable Actions →]]


---

<a name="top"></a>
# Workflow Semantics & Reusable Actions

> **Summary:** Defines stage semantics and how reusable actions implement them.

**Status:** ✅ Stable

## Pipeline Stages (Visual)

```mermaid
graph LR;
A[Repo Event] --> G["Integrity Gate (Dev Mode ON + MIP)"];
G --> T[Unit Tests];
T --> B1[Build PPL x64];
T --> B2[Build PPL x86];
B1 --> P["VIPM Package Merge x86/x64"];
B2 --> P;
P --> R["Release / Artifacts"];
```

### Stage Contracts (Summary)

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project membership; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned/missing artifact blocks release |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Runner Provisioning Contract|← Previous: Runner Provisioning Contract]] • [[Home|Home]] • [[Action Contracts (API)|Next: Action Contracts (API) →]]


---

<a name="top"></a>
# Action Contracts (API)

> **Summary:** API contracts for reusable actions, with failure modes and I/O schema examples.

**Status:** ✅ Stable

## Wrapper → Dispatcher → LabVIEW

```mermaid
sequenceDiagram
  participant WF as Reusable Action
  participant PS as Dispatcher (PowerShell)
  participant GC as G-CLI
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

**Behavior:** Runs tests headlessly; non‑zero fails the job.  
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
**Outputs:** Versioned `.vip` artifact.

## Failure Modes (per Action)

### `run-unit-tests@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Non‑zero exit; “Test failed” | One or more unit tests failed | Inspect test summary artifact | Fix failing tests; re‑run |
| “Could not start LabVIEW” | LabVIEW version/bitness not available | Verify installed versions | Install required LabVIEW |
| “g-cli not found” | G‑CLI missing from PATH | `g-cli --help` | Apply VIPC; fix PATH |
| “No tests discovered” | Wrong test path/config | Review inputs & test locations | Correct paths; include tests in `.lvproj` |

### `build-lvlibp@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error/missing dep | Build locally with dispatcher | Fix source; apply VIPC |
| “Bitness mismatch” | Requested bitness not installed | Confirm installed LV bitness | Install missing bitness |
| “Project item missing” | `.lvproj` missing files | Run MIP gate output | Add files to `.lvproj` |

### `build-vi-package@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Missing x86/x64 artifact” | One build leg failed/skipped | Verify matrix results | Fix failing leg; re‑run packaging |
| “VIPM repack failed” | VIPM unavailable/script error | Check VIPM presence/logs | Install/repair VIPM |
| “Version conflict” | Metadata mismatch | Inspect labels/artifacts | Align metadata; rebuild legs |

## Example Input Payloads (YAML / JSON)

**YAML**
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

**JSON (local dispatcher)**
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
    $errors += "Invalid supported_bitness ('32' or '64')"
  }
}
if ($inp.minimum_supported_lv_version -and $inp.minimum_supported_lv_version -notmatch '^(20\d{2})$') {
  $errors += "minimum_supported_lv_version like '2021'"
}
if (-not (Get-Command g-cli -ErrorAction SilentlyContinue)) { $errors += "g-cli not found on PATH" }

if ($errors.Count -gt 0) { Write-Host "Validator: FAIL"; $errors | % { " - $_" }; exit 1 } else { Write-Host "Validator: PASS"; exit 0 }
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Workflow Semantics & Reusable Actions|← Previous: Workflow Semantics & Reusable Actions]] • [[Home|Home]] • [[Quality Gates — Dev Mode and MIP|Next: Quality Gates — Dev Mode and MIP →]]


---

<a id="top"></a>
# Quality Gates — Dev Mode and MIP

> **Summary:** Early gates prevent false greens by pairing **Dev Mode ON** with **Missing‑In‑Project (MIP)** before tests and builds proceed.

**Status:** ✅ Stable

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies—this exposes missing project membership and path mistakes.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no “works on my machine” leaks).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job fails **fast**.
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
</details>

### Stage contracts (at a glance)
| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP | Missing in project; G-CLI missing |
| Tests | Headless via dispatcher | Any failing test |
| Build | PPLs per bitness | Compile failure |
| Package | Merge x86/x64 into one `.vip` | One leg missing |
| Release | Tag/main semantics | Missing artifact or bad version |

### CLI & scripts (examples)
Use whatever names your repo uses for these helpers; below are typical schemes.

```powershell
# Turn Dev Mode ON to ensure repo code is used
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
| G-CLI not on PATH | Dispatcher fails early | Apply VIPC; verify `g-cli --help` on the runner |
| Project vs filesystem mismatch | MIP lists missing `.vi` / `.ctl` | Add items to `.lvproj`; re-run gate |

### Signals mapping
- **SIG-MIP-002** — Missing items detected in MIP output  
- **SIG-DEV-005** — Dev Mode must be OFF for packaging  

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:41 UTC_

**Navigation:** [[Action Contracts (API)|← Previous: Action Contracts (API)]] • [[Home|Home]] • [[Packaging & Release Artifacts|Next: Packaging & Release Artifacts →]]


---

<a name="top"></a>
# Packaging & Release Artifacts

> **Summary:** Artifact strategy and merged VIP packaging mapped to LVAddons layout.

**Status:** ✅ Stable

## Packaging Flow

```mermaid
graph LR;
B64[PPL x64] --> M[Merge];
B32[PPL x32] --> M;
M --> U[Unpack VIPM Template];
U --> I["Insert x86 & x64 binaries"];
I --> R["Repack as single .vip"];
R --> A["Attach to Release / Artifacts"];
```

### Artifact Matrix

| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

> Ensure `lvaddoninfo.json` is installed into the version folder.

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Quality Gates — Dev Mode and MIP|← Previous: Quality Gates — Dev Mode and MIP]] • [[Home|Home]] • [[LVAddons — System-level Installation|Next: LVAddons — System-level Installation →]]


---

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


---

<a name="top"></a>
# Release Semantics & Versioning

> **Summary:** Defines PR/main/tag behaviors and release outputs.

**Status:** ✅ Stable

## Event Semantics

| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

```mermaid
graph LR;
PR[PR] --> ART["Artifacts (preview)"];
MAIN[main merge] --> DRAFT["Draft Release + .vip"];
TAG[Tag] --> PUB[Published Release];
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Packaging & Release Artifacts]] • [[Matrix Strategy Patterns]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[LVAddons — System-level Installation|← Previous: LVAddons — System-level Installation]] • [[Home|Home]] • [[Matrix Strategy Patterns|Next: Matrix Strategy Patterns →]]


---

<a name="top"></a>
# Matrix Strategy Patterns

> **Summary:** Common CI matrix layouts with YAML sketches and trade‑offs.

**Status:** ✅ Stable

## Patterns (At a Glance)
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version, dual-bitness | Most toolkits supporting both x86/x64 | Fast feedback, one `.vip` | Longer packaging step |
| Multi-version, single-bitness | Validating across LV 2021/2023 | Cross-version assurance | Longer CI wall time |
| Multi-version, dual-bitness | Broad support matrix | Maximum coverage | Highest runtime |
| Nightly matrix (schedule) | Heavy builds/tests | Keeps PRs fast | Needs infra capacity |

## YAML Sketch — Single-version, dual-bitness
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - name: Build
    uses: .../build-lvlibp@v1
    with: { supported_bitness: ${{ matrix.bitness }} }
```

## YAML Sketch — Multi-version, dual-bitness
```yaml
strategy:
  matrix:
    lv: [2021, 2023]
    bitness: [32, 64]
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
    - cron: "0 3 * * *" # 03:00 UTC nightly
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Release Semantics & Versioning|← Previous: Release Semantics & Versioning]] • [[Home|Home]] • [[Adoption & Fork Model|Next: Adoption & Fork Model →]]


---

<a name="top"></a>
# Adoption & Fork Model

> **Summary:** How forks inherit the pipeline safely with auto‑branding for release identity.

**Status:** ✅ Stable

## Fork Lifecycle

```mermaid
graph TB;
F[User Forks Repo] --> EA[Enable Actions];
EA --> SR["Self-Hosted Runner ready"];
SR --> CI["Run CI (same actions)"];
CI --> AB["Auto-Brand Artifacts"];
CI --> UI[Update to latest actions];
UI --> CI;
```

### Official vs Fork (At a Glance)

| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | Project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Case Studies - Icon Editor & Actor Framework]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Matrix Strategy Patterns|← Previous: Matrix Strategy Patterns]] • [[Home|Home]] • [[Local Parity How-To|Next: Local Parity How-To →]]


---

<a name="top"></a>
# Local Parity How‑To

> **Summary:** Run the same dispatcher code paths locally to reproduce CI behavior and iterate quickly.

**Status:** ✅ Stable

## 1) Preflight (Environment Parity)
```powershell
pwsh -NoProfile -File .\tools\Validate-ActionContract.ps1 -InputJsonPath .\inputs.json
g-cli --help
pwsh -v
node -v
```

## 2) Prepare Inputs (JSON)
```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```

## 3) Invoke the Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

## 4) Integrity Gates (Dev Mode + MIP)
Dev Mode ON → MIP → Tests → Build → Dev Mode OFF → Package.

## 5) Artifacts & Logs
| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip` |

## 6) LVAddons Parity
Validate `lvaddoninfo.json`, `Targets/win32` & `Targets/win64` PPL placement; first‑load compile is expected.

## 7) Common Local Pitfalls
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher can’t start LV | Version/bitness not installed | Verify paths/versions | Install required LV |
| `g-cli` not found | PATH mismatch | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner dep mismatch | Compare VIPC/apply logs | Re‑apply VIPC |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[CI Log Snippets & Triage Examples]] • [[Troubleshooting Signals]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[Hello LV Addon — Sample Skeleton|Next: Hello LV Addon — Sample Skeleton →]]


---

<a name="top"></a>
# hello‑LV‑addon — Sample Skeleton (LVAddons‑ready)

> **Summary:** Minimal, LVAddons‑compliant example you can adapt for packaging and CI.

**Status:** ✅ Stable

## Recommended LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  resource\dialog\QuickDrop\plugins\*.vi      (LabVIEW 2025 Q1+)
  Targets\win32\acme\hello\*.lvlibp          (Desktop targets 2023 Q3+)
  Targets\win64\acme\hello\*.lvlibp          (Desktop targets 2023 Q3+)
  examples\acme\hello\*.vi
  help\acme\hello\*
```

## `lvaddoninfo.json` (example)
```json
{ "AddonName": "acme-hello-addon", "ApiVersion": "v1", "MinimumSupportedLVVersion": "22.3" }
```

### CI Alignment
- Build PPL per bitness → `artifacts/ppl/{x86|x64}`  
- Package as merged `.vip` that installs to LVAddons layout  
- Release attaches the `.vip`

### Artifact Naming
| Artifact | Pattern |
|---|---|
| PPL (x64) | `artifacts/ppl/x64/acme.hello.lvlibp` |
| PPL (x86) | `artifacts/ppl/x86/acme.hello.lvlibp` |
| VIPM | `artifacts/vip/acme-hello-addon_<semver>.vip` |

### Version Folder Caveat
If alphabetical ordering applies, prefer zero‑padded names (`01`, `02`, `10`).

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Local Parity How-To|← Previous: Local Parity How-To]] • [[Home|Home]] • [[Case Studies - Icon Editor & Actor Framework|Next: Case Studies - Icon Editor & Actor Framework →]]


---

<a id="top"></a>
# Case Studies – Icon Editor & Actor Framework

> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**. Centralized actions replaced per-repo scripts, improved determinism, and standardized release artifacts.

**Status:** ⚠️ Evolving

## Icon Editor (pilot)
- Public repo: **ni/labview-icon-editor** — used as the first adopter of the centralized CI approach.  
  Link: https://github.com/ni/labview-icon-editor
- **Before:** per-repo bespoke scripts, harder maintenance, non-uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

**Highlights**
- Faster triage (consistent logs & signals).
- Reproducible builds (VIPC + G-CLI + dispatcher).
- Channelized releases (PR artifacts vs tag releases).

<details>
<summary>📌 Outcome snapshot (table)</summary>

| Area | Before (per-repo) | After (centralized) |
|---|---|---|
| Pipeline | Custom scripts | Reusable actions + dispatcher |
| Gate | Implicit/manual | Dev Mode + MIP first |
| Builds | Ad-hoc | Matrix PPLs x86/x64 |
| Package | Inconsistent | Single merged `.vip` |
| Release | Manual | Draft on `main`, publish on tag |
</details>

## Actor Framework (first consumer)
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
_Last updated: 2025-08-27 05:41 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[CI Log Snippets & Triage Examples|Next: CI Log Snippets & Triage Examples →]]


---

<a name="top"></a>
# CI Log Snippets & Triage Examples

> **Summary:** Sanitized example logs mapped to common failure patterns.

**Status:** ✅ Stable

## A) G‑CLI missing on runner
```
'g-cli' is not recognized as an internal or external command
```
**Triage**: Apply VIPC; ensure PATH for runner user.

## B) MIP failure (missing project membership)
```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage**: Add files to `.lvproj`; re‑run.

## C) Unit test failure
```
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
```
**Triage**: Reproduce locally via dispatcher; fix test.

## D) Packaging merge missing one architecture
```
[Package] Missing: PPL_x86 -> NOT FOUND
```
**Triage**: Fix failing build leg; re‑run packaging.

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Case Studies - Icon Editor & Actor Framework|← Previous: Case Studies - Icon Editor & Actor Framework]] • [[Home|Home]] • [[Troubleshooting Signals|Next: Troubleshooting Signals →]]


---

<a name="top"></a>
# Troubleshooting Signals

> **Summary:** Decision trees and triage matrices for the most common CI failures.

**Status:** ✅ Stable

## Decision Trees

### Gate Failures
```mermaid
graph TD;
A[Gate failed] --> B{Message?};
B -->|MissingInProject| C["Add missing files to .lvproj"] --> Z["Re-run gate"];
B -->|g-cli not found| D["Apply VIPC; fix PATH"] --> Z;
B -->|Dev Mode ON| E[Toggle Dev Mode OFF] --> Z;
```

### Test Failures
```mermaid
graph TD;
A[Tests failed] --> B{Type?};
B -->|Assertion| C[Fix test or code] --> Z["Re-run tests"];
B -->|Environment| D[Runner deps mismatch] --> E["Apply VIPC; confirm versions"] --> Z;
B -->|No tests discovered| F["Check paths & inputs"] --> Z;
```

### Packaging/Release Failures
```mermaid
graph TD;
A["Packaging/Release failed"] --> B{Issue?};
B -->|Missing x86/x64| C[Fix failing build leg] --> Z["Re-run packaging"];
B -->|Repack error| D["Verify VIPM installed/logs"] --> Z;
B -->|Version mismatch| E["Align metadata; rebuild both legs"] --> Z;
```

## Triage Matrix

| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing from PATH | `g-cli --help` | Apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Missing dependency on runner | VIPC applied? | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP output lists missing | Add to `.lvproj` |
| Only one bitness packaged | One build leg skipped/failed | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Check package metadata | Accept (by design) |
| Add‑on not recognized after install | Missing `lvaddoninfo.json` | Check descriptor/name | Fix descriptor; reinstall |
| PPLs not found at runtime | Not under LVAddons `Targets` | Inspect package | Place PPLs under `Targets` |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[CI Log Snippets & Triage Examples|← Previous: CI Log Snippets & Triage Examples]] • [[Home|Home]] • [[Signals Catalog|Next: Signals Catalog →]]


---

<a name="top"></a>
# Signals Catalog

> **Summary:** Canonical IDs for frequent CI signals with causes and next steps.

**Status:** ✅ Stable

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Files not added to `.lvproj` | Add to project; re‑run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in unit tests | Test regressions | Reproduce locally; fix tests |
| SIG-PKG-004 | Package | `Missing: PPL_x86` | One build leg failed/skipped | Fix matrix leg; re‑run packaging |
| SIG-DEV-005 | Gate/Package | `Dev Mode must be OFF for packaging` | Dev Mode left ON | Ensure OFF before package |
| SIG-LVADDONS-006 | Package | Add‑on not recognized | Missing `lvaddoninfo.json` | Ensure descriptor present & correct |
| SIG-LVADDONS-007 | Layout | PPLs not under LVAddons `Targets` | Misconfigured package map | Place under `Targets/win32` & `win64` |
| SIG-LVADDONS-008 | Compatibility | Visible in older LV, not newer | `MinimumSupportedLVVersion` too high | Adjust descriptor |
| SIG-LVADDONS-009 | Performance | First‑load very slow | Expected initial compile | Warm cache once |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Troubleshooting Signals|← Previous: Troubleshooting Signals]] • [[Home|Home]] • [[Release Hygiene Checklist|Next: Release Hygiene Checklist →]]


---

<a name="top"></a>
# Release Hygiene Checklist

> **Summary:** Print‑friendly pre‑release verification list for maintainers.

**Status:** ✅ Stable

Use this checklist before publishing a tag.

| Check | Pass? | Notes |
|---|---|---|
| Gate passed (MIP + Dev Mode sequencing) | ☐ | |
| Unit tests green on all matrix legs | ☐ | |
| PPL artifacts present for x86 and x64 | ☐ | |
| `.vip` merged package present | ☐ | |
| Artifact metadata (branding/version) correct | ☐ | |
| Dev Mode OFF during packaging | ☐ | |
| `lvaddoninfo.json` present & valid | ☐ | |
| LVAddons layout correct (`vi.lib`, `Targets/win32`, `Targets/win64`) | ☐ | |
| PPL flag: “Allow future versions to load” | ☐ | |
| First‑load compile sanity checked | ☐ | |
| Release notes updated | ☐ | |
| Smoke tests on clean LV x86/x64 | ☐ | |
| Tag follows policy | ☐ | |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Packaging & Release Artifacts]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Signals Catalog|← Previous: Signals Catalog]] • [[Home|Home]] • [[Figures & Architecture Diagrams|Next: Figures & Architecture Diagrams →]]


---

<a name="top"></a>
# Figures & Architecture Diagrams

> **Summary:** Diagram index for architecture, pipeline, packaging, and LVAddons structure.

**Status:** ✅ Stable

## Inline Diagrams

```mermaid
graph LR;
Old["Per-Repo Scripts"] -->|duplication| Drift;
Drift --> Pain["Maintenance & Onboarding Pain"];
Old -->|migration| Central[Centralized Actions];
Central --> One[One Dispatcher];
One --> Many[Many Projects Benefit];
```

```mermaid
graph LR;
Root[LVAddons Root] --> Addon["Add-on Folder"];
Addon --> Ver[Version Folder];
Ver --> VIL["vi.lib/..."];
Ver --> T32["Targets/win32/..."];
Ver --> T64["Targets/win64/..."];
Ver --> RES["resource/..."];
Ver --> EX["examples/..."];
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Release Hygiene Checklist|← Previous: Release Hygiene Checklist]] • [[Home|Home]] • [[Glossary & Abbreviations|Next: Glossary & Abbreviations →]]


---

<a name="top"></a>
# Glossary & Abbreviations

> **Summary:** Quick reference for terms used across the wiki.

**Status:** ✅ Stable

## Terms (Quick Reference)

| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G‑CLI |
| G‑CLI | Command‑line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load from repository VIs instead of installed tool |
| MIP | Missing‑In‑Project check for `.lvproj` parity |
| PPL | Packed Project Library |
| LVAddons | System‑level add‑on root(s) discoverable by LabVIEW |
| `lvaddoninfo.json` | Descriptor declaring add‑on identity and minimum supported LV version |
| LibraryPaths | Per‑target lists of additional library paths (first wins) |
| `LVAddons.CustomLocation` | Pref token to set custom LVAddons root |
| `LVAddons.AdditionalLocations` | Pref token for extra LVAddons roots |

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Concepts & Architecture]] • [[LVAddons — System-level Installation]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Figures & Architecture Diagrams|← Previous: Figures & Architecture Diagrams]] • [[Home|Home]] • [[References|Next: References →]]


---

<a name="top"></a>
# References

> **Summary:** Provenance note and direction to public examples where available.

**Status:** ✅ Stable

This wiki distills internal briefs and public open‑source practices into a self‑contained guide.
For examples in the wild, see NI’s public `ni/labview-icon-editor` repository.

> This page is intentionally light; diagrams and tables are the primary references.

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Home]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Glossary & Abbreviations|← Previous: Glossary & Abbreviations]] • [[Home|Home]]
