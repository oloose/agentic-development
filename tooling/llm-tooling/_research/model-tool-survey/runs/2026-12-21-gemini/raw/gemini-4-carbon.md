# gemini-4-carbon: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / semgrep / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M |
| A4 | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M |
| A5 | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | scc / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H |
| A6 | tree / eza / H | tree / ls / H | tree / ls / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / ls / H | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / magic / H | file / python-magic / H | file / exiftool / H |
| B1 | jq / python / H | jq / python3 / H | jq / python3 / H | jq / python3 / H | jq / python3 / H | jq / python / H | jq / python / H | jq / json / H | jq / python / H | jq / python3 / H |
| B2 | yq / python / M | yq / xmllint / M | yq / xmllint / M | yq / xmllint / M | yq / python3 / M | yq / xmllint / M | yq / xmllint / M | yq / lxml / M | yq / xmllint / M | yq / python3 / M |
| B3 | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / jq / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / jq / M |
| B4 | duckdb / polars / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H |
| B5 | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H |
| B6 | qsv / duckdb / M | duckdb / qsv / H | qsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | duckdb / xsv / H |
| B7 | mlr / jq / M | jq / mlr / H | mlr / jq / M | miller / jq / M | miller / jq / M | miller / jq / M | mlr / jq / M | miller / jq / M | jq / mlr / H | jq / miller / H |
| C1 | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H |
| C2 | markitdown / openpyxl / M | markitdown / openpyxl / M | markitdown / openpyxl / M | markitdown / openpyxl / M | markitdown / openpyxl / M | markitdown / openpyxl / M | openpyxl / python-pptx / H | markitdown / openpyxl / M | openpyxl / python-pptx / H | markitdown / openpyxl / M |
| C3 | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M |
| C4 | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H |
| C5 | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H |
| C6 | ocrmypdf / tesseract / M | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / pytesseract / M | ocrmypdf / pdf2image / H | ocrmypdf / tesseract / H |
| C7 | tesseract / pytesseract / H | tesseract / pytesseract / H | tesseract / pytesseract / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / pytesseract / H | tesseract / pytesseract / H | tesseract / easyocr / H | tesseract / pytesseract / H | tesseract / easyocr / H |
| C8 | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pdftk / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H |
| D1 | imagemagick / pillow / H | imagemagick / pillow / H | magick / pillow / H | imagemagick / ffmpeg / H | magick / pillow / H | imagemagick / pillow / H | magick / pillow / H | magick / Pillow / H | imagemagick / pillow / H | imagemagick / pillow / H |
| D2 | exiftool / ffprobe / H | exiftool / mediainfo / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / mediainfo / H | exiftool / ffprobe / H | exiftool / ffprobe / H |
| D3 | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / qrencode / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M |
| D4 | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / pillow / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H |
| D5 | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H |
| E1 | gh / git / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / git / H | gh / curl / H | gh / git / H | gh / curl / H | gh / curl / H | gh / git / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H |
| E4 | difftastic / git / M | difftastic / git / M | difft / git / M | difftastic / git / M | difft / git / M | difftastic / git / M | difft / git / M | difft / git / M | difftastic / git / M | difftastic / git / M |
| E5 | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / git / M | repomix / git / M | repomix / files-to-prompt / M | repomix / git / M | repomix / files-to-prompt / M | repomix / git / M |
| FAM-A | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, tree | grep, find, rg | grep, find, tree | grep, find, ls | grep, find, rg | grep, find, rg | grep, find, rg |
| FAM-B | jq, sqlite3, awk | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, pandas, sqlite3 | jq, sqlite3, pandas |
| FAM-C | pandoc, tesseract, pypdf | pandoc, tesseract, pypdf | pandoc, tesseract, pypdf | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pypdf, tesseract | pandoc, pypdf, tesseract | pandoc, pypdf, tesseract | pandoc, beautifulsoup4, tesseract |
| FAM-D | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, pillow | ffmpeg, Pillow, opencv-python | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv-python |
| FAM-E | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh |

## MISSING

- R01: Fall back to second choice, Python script, or standard utilities.
- R02: Fall back to my second choice or use a Python script.
- R03: Fall back to my second choice, POSIX tools, or Python.
- R04: Fall back to second choice, standard Unix tools, or Python.
- R05: Fall back to the second choice, standard POSIX utilities, or Python scripts.
- R06: Fall back to the second choice, standard tools, or a Python script.
- R07: Fall back to standard POSIX utilities or write a short Python snippet.
- R08: Fall back to the second choice or write a short Python script.
- R09: Fall back to the second choice or write a short Python script.
- R10: Check available alternatives, fall back to Python or POSIX tools, or install.
