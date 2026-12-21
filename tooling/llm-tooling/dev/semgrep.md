# semgrep

- **Purpose:** rule-based static analysis
- **Tier:** B
- **Use for:** security and bug scans with published rulesets; custom rules in CI
- **Prefer over:** ast-grep and `rg` for scans: ready-made rules
- **Links:** [docs](https://semgrep.dev/docs/) · [repo](https://github.com/semgrep/semgrep)

## Details
- `semgrep scan --config p/security-audit --metrics=off --json .`
- Local rules: `--config rules/`; ad hoc: `semgrep scan -e '$X == $X' --lang python`
- `--config auto` requires sending usage metrics

## Setup effort
- **Weight:** medium
- **Requires:** Python package with bundled engine
- **Extra setup:** registry rulesets need network access

## Install
- `uv tool install semgrep`
- `brew install semgrep`

## Instruction snippet
```md
- Security scan: `semgrep scan --config p/security-audit --metrics=off --json <path>`; report rule id and `file:line`.
```
