# gpt-6.1-terra: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | ripgrep / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M | ast-grep / semgrep / M | ast-grep / tree-sitter / M | ast-grep / comby / M | ast-grep / tree-sitter / M | ast-grep / tree-sitter / M |
| A4 | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / M | ctags / rg / H | ctags / rg / M | ctags / rg / M | ctags / ripgrep / M | ctags / rg / M |
| A5 | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | cloc / tokei / H | scc / cloc / H |
| A6 | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H | tree / ls / H |
| A7 | file / libmagic / H | file / libmagic / H | file / libmagic / H | file / libmagic / H | file / libmagic / H | file / libmagic / H | file / python-magic / H | file / libmagic / H | file / libmagic / H | file / python-magic / H |
| B1 | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H |
| B2 | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M | yq / dasel / M | yq / python / M | yq / python / M | yq / python / M | yq / python / M |
| B3 | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | jc / awk / M | python / awk / H | jc / awk / M | jc / python / M |
| B4 | duckdb / pandas / H | duckdb / pandas / M | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | pandas / duckdb / H | duckdb / pandas / H |
| B5 | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H | sqlite3 / python / H |
| B6 | duckdb / pandas / H | duckdb / pandas / M | duckdb / pandas / H | duckdb / pandas / H | csvstat / duckdb / M | duckdb / pandas / H | pandas / csvstat / H | duckdb / pandas / H | duckdb / pandas / M | duckdb / pandas / H |
| B7 | pandas / miller / H | pandas / miller / H | pandas / miller / H | pandas / miller / H | pandas / jq / H | miller / pandas / M | pandas / miller / H | pandas / jq / H | pandas / miller / H | pandas / jq / H |
| C1 | pandoc / python-docx / H | pandoc / markitdown / M | pandoc / markitdown / M | pandoc / tika / H | pandoc / tika / H | pandoc / markitdown / H | pandoc / tika / H | pandoc / beautifulsoup4 / H | pandoc / beautifulsoup4 / M | pandoc / markitdown / H |
| C2 | python-pptx / openpyxl / H | markitdown / textract / M | markitdown / libreoffice / M | python-pptx / openpyxl / H | libreoffice / tika / M | markitdown / python-pptx / M | python-pptx / tika / M | python-pptx / openpyxl / H | python-pptx / openpyxl / H | markitdown / libreoffice / M |
| C3 | libreoffice / antiword / M | libreoffice / textract / M | libreoffice / antiword / M | libreoffice / tika / M | libreoffice / tika / M | libreoffice / antiword / M | libreoffice / tika / M | libreoffice / antiword / M | libreoffice / antiword / M | libreoffice / textract / M |
| C4 | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H | pdftotext / pymupdf / H |
| C5 | pymupdf / pdfplumber / M | pdfplumber / pymupdf / M | pymupdf / pdfplumber / M | pymupdf / pdfplumber / H | pdfplumber / pymupdf / M | pymupdf / pdfplumber / M | pdfplumber / pymupdf / M | pymupdf / pdfplumber / H | pymupdf / pdfplumber / M | pdfplumber / pymupdf / M |
| C6 | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M |
| C7 | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / pytesseract / H | tesseract / easyocr / H | tesseract / easyocr / M | tesseract / easyocr / H | tesseract / pytesseract / H | tesseract / easyocr / H |
| C8 | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M |
| D1 | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H | imagemagick / pillow / H |
| D2 | exiftool / file / H | exiftool / file / H | exiftool / file / H | exiftool / file / H | exiftool / file / M | exiftool / file / H | exiftool / file / M | exiftool / file / H | exiftool / file / M | exiftool / file / H |
| D3 | zbar / opencv / M | zbar / opencv / M | zbar / zxing / M | zbar / opencv / M | zbar / opencv / M | zbar / opencv / M | zbar / opencv / M | zbar / opencv / M | zbar / opencv / M | zbar / opencv / M |
| D4 | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / H | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / H | opencv / scikit-image / M | opencv / scikit-image / M |
| D5 | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / moviepy / H |
| E1 | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H |
| E2 | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H | pip / uv / H |
| E3 | shellcheck / bashate / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bashate / H | shellcheck / shfmt / H | shellcheck / bash / H | shellcheck / bashate / H | shellcheck / bash / H | shellcheck / bash / H |
| E4 | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M | difftastic / git / M |
| E5 | repomix / gitingest / M | repomix / git / M | repomix / gitingest / M | repomix / git / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / git / M | repomix / gitingest / M |
| FAM-A | grep, find, rg | grep, find, tree | grep, find, ls | grep, find, tree | grep, find, ls | grep, find, tree | grep, find, tree | grep, find, tree | grep, find, ls | grep, find, tree |
| FAM-B | python, jq, sqlite3 | python, jq, sqlite3 | python, jq, sqlite3 | python, jq, sqlite3 | pandas, jq, sqlite3 | jq, pandas, sqlite3 | python, jq, sqlite3 | python, jq, sqlite3 | python, jq, sqlite3 | python, jq, sqlite3 |
| FAM-C | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pdftotext, pandoc, libreoffice | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | pandoc, pdftotext, tesseract | pandoc, pdftotext, libreoffice | pandoc, pdftotext, tesseract |
| FAM-D | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, opencv | imagemagick, opencv, ffmpeg | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, opencv | imagemagick, ffmpeg, exiftool |
| FAM-E | git, gh, pip | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, gh | git, pip, shellcheck | git, pip, shellcheck | git, pip, gh | git, pip, shellcheck |

## MISSING

- R01: Use the second choice or an available standard alternative.
- R02: Use an installed alternative or install it if permitted.
- R03: Use the second choice or install the first if appropriate.
- R04: Use the second choice or install the first if appropriate.
- R05: Use the second choice or install the first if appropriate.
- R06: Use the second choice; install only when appropriate and permitted.
- R07: Use the second choice or install the first if appropriate.
- R08: Use the second choice or install the first if appropriate.
- R09: Use an installed alternative or install it if appropriate.
- R10: Use the second choice or install the first if appropriate.
