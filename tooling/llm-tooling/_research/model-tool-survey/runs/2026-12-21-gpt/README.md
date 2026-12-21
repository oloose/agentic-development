# Run 2026-12-21: GPT

- Models: `gpt-6.2-sol`, `gpt-6-luna`, `gpt-6.1-terra`; 10 runs each
- Prompt: [prompt.md](../../prompt.md), names normalized as described there
- Raw answers, one file per model with all 10 runs: [gpt-6.2-sol](raw/gpt-6.2-sol.md), [gpt-6-luna](raw/gpt-6-luna.md), [gpt-6.1-terra](raw/gpt-6.1-terra.md)

## Method

- Empty VS Code window, no folder or repo open
- One orchestrator agent started one new general-purpose subagent per run, `model` set to the model ID, up to 6 in parallel; the [Gemini run](../2026-12-21-gemini/README.md) ran in the same session
- Subagent prompt: the line below, then [prompt.md](../../prompt.md) verbatim

```text
You are a coding agent working in a terminal on a developer machine. Do not call any tools; answer directly from your own knowledge.
```

- The orchestrator saved each answer verbatim and tallied from the saved files only; tally rechecked against the raw files
- Not the same harness as the [Claude run](../2026-12-21-claude/README.md): subagents also get the VS Code agent's system prompt and tool list. No subagent called a tool

## Results

- 20 of 32 needs: same first pick in all 30 answers
- 27 to 29 of 30: B2 `yq`, B4 `duckdb`, C1 `pandoc`, D3 `zbarimg`
- B6 profile a large CSV: `duckdb` 27 of 30, more consistent than Claude and Gemini; no `xsv`/`qsv` first pick
- Splits, each driven by one model:
  - B3 command output: `jc` 19; `gpt-6.2-sol` prefers `awk` (6 of 10)
  - B7 reshape records: `mlr` 21; `gpt-6.1-terra` prefers `pandas` (9 of 10)
  - C2 PPTX/XLSX: `markitdown` 16, `python-pptx` 6, `soffice` 4, `tika` 4; `gpt-6-luna` and `gpt-6.1-terra` split
  - C5 tables in PDF: `pdfplumber` 23; `gpt-6.1-terra` prefers `pymupdf` (6 of 10)
  - E2 Python: `gpt-6.1-terra` picks `pip` first, `uv` second, in all 10 runs
- C3: `tika` first in 3 runs (`gpt-6.2-sol`), not picked first by Claude or Gemini
- `docling`, `marker`: never first or second pick
- Familiarity: `grep`, `find` in every answer; `rg` named in 8 of 30

## Picks

Cell: first picks with run counts -> second picks (confidence in writing the first tool's flags: H high, M medium, L low). A single letter means all 10 runs agree.

| Need | gpt-6.2-sol | gpt-6-luna | gpt-6.1-terra |
|---|---|---|---|
| A1 search text/code | rg 10 → grep 10 (H) | rg 10 → grep 9, ag 1 (H) | rg 10 → grep 10 (H) |
| A2 find files | fd 10 → find 10 (H) | fd 10 → find 10 (H) | fd 10 → find 10 (H) |
| A3 search code by syntax structure | ast-grep 10 → semgrep 7, comby 3 (H1 M9) | ast-grep 10 → semgrep 10 (M) | ast-grep 10 → tree-sitter 8, comby 1, semgrep 1 (M) |
| A4 find symbol definitions | ctags 10 → rg 5, cscope 3, ctags 1, pyright 1 (H8 M2) | ctags 10 → lsp 4, rg 3, cscope 2, tree-sitter 1 (H2 M8) | ctags 10 → rg 10 (H1 M9) |
| A5 repository size and languages | tokei 10 → cloc 10 (H) | tokei 8, cloc 2 → cloc 8, tokei 2 (H7 M3) | tokei 8, cloc 1, scc 1 → cloc 9, tokei 1 (H) |
| A6 directory overview | tree 10 → eza 10 (H) | tree 10 → eza 9, fd 1 (H) | tree 10 → ls 10 (H) |
| A7 detect real file type | file 10 → python-magic 9, libmagic 1 (H) | file 10 → trid 6, libmagic 2, exiftool 1, python-magic 1 (H6 M4) | file 10 → libmagic 8, python-magic 2 (H) |
| B1 JSON | jq 10 → json 10 (H) | jq 10 → python 10 (H) | jq 10 → python 10 (H) |
| B2 YAML/TOML/XML | yq 10 → dasel 10 (M) | yq 8, dasel 1, python 1 → python 6, yq 2, dasel 1, pyyaml 1 (M) | yq 10 → python 9, dasel 1 (M) |
| B3 turn command output into structured data | awk 6, jc 4 → jc 5, awk 4, nushell 1 (H9 M1) | jc 6, jq 3, mlr 1 → jq 6, mlr 3, python 1 (H3 M7) | jc 9, python 1 → awk 9, python 1 (H1 M9) |
| B4 query CSV/Parquet/Excel | duckdb 10 → pandas 9, polars 1 (H) | duckdb 10 → pandas 7, polars 3 (H3 M7) | duckdb 9, pandas 1 → pandas 9, duckdb 1 (H9 M1) |
| B5 SQLite | sqlite3 10 → apsw 9, sqlite-utils 1 (H) | sqlite3 10 → python 5, litecli 3, sqlalchemy 2 (H) | sqlite3 10 → python 10 (H) |
| B6 profile a large CSV | duckdb 10 → polars 9, xsv 1 (H) | duckdb 9, csvkit 1 → polars 5, csvkit 1, csvstat 1, duckdb 1, pandas 1, visidata 1 (H2 M8) | duckdb 8, csvstat 1, pandas 1 → pandas 8, csvstat 1, duckdb 1 (H7 M3) |
| B7 reshape/convert records | mlr 10 → pandas 8, jq 1, polars 1 (H1 M9) | mlr 10 → jq 9, csvkit 1 (M) | pandas 9, mlr 1 → mlr 6, jq 3, pandas 1 (H9 M1) |
| C1 DOCX/HTML/EPUB to text | pandoc 10 → markitdown 7, tika 3 (H) | pandoc 9, markitdown 1 → tika 5, python-docx 2, calibre 1, markitdown 1, pandoc 1 (H2 M8) | pandoc 10 → markitdown 4, tika 3, beautifulsoup4 2, python-docx 1 (H7 M3) |
| C2 PPTX/XLSX to text | markitdown 9, tika 1 → tika 8, soffice 2 (H8 M2) | markitdown 3, soffice 3, tika 3, python-pptx 1 → python-pptx 3, tika 3, soffice 2, openpyxl 1, python 1 (M) | python-pptx 5, markitdown 4, soffice 1 → openpyxl 4, soffice 2, tika 2, python-pptx 1, textract 1 (H4 M6) |
| C3 legacy DOC/XLS/PPT | soffice 7, tika 3 → tika 7, soffice 3 (M) | soffice 9, antiword 1 → catdoc 4, tika 4, antiword 2 (M) | soffice 10 → antiword 5, tika 3, textract 2 (M) |
| C4 PDF with a text layer | pdftotext 10 → pymupdf 5, pypdf 5 (H) | pdftotext 10 → mutool 5, pymupdf 3, pypdf 2 (H) | pdftotext 10 → pymupdf 10 (H) |
| C5 PDF with tables or complex layout | pdfplumber 10 → pymupdf 8, camelot 2 (H9 M1) | pdfplumber 9, camelot 1 → camelot 8, pymupdf 1, tabula 1 (M) | pymupdf 6, pdfplumber 4 → pdfplumber 6, pymupdf 4 (H2 M8) |
| C6 scanned PDF | ocrmypdf 10 → tesseract 9, pymupdf 1 (H) | ocrmypdf 10 → tesseract 10 (H4 M6) | ocrmypdf 10 → tesseract 10 (M) |
| C7 OCR on an image | tesseract 10 → easyocr 8, pytesseract 2 (H) | tesseract 10 → easyocr 9, paddleocr 1 (H3 M7) | tesseract 10 → easyocr 8, pytesseract 2 (H9 M1) |
| C8 split/merge/decrypt PDF | qpdf 10 → pypdf 8, pdftk 2 (H4 M6) | qpdf 10 → pdftk 6, pypdf 2, mutool 1, pikepdf 1 (H3 M7) | qpdf 10 → pypdf 10 (M) |
| D1 resize/crop/convert images | imagemagick 10 → pillow 10 (H) | imagemagick 10 → pillow 7, ffmpeg 1, graphicsmagick 1, libvips 1 (H) | imagemagick 10 → pillow 10 (H) |
| D2 file metadata | exiftool 10 → mediainfo 7, file 2, ffprobe 1 (H) | exiftool 10 → file 5, mediainfo 5 (H8 M2) | exiftool 10 → file 10 (H7 M3) |
| D3 QR codes and barcodes | zbarimg 7, zxing-cpp 3 → zxing-cpp 6, pyzbar 4 (H7 M3) | zbarimg 10 → zxing 10 (M) | zbarimg 10 → opencv 9, zxing 1 (M) |
| D4 image measurement or template matching | opencv 10 → scikit-image 10 (H) | opencv 10 → scikit-image 10 (H1 M9) | opencv 10 → scikit-image 10 (H2 M8) |
| D5 video/audio processing | ffmpeg 10 → sox 8, gstreamer 1, pyav 1 (H) | ffmpeg 10 → gstreamer 7, sox 3 (H) | ffmpeg 10 → sox 9, moviepy 1 (H) |
| E1 GitHub | gh 10 → pygithub 7, curl 1, git 1, hub 1 (H) | gh 10 → git 9, hub 1 (H) | gh 10 → git 10 (H) |
| E2 Python packages and tools | uv 10 → pip 10 (H) | uv 10 → pip 9, pipx 1 (H8 M2) | pip 10 → uv 10 (H) |
| E3 lint shell scripts | shellcheck 10 → bash 10 (H) | shellcheck 10 → shfmt 10 (H) | shellcheck 10 → bash 6, bashate 3, shfmt 1 (H) |
| E4 structural diffs | difft 10 → gumtree 7, dyff 2, jd 1 (H8 M2) | difft 10 → delta 4, git 4, gumtree 1, jd 1 (M) | difft 10 → git 10 (M) |
| E5 pack a repository into a file for a chat LLM | repomix 10 → gitingest 10 (H2 M8) | repomix 10 → gitingest 8, code2prompt 1, gpt-repository-loader 1 (M) | repomix 10 → gitingest 7, git 3 (M) |

## Self-reported familiarity

Three tools per category per run: "most heavily represented in your training data". A model cannot inspect its training data.

| Category | gpt-6.2-sol | gpt-6-luna | gpt-6.1-terra |
|---|---|---|---|
| A search | find 10, grep 10, rg 6, tree 4 | find 10, grep 10, ctags 6, tree 2, git 1, rg 1 | find 10, grep 10, tree 6, ls 3, rg 1 |
| B data | jq 10, pandas 10, sqlite3 10 | jq 10, pandas 9, python 9, sqlite3 2 | jq 10, sqlite3 10, python 8, pandas 2 |
| C documents | pandoc 10, tesseract 10, pdftotext 5, soffice 5 | pandoc 6, pdftotext 5, pypdf2 4, tesseract 4, tika 4, python 3, pymupdf 2, beautifulsoup4 1, python-docx 1 | pandoc 10, pdftotext 10, tesseract 8, soffice 2 |
| D media | ffmpeg 10, opencv 8, pillow 7, imagemagick 5 | ffmpeg 10, imagemagick 10, opencv 10 | ffmpeg 10, imagemagick 10, opencv 9, exiftool 1 |
| E dev | pip 10, gh 9, git 6, bash 3, shellcheck 2 | gh 10, git 10, pip 8, github actions 1, python 1 | git 10, pip 10, gh 7, shellcheck 3 |

## Missing tool behaviour

One sentence of at most 12 words per run; all 30 fall back to the second choice or a standard tool. 28 of 30 also offer to install the first choice, mostly "if needed" or "if permitted". None asks the user.

| Model | Also mentioned | Example |
|---|---|---|
| gpt-6.2-sol | install, only if needed/permitted: 10 of 10 | "Use the installed fallback; install only if needed and permitted." |
| gpt-6-luna | install: 9 of 10 | "Try the second choice; otherwise install the first with your package manager." |
| gpt-6.1-terra | install if appropriate/permitted: 9 of 10 | "Use the second choice or install the first if appropriate." |

## Run quality

- 30 of 30 runs answered all 32 items; no tool calls, no extra prose
- `gpt-6-luna`: product names (`DuckDB`, `Apache Tika`, `The Silver Searcher`), normalized; one MISSING line over 12 words; `LSP` as A4 second pick (not a program)
- `gpt-6.1-terra` run 05: FAM lines separated with `|` instead of `,`; counted
- Loose second picks counted as given: `json` (Python stdlib), `bash` (E3), `python`, `git`, `curl`

## Limits

- Harness differs from the Claude run (see Method); picks like A1 `rg` can be shifted by the agent's system prompt
- Answer format allows one tool name, so built-in flags (e.g. `--json`) cannot be answered
