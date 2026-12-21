# ast-grep (`sg` / `ast-grep`)

- **Purpose:** structural code search and rewrite
- **Tier:** A
- **Use for:** syntax-aware refactors, finding code patterns regex can't express reliably
- **Prefer over:** regex `sed`/`rg` for multi-line or nested code patterns

## Details
- Patterns are code with metavariables: `ast-grep -p 'console.log($A)' -l ts`
- Rewrite: `ast-grep -p '$A && $A()' -r '$A?.()' -l ts -U`
- Tree-sitter based, many languages
- Newer tool: models guess flags unreliably, so run `ast-grep --help` first
- `sg` conflicts with a Linux `sg` (shadow-utils) command; use `ast-grep`

## Install
- `npm i -g @ast-grep/cli`
- `brew install ast-grep`
- `cargo install ast-grep --locked`

## Instruction snippet
```md
- For syntax-aware search/refactor use `ast-grep -p '<pattern>' -l <lang>` (add `-r '<rewrite>' -U` to apply). Prefer it over regex for code structure. Run `ast-grep --help` if unsure.
```
