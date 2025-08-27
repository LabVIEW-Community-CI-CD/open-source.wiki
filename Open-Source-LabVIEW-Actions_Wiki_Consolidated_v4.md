# Home
<a id="top"></a>

> **Summary:** NI‑style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open‑source projects.

**Status:** ✅ Stable

## Visual Overview

```mermaid
flowchart LR
  A[Repo Event (PR/Push/Tag)] --> B[Reusable Workflow]
  B --> C[Dispatcher (PowerShell)]
  C --> D[G-CLI]
  D --> E[LabVIEW Headless]
  E --> F[Artifacts (PPL, Tests)]
  F --> G[VIPM Package]
  G --> H[Draft Release / Assets]
```
![Overview Flow (PNG)](sandbox:/mnt/data/fig-overview.png)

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

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Home|Home]] • [[Concepts & Architecture|Next: Concepts & Architecture →]]


---

# Concepts & Architecture
<a id="top"></a>

> **Summary:** Architecture of the unified pipeline: reusable workflows, dispatcher → G‑CLI → headless LabVIEW, and stage orchestration.

**Status:** ✅ Stable

## Architecture at a Glance

```mermaid
flowchart TB
 subgraph Projects [Project Repositories]
 IE[Icon Editor] --- AF[Actor Framework] --- NX[Next Toolkit]
 end
 Projects --> RF[Reusable GitHub Workflows]
 RF --> DISP[Dispatcher (PowerShell)]
 DISP --> GCLI[G‑CLI]
 GCLI --> LV[LabVIEW Headless]
 subgraph Pipeline [Pipeline Stages]
 LV --> UT[Unit Tests]
 UT --> BL[Build PPL (x86/x64)]
 BL --> PKG[VIPM Package (merged)]
 PKG --> REL[GitHub Release / Artifacts]
 end
```

<details><summary> Why Centralize? (Comparison) </summary>

| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes across repos | Fix once, benefit everywhere |
| Consistency | Drift between projects | Uniform stages & artifacts |
| Onboarding | Each repo unique | Learn once, apply broadly |
| Community | Hard to replicate | Transparent and reproducible |

</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Figures & Architecture Diagrams]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Home|← Previous: Home]] • [[Home|Home]] • [[Toolchain & Runner Model|Next: Toolchain & Runner Model →]]


---

# Toolchain & Runner Model
<a id="top"></a>

> **Summary:** Defines the expected runner state and toolchain components required for deterministic builds and tests.

**Status:** ✅ Stable

## Runner State Checklist
<details><summary> Show runner state checklist </summary>

| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; `runner_dependencies.vipc` applied |
| G‑CLI | Installed and on PATH (`g-cli --version` works) |
| PowerShell | 7+ available (`pwsh`) |
| Node.js | 18+ available |

</details>

## Provisioning Flow (Conceptual)
<details><summary> Show provisioning flow diagram </summary>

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
</details>

**See also:** [[Runner Provisioning Contract]] • [[Troubleshooting Signals]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Concepts & Architecture|← Previous: Concepts & Architecture]] • [[Home|Home]] • [[Runner Provisioning Contract|Next: Runner Provisioning Contract →]]


---

# Runner Provisioning Contract
<a id="top"></a>

> **Summary:** Formal runner state contract: VIPC as source of truth, apply‑on‑change, and early fail‑fast checks.

**Status:** ✅ Stable

## Health Checks
<details><summary> Show health checks table </summary>

| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help text prints (non‑zero exit indicates failure) |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher can launch target version | Headless start succeeds |

</details>

**See also:** [[Toolchain & Runner Model]] • [[Local Parity How-To]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Toolchain & Runner Model|← Previous: Toolchain & Runner Model]] • [[Home|Home]] • [[Workflow Semantics & Reusable Actions|Next: Workflow Semantics & Reusable Actions →]]


---

# Workflow Semantics & Reusable Actions
<a id="top"></a>

> **Summary:** Semantics of each pipeline stage and how reusable actions compose a full build‑test‑package flow.

**Status:** ✅ Stable

## Pipeline Stages (Visual)
<details><summary> View stage diagram </summary>

```mermaid
flowchart LR
  A[Repo Event] --> G[Integrity Gate (Dev Mode ON + MIP)]
  G --> T[Unit Tests]
  T --> B1[Build PPL x64]
  T --> B2[Build PPL x86]
  B1 --> P[VIPM Package (Merge)]
  B2 --> P
  P --> R[Release / Artifacts]
```
![Pipeline Stages (PNG)](sandbox:/mnt/data/fig-pipeline.png)
</details>

## Stage Contracts (Summary)
<details><summary> View stage contracts table </summary>

| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project membership; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged artifacts) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned or missing artifact blocks release |

</details>

**See also:** [[Action Contracts (API)]] • [[Quality Gates — Dev Mode and MIP]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Runner Provisioning Contract|← Previous: Runner Provisioning Contract]] • [[Home|Home]] • [[Action Contracts (API)|Next: Action Contracts (API) →]]


---

# Action Contracts (API)
<a id="top"></a>

> **Summary:** API‑like contracts for the actions: inputs, behavior, outputs, and common failure modes.

**Status:** ✅ Stable

## Wrapper → Dispatcher → LabVIEW
<details><summary> Show call sequence </summary>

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
</details>

### `run-unit-tests@v1`
<details><summary> Show test action contract </summary>

| Input | Description |
|---|---|
| `minimum_supported_lv_version` | Minimum LabVIEW version expected |
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` | Simulate without writing artifacts |
| `log_level` | `INFO` or `DEBUG` |

**Behavior:** Runs tests headlessly; non‑zero returns fail the job.  
**Outputs:** Test logs + summary artifacts.

</details>

### `build-lvlibp@v1`
<details><summary> Show build action contract </summary>

| Input | Description |
|---|---|
| `supported_bitness` | `"32"` or `"64"` |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Builds PPL for requested bitness.  
**Outputs:** Bitness‑specific PPL artifact.

</details>

### `build-vi-package@v1`
<details><summary> Show package action contract </summary>

| Input | Description |
|---|---|
| (implicit) | Consumes PPL artifacts from both bitnesses |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact (attached or released).

</details>

## Failure Modes (per Action)
<details><summary> Show failure modes tables </summary>

### `run-unit-tests@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Non‑zero exit; message contains “Test failed” | One or more unit tests failed | Inspect test summary artifact | Fix failing tests; re‑run |
| “Could not start LabVIEW” | LabVIEW version/bitness not available | Verify installed versions on runner | Install required LabVIEW; rerun |
| “g-cli not found” / command not recognized | G‑CLI missing from PATH | `g-cli --help` on runner | Apply VIPC; ensure PATH is set for runner user |
| “No tests discovered” | Wrong test path or config | Review action inputs & project test locations | Correct paths; ensure tests are included in `.lvproj` |

### `build-lvlibp@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error or missing dependency | Build locally with same dispatcher | Fix source; apply VIPC for missing deps |
| “Bitness mismatch” | Requested bitness not installed | Confirm installed LV bitness | Install missing bitness; adjust inputs |
| “Project item missing” | `.lvproj` missing files | Run MIP gate output | Add files to `.lvproj`; re‑run |

### `build-vi-package@v1` — Failure Modes
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Missing x86 (or x64) artifact” | One build leg failed or skipped | Verify matrix results | Fix failing leg; re‑run packaging |
| “VIPM repack failed” | VIPM unavailable or script error | Check VIPM presence/logs | Install/repair VIPM; review repack step |
| “Version conflict” | Metadata mismatch across legs | Inspect version labels/artifacts | Align metadata; rebuild both legs |

</details>

## Example Input Payloads (YAML / JSON)
<details><summary> Show example inputs </summary>

**YAML (workflow uses:)**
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

**JSON (local dispatcher input)**
```json
{
  "action": "run-unit-tests",
  "minimum_supported_lv_version": "2021",
  "supported_bitness": "64",
  "dry_run": false,
  "log_level": "INFO"
}
```

### Expected Artifacts

| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | `artifacts/tests/*.xml` | JUnit/summary logs (varies by test harness) |
| Build (x64) | `artifacts/ppl/x64/*.lvlibp` | Built PPL, 64-bit leg |
| Build (x86) | `artifacts/ppl/x86/*.lvlibp` | Built PPL, 32-bit leg |
| Package | `artifacts/vip/*.vip` | Merged `.vip` containing both bitness binaries |

</details>

## Contract Validator (PowerShell)
<details><summary> Show validator script </summary>

```powershell
Param(
  [Parameter(Mandatory=$true)]
  [string]$InputJsonPath
)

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

$gcli = (Get-Command g-cli -ErrorAction SilentlyContinue)
if (-not $gcli) { $errors += "g-cli not found on PATH" }

$lvPaths = @(
  "$Env:ProgramFiles\National Instruments\LabVIEW 2021\LabVIEW.exe",
  "$Env:ProgramFiles(x86)\National Instruments\LabVIEW 2021\LabVIEW.exe"
) | ? { Test-Path $_ }
if ($lvPaths.Count -eq 0) { Write-Warning "LabVIEW not detected at common paths. Ensure required versions are installed." }

if ($errors.Count -gt 0) {
  Write-Host "Validator: FAIL" -ForegroundColor Red
  $errors | ForEach-Object { Write-Host " - $_" -ForegroundColor Red }
  exit 1
} else {
  Write-Host "Validator: PASS" -ForegroundColor Green
  exit 0
}
```
</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Workflow Semantics & Reusable Actions|← Previous: Workflow Semantics & Reusable Actions]] • [[Home|Home]] • [[Quality Gates — Dev Mode and MIP|Next: Quality Gates — Dev Mode and MIP →]]


---

# Quality Gates — Dev Mode and MIP
> **Status:** ✅ Stable  
> **Summary:** Defines the early pipeline gate that prevents false-green builds by pairing **Dev Mode ON** with **Missing-In-Project (MIP)** before tests and builds.

<a id="top"></a>

## Why Dev Mode + MIP?
- **Dev Mode ON** forces LabVIEW to load VIs from the repository, not globally installed copies. This exposes missing project membership and path mistakes.
- **MIP** verifies the `.lvproj` contains everything the build/test expects (no "works on my machine" by leaking installed bits).

## Gate contract (what must be true)
- Dev Mode is **ON** before running MIP and tests.
- MIP **must pass** (no missing items) or the job fails **fast**.
- Tests and builds run **only** after Dev Mode + MIP are green.
- Dev Mode is **OFF** before packaging.

<details>
<summary>Gate sequence (Mermaid)</summary>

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
<a id="top"></a>

> **Summary:** How artifacts are packaged via VIPM (merged x86/x64) and published across PR/main/tag events.

**Status:** ✅ Stable

## Packaging Flow
<details><summary> View packaging flow diagram </summary>

```mermaid
flowchart LR
  B64[PPL x64] --> M[Merge]
  B32[PPL x86] --> M
  M --> U[Unpack Template]
  U --> I[Insert Binaries]
  I --> R[Repack .vip]
  R --> A[Attach Artifacts / Release]
```
![Packaging Flow (PNG)](sandbox:/mnt/data/fig-packaging.png)
</details>

## Artifact Matrix
<details><summary> Show artifact matrix </summary>

| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

</details>

## LVAddons Packaging Map (VIPM)
<details><summary> Show LVAddons mapping </summary>

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

> Ensure the package installs `lvaddoninfo.json` into the version folder.

</details>

**See also:** [[Release Semantics & Versioning]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Quality Gates — Dev Mode and MIP|← Previous: Quality Gates — Dev Mode and MIP]] • [[Home|Home]] • [[LVAddons — System-level Installation|Next: LVAddons — System-level Installation →]]


---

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


---

# Release Semantics & Versioning
<a id="top"></a>

> **Summary:** Event semantics for PR, main merges, and tags, including artifact and release outcomes.

**Status:** ✅ Stable

## Event Semantics
<details><summary> Show event table </summary>

| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

</details>

```mermaid
flowchart LR
  PR[PR] --> ART[Artifacts (preview)]
  MAIN[main merge] --> DRAFT[Draft Release + .vip]
  TAG[Tag] --> PUB[Published Release]
```

**See also:** [[Packaging & Release Artifacts]] • [[Matrix Strategy Patterns]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[LVAddons — System-level Installation|← Previous: LVAddons — System-level Installation]] • [[Home|Home]] • [[Matrix Strategy Patterns|Next: Matrix Strategy Patterns →]]


---

# Matrix Strategy Patterns
<a id="top"></a>

> **Summary:** Matrix design choices (versions × bitness) with pros, trade‑offs, and YAML sketches.

**Status:** ✅ Stable

## Patterns (At a Glance)
<details><summary> Show pattern comparison </summary>

| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version, dual-bitness | Most toolkits supporting both x86/x64 | Fast feedback, one `.vip` | Longer packaging step |
| Multi-version, single-bitness | Validating across LV 2021/2023 | Cross-version assurance | Longer CI wall time |
| Multi-version, dual-bitness | Broad support matrix | Maximum coverage | Highest runtime |
| Nightly matrix (schedule) | Heavy builds/tests | Keeps PRs fast | Needs infra capacity |

</details>

## YAML Sketch — Single-version, dual-bitness
<details><summary> Show YAML sketch (single version) </summary>

```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - name: Build
    uses: .../build-lvlibp@v1
    with: { supported_bitness: ${{ matrix.bitness }} }
```

</details>

## YAML Sketch — Multi-version, dual-bitness
<details><summary> Show YAML sketch (multi version) </summary>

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

</details>

## Scheduled Nightly
<details><summary> Show schedule YAML </summary>

```yaml
on:
  schedule:
    - cron: "0 3 * * *" # 03:00 UTC nightly
```

</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Release Semantics & Versioning|← Previous: Release Semantics & Versioning]] • [[Home|Home]] • [[Adoption & Fork Model|Next: Adoption & Fork Model →]]


---

# Adoption & Fork Model
<a id="top"></a>

> **Summary:** Standard fork adoption patterns and artifact branding conventions across repositories.

**Status:** ✅ Stable

## Fork Lifecycle
```mermaid
flowchart TB
  F[User Forks Repo] --> EA[Enable Actions]
  EA --> SR[Self-Hosted Runner Ready]
  SR --> CI[Run CI]
  CI --> AB[Auto-Brand Artifacts]
  CI --> UI[Update to latest actions]
  UI --> CI
```

### Official vs Fork (At a Glance)
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | NI / project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

**See also:** [[Packaging & Release Artifacts]] • [[Case Studies - Icon Editor & Actor Framework]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Matrix Strategy Patterns|← Previous: Matrix Strategy Patterns]] • [[Home|Home]] • [[Local Parity How-To|Next: Local Parity How-To →]]


---

# Local Parity How‑To
<a id="top"></a>

> **Summary:** Run the dispatcher locally with the same inputs and gates as CI to reproduce and fix issues quickly.

**Status:** ✅ Stable

## 1) Preflight (Environment Parity)
<details><summary> Show preflight checks </summary>

```powershell
pwsh -NoProfile -File .\tools\Validate-ActionContract.ps1 -InputJsonPath .\inputs.json
g-cli --help
pwsh -v
node -v
Test-Path "$Env:ProgramFiles\National Instruments\LabVIEW 2021\LabVIEW.exe"
```
</details>

## 2) Prepare Inputs (JSON)
<details><summary> Show input templates </summary>

```json
{ "action": "run-unit-tests", "minimum_supported_lv_version": "2021", "supported_bitness": "64", "log_level": "DEBUG", "dry_run": false }
```
```json
{ "action": "build-lvlibp", "supported_bitness": "32", "log_level": "INFO" }
```
```json
{ "action": "build-vi-package", "log_level": "INFO" }
```
</details>

## 3) Invoke the Dispatcher
<details><summary> Show dispatcher calls </summary>

```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
$bits = @("32","64")
foreach ($b in $bits) { 
  $inp = @{ action="build-lvlibp"; supported_bitness=$b; log_level="INFO" } | ConvertTo-Json
  $tmp = Join-Path $PWD "inputs.tmp.json"
  $inp | Out-File -Encoding utf8 $tmp
  pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath $tmp
  if ($LASTEXITCODE -ne 0) { throw "Build failed for bitness $b" }
}
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.package.json
```
</details>

## 4) Integrity Gates (Dev Mode + MIP)
<details><summary> Show gate sequence commands </summary>

```powershell
pwsh -NoProfile -File .\tools\Set_Development_Mode.ps1
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json
pwsh -NoProfile -File .\tools\RevertDevelopmentMode.ps1
```
</details>

## 5) Artifacts & Logs
<details><summary> Show artifacts table </summary>

| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml`, `artifacts/logs/tests/*.log` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip`, `artifacts/logs/package/*.log` |

</details>

## 6) LVAddons Parity (optional but recommended)
<details><summary> Show LVAddons parity checks </summary>

- `lvaddoninfo.json` exists and `AddonName` matches folder name.  
- PPLs under `Targets\win32` and `Targets\win64` (desktop, 2023 Q3+).  
- First load compiles into version‑specific cache (expected).

</details>

## 7) Common Local Pitfalls
<details><summary> Show common pitfalls </summary>

| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher can’t start LabVIEW | Version/bitness not installed | Verify paths / versions | Install required LV; retry |
| `g-cli` not found | PATH mismatch (user vs service) | `g-cli --help` | Apply VIPC; fix PATH for your user |
| Tests pass locally, fail in CI | Runner dependency mismatch | Compare VIPC/apply logs | Re‑apply VIPC; align versions |
| Package missing one bitness | Only one build leg ran | Check artifacts/pipeline order | Run both legs; then package |
| Add‑on not recognized post‑install | Missing/wrong `lvaddoninfo.json` | Inspect contents & name | Fix descriptor; reinstall |

</details>

## 8) Handy Scripts
<details><summary> Show handy scripts </summary>

```powershell
@(
  @{ name="inputs.tests.json";  obj=@{ action="run-unit-tests"; minimum_supported_lv_version="2021"; supported_bitness="64"; log_level="DEBUG" } }
  @{ name="inputs.build32.json"; obj=@{ action="build-lvlibp"; supported_bitness="32"; log_level="INFO" } }
  @{ name="inputs.build64.json"; obj=@{ action="build-lvlibp"; supported_bitness="64"; log_level="INFO" } }
  @{ name="inputs.package.json"; obj=@{ action="build-vi-package"; log_level="INFO" } }
) | ForEach-Object {
  $_.obj | ConvertTo-Json | Out-File -Encoding utf8 $_.name
  Write-Host "Wrote $($_.name)"
}
```
</details>

**See also:** [[Runner Provisioning Contract]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[Hello LV Addon — Sample Skeleton|Next: Hello LV Addon — Sample Skeleton →]]


---

# Hello LV Addon — Sample Skeleton
<a id="top"></a>

> **Summary:** Minimal LVAddons‑ready add‑on skeleton for exercising build/package/release in CI.

**Status:** ✅ Stable

## Recommended LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\01\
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
{ "AddonName": "acme-hello-addon", "ApiVersion": "v01", "MinimumSupportedLVVersion": "22.3" }
```

### Artifact Naming (suggestion)
| Artifact | Pattern |
|---|---|
| PPL (x64) | `artifacts/ppl/x64/acme.hello.lvlibp` |
| PPL (x86) | `artifacts/ppl/x86/acme.hello.lvlibp` |
| VIPM | `artifacts/vip/acme-hello-addon_<semver>.vip` |

**See also:** [[LVAddons — System-level Installation]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Local Parity How-To|← Previous: Local Parity How-To]] • [[Home|Home]] • [[Case Studies - Icon Editor & Actor Framework|Next: Case Studies - Icon Editor & Actor Framework →]]


---

# Case Studies - Icon Editor & Actor Framework
> **Status:** ⚠️ Evolving  
> **Summary:** What we learned by piloting on **NI LabVIEW Icon Editor** and rolling out to **Actor Framework**. Centralized actions replaced per-repo scripts, improved determinism, and standardized release artifacts.

<a id="top"></a>

## Icon Editor (pilot)
- Public repo: **ni/labview-icon-editor** — used as the first adopter of the centralized CI approach.  
  Link: https://github.com/ni/labview-icon-editor
- **Before:** per-repo bespoke scripts, harder maintenance, non-uniform artifacts.  
- **After:** reusable GitHub Actions + dispatcher; **Dev Mode + MIP** gate; matrix builds; merged `.vip`.

### Highlights
- Faster triage (consistent logs and signals).
- Reproducible builds (VIPC + G-CLI + dispatcher).
- Channelized releases (PR artifacts vs tag releases).

<details>
<summary>Outcome snapshot (table)</summary>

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
<a id="top"></a>

> **Summary:** Sanitized logs mapped to triage actions for common failures across gates, tests, packaging.

**Status:** ✅ Stable

## A) G‑CLI missing on runner
<details><summary> Show missing G‑CLI snippet </summary>

```
PS> g-cli --help
'g-cli' is not recognized as an internal or external command,
operable program or batch file.
```
**Triage:** Install/apply VIPC; ensure PATH includes G‑CLI for the runner user.

</details>

## B) MIP failure (missing project membership)
<details><summary> Show MIP failure snippet </summary>

```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage:** Add listed files to `.lvproj`; commit; re‑run the gate.

</details>

## C) Unit test failure
<details><summary> Show test failure snippet </summary>

```
[UnitTest] Executing 124 tests...
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
[UnitTest] PASS: 123
[UnitTest] FAIL: 1
Result: FAIL (exit code non-zero)
```
**Triage:** Reproduce locally with dispatcher inputs; fix; re‑run.

</details>

## D) Packaging merge missing one architecture
<details><summary> Show packaging failure snippet </summary>

```
[Package] Collecting artifacts...
[Package] Found: PPL_x64 -> OK
[Package] Missing: PPL_x86 -> NOT FOUND
[Package] Abort: cannot produce merged .vip
```
**Triage:** Fix failing bitness build; re‑run package.

</details>

## E) Dev Mode left ON during packaging
<details><summary> Show dev-mode packaging snippet </summary>

```
[DevMode] State: ON
[Package] Warning: dev-mode artifacts detected in build path
[Package] Abort: Dev Mode must be OFF for packaging
```
**Triage:** Ensure explicit Dev Mode OFF before packaging.

</details>

**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Case Studies - Icon Editor & Actor Framework|← Previous: Case Studies - Icon Editor & Actor Framework]] • [[Home|Home]] • [[Troubleshooting Signals|Next: Troubleshooting Signals →]]


---

# Troubleshooting Signals
<a id="top"></a>

> **Summary:** Symptom → cause → check → fix matrix and decision trees for rapid incident triage.

**Status:** ⚠️ Evolving (expanded as new signals emerge)

## Triage Matrix
<details><summary> Show triage matrix </summary>

| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing from PATH | Run `g-cli --help` on runner | Re‑apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Missing dependency on runner | Verify VIPM applied; compare VIPC | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP output lists missing | Add to `.lvproj`; re‑run gate |
| Only one bitness packaged | One build leg skipped/failed | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Check package metadata | Accept (by design) |
| Add‑on not recognized after install | Missing/wrong `lvaddoninfo.json` | Inspect descriptor & name | Fix descriptor; reinstall |
| PPLs not found at runtime | PPLs not under LVAddons `Targets` | Inspect package contents | Place under `Targets/win32` or `Targets/win64` |
| Version differences across LV | Folder naming/compatibility | Check min version & folder names | Adjust descriptor; normalize names |

</details>

## Decision Trees
<details><summary> Show decision trees </summary>

```mermaid
flowchart TD
 A[Gate failed] --> B{Message?}
 B -->|MissingInProject| C[Add missing files to .lvproj] --> Z[Re-run gate]
 B -->|g-cli not found| D[Apply VIPC; fix PATH] --> Z
 B -->|Dev Mode ON| E[Toggle Dev Mode OFF] --> Z
```
```mermaid
flowchart TD
 A[Tests failed] --> B{Type?}
 B -->|Assertion| C[Fix test or code] --> Z[Re-run tests]
 B -->|Environment| D[Runner deps mismatch] --> E[Apply VIPC; confirm versions] --> Z
 B -->|No tests discovered| F[Check paths & inputs] --> Z
```
```mermaid
flowchart TD
 A[Packaging/Release failed] --> B{Issue?}
 B -->|Missing x86/x64| C[Fix failing build leg] --> Z[Re-run packaging]
 B -->|Repack error| D[Verify VIPM installed/logs] --> Z
 B -->|Version mismatch| E[Align metadata; rebuild both legs] --> Z
```

</details>

**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[CI Log Snippets & Triage Examples|← Previous: CI Log Snippets & Triage Examples]] • [[Home|Home]] • [[Signals Catalog|Next: Signals Catalog →]]


---

# Signals Catalog
<a id="top"></a>

> **Summary:** Canonical IDs for frequent CI signals with patterns, causes, and next steps.

**Status:** ⚠️ Evolving (IDs grow over time)

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH; see [[CI Log Snippets & Triage Examples]] |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Files not added to `.lvproj` | Add items; re-run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in unit test summary | Test regressions | Reproduce locally with dispatcher; fix tests |
| SIG-PKG-004 | Package | `Missing: PPL_x86 -> NOT FOUND` | One build leg failed/skipped | Fix matrix leg; re-run packaging |
| SIG-DEV-005 | Gate/Package | `Dev Mode must be OFF for packaging` | Dev Mode left ON | Ensure OFF before package |
| SIG-LVADDONS-006 | Package | Add‑on not recognized post‑install | Missing `lvaddoninfo.json` or wrong `AddonName` | Ensure descriptor present and matches folder |
| SIG-LVADDONS-007 | Layout | PPLs in LabVIEW folder (not LVAddons `Targets`) | Misconfigured package map | Map PPLs to `Targets/win32` & `Targets/win64` |
| SIG-LVADDONS-008 | Compat | Visible in older LV, not newer | Min version too high | Adjust descriptor |
| SIG-LVADDONS-009 | Perf | First‑load very slow | Expected compile/cache | Warm cache once |

**See also:** [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Troubleshooting Signals|← Previous: Troubleshooting Signals]] • [[Home|Home]] • [[Release Hygiene Checklist|Next: Release Hygiene Checklist →]]


---

# Release Hygiene Checklist
<a id="top"></a>

> **Summary:** Pre‑release checks to ensure artifacts, metadata, and quality gates meet policy.

**Status:** ✅ Stable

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
| PPL advanced flag set (future versions) | ☐ | |
| First‑load compile tested | ☐ | |
| Release notes updated | ☐ | |
| Tag follows policy/semver | ☐ | |

**See also:** [[Release Semantics & Versioning]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Signals Catalog|← Previous: Signals Catalog]] • [[Home|Home]] • [[Figures & Architecture Diagrams|Next: Figures & Architecture Diagrams →]]


---

# Figures & Architecture Diagrams
<a id="top"></a>

> **Summary:** Inline mermaid and PNG schematics summarizing the pipeline and LVAddons structure.

**Status:** ✅ Stable

## Inline Diagrams (for quick reference)
<details><summary> Show diagrams </summary>

```mermaid
flowchart LR
  Root[LVAddons Root] --> Addon[Add-on Folder]
  Addon --> Ver[Version Folder]
  Ver --> VIL[vi.lib/...]
  Ver --> T32[Targets/win32/...]
  Ver --> T64[Targets/win64/...]
  Ver --> RES[resource/...]
  Ver --> EX[examples/...]
```
![Overview Flow (PNG)](sandbox:/mnt/data/fig-overview.png)
![Pipeline Stages (PNG)](sandbox:/mnt/data/fig-pipeline.png)
![Packaging Flow (PNG)](sandbox:/mnt/data/fig-packaging.png)
</details>

## LVAddons Structure
<details><summary> Show LVAddons structure </summary>

```mermaid
flowchart LR
 Root[LVAddons Root] --> Addon[Add-on Folder]
 Addon --> Ver[Version Folder]
 Ver --> VIL[vi.lib/...]
 Ver --> T32[Targets/win32/...]
 Ver --> T64[Targets/win64/...]
 Ver --> RES[resource/...]
 Ver --> EX[examples/...]
```
![LVAddons Structure (PNG)](sandbox:/mnt/data/fig-lvaddons-structure.png)
</details>

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Release Hygiene Checklist|← Previous: Release Hygiene Checklist]] • [[Home|Home]] • [[Glossary & Abbreviations|Next: Glossary & Abbreviations →]]


---

# Glossary & Abbreviations
<a id="top"></a>

> **Summary:** Quick lookup of terms and abbreviations used throughout the wiki.

**Status:** ✅ Stable

## Terms (Quick Reference)
<details><summary> Show glossary table </summary>

| Term | Definition |
|---|---|
| Dispatcher | PowerShell entrypoint controlling LabVIEW via G‑CLI |
| G‑CLI | Community command‑line interface to automate LabVIEW |
| VIPM / VIPC | Package manager / dependency configuration file |
| Dev Mode | Load from repository VIs instead of installed tool |
| MIP | Missing‑In‑Project check for `.lvproj` parity |
| PPL | Packed Project Library |
| LVAddons | System‑level add‑on root(s) discoverable by LabVIEW |
| `lvaddoninfo.json` | Descriptor declaring add‑on identity and minimum supported LV version |
| LibraryPaths | Per‑target lists of additional library paths (first wins) |
| `LVAddons.CustomLocation` | Pref token to set custom LVAddons root |
| `LVAddons.AdditionalLocations` | Pref token for extra LVAddons roots |

</details>

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Figures & Architecture Diagrams|← Previous: Figures & Architecture Diagrams]] • [[Home|Home]] • [[References|Next: References →]]


---

# References
<a id="top"></a>

> **Summary:** Provenance note and mapping to primary briefs/decks (kept minimal).

**Status:** ✅ Stable

This wiki distills internal briefs, technical decks, and executive summaries for Open Source LabVIEW Actions into an implementable reference. Diagrams and tables intentionally capture behavior so each page is **self‑contained**.

**See also:** [[Home]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:10 UTC_

**Navigation:** [[Glossary & Abbreviations|← Previous: Glossary & Abbreviations]] • [[Home|Home]]
