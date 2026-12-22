# fd

- **Purpose:** find files by name/path
- **Tier:** A
- **Use for:** locating files by name, extension, or glob
- **Prefer over:** `find` (verbose syntax, no `.gitignore` handling)
- **Links:** [repo and docs](https://github.com/sharkdp/fd)

## Details
- Respects `.gitignore`, skips hidden files by default (`-H` to include, `-I` to ignore ignore-rules)
- Simple syntax: `fd <regex>`, `-e <ext>`, `-t f|d`, `-x <cmd>` to run per result
- Directory overview: `fd -t d -d 2` (depth limit keeps output small)
- Newer than `find`, flags known less reliably; `find` remains the fallback

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** Debian/Ubuntu names it `fdfind`: add a symlink

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install fd-find` (binary is `fdfind`; `ln -s $(which fdfind) ~/.local/bin/fd`)

</details>

<details><summary>macOS</summary>

- `brew install fd`

</details>

<details><summary>Windows</summary>

- `winget install sharkdp.fd`

</details>

## Instruction snippet
```md
- Find files with `fd` (`fd -e ts <pattern>`), list directories with `fd -t d -d 2`; fall back to `find` if missing.
```
