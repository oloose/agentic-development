# ast-grep

- **Purpose:** syntax-aware code rewrites
- **Tier:** C
- **Use for:** the same structural change across many files
- **Prefer over:** regex `sed` for multi-line or nested code patterns; not over `rg` for search
- **Links:** [docs](https://ast-grep.github.io/) · [repo](https://github.com/ast-grep/ast-grep)

## Details
- Patterns are code with metavariables: `ast-grep -p 'console.log($A)' -l ts`
- Rewrite: `ast-grep -p '$A && $A()' -r '$A?.()' -l ts` shows the diff, `-U` applies it
- Tree-sitter based, many languages
- Newer tool: models guess flags unreliably, so run `ast-grep --help` first
- Call it as `ast-grep`: the `sg` alias is deprecated and conflicts with a Linux `sg` (shadow-utils) command

## Getting the most out of it
- Search: use `rg`; ast-grep gave no better answers in the evaluation and missed matches silently
- Store recurring rules in a repo-specific skill, so agents don't regenerate them: `.claude/skills/ast-grep/` with `SKILL.md`, `sgconfig.yml`, `rules/`, `rule-tests/`
- Test rules with `ast-grep test` (wrong pattern shapes miss silently); cross-check match counts with `rg -c`
- Run the same rules in CI with `ast-grep scan`
- Evaluation (search only; rewrites and stored rules in CI not tested): [ast-grep-evaluation.md](../_research/ast-grep-evaluation.md)

## Setup effort
- **Weight:** light
- **Requires:** single binary (npm install needs Node.js)
- **Extra setup:** high for recurring checks: write and test rules, add a skill

## Install
<details><summary>Linux</summary>

- `npm i -g @ast-grep/cli`
- `cargo install ast-grep --locked`

</details>

<details><summary>macOS</summary>

- `brew install ast-grep`
- `npm i -g @ast-grep/cli`

</details>

<details><summary>Windows</summary>

- `winget install ast-grep.ast-grep`
- `npm i -g @ast-grep/cli`

</details>

## Instruction snippet
```md
- Same structural change across many files: `ast-grep -p '<pattern>' -r '<rewrite>' -l <lang>`, check the diff and compare the match count with `rg -c`, then add `-U` to apply. Search with `rg`. Run `ast-grep --help` if unsure.
```
