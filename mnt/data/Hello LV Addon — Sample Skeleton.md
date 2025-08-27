# Hello LV Addon — Sample Skeleton
<a id="top"></a>
**Summary:** A minimal, end‑to‑end **LVAddon** sample you can clone to validate the unified CI. It mirrors the structure used by the **Icon Editor** project and shows how to build, test, and package an LVAddon with GitHub Actions, producing a single merged **.vip** that installs into **LVAddons**.

**Status:** ✅ Stable  

---

## What you will build
- A repository that **builds a LabVIEW add‑on as an LVAddon** using shared CI actions.
- A **matrix build** (x86/x64) that compiles PPLs per bitness.
- A **single VIP package** that lays out files for **LVAddons** (with `lvaddoninfo.json`) and places bitness‑specific binaries in `Targets\win32` and `Targets\win64` (LabVIEW 2023 Q3+).
- A **draft release** with artifacts on `main` merges; **published release** on tags.

> **Note:** The sample uses placeholder names (`iconeditor`) purely for illustration; adjust names to your repository.

---

## Visual overview (CI for an LVAddon)
```mermaid
graph TD;
  subgraph "Repo"
    A["PR / Push / Tag"];
    B["Reusable Workflow"];
  end
  subgraph "Runner"
    C["Dispatcher (PowerShell)"];
    D["Integrity Gate: Dev Mode ON + MIP"];
    E["Unit Tests"];
    F32["Build PPL x86"];
    F64["Build PPL x64"];
  end
  subgraph "Packaging and Release"
    G["Package VIP: Merge x86 and x64"];
    H["Draft Release and Assets"];
    I["Publish on Tag"];
  end
  A --> B;
  B --> C;
  C --> D;
  D --> E;
  E --> F32;
  E --> F64;
  F32 --> G;
  F64 --> G;
  G --> H;
  H --> I;
```

**See also:** [[Quality Gates — Dev Mode and MIP]] • [[Packaging & Release Artifacts]] • [[LVAddons — System-level Installation]]

---

## Repository layout (suggested)
```
iconeditor/
├─ src/
│  ├─ iconeditor.lvproj
│  ├─ vi.lib/
│  ├─ resource/                 # dialogs, QuickDrop plugins (2025 Q1+ for QuickDrop in LVAddons)
│  ├─ examples/
│  └─ tests/                    # unit tests
├─ vip/
│  ├─ _template/                # base VIP structure (control metadata, icons)
│  └─ postprocess/              # scripts to merge x86/x64 binaries
├─ tools/
│  ├─ Set_Development_Mode.ps1
│  └─ RevertDevelopmentMode.ps1
├─ actions/
│  └─ Invoke-OSAction.ps1       # dispatcher wrapper to call G-CLI / headless VIs
├─ .github/
│  └─ workflows/
│     ├─ pr-ci.yml
│     ├─ release.yml
│     └─ lv-build-reusable.yml  # callable from other repos (optional)
└─ README.md
```

---

## LVAddons packaging map (what goes inside the .vip)
When the VIP installs, it lays out content under **LVAddons**. For an add‑on named `iconeditor`:

```
C:\Program Files\NI\LVAddons\iconeditor\1\
├─ vi.lib\...                  # public API VIs, library files
├─ resource\...                # palettes, dialogs, QD plugins (2025 Q1+)
├─ examples\...                # examples
├─ Targets\win32\...          # x86 PPLs and binaries (LV 2023 Q3+)
├─ Targets\win64\...          # x64 PPLs and binaries (LV 2023 Q3+)
└─ lvaddoninfo.json
```

**Descriptor file (`lvaddoninfo.json`)**
```json
{
  "AddonName": "iconeditor",
  "ApiVersion": "v1",
  "MinimumSupportedLVVersion": "24.0"
}
```
- **AddonName** must match the add‑on folder (`iconeditor`).  
- **ApiVersion**: use `v` + the version folder name.  
- **MinimumSupportedLVVersion**: `22.3` or later is required for LVAddons; choose the minimum that you intend to support.

> For LabVIEW 2023 Q3+, prefer `Targets\win32` / `Targets\win64` over `SupportedBitness`. See [[LVAddons — System-level Installation]].

---

## CI workflows (copy/paste starters)

### A) Pull Request CI (matrix x86/x64)
```yaml
name: PR CI (LVAddon)
on:
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build-test:
    runs-on: [self-hosted, windows]   # your runner labels here
    strategy:
      fail-fast: false
      matrix:
        bitness: [x86, x64]
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Dev Mode ON
        run: pwsh -NoProfile -File tools/Set_Development_Mode.ps1

      - name: MIP check
        run: |
          @{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 inputs.mip.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.mip.json

      - name: Unit tests
        run: |
          @{ action="run-unit-tests" } | ConvertTo-Json | Out-File -Encoding utf8 inputs.tests.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.tests.json

      - name: Build PPL
        run: |
          @{ action="build-lvlibp"; bitness="${{ matrix.bitness }}" } `
            | ConvertTo-Json | Out-File -Encoding utf8 inputs.build.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.build.json

      - name: Dev Mode OFF
        if: always()
        run: pwsh -NoProfile -File tools/RevertDevelopmentMode.ps1

      - name: Upload PPL artifacts
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: ppl-${{ matrix.bitness }}
          path: out/ppl/${{ matrix.bitness }}/
```

### B) Release on tag → merge and package VIP
```yaml
name: Release (LVAddon)
on:
  push:
    tags:
      - "v*.*.*"

jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      fail-fast: false
      matrix: { bitness: [x86, x64] }
    steps:
      - uses: actions/checkout@v4
      - name: Dev Mode ON
        run: pwsh -NoProfile -File tools/Set_Development_Mode.ps1
      - name: Integrity Gate (MIP)
        run: |
          @{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 inputs.mip.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.mip.json
      - name: Unit tests
        run: |
          @{ action="run-unit-tests" } | ConvertTo-Json | Out-File -Encoding utf8 inputs.tests.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.tests.json
      - name: Build PPL ${{ matrix.bitness }}
        run: |
          @{ action="build-lvlibp"; bitness="${{ matrix.bitness }}" } `
            | ConvertTo-Json | Out-File -Encoding utf8 inputs.build.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.build.json
      - name: Dev Mode OFF
        if: always()
        run: pwsh -NoProfile -File tools/RevertDevelopmentMode.ps1
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: ppl-${{ matrix.bitness }}
          path: out/ppl/${{ matrix.bitness }}/

  package:
    runs-on: [self-hosted, windows]
    needs: build
    steps:
      - uses: actions/checkout@v4
      - name: Download artifacts
        uses: actions/download-artifact@v4
        with:
          path: ./artifacts
      - name: Package VIP (merge x86/x64)
        run: |
          @{ action="build-vi-package"; pplRoot="artifacts"; addonName="iconeditor" } `
            | ConvertTo-Json | Out-File -Encoding utf8 inputs.package.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.package.json
      - name: Upload .vip
        uses: actions/upload-artifact@v4
        with:
          name: vip
          path: out/package/*.vip

  release:
    runs-on: [self-hosted, windows]
    needs: package
    steps:
      - name: Create draft release
        uses: softprops/action-gh-release@v2
        with:
          draft: true
          files: out/package/*.vip
```

### C) Reusable workflow (optional)
```yaml
name: lvaddon-build
on:
  workflow_call:
    inputs:
      bitness:
        required: true
        type: string
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - name: Dev Mode ON
        run: pwsh -NoProfile -File tools/Set_Development_Mode.ps1
      - name: Integrity Gate (MIP)
        run: |
          @{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 inputs.mip.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.mip.json
      - name: Unit tests
        run: |
          @{ action="run-unit-tests" } | ConvertTo-Json | Out-File -Encoding utf8 inputs.tests.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.tests.json
      - name: Build PPL
        run: |
          @{ action="build-lvlibp"; bitness="${{ inputs.bitness }}" } `
            | ConvertTo-Json | Out-File -Encoding utf8 inputs.build.json
          pwsh -NoProfile -File actions/Invoke-OSAction.ps1 -InputJsonPath inputs.build.json
```

> These YAMLs assume your **self‑hosted Windows runner** has LabVIEW, VIPM, and G‑CLI installed; see [[Toolchain & Runner Model]] and [[Runner Provisioning Contract]].

---

## Input contracts (dispatcher)
Minimal input examples passed to `Invoke-OSAction.ps1`:

| Action | Input JSON (example) | Output |
|---|---|---|
| **mip-check** | `{ "action": "mip-check" }` | non‑zero exit on missing items |
| **run-unit-tests** | `{ "action": "run-unit-tests" }` | JUnit/XML and logs under `out\tests` |
| **build-lvlibp** | `{ "action": "build-lvlibp", "bitness": "x64" }` | PPLs under `out\ppl\x64` |
| **build-vi-package** | `{ "action": "build-vi-package", "pplRoot": "artifacts", "addonName": "iconeditor" }` | `.vip` under `out\package` |

> Exact field names can vary with your dispatcher version; align with [[Action Contracts (API)]].

---

## Local parity (run the same steps locally)
```powershell
# 1) Dev Mode ON
pwsh -NoProfile -File tools\Set_Development_Mode.ps1

# 2) MIP
@{ action="mip-check" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.mip.json
pwsh -NoProfile -File actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.mip.json

# 3) Tests
@{ action="run-unit-tests" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.tests.json
pwsh -NoProfile -File actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.tests.json

# 4) Build PPLs
@{ action="build-lvlibp"; bitness="x64" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.build.x64.json
pwsh -NoProfile -File actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.build.x64.json

@{ action="build-lvlibp"; bitness="x86" } | ConvertTo-Json | Out-File -Encoding utf8 .\inputs.build.x86.json
pwsh -NoProfile -File actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.build.x86.json

# 5) Dev Mode OFF
pwsh -NoProfile -File tools\RevertDevelopmentMode.ps1

# 6) Package VIP (merge)
@{ action="build-vi-package"; pplRoot="out\ppl"; addonName="iconeditor" } | ConvertTo-Json `
  | Out-File -Encoding utf8 .\inputs.package.json
pwsh -NoProfile -File actions\Invoke-OSAction.ps1 -InputJsonPath .\inputs.package.json
```

---

## Success criteria
- **Integrity Gate** fails fast when items are missing (MIP).  
- **Tests** run headless with logs saved as artifacts.  
- **PPLs** produced for **x86** and **x64**.  
- **VIP** merges both legs and contains a valid `lvaddoninfo.json`.  
- **Release** workflow attaches the `.vip` and marks drafts on `main`, publishes on tags.

---

## Troubleshooting quick map
| Symptom | Likely cause | Fix |
|---|---|---|
| VIP missing one bitness | One build leg failed | Re‑run failed job; ensure matrix includes both x86/x64 |
| MIP fails with missing items | Project vs filesystem mismatch | Add files to `.lvproj` and re‑run |
| Dispatcher not found | G‑CLI / toolchain missing on runner | Verify runner provisions and PATH |
| Dev Mode still ON at packaging | Sequence order issue | Ensure `RevertDevelopmentMode.ps1` runs before packaging |

**See also:** [[Quality Gates — Dev Mode and MIP]] • [[Packaging & Release Artifacts]] • [[LVAddons — System-level Installation]] • [[Troubleshooting Signals]]

[↑ Back to top](#top)
