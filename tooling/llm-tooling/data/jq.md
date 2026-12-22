# jq

- **Purpose:** JSON querying/transforming
- **Tier:** S
- **Use for:** extracting fields from JSON files, API responses, tool output
- **Prefer over:** reading large JSON into context, ad-hoc Python
- **Links:** [docs](https://jqlang.org/manual/) · [repo](https://github.com/jqlang/jq)

## Details
- Among the best-known tools: models write correct filters reliably
- Typical: `jq '.items[] | {id, name}' f.json`, `jq -r '.a.b'`, `jq 'length'`, `jq -c` for JSON lines
- Use native JSON output where a CLI has it: `ip -j addr | jq ...`, `gh ... --json`
- For YAML/TOML/XML use `yq`

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install jq`

</details>

<details><summary>macOS</summary>

- `brew install jq`

</details>

<details><summary>Windows</summary>

- `winget install jqlang.jq`

</details>

## Instruction snippet
```md
- Query JSON with `jq`; never print whole large JSON files. Use `jq 'keys'` / `jq 'length'` first, then extract only needed fields.
```
