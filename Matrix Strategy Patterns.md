# Matrix Strategy Patterns
<a name="top"></a>
> **Summary:** Recommended build matrices (bitness, versions, schedules) with YAML sketches and trade‑offs.  
> **Status:** ✅ Stable

## Patterns (At a Glance)
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version, dual-bitness | Toolkits supporting x86/x64 | Fast feedback, one `.vip` | Longer packaging step |
| Multi-version, single-bitness | Validate across LV 2021/2023 | Cross-version assurance | Longer CI wall time |
| Multi-version, dual-bitness | Broad support | Maximum coverage | Highest runtime |
| Nightly matrix (schedule) | Heavy builds/tests | Keeps PRs fast | Needs infra capacity |

## YAML Sketch — Single-version, dual-bitness
```yaml
strategy:
  matrix: { bitness: [32, 64] }
steps:
  - name: Build
    uses: .../build-lvlibp@v1
    with: { supported_bitness: ${{ matrix.bitness }} }
```

## YAML Sketch — Multi-version, dual-bitness
```yaml
strategy:
  matrix: { lv: [2021, 2023], bitness: [32, 64] }
steps:
  - name: Run tests
    uses: .../run-unit-tests@v1
    with:
      minimum_supported_lv_version: ${{ matrix.lv }}
      supported_bitness: ${{ matrix.bitness }}
```

## Scheduled Nightly
```yaml
on:
  schedule:
    - cron: "0 3 * * *"  # 03:00 UTC nightly
```

<details>
<summary>🔎 <strong>Details & Rationale</strong> (click to expand)</summary>

- NI whitepaper tone; technical contracts and behavior over tutorials.
- Use “See also” to jump laterally across related topics.
- References to `ni/labview-icon-editor` are included where public and relevant.

</details>


## See also

- [[Release Semantics & Versioning]]
- [[Action Contracts (API)]]

[↑ Back to Top](#top)
