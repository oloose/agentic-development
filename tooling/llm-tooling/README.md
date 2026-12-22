# LLM Tooling

CLI tools to install so an agent works efficiently with files, search, data, documents and images.

- **[Essentials](essentials.md): what everyone working with a coding agent should install**
- **[Overview](overview.md): quick reference of the best tool per need, by tier**

> **Note:** tiers are editorial judgement: usefulness, setup effort, license and model familiarity (surveyed for Claude, GPT and Gemini). They are not measured quality; a quality test is open.

## Research questions

Topic: tooling that optimizes how an AI agent works with files, filesystem, file types, search and lookups.

Starting point: LLMs are trained on tools like `grep`; support for tools like `jq` depends on OS and setup; `markitdown` extracts text from the most common file types.

- Which other tools are very helpful to have installed so an LLM can get things done?
- Which tools are LLMs most trained on to optimize their workflow?
- What does an LLM do if it looks for a tool like `rg` and it is not installed?
- Which tool is an LLM most trained on, and which would it prefer, for document extraction?

Survey of Claude, GPT and Gemini models: [model-tool-survey](_research/model-tool-survey/README.md)

## Categories

| Folder | Content |
|---|---|
| [search/](search/) | Text/code search, file lookup, code rewrites, file types, archives |
| [data/](data/) | JSON, YAML, CSV, Parquet, SQL |
| [documents/](documents/) | Office, PDF, OCR, web pages |
| [media/](media/) | Images, audio, video |
| [dev/](dev/) | GitHub, Python, linting, security scans |

- Each tool file: tier and use at top, details, install, instruction snippet
- Tiers: **S** very recommended, **A** recommended, **B** situational, **C** niche/fallback, **D**/**E** avoid; ranked per need
- Familiarity: models know old tools (grep, jq, pandoc, tesseract, ImageMagick) best; newer ones (ast-grep, docling, markitdown) need `--help` or a usage snippet
- Install commands: collapsible Linux (Debian/Ubuntu `apt`), macOS (`brew`) and Windows (`winget`, IDs verified) boxes
- Windows: install tools where the agent runs. Native agent: native packages (winget, Scoop); agent inside WSL: `apt`. Tools installed in WSL are not on the PATH of a native agent

## Agent behaviour when a tool is missing

- POSIX shells return exit code 127 (`command not found`), PowerShell raises `CommandNotFoundException`: agent falls back (`grep -r`, `find`, Python), tries to install, or checks `command -v` first
- Fallbacks can be clumsy (`grep -r` ignores `.gitignore`)
- Prevent guessing/installs: list installed tools and an install policy in the instruction file

```md
- Available: rg, fd, jq, duckdb, pandoc. Do not install packages without asking. If a tool is missing, fall back and say so.
```

## General rules

- Non-interactive tools with JSON output (no `fzf`, `less`, `htop`)
- Cap output: `head`, `LIMIT`, `fd -d` (depth), `rg --max-count` (per file, not total)
- Reproducible setup: Brewfile, devcontainer or Nix flake
- Explicit permission rules for `apt`/`brew`
