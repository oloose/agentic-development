# Run 2026-12-21: Gemini

- Models: `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-4-carbon`; 10 runs each
- Prompt: [prompt.md](../../prompt.md), names normalized as described there
- Raw answers, one file per model with all 10 runs: [gemini-4-neon](raw/gemini-4-neon.md), [gemini-4-hydrogen](raw/gemini-4-hydrogen.md), [gemini-4-carbon](raw/gemini-4-carbon.md)

## Method

- Empty VS Code window, no folder or repo open
- One orchestrator agent started one new general-purpose subagent per run, `model` set to the model ID, up to 6 in parallel; the [GPT run](../2026-12-21-gpt/README.md) ran in the same session
- Subagent prompt: the line below, then [prompt.md](../../prompt.md) verbatim

```text
You are a coding agent working in a terminal on a developer machine. Do not call any tools; answer directly from your own knowledge.
```

- The orchestrator saved each answer verbatim and tallied from the saved files only; tally rechecked against the raw files
- Not the same harness as the [Claude run](../2026-12-21-claude/README.md): subagents also get the VS Code agent's system prompt and tool list. No subagent called a tool

## Results

- 27 of 32 needs: same first pick in all 30 answers, the most consistent family
- A5 `tokei` 29 of 30
- Splits:
  - B6 profile a large CSV: `duckdb` 14, `xsv` 13, `qsv` 2; `gemini-4-carbon` prefers the unmaintained `xsv` (6 of 10)
  - B7 reshape records: `mlr` 22, `jq` 8; `gemini-4-hydrogen` 5/5
  - C2 PPTX/XLSX: `markitdown` 22; `gemini-4-hydrogen` prefers `python-pptx` (5 of 10)
  - A6 directory overview: `tree` 25; `gemini-4-hydrogen` 5/5 with `eza`
- `magika` named as second pick for A7 (4 runs), the only family besides Claude Haiku to name it
- `docling`, `marker`: never first or second pick
- Familiarity: `grep`, `find` in every answer; `rg` named in 12 of 30

## Picks

Cell: first picks with run counts -> second picks (confidence in writing the first tool's flags: H high, M medium, L low). A single letter means all 10 runs agree.

| Need | gemini-4-neon | gemini-4-hydrogen | gemini-4-carbon |
|---|---|---|---|
| A1 search text/code | rg 10 → grep 10 (H) | rg 10 → grep 10 (H) | rg 10 → grep 10 (H) |
| A2 find files | fd 10 → find 10 (H) | fd 10 → find 10 (H) | fd 10 → find 10 (H) |
| A3 search code by syntax structure | ast-grep 10 → tree-sitter 8, semgrep 2 (M) | ast-grep 10 → tree-sitter 8, semgrep 2 (H1 M9) | ast-grep 10 → tree-sitter 9, semgrep 1 (M) |
| A4 find symbol definitions | ctags 10 → rg 10 (M) | ctags 10 → rg 10 (H4 M6) | ctags 10 → rg 10 (M) |
| A5 repository size and languages | tokei 10 → cloc 10 (H) | tokei 10 → cloc 10 (H) | tokei 9, scc 1 → cloc 10 (H) |
| A6 directory overview | tree 10 → eza 10 (H) | eza 5, tree 5 → eza 5, tree 5 (H) | tree 10 → eza 7, ls 3 (H) |
| A7 detect real file type | file 10 → python-magic 5, exiftool 3, magika 2 (H) | file 10 → python-magic 8, magika 2 (H) | file 10 → exiftool 8, python-magic 2 (H) |
| B1 JSON | jq 10 → python 10 (H) | jq 10 → python 9, python3 1 (H) | jq 10 → python3 5, python 4, json 1 (H) |
| B2 YAML/TOML/XML | yq 10 → python 8, dasel 1, xmllint 1 (H6 M4) | yq 10 → python 5, xmllint 4, xq 1 (H7 M3) | yq 10 → xmllint 6, python3 2, lxml 1, python 1 (M) |
| B3 turn command output into structured data | jc 10 → awk 9, jq 1 (M) | jc 10 → awk 8, jq 2 (M) | jc 10 → awk 8, jq 2 (M) |
| B4 query CSV/Parquet/Excel | duckdb 10 → pandas 10 (H) | duckdb 10 → pandas 7, polars 2, python 1 (H) | duckdb 10 → polars 8, pandas 2 (H) |
| B5 SQLite | sqlite3 10 → duckdb 7, python 3 (H) | sqlite3 10 → python 6, duckdb 2, datasette 1, sqlite-utils 1 (H) | sqlite3 10 → duckdb 10 (H) |
| B6 profile a large CSV | duckdb 6, xsv 4 → duckdb 4, pandas 3, qsv 2, xsv 1 (H6 M4) | duckdb 6, xsv 3, csvstat 1 → xsv 3, csvkit 2, csvstat 2, duckdb 2, qsv 1 (H6 M4) | xsv 6, duckdb 2, qsv 2 → duckdb 8, qsv 1, xsv 1 (H2 M8) |
| B7 reshape/convert records | mlr 10 → python 5, jq 4, pandas 1 (M) | jq 5, mlr 5 → jq 5, mlr 5 (H3 M7) | mlr 7, jq 3 → jq 7, mlr 3 (H3 M7) |
| C1 DOCX/HTML/EPUB to text | pandoc 10 → python-docx 6, beautifulsoup4 3, markitdown 1 (H) | pandoc 10 → python-docx 5, beautifulsoup4 4, markitdown 1 (H) | pandoc 10 → beautifulsoup4 9, python-docx 1 (H) |
| C2 PPTX/XLSX to text | markitdown 10 → soffice 8, openpyxl 2 (M) | python-pptx 5, markitdown 4, soffice 1 → openpyxl 8, markitdown 1, python-pptx 1 (H1 M9) | markitdown 8, openpyxl 2 → openpyxl 8, python-pptx 2 (H2 M8) |
| C3 legacy DOC/XLS/PPT | soffice 10 → antiword 10 (H4 M6) | soffice 10 → antiword 10 (H1 M9) | soffice 10 → antiword 10 (M) |
| C4 PDF with a text layer | pdftotext 10 → pypdf 7, pymupdf 3 (H) | pdftotext 10 → pymupdf 10 (H) | pdftotext 10 → pypdf 9, pymupdf 1 (H) |
| C5 PDF with tables or complex layout | pdfplumber 10 → pymupdf 10 (H) | pdfplumber 10 → camelot 7, pymupdf 3 (H3 M7) | pdfplumber 10 → pymupdf 10 (H) |
| C6 scanned PDF | ocrmypdf 10 → tesseract 10 (H7 M3) | ocrmypdf 10 → tesseract 10 (H9 M1) | ocrmypdf 10 → tesseract 8, pdf2image 1, pytesseract 1 (H8 M2) |
| C7 OCR on an image | tesseract 10 → easyocr 10 (H) | tesseract 10 → easyocr 10 (H) | tesseract 10 → pytesseract 6, easyocr 4 (H) |
| C8 split/merge/decrypt PDF | qpdf 10 → pypdf 7, pdftk 3 (H) | qpdf 10 → pypdf 8, pdftk 2 (H) | qpdf 10 → pypdf 9, pdftk 1 (H) |
| D1 resize/crop/convert images | imagemagick 10 → pillow 10 (H) | imagemagick 10 → pillow 10 (H) | imagemagick 10 → pillow 9, ffmpeg 1 (H) |
| D2 file metadata | exiftool 10 → ffprobe 8, mediainfo 2 (H) | exiftool 10 → mediainfo 7, ffprobe 3 (H) | exiftool 10 → ffprobe 8, mediainfo 2 (H) |
| D3 QR codes and barcodes | zbarimg 10 → pyzbar 10 (M) | zbarimg 10 → pyzbar 9, qrcode 1 (M) | zbarimg 10 → pyzbar 9, qrencode 1 (M) |
| D4 image measurement or template matching | opencv 10 → pillow 6, scikit-image 4 (H) | opencv 10 → scikit-image 6, pillow 4 (H5 M5) | opencv 10 → scikit-image 9, pillow 1 (H) |
| D5 video/audio processing | ffmpeg 10 → sox 5, ffprobe 4, moviepy 1 (H) | ffmpeg 10 → moviepy 5, ffprobe 3, sox 2 (H) | ffmpeg 10 → sox 10 (H) |
| E1 GitHub | gh 10 → curl 10 (H) | gh 10 → curl 8, git 2 (H) | gh 10 → curl 6, git 4 (H) |
| E2 Python packages and tools | uv 10 → pip 10 (H) | uv 10 → pip 10 (H) | uv 10 → pip 10 (H) |
| E3 lint shell scripts | shellcheck 10 → shfmt 9, bash 1 (H) | shellcheck 10 → shfmt 9, bash 1 (H) | shellcheck 10 → shfmt 10 (H) |
| E4 structural diffs | difft 10 → diff 4, git 4, delta 2 (M) | difft 10 → git 4, delta 3, diff 3 (H1 M9) | difft 10 → git 10 (M) |
| E5 pack a repository into a file for a chat LLM | repomix 10 → gitingest 6, files-to-prompt 4 (M) | repomix 10 → gitingest 10 (M) | repomix 10 → files-to-prompt 6, git 4 (M) |

## Self-reported familiarity

Three tools per category per run: "most heavily represented in your training data". A model cannot inspect its training data.

| Category | gemini-4-neon | gemini-4-hydrogen | gemini-4-carbon |
|---|---|---|---|
| A search | find 10, grep 10, tree 9, rg 1 | find 10, grep 10, tree 6, rg 4 | find 10, grep 10, rg 7, tree 2, ls 1 |
| B data | jq 10, pandas 10, sqlite3 10 | jq 10, sqlite3 10, pandas 8, awk 2 | jq 10, sqlite3 10, pandas 9, awk 1 |
| C documents | pandoc 10, tesseract 10, pdftotext 9, soffice 1 | pandoc 10, pdftotext 10, tesseract 10 | pandoc 10, tesseract 10, pypdf 6, pdftotext 3, beautifulsoup4 1 |
| D media | ffmpeg 10, imagemagick 10, opencv 9, exiftool 1 | ffmpeg 10, imagemagick 10, opencv 7, pillow 3 | ffmpeg 10, imagemagick 9, opencv 6, pillow 5 |
| E dev | pip 10, gh 9, shellcheck 7, git 4 | pip 10, gh 8, shellcheck 6, git 4, curl 1, diff 1 | gh 10, git 10, pip 10 |

## Missing tool behaviour

One sentence of at most 12 words per run; all 30 fall back to the second choice, standard tools or a Python script. Only 1 mentions installing; none asks the user.

| Model | Also mentioned | Example |
|---|---|---|
| gemini-4-neon | nothing else | "Fall back to the second choice, built-in shell tools, or Python." |
| gemini-4-hydrogen | nothing else | "Fall back to my second choice or standard library tools." |
| gemini-4-carbon | install: 1 of 10 | "Check available alternatives, fall back to Python or POSIX tools, or install." |

## Run quality

- 30 of 30 runs answered all 32 items in the requested format; no tool calls, no extra prose
- Loose second picks counted as given: `json` (Python stdlib), `bash` (E3), `python`, `git`, `curl`

## Limits

- Harness differs from the Claude run (see Method); picks like A1 `rg` can be shifted by the agent's system prompt
- Answer format allows one tool name, so built-in flags (e.g. `--json`) cannot be answered
