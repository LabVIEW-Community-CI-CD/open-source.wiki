# Home
<a id="top"></a>
<a id="top"></a>
**Summary:** NI-style reference for the centralized, reusable GitHub Actions that standardize CI/CD for LabVIEW open-source projects.  
**Status:** ✅ Stable

## Visual Overview
```mermaid
graph LR;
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

**See also:** [[Concepts & Architecture]] • [[Workflow Semantics & Reusable Actions]]

---
_Last updated: 2025-08-27 06:35 UTC_

[↑ Back to top](#top)


---

<a id="top"></a>

> **Summary** — Single dispatcher + reusable workflows replace per‑repo scripts, ensuring consistent gates, builds, packaging and releases. **✅ Stable**

# Concepts & Architecture

## Architecture at a Glance
<details><summary>📐 Show architecture</summary>

```mermaid
graph LR;
 subgraph Projects ["Project Repositories"];
 IE["''Icon Editor''"] --- AF["''Actor Framework''"] --- NX["''Next Toolkit''"];
 end;
 Projects -- RF["''Reusable GitHub Workflows''"];
 RF -- DISP["''Dispatcher ('PowerShell')''"];
 DISP -- GCLI["''G-CLI''"];
 GCLI -- LV["''LabVIEW Headless''"];
 subgraph Pipeline ["Pipeline Stages"];
 LV -- UT["''Unit Tests''"];
 UT -- BL["''Build PPL ('x86/x64')''"];
 BL -- PKG["''VIPM Package ('merged')''"];
 PKG -- REL["''GitHub Release / Artifacts''"];
 end;
```
</details>

### Why Centralize?
| Topic | Per‑Repo Scripts | Centralized Actions |
|---|---|---|
| Maintenance | Duplicate fixes everywhere | Fix once, benefit everywhere |
| Consistency | Drift between repos | Uniform gates, artifacts, releases |
| Onboarding | Varies wildly | Learn once, apply broadly |
| Community | Hard to replicate | Transparent & reproducible

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Home|← Previous: Home]] • [[Home|Home]] • [[Toolchain & Runner Model|Next: Toolchain & Runner Model →]]


---

<a id="top"></a>

> **Summary** — Deterministic, self‑hosted Windows runners with LabVIEW, VIPM, G‑CLI, PowerShell 7+, Node 18+. **✅ Stable**

# Toolchain & Runner Model

## Runner State Checklist
| Category | Requirement |
|---|---|
| OS | Windows (self‑hosted GitHub runner) |
| LabVIEW | Required versions + bitness installed |
| VIPM | Installed; runner_dependencies.vipc applied |
| G‑CLI | On PATH (`g-cli --version`) |
| PowerShell | 7+ (`pwsh`) |
| Node.js | 18+ |

## Provisioning Flow (Conceptual)
<details><summary>🧭 Show sequence</summary>

```mermaid
sequenceDiagram
 participant M as Maintainer
 participant R as Runner
 M-R: Install LabVIEW (versions/bitness)
 M-R: Install VIPM and G-CLI
 M-R: Apply runner_dependencies.vipc
 R--M: G-CLI on PATH
 M-R: Register self-hosted runner
```
</details>

**See also:** [[Runner Provisioning Contract]] • [[Quality Gates — Dev Mode and MIP|Quality Gates: Dev Mode & MIP]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Concepts & Architecture|← Previous: Concepts & Architecture]] • [[Home|Home]] • [[Runner Provisioning Contract|Next: Runner Provisioning Contract →]]


---

<a id="top"></a>

> **Summary** — Defines the runner **state** the pipeline expects (not a setup guide). **✅ Stable**

# Runner Provisioning Contract

## Required State
- LabVIEW installed for required versions/bitness
- VIPM present; **VIPC** applied (e.g., installs **G‑CLI**)
- PowerShell 7+, Node 18+

## Determinism
- VIPC is the **source of truth** for add‑ons/toolkits
- Apply dependencies **on VIPC change**, not on every run

## Health Checks
| Check | Command / Evidence | Expectation |
|---|---|---|
| G‑CLI present | `g-cli --help` | Help text prints |
| VIPC applied | VIPM shows all packages installed | No missing toolkits |
| LabVIEW access | Dispatcher launches target version | Headless start succeeds |

**See also:** [[Toolchain & Runner Model]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Toolchain & Runner Model|← Previous: Toolchain & Runner Model]] • [[Home|Home]] • [[Workflow Semantics & Reusable Actions|Next: Workflow Semantics & Reusable Actions →]]


---

<a id="top"></a>

> **Summary** — Contractual stages: **Gate → Tests → Build → Package → Release**. **✅ Stable**

# Workflow Semantics & Reusable Actions

## Pipeline Stages (Visual)
<details><summary>📈 Show pipeline</summary>

```mermaid
graph LR;
 A["''Repo Event''"] -- G["''Integrity Gate ('Dev Mode ON + MIP')''"];
 G -- T["''Unit Tests''"];
 T -- B1["''Build PPL x64''"];
 T -- B2["''Build PPL x86''"];
 B1 -- P["''VIPM Package ('Merge')''"];
 B2 -- P;
 P -- R["''Release / Artifacts''"];
```
</details>

### Stage Contracts (Summary)
| Stage | Contract | Fail‑Fast Condition |
|---|---|---|
| Integrity Gate | Dev Mode ON + MIP parity | Missing project membership; G‑CLI missing |
| Tests | Headless execution via dispatcher | Any test failure aborts pipeline |
| Build | Bitness‑specific PPLs | Compilation errors stop merge |
| Package | VIPM repack (merged artifacts) | Missing one bitness halts packaging |
| Release | Tag/main semantics | Mis‑versioned or missing artifact |

**See also:** [[Action Contracts (API)]] • [[Packaging & Release Artifacts]] • [[Quality Gates — Dev Mode and MIP|Quality Gates]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Runner Provisioning Contract|← Previous: Runner Provisioning Contract]] • [[Home|Home]] • [[Action Contracts (API)|Next: Action Contracts (API) →]]


---

<a id="top"></a>

> **Summary** — API‑style docs for reusable actions: inputs, behavior, outputs, and failure modes. **✅ Stable**

# Action Contracts (API)

## Wrapper → Dispatcher → LabVIEW
<details><summary>🔌 Show sequence</summary>

```mermaid
sequenceDiagram
 participant WF as Reusable Action
 participant PS as Dispatcher
 participant GC as G-CLI
 participant LV as LabVIEW
 WF-PS: Inputs (bitness, min LV, dry_run, log_level)
 PS-GC: Invoke target LabVIEW & VI
 GC-LV: Headless VI execution
 LV--GC: Exit code and logs
 GC--PS: Propagate status
 PS--WF: Artifacts and status
```
</details>

### `run-unit-tests@v1`
| Input | Description |
|---|---|
| `minimum_supported_lv_version` | Minimum LabVIEW version |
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
| (implicit) | Consumes both bitness PPL artifacts |
| `dry_run` / `log_level` | Optional diagnostics |

**Behavior:** Merges x86/x64 into a single `.vip`.  
**Outputs:** Versioned `.vip` artifact.

## Example Input Payloads (YAML / JSON)
<details><summary>🧾 Show examples</summary>

**YAML (workflow uses:)**
```yaml
- uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
  with: { minimum_supported_lv_version: "2021", supported_bitness: "64", log_level: "INFO" }
- uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
  with: { supported_bitness: "64" }
- uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
  with: { supported_bitness: "32" }
- uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
  with: { log_level: "INFO" }
```

**JSON (local dispatcher input)**
```json
{ "action":"run-unit-tests", "minimum_supported_lv_version":"2021", "supported_bitness":"64", "dry_run":false, "log_level":"INFO" }
```
</details>

### Expected Artifacts
| Stage | Path Pattern | Notes |
|---|---|---|
| Unit Tests | `artifacts/tests/*.xml` | JUnit/summary logs |
| Build (x64) | `artifacts/ppl/x64/*.lvlibp` | 64‑bit leg |
| Build (x86) | `artifacts/ppl/x86/*.lvlibp` | 32‑bit leg |
| Package | `artifacts/vip/*.vip` | Merged `.vip` |

## Failure Modes (per Action)
<details><summary>🛑 Show tables</summary>

### `run-unit-tests@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Test failed” non‑zero | Failing unit tests | Check summary | Fix tests |
| “Could not start LabVIEW” | Version/bitness unavailable | Verify installed versions | Install required LV |
| “g-cli not found” | PATH missing G‑CLI | `g-cli --help` | Apply VIPC / fix PATH |
| “No tests discovered” | Wrong path/config | Check inputs and `.lvproj` | Fix test discovery |

### `build-lvlibp@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| “Compilation failed” | Source error/missing dep | Build locally | Fix source/apply VIPC |
| “Bitness mismatch” | Requested bitness missing | Confirm installed bitness | Install correct LV |
| “Project item missing” | `.lvproj` missing files | Run MIP gate | Add to project |

### `build-vi-package@v1`
| Symptom / Exit | Likely Cause | Quick Check | Resolution |
|---|---|---|---|
| Missing x86/x64 artifact | One leg failed/skipped | Verify matrix | Fix leg; re‑run |
| VIPM repack failed | VIPM unavailable/error | Check logs | Install/repair VIPM |
| Version conflict | Metadata mismatch | Compare artifacts | Align metadata; rebuild |
</details>

## Contract Validator (PowerShell)
<details><summary>🧪 Show script</summary>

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
$gcli = (Get-Command g-cli -ErrorAction SilentlyContinue)
if (-not $gcli) { $errors += "g-cli not found on PATH" }
if ($errors.Count -gt 0) { Write-Host "Validator: FAIL"; $errors | % {" - $_"}; exit 1 } else { Write-Host "Validator: PASS"; exit 0 }
```
</details>

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Workflow Semantics & Reusable Actions|← Previous: Workflow Semantics & Reusable Actions]] • [[Home|Home]] • [[Quality Gates — Dev Mode and MIP|Next: Quality Gates — Dev Mode and MIP →]]


---

# Quality Gates — Dev Mode and MIP
<a id="top"></a>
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

<a id="top"></a>

> **Summary** — Merge x86/x64 PPLs into a **single .vip** and attach to releases; LVAddons layout aware. **✅ Stable**

# Packaging & Release Artifacts

## Packaging Flow
<details><summary>📦 Show flow</summary>

```mermaid
graph LR;
 B64["''PPL x64''"] -- M["''Merge''"];
 B32["''PPL x86''"] -- M;
 M -- U["''Unpack Template''"];
 U -- I["''Insert Binaries''"];
 I -- R["''Repack .vip''"];
 R -- A["''Attach Artifacts / Release''"];
```
</details>

### Artifact Matrix
| Event | PPL x86 | PPL x64 | .vip (merged) | Release |
|---|---|---|---|---|
| PR | ✓ | ✓ | preview artifact | — |
| `main` merge | ✓ | ✓ | ✓ | draft (optional) |
| Tag | ✓ | ✓ | ✓ | published |

## LVAddons Packaging Map (VIPM)
**Goal:** Package outputs into a `.vip` that deploys under **LVAddons** (not the LabVIEW folder).

| VIPM Payload | LVAddons Destination |
|---|---|
| `vi.lib/acme/hello/...` | `LVAddons/<addon>/<version>/vi.lib/acme/hello/...` |
| `examples/acme/hello/...` | `LVAddons/<addon>/<version>/examples/...` |
| `Targets/win32/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win32/acme/hello/*.lvlibp` |
| `Targets/win64/acme/hello/*.lvlibp` | `LVAddons/<addon>/<version>/Targets/win64/acme/hello/*.lvlibp` |
| `resource/dialog/QuickDrop/plugins/*.vi` | `LVAddons/<addon>/<version>/resource/dialog/QuickDrop/plugins/*.vi` (2025 Q1+) |

> Prefer `Targets\win32`/`win64` for desktop PPLs (2023 Q3+). Ensure the package installs **`lvaddoninfo.json`** into the **version** folder.

**See also:** [[LVAddons — System-level Installation]] • [[Release Semantics & Versioning]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Quality Gates — Dev Mode and MIP|← Previous: Quality Gates — Dev Mode and MIP]] • [[Home|Home]] • [[LVAddons — System-level Installation|Next: LVAddons — System-level Installation →]]


---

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


---

<a id="top"></a>

> **Summary** — PRs produce preview artifacts; `main` merges draft releases; **tags publish** full releases. **✅ Stable**

# Release Semantics & Versioning

## Event Semantics
| Event | What Runs | Output |
|---|---|---|
| Pull Request | Gate → Tests → Builds | Review artifacts |
| `main` merge | Gate → Tests → Builds → Package | Draft release + artifacts |
| Tag | Full pipeline | Published release |

<details><summary>🗓️ Show timeline</summary>

```mermaid
graph LR;
 PR["''PR''"] -- ART["''Artifacts ('preview')''"];
 MAIN["''main merge''"] -- DRAFT["''Draft Release + .vip''"];
 TAG["''Tag''"] -- PUB["''Published Release''"];
```
</details>

**See also:** [[Packaging & Release Artifacts]] • [[Matrix Strategy Patterns]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[LVAddons — System-level Installation|← Previous: LVAddons — System-level Installation]] • [[Home|Home]] • [[Matrix Strategy Patterns|Next: Matrix Strategy Patterns →]]


---

<a id="top"></a>

> **Summary** — Choose matrix breadth vs speed: dual‑bitness, multi‑version, or nightly heavy builds. **✅ Stable**

# Matrix Strategy Patterns

## Patterns (At a Glance)
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version, dual-bitness | Most toolkits supporting x86/x64 | Fast feedback, single `.vip` | Longer packaging step |
| Multi-version, single-bitness | Validate across LV 2021/2023 | Cross-version assurance | More CI time |
| Multi-version, dual-bitness | Broad support matrix | Maximum coverage | Highest runtime |
| Nightly matrix (schedule) | Heavy builds/tests | Keeps PRs fast | Needs infra capacity |

## YAML — Single-version, dual-bitness
<details><summary>📜 Show YAML</summary>

```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - uses: .../build-lvlibp@v1
    with: { supported_bitness: ${{ matrix.bitness }} }
```
</details>

## YAML — Multi-version, dual-bitness
<details><summary>📜 Show YAML</summary>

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
</details>

## Scheduled Nightly
```yaml
on:
  schedule:
    - cron: "0 3 * * *" # 03:00 UTC nightly
```

**See also:** [[Release Semantics & Versioning]] • [[Action Contracts (API)]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Release Semantics & Versioning|← Previous: Release Semantics & Versioning]] • [[Home|Home]] • [[Adoption & Fork Model|Next: Adoption & Fork Model →]]


---

<a id="top"></a>

> **Summary** — Forks reuse the same actions; artifacts auto‑brand to fork owner/repo to avoid collisions. **✅ Stable**

# Adoption & Fork Model

## Fork Lifecycle
<details><summary>🌱 Show flow</summary>

```mermaid
graph LR;
 F["''User Forks Repo''"] -- EA["''Enable Actions''"];
 EA -- SR["''Self-Hosted Runner Ready''"];
 SR -- CI["''Run CI''"];
 CI -- AB["''Auto-Brand Artifacts''"];
 CI -- UI["''Update to latest actions''"];
 UI -- CI;
```
</details>

### Official vs Fork (At a Glance)
| Aspect | Official Repo | Fork |
|---|---|---|
| Branding | NI / project org | Fork owner + repo |
| CI Workflows | Reusable actions | Same actions |
| Updates | Central pipeline updates | Pull/retag actions to inherit |

**See also:** [[Packaging & Release Artifacts]] • [[Case Studies - Icon Editor & Actor Framework|Case Studies]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Matrix Strategy Patterns|← Previous: Matrix Strategy Patterns]] • [[Home|Home]] • [[Local Parity How-To|Next: Local Parity How-To →]]


---

<a id="top"></a>

> **Summary** — Reproduce CI locally with the dispatcher; mirror gates, matrix legs, and artifact paths. **✅ Stable**

# Local Parity How‑To

## 1) Preflight (Environment Parity)
<details><summary>🔎 Checks</summary>

```powershell
# Contract validator + health
pwsh -NoProfile -File .\tools\Validate-ActionContract.ps1 -InputJsonPath .\inputs.json
g-cli --help
pwsh -v
node -v
```
</details>

## 2) Prepare Inputs (JSON)
```json
{ "action":"run-unit-tests","minimum_supported_lv_version":"2021","supported_bitness":"64","log_level":"DEBUG","dry_run":false }
```

## 3) Invoke the Dispatcher
```powershell
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json
```

**Matrix emulation:**
```powershell
foreach ($b in @("32","64")) { 
  $inp = @{ action="build-lvlibp"; supported_bitness=$b; log_level="INFO" } | ConvertTo-Json
  $tmp = "inputs.tmp.json"; $inp | Out-File -Encoding utf8 $tmp
  pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath $tmp
}
pwsh -NoProfile -File .\actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.package.json
```

## 4) Integrity Gates (Dev Mode + MIP)
Ensure **Dev Mode ON → MIP → Tests → Build → Dev Mode OFF → Package**.

## 5) Artifacts & Logs
| Stage | Example Outputs |
|---|---|
| Tests | `artifacts/tests/*.xml` |
| Build x64 | `artifacts/ppl/x64/*.lvlibp` |
| Build x86 | `artifacts/ppl/x86/*.lvlibp` |
| Package | `artifacts/vip/*.vip` |

## 6) LVAddons Parity
Validate **lvaddoninfo.json**, `Targets/win32` & `win64` placement, and first‑load compile expectations.

**See also:** [[Troubleshooting Signals]] • [[CI Log Snippets & Triage Examples]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Adoption & Fork Model|← Previous: Adoption & Fork Model]] • [[Home|Home]] • [[Hello LV Addon — Sample Skeleton|Next: Hello LV Addon — Sample Skeleton →]]


---

<a id="top"></a>

> **Summary** — Minimal LVAddons‑compliant add‑on skeleton for packaging & CI demonstration. **✅ Stable**

# Hello LV Addon — Sample Skeleton

## Recommended LVAddons Layout
```
C:\Program Files\NI\LVAddons\acme-hello-addon\1\
  lvaddoninfo.json
  vi.lib\acme\hello\*.vi
  resource\dialog\QuickDrop\plugins\*.vi      (LabVIEW 2025 Q1+)
  Targets\win32\acme\hello\*.lvlibp          (desktop 2023 Q3+)
  Targets\win64\acme\hello\*.lvlibp          (desktop 2023 Q3+)
  examples\acme\hello\*.vi
  help\acme\hello\*
```

## `lvaddoninfo.json` (example)
```json
{ "AddonName":"acme-hello-addon", "ApiVersion":"v1", "MinimumSupportedLVVersion":"22.3" }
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
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Local Parity How-To|← Previous: Local Parity How-To]] • [[Home|Home]] • [[Case Studies - Icon Editor & Actor Framework|Next: Case Studies - Icon Editor & Actor Framework →]]


---

# Case Studies - Icon Editor & Actor Framework
<a id="top"></a>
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

<a id="top"></a>

> **Summary** — Sanitized log snippets mapped to frequent failures with quick triage guidance. **✅ Stable**

# CI Log Snippets & Triage Examples

## A) G‑CLI missing on runner
```
'g-cli' is not recognized as an internal or external command
```
**Triage:** Apply VIPC; ensure PATH includes G‑CLI for the runner user.

## B) MIP failure (missing project membership)
```
[MissingInProjectCLI] Missing items detected:
  /src/editor/Controls/NewGlyph.ctl
  /src/editor/Dialogs/IconPreview.vi
Result: FAIL (2 items missing from project)
```
**Triage:** Add listed files to `.lvproj`; commit; re‑run the gate.

## C) Unit test failure
```
[UnitTest] FAIL: IconEditor.Renderer.Tests::Renders_Default_Template
```
**Triage:** Reproduce locally with dispatcher using same inputs; fix; re‑run.

## D) Packaging merge missing one architecture
```
[Package] Missing: PPL_x86 -> NOT FOUND
```
**Triage:** Fix failing matrix leg; re‑run package.

## E) Dev Mode left ON during packaging
```
[Package] Abort: Dev Mode must be OFF for packaging
```
**Triage:** Ensure explicit Dev Mode OFF before packaging.

**See also:** [[Troubleshooting Signals]] • [[Signals Catalog]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Case Studies - Icon Editor & Actor Framework|← Previous: Case Studies - Icon Editor & Actor Framework]] • [[Home|Home]] • [[Troubleshooting Signals|Next: Troubleshooting Signals →]]


---

<a id="top"></a>

> **Summary** — Symptom → Cause → Quick Check → Fix matrix, with decision trees for gate/tests/package failures. **✅ Stable**

# Troubleshooting Signals

## Triage Matrix
| Symptom | Likely Cause | Quick Check | Fix |
|---|---|---|---|
| Dispatcher fails before tests | `g-cli` missing from PATH | `g-cli --help` | Re‑apply VIPC; fix PATH |
| Tests pass locally, fail in CI | Runner missing dependency | Compare VIPC/apply logs | Apply VIPC; re‑run |
| Build artifacts missing VIs | Project/FS mismatch | MIP lists missing | Add to `.lvproj`; re‑run gate |
| Only one bitness packaged | One leg skipped/failed | Check matrix logs | Fix failing leg; re‑package |
| Unexpected branding | Fork auto‑branding | Check package metadata | Accept (by design) |
| Add‑on not recognized after install | Missing/wrong `lvaddoninfo.json` | Inspect descriptor | Fix descriptor; reinstall |
| PPLs not found at runtime | PPLs not under LVAddons `Targets` | Inspect package contents | Place PPLs under `Targets/win32` or `win64` |

## Decision Trees
<details><summary>🧭 Gate Failures</summary>

```mermaid
graph LR;
 A["''Gate failed''"] -- B{"Message?"};
 B --|MissingInProject| C["''Add missing files to .lvproj''"] -- Z["''Re-run gate''"];
 B --|g-cli not found| D["''Apply VIPC; fix PATH''"] -- Z;
 B --|Dev Mode ON| E["''Toggle Dev Mode OFF''"] -- Z;
```
</details>

<details><summary>🧪 Test Failures</summary>

```mermaid
graph LR;
 A["''Tests failed''"] -- B{"Type?"};
 B --|Assertion| C["''Fix test or code''"] -- Z["''Re-run tests''"];
 B --|Environment| D["''Runner deps mismatch''"] -- E["''Apply VIPC; confirm versions''"] -- Z;
 B --|No tests discovered| F["''Check paths & inputs''"] -- Z;
```
</details>

<details><summary>📦 Packaging/Release Failures</summary>

```mermaid
graph LR;
 A["''Packaging/Release failed''"] -- B{"Issue?"};
 B --|Missing x86/x64| C["''Fix failing build leg''"] -- Z["''Re-run packaging''"];
 B --|Repack error| D["''Verify VIPM installed/logs''"] -- Z;
 B --|Version mismatch| E["''Align metadata; rebuild both legs''"] -- Z;
```
</details>

**See also:** [[CI Log Snippets & Triage Examples]] • [[Signals Catalog]] • [[Quality Gates — Dev Mode and MIP|Quality Gates]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[CI Log Snippets & Triage Examples|← Previous: CI Log Snippets & Triage Examples]] • [[Home|Home]] • [[Signals Catalog|Next: Signals Catalog →]]


---

<a id="top"></a>

> **Summary** — Canonical IDs for frequent CI signals to standardize triage and issues. **✅ Stable**

# Signals Catalog

| ID | Scope | Pattern (snippet) | Likely Cause | Next Step |
|---|---|---|---|---|
| SIG-GCLI-001 | Runner | `'g-cli' is not recognized` | G‑CLI missing on PATH | Apply VIPC; verify PATH; see [[CI Log Snippets & Triage Examples]] |
| SIG-MIP-002 | Gate | `MissingInProjectCLI] Missing items detected` | Files not added to `.lvproj` | Add items to project; re-run gate |
| SIG-TEST-003 | Tests | `FAIL:` lines in unit test summary | Test regressions | Reproduce locally; fix tests |
| SIG-PKG-004 | Package | `Missing: PPL_x86 -> NOT FOUND` | One build leg failed/skipped | Fix matrix leg; re-run packaging |
| SIG-DEV-005 | Gate/Package | `Dev Mode must be OFF for packaging` | Dev Mode left ON | Ensure OFF before package |
| SIG-LVADDONS-006 | Package | Add‑on not recognized post‑install | Missing `lvaddoninfo.json` or wrong `AddonName` | Ensure descriptor present and matches folder |
| SIG-LVADDONS-007 | Layout | PPLs placed under LabVIEW folder | Misconfigured package map | Map PPLs to `Targets/win32` & `Targets/win64` under LVAddons |
| SIG-LVADDONS-008 | Compatibility | Add‑on visible in older LV, not newer | Minimum version too high | Adjust descriptor minimum |
| SIG-LVADDONS-009 | Performance | First‑load very slow | Expected compile on first load | Warm cache by opening key VIs once |

**See also:** [[CI Log Snippets & Triage Examples]] • [[Troubleshooting Signals]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Troubleshooting Signals|← Previous: Troubleshooting Signals]] • [[Home|Home]] • [[Release Hygiene Checklist|Next: Release Hygiene Checklist →]]


---

<a id="top"></a>

> **Summary** — One‑page pre‑publish checklist for artifacts, metadata, Dev Mode and LVAddons. **✅ Stable**

# Release Hygiene Checklist

| Check | Pass? | Notes |
|---|---|---|
| Gate passed (MIP + Dev Mode sequencing) | ☐ | |
| Unit tests green on all matrix legs | ☐ | |
| PPL artifacts present for x86 and x64 | ☐ | |
| `.vip` merged package present | ☐ | |
| Artifact metadata (branding/version) correct | ☐ | |
| Dev Mode OFF during packaging | ☐ | |
| `lvaddoninfo.json` present & valid | ☐ | |
| LVAddons layout correct (vi.lib, Targets/...) | ☐ | |
| PPL flag “Allow future versions to load” set | ☐ | |
| First‑load compile sanity‑checked | ☐ | |
| Release notes updated (changes, known issues) | ☐ | |
| Smoke tests executed on clean LV x86/x64 | ☐ | |
| Tag follows semver/policy | ☐ | |

**See also:** [[Release Semantics & Versioning]] • [[Packaging & Release Artifacts]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Signals Catalog|← Previous: Signals Catalog]] • [[Home|Home]] • [[Figures & Architecture Diagrams|Next: Figures & Architecture Diagrams →]]


---

<a id="top"></a>

> **Summary** — Quick visual references for architecture, pipeline, packaging, and LVAddons structure. **✅ Stable**

# Figures & Architecture Diagrams

## Centralization (Concept)
```mermaid
graph LR;
 Old["''Per-Repo Scripts''"] -- Drift["''Drift''"];
 Drift -- Pain["''Maintenance Pain''"];
 Old -- Central["''Centralized Actions''"];
 Central -- One["''One Dispatcher''"];
 One -- Many["''Many Projects''"];
```

## Pipeline Stages
```mermaid
graph LR;
 A["''Repo Event''"] -- G["''Gate''"];
 G -- T["''Tests''"];
 T -- B1["''Build x64''"];
 T -- B2["''Build x86''"];
 B1 -- P["''Package''"];
 B2 -- P;
 P -- R["''Release''"];
```

## Packaging Flow
```mermaid
graph LR;
 X64["''PPL x64''"] -- M["''Merge''"];
 X86["''PPL x86''"] -- M;
 M -- VIP["''.vip''"];
```

## LVAddons Structure
```mermaid
graph LR;
 Root["''LVAddons Root''"] -- Addon["''Add-on Folder''"];
 Addon -- Ver["''Version Folder''"];
 Ver -- VIL["''vi.lib/...''"];
 Ver -- T32["''Targets/win32/...''"];
 Ver -- T64["''Targets/win64/...''"];
 Ver -- RES["''resource/...''"];
 Ver -- EX["''examples/...''"];
```

**See also:** [[Concepts & Architecture]] • [[Packaging & Release Artifacts]] • [[LVAddons — System-level Installation]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Release Hygiene Checklist|← Previous: Release Hygiene Checklist]] • [[Home|Home]] • [[Glossary & Abbreviations|Next: Glossary & Abbreviations →]]


---

<a id="top"></a>

> **Summary** — Quick reference for terms, abbreviations, and components. **✅ Stable**

# Glossary & Abbreviations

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

**See also:** [[Signals Catalog]] • [[Quality Gates — Dev Mode and MIP|Quality Gates]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Figures & Architecture Diagrams|← Previous: Figures & Architecture Diagrams]] • [[Home|Home]] • [[References|Next: References →]]


---

<a id="top"></a>

> **Summary** — Minimal provenance note; wiki is self‑contained. **✅ Stable**

# References

This wiki summarizes the Open Source LabVIEW Actions architecture and practices distilled from internal briefs and public project documentation. Where relevant, individual pages link to public examples.

**See also:** [[Case Studies - Icon Editor & Actor Framework|Case Studies]]

[↑ Back to top](#top)

---
_Last updated: 2025-08-27 05:08 UTC_

**Navigation:** [[Glossary & Abbreviations|← Previous: Glossary & Abbreviations]] • [[Home|Home]]
