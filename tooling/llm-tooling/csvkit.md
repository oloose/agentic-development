# csvkit

- **Purpose:** CSV tool suite, Excel to CSV
- **Tier:** C (vs. qsv: A, duckdb: S)
- **Use for:** `in2csv` (Excel/JSON to CSV), `csvlook` (pretty table), `csvstat`
- **Prefer over:** nothing if qsv/DuckDB are available; keep only for `in2csv`

## Details
- `csvcut`, `csvgrep`, `csvsql`, `csvstat`, `csvlook`
- Python, slow on big files, but well documented and familiar to models
- Excel alternative: DuckDB `read_xlsx` (needs extension) or Python `openpyxl`

## Install
- `uv tool install csvkit`
- `sudo apt install csvkit`

## Instruction snippet
```md
- Convert Excel with `in2csv file.xlsx > file.csv`, preview with `csvlook file.csv | head`.
```
