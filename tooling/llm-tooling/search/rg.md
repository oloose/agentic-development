# ripgrep (`rg`)

- **Purpose:** text/code search
- **Tier:** S
- **Use for:** searching file contents in repos, logs, docs
- **Prefer over:** `grep -r` (ignores `.gitignore`, floods context with `node_modules`/build output)
- **Links:** [docs](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) · [repo](https://github.com/BurntSushi/ripgrep)

## Details
- Fast, recursive, respects `.gitignore`, skips binary/hidden files by default
- Built-in search: Claude Code uses ripgrep (Grep tool) on native Windows, embedded `ugrep`/`bfs` via Bash on macOS, Linux and WSL; Copilot CLI bundles ripgrep
- Models know the flags well (`-n`, `-i`, `-l`, `-C`, `-g`, `-t`, `--json`)
- Keep output small: `-l`, `--max-columns`, `| head`; `--max-count` limits matches per file, not in total

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install ripgrep`

</details>

<details><summary>macOS</summary>

- `brew install ripgrep`

</details>

<details><summary>Windows</summary>

- `winget install BurntSushi.ripgrep.MSVC`

</details>

## Instruction snippet
```md
- Search content with `rg` (never `grep -r`). Use `-l` to list files first, `-g '<glob>'`/`-t <type>` to narrow, `| head -n 50` to cap output (`--max-count` is per file).
```
