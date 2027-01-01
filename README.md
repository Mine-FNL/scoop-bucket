# Mine-FNL Scoop bucket
[![CI](https://github.com/Mine-FNL/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Mine-FNL/scoop-bucket/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Mine-FNL/scoop-bucket/blob/main/LICENSE)

```powershell
scoop bucket add Mine-FNL https://github.com/Mine-FNL/scoop-bucket
scoop install skillmd-lint
skillmd-lint --version
```

## Manifests

| Manifest | Description |
|----------|-------------|
| `skillmd-lint` | Linter for the SKILL.md spec with JSON Schema validation |

## Updates

`checkver` tracks **GitHub releases** of `Mine-FNL/skillmd-lint` — not PyPI.

When a new release is tagged, running `scoop checkver skillmd-lint` applies the
manifest's `autoupdate` block: it rewrites `version` and `url`, then recomputes
`hash` from the release asset. The hash never has to be edited by hand.

## CI

Every manifest under `bucket/` is validated on each push and pull request by
[`.github/workflows/ci.yml`](.github/workflows/ci.yml).
