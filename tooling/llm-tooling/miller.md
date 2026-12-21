# Miller (`mlr`)

- **Purpose:** reshape/convert CSV, TSV, JSON by field name
- **Tier:** B
- **Use for:** format conversion and field-based transforms in a pipeline
- **Prefer over:** `awk`/`cut` on headered data

## Details
- `mlr --icsv --ojson filter '$age > 30' then sort -f name data.csv`
- Best for reshaping/converting, not analysis (use DuckDB)
- Redundant if DuckDB is installed, except for streaming/format juggling

## Install
- `sudo apt install miller`
- `brew install miller`

## Instruction snippet
```md
- Convert/reshape CSV/TSV/JSON with `mlr --icsv --ojson ...` when field-aware streaming is needed.
```
