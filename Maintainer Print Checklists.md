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
