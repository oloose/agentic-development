# jc

- **Purpose:** CLI output to JSON
- **Tier:** B
- **Use for:** parsing output of `ls`, `ps`, `dig`, `df`, `ip` etc. into JSON, then `jq`
- **Prefer over:** parsing columns with `awk`/`cut`

## Details
- `ps aux | jc --ps | jq '.[0]'` or `jc ps aux`
- Value depends on how often the agent parses fixed-format output; skip if awk suffices
- Python-based, many parsers (`jc -h`)

## Install
- `uv tool install jc`
- `brew install jc`
- `sudo apt install jc`

## Instruction snippet
```md
- Parse structured CLI output with `jc <cmd>` piped to `jq` instead of `awk` column parsing.
```
