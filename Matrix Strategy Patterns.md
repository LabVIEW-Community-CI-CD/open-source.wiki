<a name="top"></a>
# Matrix Strategy Patterns

> **Summary:** Common CI matrix layouts with YAML sketches and trade‑offs.

**Status:** ✅ Stable

## Patterns (At a Glance)
| Pattern | When to Use | Pros | Trade-offs |
|---|---|---|---|
| Single-version, dual-bitness | Most toolkits supporting both x86/x64 | Fast feedback, one `.vip` | Longer packaging step |
| Multi-version, single-bitness | Validating across LV 2021/2023 | Cross-version assurance | Longer CI wall time |
| Multi-version, dual-bitness | Broad support matrix | Maximum coverage | Highest runtime |
| Nightly matrix (schedule) | Heavy builds/tests | Keeps PRs fast | Needs infra capacity |

## YAML Sketch — Single-version, dual-bitness
```yaml
strategy:
  matrix:
    bitness: [32, 64]
steps:
  - name: Build
    uses: .../build-lvlibp@v1
    with: { supported_bitness: ${{ matrix.bitness }} }
```

## YAML Sketch — Multi-version, dual-bitness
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

## Scheduled Nightly
```yaml
on:
  schedule:
    - cron: "0 3 * * *" # 03:00 UTC nightly
```

<details>
<summary>🔎 Details (click to expand)</summary>

- GitHub‑flavored Markdown with Mermaid diagrams is used throughout.
- Use **See also** links to jump to related topics.
- Public examples exist in NI’s open‑source projects (e.g., `ni/labview-icon-editor`).

</details>

[↑ Back to top](#top)

**See also:** [[Workflow Semantics & Reusable Actions]] • [[Release Semantics & Versioning]]

---
_Last updated: 2025-08-27 05:07 UTC_

**Navigation:** [[Release Semantics & Versioning|← Previous: Release Semantics & Versioning]] • [[Home|Home]] • [[Adoption & Fork Model|Next: Adoption & Fork Model →]]
