# LLM Tooling

CLI tools to install so an agent works efficiently with files, search, data, documents and images.

- Tier: **S** very recommended, **A** recommended, **B** situational, **C** niche/fallback, **D**/**E** avoid. Ranked within each purpose.
- Familiarity: models know old tools (grep, jq, pandoc, tesseract, ImageMagick) best. Newer ones (qsv, ast-grep, docling, markitdown) need `--help` or a usage snippet.
- Install commands: Debian/Ubuntu (`apt`) and macOS (`brew`). Windows: use WSL.
- Each tool file: tier and use at top, details, install, instruction snippet.

## Tiers by purpose

| Purpose | S | A | B | C |
|---|---|---|---|---|
| Text/code search | [rg](rg.md) | | | |
| Find files | | [fd](fd.md) | | |
| Structural code search | | [ast-grep](ast-grep.md) | | |
| Symbols | | | [ctags](ctags.md) | |
| Repo overview | | [tokei](tokei.md) | [tree](tree.md) | |
| JSON / YAML / CLI output | [jq](jq.md) | [yq](yq.md) | [jc](jc.md) | |
| Tabular data | [duckdb](duckdb.md) | [sqlite3](sqlite3.md), [qsv](qsv.md) | [miller](miller.md) | [csvkit](csvkit.md) |
| File type | [file](file.md) | | | |
| Office/HTML/EPUB to text | [pandoc](pandoc.md) | [libreoffice](libreoffice.md) | [markitdown](markitdown.md) | |
| PDF text (simple) | [poppler](poppler.md) | | [qpdf](qpdf.md) (structure ops) | |
| PDF text (complex layout) | | [docling](docling.md) | | [marker](marker.md) |
| OCR | [tesseract](tesseract.md) | [ocrmypdf](ocrmypdf.md) | | |
| Images | [imagemagick](imagemagick.md) | [exiftool](exiftool.md) | [zbar](zbar.md), [opencv](opencv.md) | [libvips](libvips.md) |
| Video/audio | [ffmpeg](ffmpeg.md) | | | |
| Dev workflow | [gh](gh.md) | [uv](uv.md), [shellcheck](shellcheck.md) | [repomix](repomix.md) | [difftastic](difftastic.md) |

## Document extraction flow

```mermaid
flowchart TD
  A[Unknown file] --> B[file]
  B -->|DOCX/HTML/EPUB| C[pandoc -t gfm]
  B -->|DOC/PPT/XLS/RTF| D[soffice --convert-to] --> C
  B -->|PPTX/XLSX/mixed| M[markitdown]
  B -->|PDF| E[pdftotext -layout]
  E -->|no text: scanned| F[ocrmypdf] --> E
  E -->|tables/columns garbled| G[docling]
  G -->|still bad| H[marker]
  B -->|image| I[view directly / tesseract]
  B -->|CSV/JSON/Parquet| J[duckdb]
```

## Agent behaviour when a tool is missing

- Exit code 127 (`command not found`): agent falls back (`grep -r`, `find`, Python), tries to install, or checks `command -v` first
- Fallbacks can be clumsy (`grep -r` ignores `.gitignore`)
- Prevent guessing/installs: list installed tools and an install policy in the instruction file

```md
- Available: rg, fd, jq, duckdb, pandoc. Do not install packages without asking. If a tool is missing, fall back and say so.
```

## General rules

- Non-interactive tools with JSON output (no `fzf`, `less`, `htop`)
- Cap output: `--max-count`, `LIMIT`, `-L`, `head`
- Reproducible setup: Brewfile, devcontainer or Nix flake
- Explicit permission rules for `apt`/`brew`
