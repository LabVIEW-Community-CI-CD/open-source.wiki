# FAQ — Hello LV Addon
<a id="top"></a>

**Purpose:** Answers the most common questions when using the **Hello LV Addon** sample to reproduce the **Icon Editor** CI flow end‑to‑end (**Apply VIPC → Dev Mode ON → MIP → Unit Tests → Build PPL x86/x64 → Package VIP for LVAddons → Draft/Publish release**).  
**When to use:**
- You want a **minimal, known‑good path** from clone to release using centralized actions.  
- You’re **renaming** the sample from `iconeditor` to your add‑on and want the checklist.  
- You need to confirm **what each action does**, its inputs/outputs, and where artifacts land.

**See also:** [[Hello LV Addon — Sample Skeleton]] • [[Quality Gates — Dev Mode and MIP]] • [[Packaging & Release Artifacts]] • [[LVAddons — System-level Installation]] • [[Troubleshooting Signals]]

---

## Visual overview (top‑down)
```mermaid
graph TD;
  subgraph "GitHub"
    A["PR / Push / Tag"];
    B["Composite & Reusable Actions"];
  end
  subgraph "Runner"
    V["Apply VIPC (Dependencies)"];
    C["Set Dev Mode ON"];
    D["Missing in Project (MIP)"];
    E["Run Unit Tests"];
    F32["Build PPL x86"];
    F64["Build PPL x64"];
  end
  subgraph "Packaging & Release"
    G["Package VIP (merge x86 + x64)"];
    H["Draft Release (main)"];
    I["Publish on Tag"];
  end
  A --> B;
  B --> V;
  V --> C;
  C --> D;
  D --> E;
  E --> F32;
  E --> F64;
  F32 --> G;
  F64 --> G;
  G --> H;
  H --> I;
```

---

## Quick start
**Q: What is the minimal path to green?**

**A:** Keep the defaults in the sample and push a PR:

1) **PR CI** runs:
   - `LabVIEW-Community-CI-CD/open-source/apply-vipc@v1`
   - `LabVIEW-Community-CI-CD/open-source/set-development-mode@v1`
   - `LabVIEW-Community-CI-CD/open-source/missing-in-project@v1`
   - `LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1`
   - `LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1` (matrix: `x86`, `x64`)
   - `LabVIEW-Community-CI-CD/open-source/revert-development-mode@v1` (always)
   - Uploads PPL artifacts under `out/ppl/x86/` and `out/ppl/x64/`.

2) **Release on tag (`vX.Y.Z`)** rebuilds both bitnesses, then:
   - `LabVIEW-Community-CI-CD/open-source/build-vi-package@v1` merges x86+x64 into **one VIP** laid out for **LVAddons** (with `Targets/win32` and `Targets/win64` + `lvaddoninfo.json`).  
   - Draft release attaches the `.vip`; publishing occurs on tag.

---

## Names & renaming
**Q: How do I rename from `iconeditor` to my add‑on safely?**

**A:** Update **four places**:

1. **Env in workflows** (kept in one place for clarity):
   ```yaml
   env:
     LVPROJ_PATH: my_addon.lvproj          # was lv_icon_editor.lvproj
     VIPC_PATH: my_addon-developer.vipc    # was icon-editor-developer.vipc
     ADDON_NAME: myaddon                   # folder name inside LVAddons
   ```
2. **Packaging step input** (`addon_name`):
   ```yaml
   - name: Package VIP (LVAddons layout; merge x86/x64)
     uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
     with:
       addon_name: ${ env.ADDON_NAME }
       ppl_root: artifacts
       lvaddons_layout: true
   ```
3. **LVAddons descriptor** (`lvaddoninfo.json`) inside the VIP content:
   ```json
   {
     "AddonName": "myaddon",
     "ApiVersion": "v1",
     "MinimumSupportedLVVersion": "24.0"
   }
   ```
4. **Project & VIPC filenames** in the repo (`my_addon.lvproj`, `my_addon-developer.vipc`) and any references in readme/scripts.

> Tip: keep **`ADDON_NAME`** short and lowercase to avoid long path issues, and match it exactly in `AddonName`.

---

## Actions & order of operations
**Q: Why do we “Apply VIPC” before everything else?**

**A:** It installs project‑pinned dependencies/tools to the runner so **MIP**, tests, and builds run deterministically.

**Q: What does each action do, in plain terms?**

| Action (composite) | Typical inputs | What it does | Fails when | Outputs |
|---|---|---|---|---|
| `apply-vipc@v1` | `vipc_path` | Applies VIPC to provision dependencies | VIPC missing/invalid | Tools/packages available to subsequent steps |
| `set-development-mode@v1` | — | Forces LabVIEW to load **repo** code (not global installs) | LabVIEW not found | Dev Mode ON |
| `missing-in-project@v1` | `project_path` | MIP gate: ensure `.lvproj` contains everything used | Files missing from project | Non‑zero exit; MIP log |
| `run-unit-tests@v1` | `project_path`, (opt) `test_glob` | Runs tests headless; exports JUnit/XML | Discovery finds 0 tests or a test fails | Test results + logs under `out/tests` |
| `build-lvlibp@v1` | `project_path`, `bitness` | Builds **PPL** per matrix leg | Compile errors, missing deps | PPLs under `out/ppl/<bitness>/` |
| `revert-development-mode@v1` | — | Returns LabVIEW to normal mode | LabVIEW not found | Dev Mode OFF |
| `build-vi-package@v1` | `addon_name`, `ppl_root`, `lvaddons_layout: true` | Merges x86/x64 binaries and builds **one VIP** targeting LVAddons layout (adds `Targets/win32`, `Targets/win64`, `lvaddoninfo.json`) | Missing one leg; invalid layout | `.vip` under `out/package/` |

> **Sequence matters:** Dev Mode **ON** → **MIP** → **tests** → **build** → Dev Mode **OFF** → **package**.

---

## Tests & discovery
**Q: CI says “0 tests discovered.” How do I fix this?**

**A:** Common causes & fixes:
- **Tests path mismatch**: Point the action to your tests or add a glob:
  ```yaml
  - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
    with:
      project_path: ${ env.LVPROJ_PATH }
      test_glob: tests/**/*.vi
  ```
- **Dependencies missing**: Verify `apply-vipc@v1` ran and succeeded.
- **Wrong project file**: Confirm `LVPROJ_PATH` points to the project that contains your tests.

---

## Builds & artifacts
**Q: Where do my outputs land?**

- **PPLs**: `out/ppl/x86/` and `out/ppl/x64/` (one folder per leg).  
- **Unit test results**: `out/tests/` (JUnit/XML + logs).  
- **VIP**: `out/package/*.vip` (single, merged package).

**Q: Can I add another LabVIEW version?**

Yes—extend the matrix and pass a `lv_version` input if your actions support it:
```yaml
strategy:
  matrix:
    bitness: [x86, x64]
    lv: [2023, 2024]    # example axis
```
> Keep the **bitness** axis—packaging expects both legs to merge a single VIP.

---

## Packaging & LVAddons layout
**Q: How do I verify the VIP is LVAddons‑ready?**

**A:** After extraction of the VIP payload, expect:
```
<LVAddons>\<ADDON_NAME>\1\
├─ vi.lib\...
├─ resource\...
├─ examples\...
├─ Targets\win32\...    # x86 PPLs (LabVIEW 2023 Q3+)
├─ Targets\win64\...    # x64 PPLs (LabVIEW 2023 Q3+)
└─ lvaddoninfo.json
```
- `lvaddoninfo.json` must exist and **AddonName** must match `ADDON_NAME`.  
- For LabVIEW **2023 Q3+**, prefer the **Targets** folders over `SupportedBitness`.

---

## Release flow
**Q: Why does a tag create a draft release first?**

**A:** To let maintainers review artifacts before publishing. The tag event rebuilds both legs, merges into one VIP, and attaches it to the draft. Publishing is then a single click (or can be automatic depending on your policy).

---

## Troubleshooting (fast paths)
**Q: MIP fails; where do I look first?**  
- The MIP step output lists missing `.vi`/`.ctl` files—**add them to the `.lvproj`** and push.  
- Map to signals like **SIG‑MIP‑002** in [[Troubleshooting Signals]].

**Q: Packaging says Dev Mode is still ON.**  
- Ensure `revert-development-mode@v1` ran **before** `build-vi-package@v1`. Look for **SIG‑DEV‑005** in [[Troubleshooting Signals]].

**Q: The VIP is missing one bitness.**  
- Confirm both matrix legs passed and were **downloaded** in the packaging job:
  ```yaml
  - uses: actions/download-artifact@v4
    with:
      path: ./artifacts
  ```
  The packager expects **both** `artifacts/ppl-x86/` and `artifacts/ppl-x64/` (or their equivalents) under `ppl_root`.

---

## Minimal snippets you can paste

**PR CI (core steps):**
```yaml
- uses: LabVIEW-Community-CI-CD/open-source/apply-vipc@v1
  with: { vipc_path: ${{ env.VIPC_PATH }} }

- uses: LabVIEW-Community-CI-CD/open-source/set-development-mode@v1

- uses: LabVIEW-Community-CI-CD/open-source/missing-in-project@v1
  with: { project_path: ${{ env.LVPROJ_PATH }} }

- uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
  with:
    project_path: ${{ env.LVPROJ_PATH }}
    # test_glob: tests/**/*.vi

- uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
  with:
    project_path: ${{ env.LVPROJ_PATH }}
    bitness: ${{ matrix.bitness }}

- if: always()
  uses: LabVIEW-Community-CI-CD/open-source/revert-development-mode@v1
```

**Packaging (merge both legs into one LVAddons‑ready VIP):**
```yaml
- uses: actions/download-artifact@v4
  with: { path: ./artifacts }

- uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
  with:
    addon_name: ${{ env.ADDON_NAME }}
    ppl_root: artifacts
    lvaddons_layout: true
```

---

## Success criteria (checklist)
- ✅ **Dev Mode + MIP** gate passes before tests/builds.  
- ✅ Headless **unit tests** succeed and export results to artifacts.  
- ✅ Both **x86** and **x64** PPLs built and uploaded.  
- ✅ **One** VIP produced with **`Targets/win32` + `Targets/win64`** and a valid **`lvaddoninfo.json`**.  
- ✅ Draft release has the **VIP attached**; tag publish behaves as expected.

---

_Last updated: 2025-08-27 09:41 UTC_  

[↑ Back to top](#top)
