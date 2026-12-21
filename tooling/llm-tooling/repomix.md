# repomix

- **Purpose:** pack a repo into one context file
- **Tier:** B (alternative: gitingest)
- **Use for:** handing a whole (small/medium) repo to a chat LLM without file access
- **Prefer over:** nothing for agents with file tools: they should search (`rg`) instead

## Details
- `npx repomix`, `--style markdown`, `--include 'src/**'`, `--compress`
- Output can be huge: check size first
- Useful for web chat UIs, not for agentic workflows

## Install
- `npx repomix`
- `npm i -g repomix`

## Instruction snippet
```md
- Do not pack the whole repo into context; search with `rg` and read only relevant files.
```
