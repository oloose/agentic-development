# sqlite3

- **Purpose:** embedded SQL database, working store
- **Tier:** A
- **Use for:** persistent working data across steps; opening SQLite files from apps/browsers
- **Prefer over:** ad-hoc JSON/CSV scratch files for multi-step state
- **Links:** [docs](https://sqlite.org/cli.html) · [repo (mirror)](https://github.com/sqlite/sqlite)

## Details
- Import first for raw files: `sqlite3 db.sqlite ".mode csv" ".import f.csv t"`
- Inspect: `.tables`, `.schema`, `.mode json` / `-json`
- Many apps store data as SQLite files the agent can read directly (use read-only: `sqlite3 -readonly`)
- Very well known to models

## Setup effort
- **Weight:** light
- **Requires:** preinstalled on macOS, system package elsewhere
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install sqlite3`

</details>

<details><summary>macOS</summary>

- `brew install sqlite`

</details>

<details><summary>Windows</summary>

- `winget install SQLite.SQLite`

</details>

## Instruction snippet
```md
- Open `.sqlite`/`.db` files with `sqlite3 -readonly <db> '.tables'` then `.schema <table>` before querying. Use `-json` output and `LIMIT`.
```
