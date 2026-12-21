# claude-opus-5-5: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given. `—`: item not answered.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M |
| A4 | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M |
| A5 | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H |
| A6 | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / libmagic / H | file / python-magic / H | file / python-magic / H | file / exiftool / H | file / python-magic / H |
| B1 | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H |
| B2 | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M |
| B3 | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M |
| B4 | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H |
| B5 | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H |
| B6 | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | xsv / duckdb / M | duckdb / xsv / M | xsv / duckdb / M |
| B7 | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M | mlr / jq / M |
| C1 | pandoc / html2text / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / python-docx / H | pandoc / markitdown / H | pandoc / python-docx / H |
| C2 | markitdown / python-pptx / M | markitdown / python-pptx / M | python-pptx / openpyxl / M | python-pptx / openpyxl / H | python-pptx / openpyxl / M | python-pptx / openpyxl / M | python-pptx / openpyxl / M | python-pptx / openpyxl / M | markitdown / python-pptx / M | python-pptx / openpyxl / M |
| C3 | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / antiword / M |
| C4 | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pdfplumber / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / pypdf / H |
| C5 | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M |
| C6 | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M |
| C7 | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H |
| C8 | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / M |
| D1 | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / pillow / H | magick / ffmpeg / H | magick / pillow / H |
| D2 | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / file / H | exiftool / mediainfo / H | exiftool / file / H | exiftool / mediainfo / H | exiftool / file / H | exiftool / mediainfo / H | exiftool / file / H | exiftool / mediainfo / H |
| D3 | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M | zbarimg / qrencode / M |
| D4 | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / pillow / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M |
| D5 | ffmpeg / sox / H | ffmpeg / ffprobe / H | ffmpeg / ffprobe / H | ffmpeg / ffprobe / H | ffmpeg / ffprobe / H | ffmpeg / sox / H | ffmpeg / ffprobe / H | ffmpeg / ffprobe / H | ffmpeg / sox / H | ffmpeg / sox / H |
| E1 | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H |
| E4 | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / diff / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / diff / M |
| E5 | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / gitingest / L | repomix / gitingest / M | repomix / code2prompt / L | repomix / files-to-prompt / M | repomix / code2prompt / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M |
| FAM-A | grep, find, rg | grep, find, git | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, file | grep, find, tree | grep, find, rg | grep, find, tree | grep, find, git |
| FAM-B | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, sqlite3, pandas | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, pandas, sqlite3 | jq, sqlite3, pandas | jq, pandas, sqlite3 | jq, pandas, sqlite3 |
| FAM-C | pdftotext, pandoc, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, tesseract, pdftotext | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract |
| FAM-D | ffmpeg, magick, exiftool | ffmpeg, imagemagick, opencv | ffmpeg, magick, exiftool | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, pillow | ffmpeg, imagemagick, opencv | ffmpeg, imagemagick, pillow | ffmpeg, magick, exiftool | ffmpeg, imagemagick, exiftool | ffmpeg, imagemagick, opencv |
| FAM-E | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh |

## MISSING

- R01: Use the second choice or a Python fallback, and tell the user.
- R02: Fall back to second choice or built-in equivalent; ask before installing.
- R03: Use the second choice or install it, after asking first.
- R04: Use the second choice, or a Python/PowerShell fallback.
- R05: Use the second choice or built-in equivalent; install only if approved.
- R06: Use the second choice, or ask before installing.
- R07: Fall back to second choice or built-in shell/Python equivalent.
- R08: Use the second choice or built-ins; ask before installing anything.
- R09: Use the second choice or ask before installing anything.
- R10: Fall back to second choice or built-in equivalent; ask before installing.
