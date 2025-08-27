# Action YAML Snippets
<a id="top"></a>
> Copy/paste-ready GitHub Actions workflows for LabVIEW CI.

## PR CI (bitness matrix)
```yaml
name: PR CI
on: [pull_request]
jobs:
  build:
    runs-on: [self-hosted, windows]
    strategy:
      matrix: { bitness: [32, 64] }
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: ${{ matrix.bitness }} }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: ${{ matrix.bitness }} }
```

## Release on tag
```yaml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "32" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with: { supported_bitness: "64" }
      - uses: LabVIEW-Community-CI-CD/open-source/build-vi-package@v1
      - name: Attach artifacts
        uses: softprops/action-gh-release@v2
        with: { files: artifacts/vip/*.vip }
```

## Nightly
```yaml
name: Nightly
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  nightly:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/run-unit-tests@v1
        with: { minimum_supported_lv_version: "2021", supported_bitness: "64" }
```

## Reusable workflow (workflow_call)
```yaml
name: LV Build (reusable)
on:
  workflow_call:
    inputs:
      lv_version: { required: true, type: string }
      bitness: { required: true, type: string }
jobs:
  build:
    runs-on: [self-hosted, windows]
    steps:
      - uses: actions/checkout@v4
      - uses: LabVIEW-Community-CI-CD/open-source/build-lvlibp@v1
        with:
          supported_bitness: ${{ inputs.bitness }}
```

[↑ Back to top](#top)
