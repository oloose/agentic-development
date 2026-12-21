# universal-ctags

- **Purpose:** symbol index (definitions)
- **Tier:** B
- **Use for:** jumping to function/class definitions without reading whole files
- **Prefer over:** reading files to locate a definition

## Details
- `ctags -R --fields=+n -f tags .` builds an index; `rg '^name\s' tags` looks up
- `ctags -x --kinds-<lang>=f file` lists symbols of one file
- Often `rg 'def name|function name'` is enough; use ctags for large repos
- tree-sitter CLI is an alternative for parsing, with less agent-friendly output

## Install
- `sudo apt install universal-ctags`
- `brew install universal-ctags`

## Instruction snippet
```md
- For symbol lookup in large repos: `ctags -R -f /tmp/tags .` then `rg '^<symbol>\b' /tmp/tags`.
```
