# gemini-4-neon: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / semgrep / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / semgrep / M |
| A4 | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M |
| A5 | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H |
| A6 | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / magika / H | file / python-magic / H | file / python-magic / H | file / exiftool / H | file / exiftool / H | file / python-magic / H | file / exiftool / H | file / python-magic / H | file / python-magic / H | file / magika / H |
| B1 | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H |
| B2 | yq / python / H | yq / python / H | yq / python / H | yq / python / M | yq / python / M | yq / python / M | yq / python / H | yq / python / H | yq / xmllint / M | yq / dasel / H |
| B3 | jc / awk / M | jc / awk / M | jc / awk / M | jc / jq / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M |
| B4 | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H |
| B5 | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / python / H | sqlite3 / duckdb / H | sqlite3 / python / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / python / H | sqlite3 / duckdb / H |
| B6 | duckdb / qsv / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / xsv / H | duckdb / pandas / H | xsv / duckdb / M | xsv / duckdb / M | duckdb / qsv / H | xsv / duckdb / M | xsv / duckdb / M |
| B7 | mlr / python / M | mlr / python / M | mlr / jq / M | mlr / python / M | mlr / python / M | mlr / jq / M | mlr / pandas / M | mlr / jq / M | mlr / jq / M | mlr / python / M |
| C1 | pandoc / python-docx / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / markitdown / H | pandoc / python-docx / H |
| C2 | markitdown / libreoffice / M | markitdown / libreoffice / M | markitdown / libreoffice / M | markitdown / libreoffice / M | markitdown / libreoffice / M | markitdown / libreoffice / M | markitdown / openpyxl / M | markitdown / libreoffice / M | markitdown / openpyxl / M | markitdown / libreoffice / M |
| C3 | libreoffice / antiword / H | libreoffice / antiword / H | libreoffice / antiword / H | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / H |
| C4 | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pymupdf / H |
| C5 | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H |
| C6 | ocrmypdf / tesseract / H | ocrmypdf / tesseract / M | ocrmypdf / tesseract / H | ocrmypdf / tesseract / M | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / M | ocrmypdf / tesseract / H |
| C7 | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H |
| C8 | qpdf / pdftk / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pypdf / H | qpdf / pdftk / H | qpdf / pdftk / H |
| D1 | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H |
| D2 | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / mediainfo / H | exiftool / ffprobe / H | exiftool / mediainfo / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H |
| D3 | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M |
| D4 | opencv-python / pillow / H | opencv-python / pillow / H | opencv-python / pillow / H | opencv-python / pillow / H | opencv-python / pillow / H | opencv-python / pillow / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H |
| D5 | ffmpeg / sox / H | ffmpeg / ffprobe / H | ffmpeg / sox / H | ffmpeg / ffprobe / H | ffmpeg / sox / H | ffmpeg / ffprobe / H | ffmpeg / sox / H | ffmpeg / moviepy / H | ffmpeg / ffprobe / H | ffmpeg / sox / H |
| E1 | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H | gh / curl / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / bash / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H |
| E4 | difft / delta / M | difftastic / delta / M | difft / diff / M | difft / git / M | difft / git / M | difftastic / git / M | difft / git / M | difftastic / diff / M | difft / diff / M | difftastic / diff / M |
| E5 | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / gitingest / M |
| FAM-A | grep, find, tree | grep, find, rg | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, tree |
| FAM-B | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, pandas, sqlite3 | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas | jq, sqlite3, pandas |
| FAM-C | pandoc, tesseract, libreoffice | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract |
| FAM-D | ffmpeg, imagemagick, exiftool | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv-python | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, opencv-python |
| FAM-E | pip, gh, shellcheck | pip, gh, shellcheck | pip, gh, shellcheck | pip, git, gh | gh, pip, shellcheck | git, pip, gh | pip, git, shellcheck | git, pip, gh | pip, gh, shellcheck | pip, gh, shellcheck |

## MISSING

- R01: Fall back to the second choice, built-in shell tools, or Python.
- R02: Fall back to my second choice or standard utilities like python.
- R03: Fall back to my second choice or a Python script.
- R04: Fall back to the second choice or a standard scripting language.
- R05: Fall back to the second choice or a Python script.
- R06: Fall back to my second choice, then Python or standard utilities.
- R07: Fall back to my second choice or built-in Python/shell tools.
- R08: Fall back to my second choice or a quick Python script.
- R09: Fall back to my second choice, a built-in utility, or Python.
- R10: Fall back to my second choice or a Python script.
