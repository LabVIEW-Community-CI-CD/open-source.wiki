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
