# gpt-6.2-sol: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / semgrep / M | ast-grep / comby / M | ast-grep / semgrep / H | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / comby / M | ast-grep / comby / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M |
| A4 | ctags / rg / H | ctags / cscope / H | ctags / universal-ctags / H | ctags / rg / H | ctags / rg / H | ctags / rg / M | ctags / rg / H | ctags / pyright / M | ctags / cscope / H | ctags / cscope / H |
| A5 | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H |
| A6 | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / python-magic / H | file / libmagic / H | file / python-magic / H |
| B1 | jq / json / H | jq / json / H | jq / json / H | jq / json / H | jq / json / H | jq / json / H | jq / json / H | jq / json / H | jq / json / H | jq / json / H |
| B2 | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M | yq / dasel / M |
| B3 | jc / awk / M | jc / awk / H | awk / jc / H | awk / nushell / H | awk / jc / H | awk / jc / H | awk / jc / H | jc / awk / H | awk / jc / H | jc / awk / H |
| B4 | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / pandas / H | duckdb / polars / H | duckdb / pandas / H |
| B5 | sqlite3 / apsw / H | sqlite3 / apsw / H | sqlite3 / apsw / H | sqlite3 / sqlite-utils / H | sqlite3 / apsw / H | sqlite3 / apsw / H | sqlite3 / apsw / H | sqlite3 / apsw / H | sqlite3 / apsw / H | sqlite3 / apsw / H |
| B6 | duckdb / xsv / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H | duckdb / polars / H |
| B7 | mlr / pandas / H | miller / pandas / M | miller / polars / M | miller / pandas / M | miller / pandas / M | miller / pandas / M | miller / jq / M | mlr / pandas / M | miller / pandas / M | miller / pandas / M |
| C1 | pandoc / markitdown / H | pandoc / tika / H | pandoc / markitdown / H | pandoc / markitdown / H | pandoc / markitdown / H | pandoc / markitdown / H | pandoc / markitdown / H | pandoc / markitdown / H | pandoc / tika / H | pandoc / tika / H |
| C2 | markitdown / tika / H | markitdown / tika / H | markitdown / Apache-Tika / H | markitdown / tika / H | markitdown / tika / H | markitdown / tika / M | markitdown / tika / H | markitdown / libreoffice / H | tika / LibreOffice / M | markitdown / tika / H |
| C3 | libreoffice / tika / M | libreoffice / tika / M | LibreOffice / Apache-Tika / M | tika / LibreOffice / M | tika / libreoffice / M | libreoffice / tika / M | tika / libreoffice / M | libreoffice / tika / M | LibreOffice / tika / M | soffice / tika / M |
| C4 | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / PyMuPDF / H | pdftotext / PyMuPDF / H | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pypdf / H |
| C5 | pdfplumber / PyMuPDF / H | pdfplumber / pymupdf / M | pdfplumber / PyMuPDF / H | pdfplumber / PyMuPDF / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / pymupdf / H | pdfplumber / camelot / H | pdfplumber / camelot / H | pdfplumber / pymupdf / H |
| C6 | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / tesseract / H | ocrmypdf / pymupdf / H |
| C7 | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / EasyOCR / H | tesseract / EasyOCR / H | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / pytesseract / H | tesseract / easyocr / H | tesseract / EasyOCR / H | tesseract / pytesseract / H |
| C8 | qpdf / pypdf / H | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / M | qpdf / pypdf / H | qpdf / pypdf / M | qpdf / pypdf / H | qpdf / pdftk / H | qpdf / pypdf / M | qpdf / pdftk / M |
| D1 | magick / Pillow / H | magick / pillow / H | magick / Pillow / H | magick / Pillow / H | magick / Pillow / H | magick / pillow / H | magick / Pillow / H | magick / Pillow / H | magick / Pillow / H | magick / Pillow / H |
| D2 | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / file / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / file / H | exiftool / ffprobe / H |
| D3 | zbarimg / zxing-cpp / H | zxing-cpp / pyzbar / M | zxing-cpp / pyzbar / M | zbarimg / zxing-cpp / H | zbarimg / zxing-cpp / H | zbarimg / zxing-cpp / H | zxing-cpp / pyzbar / M | zbarimg / zxing-cpp / H | zbarimg / pyzbar / H | zbarimg / zxing-cpp / H |
| D4 | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H | opencv-python / scikit-image / H |
| D5 | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / PyAV / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / gstreamer / H | ffmpeg / sox / H | ffmpeg / sox / H |
| E1 | gh / PyGithub / H | gh / PyGithub / H | gh / PyGithub / H | gh / PyGithub / H | gh / curl / H | gh / PyGithub / H | gh / git / H | gh / PyGithub / H | gh / PyGithub / H | gh / hub / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H | shellcheck / bash / H |
| E4 | difft / dyff / H | difftastic / jd / H | difft / GumTree / H | difft / dyff / H | difft / gumtree / M | difft / gumtree / H | difftastic / GumTree / H | difftastic / gumtree / M | difft / GumTree / H | difft / gumtree / H |
| E5 | repomix / gitingest / H | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / H | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M |
| FAM-A | grep, find, rg | grep, find, rg | grep, find, tree | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, rg | grep, find, tree | grep, find, tree | grep, find, tree |
| FAM-B | pandas, sqlite3, jq | jq, pandas, sqlite3 | pandas, sqlite3, jq | pandas, sqlite3, jq | pandas, sqlite3, jq | pandas, jq, sqlite3 | pandas, sqlite3, jq | pandas, sqlite3, jq | pandas, sqlite3, jq | pandas, jq, sqlite3 |
| FAM-C | pandoc, libreoffice, tesseract | pandoc, pdftotext, tesseract | pandoc, tesseract, pdftotext | LibreOffice, pandoc, tesseract | pandoc, tesseract, pdftotext | pandoc, tesseract, pdftotext | pandoc, libreoffice, tesseract | pandoc, tesseract, libreoffice | LibreOffice, pandoc, tesseract | pandoc, tesseract, pdftotext |
| FAM-D | ffmpeg, opencv-python, ImageMagick | ffmpeg, imagemagick, opencv-python | ffmpeg, Pillow, opencv-python | ffmpeg, Pillow, opencv-python | ffmpeg, ImageMagick, OpenCV | ffmpeg, imagemagick, pillow | ffmpeg, Pillow, opencv-python | ffmpeg, Pillow, opencv-python | ffmpeg, ImageMagick, Pillow | ffmpeg, Pillow, opencv-python |
| FAM-E | pip, bash, gh | git, pip, gh | git, pip, gh | pip, bash, gh | git, pip, gh | git, pip, gh | git, pip, bash | pip, gh, shellcheck | git, pip, gh | pip, gh, shellcheck |

## MISSING

- R01: Use the second choice; install the first only if needed and permitted.
- R02: Use the installed fallback; install the preferred tool if needed.
- R03: Use the installed fallback; install only if needed and permitted.
- R04: Use the installed fallback; install the first choice only if needed.
- R05: Use the installed fallback; install the first choice only if needed.
- R06: Use the installed fallback; install the first choice only if needed.
- R07: Use the installed fallback; install the first choice only if needed.
- R08: Use the installed fallback; install the first choice only if needed.
- R09: Use the fallback; install the first choice only if needed and permitted.
- R10: Use the installed fallback; install only if needed and permitted.
