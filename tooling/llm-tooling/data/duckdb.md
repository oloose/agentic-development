# DuckDB

- **Purpose:** SQL over tabular files (CSV, Parquet, JSON, Excel)
- **Tier:** S
- **Use for:** querying/aggregating/joining data files without loading them into context
- **Prefer over:** reading big files, throwaway Python scripts
- **Links:** [docs](https://duckdb.org/docs/) · [repo](https://github.com/duckdb/duckdb)

## Details
- No import step: `duckdb -c "SELECT country, sum(revenue) FROM 'sales.csv' GROUP BY 1"`
- Globs and mixed formats: `FROM 'logs/*.json'`, joins across CSV/Parquet
- Output formats: `-json`, `-csv`, `-markdown`; add `LIMIT`
- Models write SQL very well; one query replaces pages of output
- Profile quickly: `DESCRIBE SELECT * FROM 'f.csv'`, `SUMMARIZE SELECT * FROM 'f.csv'`
- Convert: `COPY (SELECT * FROM 'f.csv') TO 'f.json' (ARRAY true)`; Excel to CSV: `INSTALL excel; LOAD excel; COPY (SELECT * FROM read_xlsx('f.xlsx')) TO 'f.csv'`
- Reshape: `PIVOT`, `UNPIVOT`; sample: `USING SAMPLE 5`; dedup: `SELECT DISTINCT ON (id) *`
- Covers most tabular needs alone

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** Excel needs the `excel` extension (download)

## Install
<details><summary>Linux</summary>

- Download CLI from duckdb.org (static binary)
- Python only: `uv pip install duckdb`

</details>

<details><summary>macOS</summary>

- `brew install duckdb`
- Python only: `uv pip install duckdb`

</details>

<details><summary>Windows</summary>

- `winget install DuckDB.cli`
- Python only: `uv pip install duckdb`

</details>

## Instruction snippet
```md
- Query CSV/Parquet/JSON with `duckdb -c "<SQL>"` directly on the file. Start with `SUMMARIZE` / `LIMIT 5`; never cat large data files.
```
