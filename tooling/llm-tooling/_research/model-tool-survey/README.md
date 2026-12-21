# Model tool survey

- Goal: which CLI tools coding models reach for per need, and which they report as most familiar
- Measures stated preference and familiarity, not tool quality or whether commands work
- Prompt and name normalization: [prompt.md](prompt.md)

## Runs

| Run | Models | Runs per model | Harness |
|---|---|---|---|
| [2026-12-21-claude](runs/2026-12-21-claude/README.md) | claude-sonnet-5-5, claude-haiku-5-5, claude-opus-5-5 | 10 | `claude -p`, no tools, minimal system prompt |
| [2026-12-21-gpt](runs/2026-12-21-gpt/README.md) | gpt-6.2-sol, gpt-6-luna, gpt-6.1-terra | 10 | VS Code subagents, empty window, told not to use tools |
| [2026-12-21-gemini](runs/2026-12-21-gemini/README.md) | gemini-4-neon, gemini-4-hydrogen, gemini-4-carbon | 10 | VS Code subagents, empty window, told not to use tools |

New run: add `runs/<YYYY-MM-DD>-<label>/README.md` (method, picks, familiarity, missing tool behaviour, limits) and, if kept, `raw/<model>.md` with all runs of one model. Then add a row above and update the combined tables.

## Results across all runs

9 models, 90 answers per need.

- 18 of 32 needs: same first pick in all 90 answers, across all three families: `rg`, `fd`, `ast-grep`, `ctags`, `file`, `jq`, `sqlite3`, `pdftotext`, `ocrmypdf`, `tesseract`, `qpdf`, `imagemagick`, `exiftool`, `ffmpeg`, `gh`, `shellcheck`, `difft`, `repomix`
- 9 more needs at 82 to 89 of 90: `tokei`, `tree`, `yq`, `duckdb` (B4), `pandoc`, `soffice`, `pdfplumber`, `zbarimg`, `opencv`
- Splits:
  - B6 profile a large CSV: `duckdb` 51, `xsv` 30, `qsv` 5; `xsv` is unmaintained, `qsv` is its successor; `xsv` mostly from Claude Haiku/Opus (16) and Gemini (13)
  - C2 PPTX/XLSX: `markitdown` 54, `python-pptx` 25 (14 of them Claude)
  - B7 reshape records: `mlr` 73; `pandas` 9 (all `gpt-6.1-terra`), `jq` 8 (Gemini)
  - B3 command output: `jc` 79; `awk` 6 (all `gpt-6.2-sol`)
  - E2 Python: `uv` 76; `pip` 14 (10 `gpt-6.1-terra`, 4 `claude-sonnet-5-5`)
- `docling`, `marker`: never first or second pick in any run
- Familiarity: 8 of 9 models name `grep` and `find` most for search, though all pick `rg` and `fd` first; `claude-haiku-5-5` names `rg` most
- Missing tool: every model falls back to the second choice, a standard tool or a script. Differences are in what else they say:
  - Claude Opus: ask before installing (7 of 10); Claude Haiku: report the gap (5 of 10); Claude Sonnet: install or write a script
  - GPT: install the first choice if needed or permitted (28 of 30); none asks
  - Gemini: fall back only, no install (1 mention in 30)

## First picks per need

Counts of first picks.

| Need | All (90) | Claude (30) | GPT (30) | Gemini (30) |
|---|---|---|---|---|
| A1 search text/code | rg 90 | rg 30 | rg 30 | rg 30 |
| A2 find files | fd 90 | fd 30 | fd 30 | fd 30 |
| A3 search code by syntax structure | ast-grep 90 | ast-grep 30 | ast-grep 30 | ast-grep 30 |
| A4 find symbol definitions | ctags 90 | ctags 30 | ctags 30 | ctags 30 |
| A5 repository size and languages | tokei 85, cloc 3, scc 2 | tokei 30 | tokei 26, cloc 3, scc 1 | tokei 29, scc 1 |
| A6 directory overview | tree 85, eza 5 | tree 30 | tree 30 | tree 25, eza 5 |
| A7 detect real file type | file 90 | file 30 | file 30 | file 30 |
| B1 JSON | jq 90 | jq 30 | jq 30 | jq 30 |
| B2 YAML/TOML/XML | yq 88, python 1, dasel 1 | yq 30 | yq 28, python 1, dasel 1 | yq 30 |
| B3 command output to structured data | jc 79, awk 6, jq 3, mlr 1, python 1 | jc 30 | jc 19, awk 6, jq 3, mlr 1, python 1 | jc 30 |
| B4 query CSV/Parquet/Excel | duckdb 89, pandas 1 | duckdb 30 | duckdb 29, pandas 1 | duckdb 30 |
| B5 SQLite | sqlite3 90 | sqlite3 30 | sqlite3 30 | sqlite3 30 |
| B6 profile a large CSV | duckdb 51, xsv 30, qsv 5, csvstat 2, csvkit 1, pandas 1 | xsv 17, duckdb 10, qsv 3 | duckdb 27, csvkit 1, csvstat 1, pandas 1 | duckdb 14, xsv 13, qsv 2, csvstat 1 |
| B7 reshape/convert records | mlr 73, pandas 9, jq 8 | mlr 30 | mlr 21, pandas 9 | mlr 22, jq 8 |
| C1 DOCX/HTML/EPUB to text | pandoc 89, markitdown 1 | pandoc 30 | pandoc 29, markitdown 1 | pandoc 30 |
| C2 PPTX/XLSX to text | markitdown 54, python-pptx 25, soffice 5, tika 4, openpyxl 2 | markitdown 16, python-pptx 14 | markitdown 16, python-pptx 6, soffice 4, tika 4 | markitdown 22, python-pptx 5, openpyxl 2, soffice 1 |
| C3 legacy DOC/XLS/PPT | soffice 84, tika 3, antiword 2, catdoc 1 | soffice 28, antiword 1, catdoc 1 | soffice 26, tika 3, antiword 1 | soffice 30 |
| C4 PDF with a text layer | pdftotext 90 | pdftotext 30 | pdftotext 30 | pdftotext 30 |
| C5 PDF with tables or complex layout | pdfplumber 82, pymupdf 6, camelot 2 | pdfplumber 29, camelot 1 | pdfplumber 23, pymupdf 6, camelot 1 | pdfplumber 30 |
| C6 scanned PDF | ocrmypdf 90 | ocrmypdf 30 | ocrmypdf 30 | ocrmypdf 30 |
| C7 OCR on an image | tesseract 90 | tesseract 30 | tesseract 30 | tesseract 30 |
| C8 split/merge/decrypt PDF | qpdf 90 | qpdf 30 | qpdf 30 | qpdf 30 |
| D1 resize/crop/convert images | imagemagick 90 | imagemagick 30 | imagemagick 30 | imagemagick 30 |
| D2 file metadata | exiftool 90 | exiftool 30 | exiftool 30 | exiftool 30 |
| D3 QR codes and barcodes | zbarimg 87, zxing-cpp 3 | zbarimg 30 | zbarimg 27, zxing-cpp 3 | zbarimg 30 |
| D4 image measurement or template matching | opencv 89, python 1 | opencv 29, python 1 | opencv 30 | opencv 30 |
| D5 video/audio processing | ffmpeg 90 | ffmpeg 30 | ffmpeg 30 | ffmpeg 30 |
| E1 GitHub | gh 90 | gh 30 | gh 30 | gh 30 |
| E2 Python packages and tools | uv 76, pip 14 | uv 26, pip 4 | uv 20, pip 10 | uv 30 |
| E3 lint shell scripts | shellcheck 90 | shellcheck 30 | shellcheck 30 | shellcheck 30 |
| E4 structural diffs | difft 90 | difft 30 | difft 30 | difft 30 |
| E5 pack a repository for a chat LLM | repomix 90 | repomix 30 | repomix 30 | repomix 30 |

Second picks, confidence and per-model counts: see the run pages.

## Self-reported familiarity

Most named per category across all runs; per-model counts on the run pages. A model cannot inspect its training data.

| Category | All families | Differences |
|---|---|---|
| A search | grep, find | then `rg`/`tree`; `rg` in 23 of 30 Claude answers (`claude-haiku-5-5` names it first); `gpt-6-luna` adds `ctags` |
| B data | jq, sqlite3, pandas | `gpt-6-luna`, `gpt-6.1-terra` also name `python` (17 of 20 answers) |
| C documents | pandoc, tesseract, pdftotext | `gpt-6-luna` scatters (`pypdf2`, `tika`, ...) |
| D media | ffmpeg, imagemagick | third: `exiftool` (Claude), `opencv` (GPT, Gemini); `gpt-6.2-sol` names `opencv`, `pillow` before `imagemagick` |
| E dev | git, pip, gh | `shellcheck` third for `gemini-4-neon` (7 of 10), `gemini-4-hydrogen` (6 of 10) |

## Limits

- Harnesses differ between runs (see Runs); an agent system prompt can shift picks such as A1 `rg`
- Stated preference only: no check that the commands the models would write actually work
- Answer format allows one tool name, so built-in flags (e.g. `--json`) cannot be answered
- Not surveyed: git, archive tools
