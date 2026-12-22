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
<details><summary>Linux</summary>

- `uv tool install semgrep`

</details>

<details><summary>macOS</summary>

- `brew install semgrep`

</details>

<details><summary>Windows</summary>

- **No reliable native install:** semgrep targets Linux/macOS; native Windows support is limited
- **Replacement:** [ast-grep](../search/ast-grep.md) (native Windows binary: `winget install ast-grep.ast-grep`) with own rules for risky patterns (e.g. `eval`, string-built SQL), plus `rg` for hardcoded secrets; no ready-made security rulesets
- Full rulesets: WSL (then the agent must run inside WSL); `uv tool install semgrep` may work for basic rules

</details>

## Instruction snippet
```md
- Security scan: `semgrep scan --config p/security-audit --metrics=off --json <path>`; report rule id and `file:line`.
```
