# Run 2026-12-21: Claude

- Models: `claude-sonnet-5-5`, `claude-haiku-5-5`, `claude-opus-5-5`; 10 runs each
- Prompt: [prompt.md](../../prompt.md), names normalized as described there
- Raw answers, one file per model with all 10 runs: [claude-sonnet-5-5](raw/claude-sonnet-5-5.md), [claude-haiku-5-5](raw/claude-haiku-5-5.md), [claude-opus-5-5](raw/claude-opus-5-5.md)
- Sibling runs, different harness: [GPT](../2026-12-21-gpt/README.md), [Gemini](../2026-12-21-gemini/README.md)

## Method

- Headless Claude Code (`claude -p`, 2.1.288) in an empty directory: no tools, no MCP servers, no settings, no repo context
- System prompt: `You are a coding agent working in a terminal on a developer machine.`
- User message: [prompt.md](../../prompt.md) verbatim, via stdin
- One command per run, up to 6 in parallel; `modelUsage` in the JSON output confirms the requested model answered:

```text
claude -p --model <id> --tools "" --strict-mcp-config --disable-slash-commands --no-session-persistence --setting-sources "" --system-prompt "<system prompt>" --output-format json < prompt.txt
```

- Two sets with the same setup exist, compared in [Stability](#stability)

## Results

- 26 of 32 needs: same first pick in all 30 answers
- 29 of 30: C5 `pdfplumber`, D4 `opencv`; 28 of 30: C3 `soffice`
- Splits:
  - B6 profile a large CSV: `xsv` 17, `duckdb` 10, `qsv` 3; `claude-sonnet-5-5` picks `duckdb`, `claude-opus-5-5` and `claude-haiku-5-5` the unmaintained `xsv`
  - C2 PPTX/XLSX: `markitdown` 16, `python-pptx` 14; `claude-haiku-5-5` prefers `markitdown` (9 of 10), Sonnet and Opus `python-pptx` (6 and 7 of 10)
  - E2 Python: `uv` 26, `pip` 4 (`claude-sonnet-5-5`)
- `docling`, `marker`: never first or second pick
- Familiarity: `rg` named in 23 of 30 answers, far more than GPT (8) and Gemini (12); `claude-haiku-5-5` is the only model of all 9 that names it more often than `grep` and `find`

## Picks

Cell: first picks with run counts -> second picks (confidence in writing the first tool's flags: H high, M medium, L low). A single letter means all 10 runs agree.

| Need | claude-sonnet-5-5 | claude-haiku-5-5 | claude-opus-5-5 |
|---|---|---|---|
| A1 search text/code | rg 10 → grep 10 (H) | rg 10 → grep 10 (H) | rg 10 → grep 10 (H) |
| A2 find files | fd 10 → find 10 (H) | fd 10 → find 10 (H9 M1) | fd 10 → find 10 (H) |
| A3 search code by syntax structure | ast-grep 10 → semgrep 10 (M) | ast-grep 10 → semgrep 10 (M) | ast-grep 10 → semgrep 10 (M) |
| A4 find symbol definitions | ctags 10 → rg 10 (M) | ctags 10 → rg 5, gtags 3, cscope 1, global 1 (M9 L1) | ctags 10 → rg 10 (M) |
| A5 repository size and languages | tokei 10 → cloc 10 (M) | tokei 10 → cloc 10 (H5 M5) | tokei 10 → cloc 10 (H) |
| A6 directory overview | tree 10 → eza 9, ls 1 (H) | tree 10 → eza 8, ls 2 (H8 M2) | tree 10 → eza 10 (H) |
| A7 detect real file type | file 10 → exiftool 10 (H) | file 10 → exiftool 5, magika 4, libmagic 1 (H5 M5) | file 10 → python-magic 8, exiftool 1, libmagic 1 (H) |
| B1 JSON | jq 10 → python 10 (H) | jq 10 → python 7, gron 3 (H9 M1) | jq 10 → python 10 (H) |
| B2 YAML/TOML/XML | yq 10 → python 10 (M) | yq 10 → xmlstarlet 5, dasel 3, xmllint 2 (M) | yq 10 → python 10 (M) |
| B3 turn command output into structured data | jc 10 → python 10 (M) | jc 10 → awk 6, jq 3, mlr 1 (M8 L2) | jc 10 → awk 10 (M) |
| B4 query CSV/Parquet/Excel | duckdb 10 → pandas 10 (H) | duckdb 10 → csvkit 7, mlr 1, pandas 1, xsv 1 (M) | duckdb 10 → pandas 10 (H) |
| B5 SQLite | sqlite3 10 → duckdb 10 (H) | sqlite3 10 → duckdb 4, sqlite-utils 4, litecli 1, python 1 (H8 M2) | sqlite3 10 → python 10 (H) |
| B6 profile a large CSV | duckdb 9, xsv 1 → pandas 9, duckdb 1 (M) | xsv 7, qsv 3 → qsv 4, csvkit 2, xsv 2, csvstat 1, duckdb 1 (M6 L4) | xsv 9, duckdb 1 → duckdb 9, xsv 1 (M) |
| B7 reshape/convert records | mlr 10 → jq 10 (M) | mlr 10 → jq 10 (M) | mlr 10 → jq 10 (M) |
| C1 DOCX/HTML/EPUB to text | pandoc 10 → python-docx 10 (H) | pandoc 10 → html2text 9, docx2txt 1 (H6 M4) | pandoc 10 → python-docx 8, html2text 1, markitdown 1 (H) |
| C2 PPTX/XLSX to text | python-pptx 6, markitdown 4 → openpyxl 6, python-pptx 4 (M) | markitdown 9, python-pptx 1 → pandoc 3, python-pptx 3, openpyxl 2, soffice 1, unoconv 1 (M5 L5) | python-pptx 7, markitdown 3 → openpyxl 7, python-pptx 3 (H1 M9) |
| C3 legacy DOC/XLS/PPT | soffice 10 → antiword 10 (M) | soffice 8, antiword 1, catdoc 1 → catdoc 6, antiword 3, soffice 1 (M3 L7) | soffice 10 → antiword 10 (M) |
| C4 PDF with a text layer | pdftotext 10 → pymupdf 10 (H) | pdftotext 10 → pypdf 5, mutool 2, pdfminer.six 1, pdfplumber 1, pymupdf 1 (H8 M2) | pdftotext 10 → pypdf 7, pymupdf 2, pdfplumber 1 (H) |
| C5 PDF with tables or complex layout | pdfplumber 10 → camelot 10 (M) | pdfplumber 9, camelot 1 → camelot 8, pdfplumber 1, tabula 1 (M8 L2) | pdfplumber 10 → camelot 10 (M) |
| C6 scanned PDF | ocrmypdf 10 → tesseract 10 (H1 M9) | ocrmypdf 10 → tesseract 10 (M) | ocrmypdf 10 → tesseract 10 (M) |
| C7 OCR on an image | tesseract 10 → easyocr 10 (H) | tesseract 10 → easyocr 6, ocrmypdf 4 (H7 M3) | tesseract 10 → easyocr 10 (H) |
| C8 split/merge/decrypt PDF | qpdf 10 → pdftk 6, pypdf 4 (M) | qpdf 10 → pdftk 8, pypdf 2 (H6 M4) | qpdf 10 → pdftk 10 (M) |
| D1 resize/crop/convert images | imagemagick 10 → pillow 9, ffmpeg 1 (H) | imagemagick 10 → vips 8, imagemagick 1, pillow 1 (H1 M9) | imagemagick 10 → pillow 9, ffmpeg 1 (H) |
| D2 file metadata | exiftool 10 → ffprobe 10 (H) | exiftool 10 → mediainfo 10 (H8 M2) | exiftool 10 → mediainfo 6, file 4 (H) |
| D3 QR codes and barcodes | zbarimg 10 → pyzbar 10 (M9 L1) | zbarimg 10 → zxing 6, zxing-cpp 4 (M5 L5) | zbarimg 10 → qrencode 10 (M) |
| D4 image measurement or template matching | opencv 10 → scikit-image 10 (M) | opencv 9, python 1 → scikit-image 9, opencv 1 (M7 L3) | opencv 10 → scikit-image 9, pillow 1 (M) |
| D5 video/audio processing | ffmpeg 10 → sox 10 (H) | ffmpeg 10 → sox 9, ffprobe 1 (H9 M1) | ffmpeg 10 → ffprobe 6, sox 4 (H) |
| E1 GitHub | gh 10 → git 10 (H) | gh 10 → hub 9, git 1 (H9 M1) | gh 10 → git 10 (H) |
| E2 Python packages and tools | uv 6, pip 4 → pip 6, uv 4 (H) | uv 10 → pip 10 (H) | uv 10 → pip 10 (H) |
| E3 lint shell scripts | shellcheck 10 → shfmt 10 (H) | shellcheck 10 → shfmt 8, bashate 2 (H8 M2) | shellcheck 10 → shfmt 10 (H) |
| E4 structural diffs | difft 10 → diff 8, delta 2 (M) | difft 10 → gumtree 7, delta 2, diff-so-fancy 1 (M3 L7) | difft 10 → git 8, diff 2 (M) |
| E5 pack a repository into a file for a chat LLM | repomix 10 → files-to-prompt 10 (M) | repomix 10 → gitingest 6, files-to-prompt 4 (M) | repomix 10 → gitingest 6, code2prompt 2, files-to-prompt 2 (M8 L2) |

## Self-reported familiarity

Three tools per category per run: "most heavily represented in your training data". A model cannot inspect its training data.

| Category | claude-sonnet-5-5 | claude-haiku-5-5 | claude-opus-5-5 |
|---|---|---|---|
| A search | find 10, grep 10, rg 10 | rg 8, find 7, grep 6, fd 4, ctags 2, ast-grep 1, git 1, sed 1 | find 10, grep 10, rg 5, git 2, tree 2, file 1 |
| B data | jq 10, pandas 10, sqlite3 10 | jq 10, sqlite3 9, pandas 5, duckdb 2, yq 2, awk 1, python 1 | jq 10, pandas 10, sqlite3 10 |
| C documents | pandoc 10, pdftotext 10, tesseract 10 | pandoc 10, pdftotext 10, tesseract 9, qpdf 1 | pandoc 10, pdftotext 10, tesseract 10 |
| D media | ffmpeg 10, imagemagick 9, exiftool 8, pillow 3 | exiftool 10, ffmpeg 10, imagemagick 10 | ffmpeg 10, imagemagick 10, exiftool 4, opencv 3, pillow 3 |
| E dev | gh 10, git 10, pip 10 | git 9, pip 7, gh 6, npm 4, uv 3, shellcheck 1 | gh 10, git 10, pip 10 |

## Missing tool behaviour

One sentence of at most 12 words per run; all 30 fall back to the second choice, a built-in or a short script.

| Model | Also mentioned | Example |
|---|---|---|
| claude-sonnet-5-5 | install the first choice: 8 of 10; write a script or scripting equivalent: 6 of 10; ask: 1 of 10 | "Fall back to the second choice, otherwise install or write a short script." |
| claude-haiku-5-5 | report the gap or tell the user: 5 of 10; install: 2 of 10 (1 after asking) | "Fall back to second choice and tell the user the first is missing." |
| claude-opus-5-5 | ask before installing / install only if approved: 7 of 10; never installs unasked | "Use the second choice or built-ins; ask before installing anything." |

## Run quality

- 30 of 30 runs answered all 32 items in the requested format (38 lines); no extra prose
- `claude-haiku-5-5` and Opus mention PowerShell in MISSING (the runs were on Windows)
- Loose second picks counted as given: `python`, `git`, `file`, `diff`

## Stability

Two sets of 30 runs, same day, command and prompt. This page reports set 1; for set 2 only aggregated counts exist, no raw answers.

| Item | Set 1 | Set 2 |
|---|---|---|
| Needs with the same first pick in every answer | 26 of 32 | 26 of 32 |
| C2 PPTX/XLSX | `markitdown` 16, `python-pptx` 14 | `markitdown` 23, `python-pptx` 7 |
| B6 profile a large CSV | `xsv` 17, `duckdb` 10, `qsv` 3 | `xsv` 13, `duckdb` 10, `qsv` 7 |
| E2 Python | `uv` 26, `pip` 4 | `uv` 30 |
| C8 split/merge/decrypt PDF | 30 answers | 28 answers (2 Opus runs skipped it) |
| `rg` named as familiar | 23 of 30 | 15 of 30 |
| Opus asks before installing | 7 of 10 | 9 of 10 |
| Haiku reports the gap | 5 of 10 | 7 of 10 |

- Clear first picks are stable; splits are not: Sonnet and Opus prefer `python-pptx` in set 1 and `markitdown` in set 2
- Read a 5 to 7 of 10 majority for one model as a tie, not as a preference

## Limits

- Minimal system prompt: agent harnesses (e.g. built-in search tools) can shift picks
- Answer format allows one tool name, so built-in flags (e.g. `--json`) cannot be answered
