# tokei

- **Purpose:** repo overview (languages, size)
- **Tier:** A (vs. cloc: B)
- **Use for:** first look at an unknown repo: languages, line counts per language
- **Prefer over:** manual `find | wc -l`

## Details
- `tokei` or `tokei -s lines <dir>`; `-o json` for machine output
- Respects `.gitignore`
- `cloc` (Perl) is the older equivalent, widely known

## Install
- `sudo apt install tokei`
- `brew install tokei`

## Instruction snippet
```md
- Get a repo overview with `tokei` before exploring.
```
