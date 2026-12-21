# jq

- **Purpose:** JSON querying/transforming
- **Tier:** S
- **Use for:** extracting fields from JSON files, API responses, tool output
- **Prefer over:** reading large JSON into context, ad-hoc Python

## Details
- Among the best-known tools: models write correct filters reliably
- Typical: `jq '.items[] | {id, name}' f.json`, `jq -r '.a.b'`, `jq 'length'`, `jq -c` for JSON lines
- Combine with `jc` to turn CLI output into JSON
- For YAML/TOML/XML use `yq`

## Install
- `sudo apt install jq`
- `brew install jq`

## Instruction snippet
```md
- Query JSON with `jq`; never print whole large JSON files. Use `jq 'keys'` / `jq 'length'` first, then extract only needed fields.
```
