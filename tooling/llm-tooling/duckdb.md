# DuckDB

- **Purpose:** SQL over tabular files (CSV, Parquet, JSON, Excel)
- **Tier:** S (vs. sqlite3: A, qsv: A, miller: B, csvkit: C)
- **Use for:** querying/aggregating/joining data files without loading them into context
- **Prefer over:** reading big files, throwaway Python scripts

## Details
- No import step: `duckdb -c "SELECT country, sum(revenue) FROM 'sales.csv' GROUP BY 1"`
- Globs and mixed formats: `FROM 'logs/*.json'`, joins across CSV/Parquet
- Output formats: `-json`, `-csv`, `-markdown`; add `LIMIT`
- Models write SQL very well; one query replaces pages of output
- Profile quickly: `DESCRIBE SELECT * FROM 'f.csv'`, `SUMMARIZE SELECT * FROM 'f.csv'`
- Covers most tabular needs alone

## Install
- `brew install duckdb`
- Download CLI from duckdb.org (static binary)
- Python only: `uv pip install duckdb`

## Instruction snippet
```md
- Query CSV/Parquet/JSON with `duckdb -c "<SQL>"` directly on the file. Start with `SUMMARIZE` / `LIMIT 5`; never cat large data files.
```
