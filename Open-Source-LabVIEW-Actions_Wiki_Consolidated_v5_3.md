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

# Mermaid Do's & Don'ts
<a id="top"></a>
**Summary:** Guidance for writing GitHub-safe Mermaid diagrams so they always render correctly in this wiki.

## Do
- Use `graph TD;` (top-to-bottom) or `graph LR;` explicitly.
- **Quote labels** that contain punctuation, slashes, parentheses, or hyphens: `A["Build PPL x64"]`.
- End flow lines and node definitions with **semicolons**.
- Keep labels **ASCII-only** (no emoji or smart quotes).
- Use `sequenceDiagram` for step-by-step flows; keep labels simple.

## Don't
- **Do not** put HTML inside labels (e.g., `<br/>`), it will fail GitHub's renderer.
- Avoid unquoted labels with characters like `(`, `)`, `/`, `-`, `,`.
- Avoid non-ASCII punctuation such as `—` (em-dash) or `→` arrows in labels.

## Minimal Templates

Top-down flow:
```mermaid
graph TD;
A["Repo Event: PR / Push / Tag"] --> B["Reusable Workflow"];
B --> C["Dispatcher (PowerShell)"];
C --> D["Integrity Gate: Dev Mode ON + MIP"];
D --> E["Unit Tests"];
E --> F64["Build PPL x64"];
E --> F32["Build PPL x86"];
F64 --> G["Package VIP: Merge x86 and x64"];
F32 --> G;
G --> H["Draft Release and Assets"];
```

Sequence:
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

**See also:** [[Figures & Architecture Diagrams]] • [[Workflow Semantics & Reusable Actions]]

[↑ Back to top](#top)


---

