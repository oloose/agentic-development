# fd

- **Purpose:** find files by name/path
- **Tier:** A (vs. find: B)
- **Use for:** locating files by name, extension, or glob
- **Prefer over:** `find` (verbose syntax, no `.gitignore` handling)

## Details
- Respects `.gitignore`, skips hidden files by default (`-H` to include, `-I` to ignore ignore-rules)
- Simple syntax: `fd <regex>`, `-e <ext>`, `-t f|d`, `-x <cmd>` to run per result
- Newer than `find`, flags known less reliably; `find` remains the fallback

## Install
- `sudo apt install fd-find` (binary is `fdfind`; `ln -s $(which fdfind) ~/.local/bin/fd`)
- `brew install fd`

## Instruction snippet
```md
- Find files with `fd` (`fd -e ts <pattern>`); fall back to `find` if missing.
```
