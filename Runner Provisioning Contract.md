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
