# difftastic (`difft`)

- **Purpose:** structural diffs
- **Tier:** C
- **Use for:** reviewing refactors where line diffs are noisy
- **Prefer over:** `git diff` only for formatting-heavy changes

## Details
- `difft old new`, `GIT_EXTERNAL_DIFF=difft git diff`
- Output designed for humans (side by side), larger and less parseable than unified diff: default to `git diff`

## Install
- `brew install difftastic`
- `cargo install difftastic`

## Instruction snippet
```md
- Use `git diff` by default; `GIT_EXTERNAL_DIFF=difft git diff` only for noisy refactor diffs.
```
