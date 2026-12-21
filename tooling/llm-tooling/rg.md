# ripgrep (`rg`)

- **Purpose:** text/code search
- **Tier:** S (vs. grep: B)
- **Use for:** searching file contents in repos, logs, docs
- **Prefer over:** `grep -r` (ignores `.gitignore`, floods context with `node_modules`/build output)

## Details
- Fast, recursive, respects `.gitignore`, skips binary/hidden files by default
- Claude Code's built-in search is built on it and ships its own binary
- Models know the flags well (`-n`, `-i`, `-l`, `-C`, `-g`, `-t`, `--json`)
- Keep output small: `--max-count`, `-l`, `--max-columns`

## Install
- `sudo apt install ripgrep`
- `brew install ripgrep`

## Instruction snippet
```md
- Search content with `rg` (never `grep -r`). Use `-l` to list files first, `-g '<glob>'`/`-t <type>` to narrow, `--max-count` to cap output.
```
