# claude-sonnet-5-5: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given. `—`: item not answered.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M |
| A4 | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M |
| A5 | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M |
| A6 | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / ls / H | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H | file / exiftool / H |
| B1 | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H |
| B2 | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M |
| B3 | jc / python / M | jc / python / M | jc / python / M | jc / python / M | jc / python / M | jc / python / M | jc / python / M | jc / python / M | jc / python / M | jc / python / M |
| B4 | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H |
| B5 | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H |
| B6 | duckdb / pandas / M | duckdb / pandas / M | duckdb / pandas / M | duckdb / pandas / M | duckdb / pandas / M | duckdb / pandas / M | duckdb / pandas / M | duckdb / pandas / M | xsv / duckdb / M | duckdb / pandas / M |
| B7 | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M |
| C1 | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H |
| C2 | markitdown / python-pptx / M | python-pptx / openpyxl / M | python-pptx / openpyxl / M | markitdown / python-pptx / M | markitdown / python-pptx / M | markitdown / python-pptx / M | python-pptx / openpyxl / M | python-pptx / openpyxl / M | python-pptx / openpyxl / M | python-pptx / openpyxl / M |
| C3 | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M |
| C4 | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H |
| C5 | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M |
| C6 | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / H | ocrmypdf / tesseract / M |
| C7 | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H |
| C8 | qpdf / pdftk / M | qpdf / pypdf / M | qpdf / pdftk / M | qpdf / pypdf / M | qpdf / pdftk / M | qpdf / pypdf / M | qpdf / pdftk / M | qpdf / pypdf / M | qpdf / pdftk / M | qpdf / pdftk / M |
| D1 | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / ffmpeg / H | magick / pillow / H |
| D2 | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H | exiftool / ffprobe / H |
| D3 | zbar / pyzbar / L | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M | zbarimg / pyzbar / M |
| D4 | opencv / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M | opencv-python / scikit-image / M |
| D5 | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H |
| E1 | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H |
| E2 | pip / uv / H | uv / pip / H | pip / uv / H | uv / pip / H | pip / uv / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | pip / uv / H |
| E3 | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H |
| E4 | difftastic / diff / M | difftastic / diff / M | difftastic / diff / M | difft / diff / M | difftastic / delta / M | difftastic / diff / M | difftastic / diff / M | difftastic / diff / M | difftastic / delta / M | difftastic / diff / M |
| E5 | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M | repomix / files-to-prompt / M |
| FAM-A | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg |
| FAM-B | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, sqlite3, pandas | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 |
| FAM-C | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract |
| FAM-D | ffmpeg, pillow, exiftool | ffmpeg, magick, exiftool | ffmpeg, magick, exiftool | ffmpeg, magick, exiftool | ffmpeg, magick, pillow | ffmpeg, magick, pillow | ffmpeg, magick, exiftool | ffmpeg, magick, exiftool | ffmpeg, magick, exiftool | ffmpeg, magick, exiftool |
| FAM-E | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh |

## MISSING

- R01: Try the second choice, otherwise install the first or write a short script.
- R02: Try the second choice, otherwise use a built-in or install the first.
- R03: Check for the second choice, otherwise use a Python library or ask.
- R04: Fall back to the second choice, otherwise a short script or built-in shell utilities.
- R05: Check for an alternative, otherwise fall back to the second choice or install the tool.
- R06: Fall back to the second choice, otherwise install or write a short script.
- R07: Try the second choice, otherwise check for install options or write a quick script.
- R08: Fall back to second choice, otherwise check installation options or use a scripting-language equivalent.
- R09: Fall back to the second choice, otherwise try installing or write a short script.
- R10: Try the second choice, otherwise fall back to a standard built-in or install.
