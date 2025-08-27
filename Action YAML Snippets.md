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
