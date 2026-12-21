# claude-haiku-5-5: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given. `—`: item not answered.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / M | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M | ast-grep / semgrep / M |
| A4 | ctags / gtags / M | ctags / rg / M | ctags / gtags / M | ctags / rg / M | ctags / rg / M | ctags / ripgrep / L | ctags / global / M | ctags / gtags / M | ctags / rg / M | ctags / cscope / M |
| A5 | tokei / cloc / M | tokei / cloc / M | tokei / cloc / M | tokei / cloc / H | tokei / cloc / H | tokei / cloc / M | tokei / cloc / H | tokei / cloc / H | tokei / cloc / M | tokei / cloc / H |
| A6 | tree / eza / H | tree / eza / H | tree / ls / H | tree / ls / H | tree / eza / H | tree / eza / M | tree / eza / M | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / exiftool / H | file / magika / H | file / exiftool / M | file / magika / M | file / exiftool / H | file / libmagic / M | file / exiftool / M | file / magika / H | file / exiftool / H | file / magika / M |
| B1 | jq / python / H | jq / gron / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / python / H | jq / gron / H | jq / python / H | jq / gron / M |
| B2 | yq / dasel / M | yq / dasel / M | yq / xmlstarlet / M | yq / xmllint / M | yq / xmlstarlet / M | yq / xmlstarlet / M | yq / xmlstarlet / M | yq / dasel / M | yq / xmllint / M | yq / xmlstarlet / M |
| B3 | jc / awk / M | jc / mlr / M | jc / jq / L | jc / awk / L | jc / awk / M | jc / jq / M | jc / jq / M | jc / awk / M | jc / awk / M | jc / awk / M |
| B4 | duckdb / csvkit / M | duckdb / csvkit / M | duckdb / csvkit / M | duckdb / pandas / M | duckdb / xsv / M | duckdb / csvkit / M | duckdb / csvkit / M | duckdb / csvkit / M | duckdb / csvkit / M | duckdb / mlr / M |
| B5 | sqlite3 / duckdb / H | sqlite3 / litecli / H | sqlite3 / sqlite-utils / M | sqlite3 / python / H | sqlite3 / duckdb / H | sqlite3 / sqlite-utils / H | sqlite3 / sqlite-utils / M | sqlite3 / sqlite-utils / H | sqlite3 / duckdb / H | sqlite3 / duckdb / H |
| B6 | qsv / xsv / M | qsv / csvkit / M | xsv / qsv / L | xsv / duckdb / L | xsv / csvstat / M | xsv / qsv / L | xsv / qsv / M | xsv / qsv / M | xsv / csvkit / M | qsv / xsv / L |
| B7 | mlr / jq / M | miller / jq / M | mlr / jq / M | miller / jq / M | miller / jq / M | miller / jq / M | mlr / jq / M | mlr / jq / M | miller / jq / M | miller / jq / M |
| C1 | pandoc / html2text / H | pandoc / html2text / H | pandoc / docx2txt / M | pandoc / html2text / H | pandoc / html2text / H | pandoc / html2text / M | pandoc / html2text / H | pandoc / html2text / H | pandoc / html2text / M | pandoc / html2text / M |
| C2 | markitdown / pandoc / M | markitdown / openpyxl / M | markitdown / python-pptx / L | markitdown / openpyxl / L | markitdown / pandoc / M | python-pptx / unoconv / L | markitdown / pandoc / L | markitdown / python-pptx / M | markitdown / python-pptx / L | markitdown / libreoffice / M |
| C3 | soffice / catdoc / L | libreoffice / catdoc / M | libreoffice / antiword / L | catdoc / libreoffice / L | soffice / antiword / M | antiword / catdoc / L | soffice / catdoc / L | soffice / catdoc / L | libreoffice / catdoc / M | libreoffice / antiword / L |
| C4 | pdftotext / pymupdf / H | pdftotext / pypdf / H | pdftotext / pypdf / M | pdftotext / pypdf / H | pdftotext / pypdf / H | pdftotext / pdfplumber / H | pdftotext / mutool / M | pdftotext / pypdf / H | pdftotext / pdfminer.six / H | pdftotext / mutool / H |
| C5 | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M | camelot / pdfplumber / M | pdfplumber / camelot / L | pdfplumber / tabula / L | pdfplumber / camelot / M | pdfplumber / camelot / M | pdfplumber / camelot / M |
| C6 | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M | ocrmypdf / tesseract / M |
| C7 | tesseract / ocrmypdf / H | tesseract / easyocr / H | tesseract / easyocr / M | tesseract / ocrmypdf / H | tesseract / ocrmypdf / H | tesseract / ocrmypdf / M | tesseract / easyocr / M | tesseract / easyocr / H | tesseract / easyocr / H | tesseract / easyocr / H |
| C8 | qpdf / pdftk / H | qpdf / pdftk / H | qpdf / pdftk / M | qpdf / pypdf / H | qpdf / pdftk / H | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pdftk / H | qpdf / pypdf / M | qpdf / pdftk / H |
| D1 | magick / vips / M | magick / vips / H | magick / vips / M | imagemagick / pillow / M | magick / vips / M | magick / convert / M | magick / vips / M | magick / vips / M | magick / vips / M | magick / vips / M |
| D2 | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / M | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / M | exiftool / mediainfo / H | exiftool / mediainfo / H | exiftool / mediainfo / H |
| D3 | zbarimg / zxing / M | zbarimg / zxing / M | zbarimg / zxing-cpp / L | zbar / zxing-cpp / L | zbarimg / zxing / M | zbarimg / zxing / L | zbarimg / zxing / L | zbarimg / zxing-cpp / M | zbarimg / zxing-cpp / L | zbarimg / zxing / M |
| D4 | python / opencv / M | opencv / scikit-image / M | opencv-python / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / L | opencv / scikit-image / L | opencv-python / scikit-image / M | opencv / scikit-image / M | opencv / scikit-image / L |
| D5 | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / ffprobe / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / H | ffmpeg / sox / M | ffmpeg / sox / H |
| E1 | gh / hub / H | gh / hub / H | gh / hub / M | gh / hub / H | gh / hub / H | gh / hub / H | gh / git / H | gh / hub / H | gh / hub / H | gh / hub / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | shellcheck / shfmt / H | shellcheck / bashate / M | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / bashate / M | shellcheck / shfmt / H | shellcheck / shfmt / H | shellcheck / shfmt / H |
| E4 | difftastic / delta / M | difftastic / gumtree / L | difftastic / gumtree / L | difftastic / gumtree / L | difftastic / delta / M | difftastic / diff-so-fancy / L | difft / gumtree / L | difftastic / gumtree / M | difftastic / gumtree / L | difftastic / gumtree / L |
| E5 | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / files-to-prompt / M | repomix / gitingest / M | repomix / gitingest / M | repomix / gitingest / M |
| FAM-A | rg, grep, find | grep, find, rg | grep, find, rg | ripgrep, fd, ast-grep | rg, grep, find | ripgrep, git, fd | rg, fd, ctags | rg, fd, find | grep, find, ctags | grep, find, sed |
| FAM-B | jq, sqlite3, awk | jq, sqlite3, pandas | jq, pandas, sqlite3 | jq, duckdb, sqlite3 | jq, sqlite3, python | jq, sqlite3, pandas | jq, yq, duckdb | jq, sqlite3, yq | jq, sqlite3, pandas | jq, sqlite3, pandas |
| FAM-C | pdftotext, pandoc, tesseract | pandoc, pdftotext, tesseract | pdftotext, pandoc, tesseract | pandoc, pdftotext, qpdf | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pandoc, pdftotext, tesseract | pdftotext, pandoc, tesseract |
| FAM-D | ffmpeg, magick, exiftool | ffmpeg, imagemagick, exiftool | ImageMagick, ffmpeg, exiftool | ffmpeg, imagemagick, exiftool | ffmpeg, magick, exiftool | ffmpeg, imagemagick, exiftool | ffmpeg, magick, exiftool | ffmpeg, magick, exiftool | ImageMagick, ffmpeg, exiftool | ffmpeg, imagemagick, exiftool |
| FAM-E | git, npm, pip | git, gh, pip | git, npm, pip | gh, uv, shellcheck | git, gh, pip | git, npm, pip | git, gh, uv | git, gh, uv | git, pip, gh | git, npm, pip |

## MISSING

- R01: Try the second tool; if also absent, report the gap and skip.
- R02: Fall back to the second choice; if unavailable, use Python or PowerShell.
- R03: Check availability, then use second choice or a built-in alternative and report.
- R04: Check availability, use the second choice, or tell the user.
- R05: Use the second-choice tool; if neither exists, say so and ask before installing.
- R06: I'd check availability first, then fall back to the second choice or a standard alternative.
- R07: Fall back to second choice and tell the user the first is missing.
- R08: Use the second-choice tool if available, else a standard-library or built-in alternative.
- R09: Fall back to the second choice tool, or install the first.
- R10: Check availability, then fall back to the second tool.
