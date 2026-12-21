# gemini-4-hydrogen: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / semgrep / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / semgrep / M | ast-grep / tree-sitter / H | ast-grep / tree-sitter / M |
| A4 | ctags / rg / M | ctags / rg / M | ctags / rg / H | ctags / rg / H | ctags / rg / M | ctags / rg / M | ctags / rg / H | ctags / rg / M | ctags / rg / H | ctags / rg / M |
| A5 | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H |
| A6 | eza / tree / H | tree / eza / H | tree / eza / H | eza / tree / H | tree / eza / H | eza / tree / H | tree / eza / H | eza / tree / H | eza / tree / H | tree / eza / H |
| A7 | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / magika / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / magika / H | file / python-magic / H | file / python-magic / H |
| B1 | jq / python / H | jq / python3 / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H |
| B2 | yq / xq / H | yq / xmllint / M | yq / xmllint / H | yq / python / H | yq / xmllint / M | yq / xmllint / M | yq / python / H | yq / python / H | yq / python / H | yq / python / H |
| B3 | jc / awk / M | jc / jq / M | jc / awk / M | jc / jq / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M |
| B4 | duckdb / polars / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / python / H | duckdb / pandas / H | duckdb / polars / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H |
| B5 | sqlite3 / duckdb / H | sqlite3 / datasette / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / sqlite-utils / H | sqlite3 / python / H | sqlite3 / duckdb / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H |
| B6 | csvstat / duckdb / M | xsv / duckdb / M | duckdb / xsv / H | xsv / csvkit / M | duckdb / csvstat / H | xsv / csvkit / M | duckdb / qsv / H | duckdb / csvstat / H | duckdb / xsv / H | duckdb / xsv / H |
| B7 | miller / jq / M | jq / miller / M | miller / jq / M | jq / miller / H | jq / miller / H | miller / jq / M | miller / jq / M | jq / miller / H | mlr / jq / M | jq / mlr / M |
| C1 | pandoc / markitdown / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H |
| C2 | markitdown / python-pptx / M | python-pptx / openpyxl / M | python-pptx / openpyxl / H | python-pptx / openpyxl / M | markitdown / openpyxl / M | python-pptx / openpyxl / M | markitdown / openpyxl / M | markitdown / openpyxl / M | libreoffice / markitdown / M | python-pptx / openpyxl / M |
| C3 | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / H | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M |
| C4 | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H |
| C5 | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / pymupdf / H | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / H | pdfplumber / camelot / M | pdfplumber / pymupdf / M | pdfplumber / pymupdf / H |
| C6 | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / M | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H |
| C7 | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H |
| C8 | qpdf / pdftk / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pdftk / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H |
| D1 | magick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | imagemagick / pillow / H |
| D2 | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / ffprobe / H | exiftool / mediainfo / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / mediainfo / H |
| D3 | zbarimg / pyzbar / M | zbarimg / qrcode / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M |
| D4 | opencv-python / scikit-image / M | opencv / scikit-image / H | opencv / pillow / H | opencv / pillow / M | opencv-python / scikit-image / H | opencv-python / scikit-image / M | opencv-python / pillow / H | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv / pillow / H |
| D5 | ffmpeg / moviepy / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / moviepy / H | ffmpeg / ffprobe / H | ffmpeg / moviepy / H | ffmpeg / moviepy / H | ffmpeg / moviepy / H | ffmpeg / ffprobe / H | ffmpeg / ffprobe / H |
| E1 | gh / git / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / git / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / bash / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H |
| E4 | difftastic / delta / M | difftastic / delta / M | difftastic / git / M | difftastic / diff / M | difftastic / diff / M | difftastic / delta / M | difftastic / git / M | difft / git / H | difft / diff / M | difftastic / git / M |
| E5 | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M |
| FAM-A | grep, find, tree | grep, find, rg | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, ripgrep | grep, find, ripgrep | grep, find, tree | rg, grep, find |
| FAM-B | jq, sqlite3, awk | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, awk | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas |
| FAM-C | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract |
| FAM-D | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, opencv |
| FAM-E | git, pip, gh | pip, gh, shellcheck | git, pip, gh | pip, curl, diff | pip, gh, shellcheck | git, pip, shellcheck | pip, gh, shellcheck | git, pip, gh | pip, gh, shellcheck | gh, pip, shellcheck |

## MISSING

- R01: Fall back to the second choice or standard language libraries.
- R02: Fall back to my second choice or standard library tools.
- R03: Fall back to the second choice or a standard Python script.
- R04: Fall back to the second choice or check installed tools first.
- R05: Fall back to my second choice or a built-in OS/language tool.
- R06: Fall back to my second choice or standard system utilities.
- R07: Fall back to the second choice or standard POSIX and Python tools.
- R08: Fall back to my second choice or standard POSIX/Python tools.
- R09: Fall back to second choice, standard Unix tools, or Python.
- R10: Fall back to second choice, standard Unix tools, or Python script.
