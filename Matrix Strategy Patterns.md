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
