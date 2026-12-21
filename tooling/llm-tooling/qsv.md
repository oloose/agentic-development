# qsv

- **Purpose:** fast CSV profiling and manipulation
- **Tier:** A (vs. csvkit: C)
- **Use for:** first look at an unknown or very large CSV
- **Prefer over:** `head` + guessing; csvkit on large files (much faster)

## Details
- `qsv stats --everything f.csv`: types, min/max, nulls, cardinality
- `qsv frequency`, `qsv search`, `qsv sample`, `qsv dedup`, `qsv sort`, `qsv select`
- Rust, gigabyte-scale; successor to xsv
- Newer: models guess flags unreliably, run `qsv <cmd> --help` first
- Complements DuckDB (profile with qsv, analyze with DuckDB)

## Install
- `brew install qsv`
- `cargo install qsv --locked`
- Prebuilt binaries: github.com/dathere/qsv/releases

## Instruction snippet
```md
- Profile unknown CSVs with `qsv stats --everything <file>` and `qsv headers`; check `qsv <cmd> --help` for flags.
```
