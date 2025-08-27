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
