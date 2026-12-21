# gpt-6-luna: raw answers

10 runs, verbatim (not normalized). Cell: `first / second / confidence`; FAM cells: tools as given.

| ID | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|
| A1 | rg / grep / H | rg / grep / H | rg / grep / H | rg / grep / H | ripgrep / grep / H | ripgrep / grep / H | ripgrep / The Silver Searcher / H | rg / grep / H | rg / grep / H | rg / grep / H |
| A2 | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H | fd / find / H |
| A3 | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / Semgrep / M | ast-grep / semgrep / M | ast-grep / Semgrep / M |
| A4 | ctags / rg / M | ctags / tree-sitter / M | ctags / cscope / M | ctags / cscope / H | ctags / LSP / M | ctags / ripgrep / M | Universal Ctags / LSP / M | ctags / rg / H | ctags / LSP / M | ctags / LSP / M |
| A5 | tokei / cloc / H | cloc / tokei / H | tokei / cloc / H | tokei / cloc / M | tokei / cloc / M | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | tokei / cloc / H | cloc / tokei / M |
| A6 | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / fd / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H | tree / eza / H |
| A7 | file / TrID / M | file / TrID / H | file / TrID / M | file / python-magic / H | file / libmagic / H | file / exiftool / H | file / TrID / H | file / TrID / M | file / TrID / M | file / libmagic / H |
| B1 | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H | jq / Python / H |
| B2 | yq / Python / M | Python / yq / M | yq / Python / M | yq / Python / M | yq / Python / M | dasel / yq / M | yq / dasel / M | yq / Python / M | yq / Python / M | yq / PyYAML / M |
| B3 | jc / jq / M | jc / jq / M | jc / jq / M | jc / jq / M | jq / Miller / H | jq / Miller / H | Miller / jq / M | jq / Miller / H | jc / Python / M | jc / jq / M |
| B4 | DuckDB / pandas / M | DuckDB / pandas / H | DuckDB / Polars / M | DuckDB / pandas / H | DuckDB / Polars / M | DuckDB / pandas / M | DuckDB / pandas / M | DuckDB / pandas / H | DuckDB / Polars / M | DuckDB / pandas / M |
| B5 | sqlite3 / SQLAlchemy / H | sqlite3 / LiteCLI / H | sqlite3 / Python / H | sqlite3 / Python / H | sqlite3 / Python / H | sqlite3 / litecli / H | SQLite / LiteCLI / H | sqlite3 / Python / H | sqlite3 / Python / H | sqlite3 / SQLAlchemy / H |
| B6 | DuckDB / VisiData / M | DuckDB / Polars / H | DuckDB / pandas / M | DuckDB / Polars / H | DuckDB / Polars / M | csvkit / DuckDB / M | DuckDB / csvkit / M | DuckDB / Polars / M | DuckDB / csvstat / M | DuckDB / Polars / M |
| B7 | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / jq / M | Miller / csvkit / M |
| C1 | Pandoc / python-docx / M | Pandoc / Apache Tika / H | Pandoc / Apache Tika / M | pandoc / Apache Tika / H | Pandoc / python-docx / M | pandoc / MarkItDown / M | Pandoc / Calibre / M | MarkItDown / Pandoc / M | pandoc / Tika / M | pandoc / Apache Tika / M |
| C2 | MarkItDown / Apache Tika / M | LibreOffice / Apache Tika / M | Apache Tika / python-pptx / M | Apache Tika / LibreOffice / M | LibreOffice / Python / M | MarkItDown / python-pptx / M | python-pptx / openpyxl / M | MarkItDown / LibreOffice / M | Tika / python-pptx / M | LibreOffice / Apache Tika / M |
| C3 | LibreOffice / Apache Tika / M | LibreOffice / Apache Tika / M | LibreOffice / catdoc / M | LibreOffice / Apache Tika / M | LibreOffice / catdoc / M | antiword / catdoc / M | LibreOffice / catdoc / M | LibreOffice / antiword / M | LibreOffice / antiword / M | LibreOffice / Apache Tika / M |
| C4 | pdftotext / PyMuPDF / H | pdftotext / MuPDF / H | pdftotext / mutool / H | pdftotext / pypdf / H | pdftotext / PyMuPDF / H | pdftotext / mutool / H | pdftotext / MuPDF / H | pdftotext / pypdf / H | pdftotext / mutool / H | pdftotext / PyMuPDF / H |
| C5 | pdfplumber / Camelot / M | pdfplumber / Camelot / M | Camelot / Tabula / M | pdfplumber / Camelot / M | pdfplumber / Camelot / M | pdfplumber / Camelot / M | pdfplumber / Camelot / M | pdfplumber / PyMuPDF / M | pdfplumber / Camelot / M | pdfplumber / Camelot / M |
| C6 | OCRmyPDF / Tesseract / H | OCRmyPDF / Tesseract / M | OCRmyPDF / Tesseract / H | ocrmypdf / Tesseract / M | OCRmyPDF / Tesseract / M | OCRmyPDF / Tesseract / M | OCRmyPDF / Tesseract / M | OCRmyPDF / Tesseract / H | OCRmyPDF / Tesseract / M | OCRmyPDF / Tesseract / H |
| C7 | Tesseract / EasyOCR / H | Tesseract / EasyOCR / M | Tesseract / EasyOCR / M | Tesseract / EasyOCR / H | Tesseract / EasyOCR / M | Tesseract / PaddleOCR / M | Tesseract / EasyOCR / M | Tesseract / EasyOCR / H | Tesseract / EasyOCR / M | Tesseract / EasyOCR / M |
| C8 | qpdf / pypdf / H | qpdf / PDFtk / M | qpdf / pdftk / M | qpdf / pdftk / M | qpdf / pypdf / M | qpdf / pdftk / M | qpdf / PDFtk / H | qpdf / pdftk / H | qpdf / mutool / M | qpdf / pikepdf / M |
| D1 | ImageMagick / Pillow / H | ImageMagick / GraphicsMagick / H | ImageMagick / Pillow / H | ImageMagick / Pillow / H | ImageMagick / Pillow / H | ImageMagick / Pillow / H | ImageMagick / libvips / H | ImageMagick / Pillow / H | ImageMagick / ffmpeg / H | ImageMagick / Pillow / H |
| D2 | ExifTool / MediaInfo / H | ExifTool / file / H | ExifTool / MediaInfo / H | ExifTool / MediaInfo / M | ExifTool / file / H | ExifTool / MediaInfo / H | ExifTool / MediaInfo / H | ExifTool / file / H | ExifTool / file / M | ExifTool / file / H |
| D3 | zbarimg / ZXing / M | zbarimg / ZXing / M | zbarimg / ZXing / M | zbarimg / ZXing / M | zbarimg / ZXing / M | zbarimg / ZXing / M | zbar / ZXing / M | zbarimg / ZXing / M | zbarimg / ZXing / M | zbarimg / ZXing / M |
| D4 | OpenCV / scikit-image / M | OpenCV / scikit-image / M | OpenCV / scikit-image / M | OpenCV / scikit-image / M | OpenCV / scikit-image / M | OpenCV / scikit-image / M | OpenCV / scikit-image / M | OpenCV / scikit-image / H | OpenCV / scikit-image / M | OpenCV / scikit-image / M |
| D5 | FFmpeg / GStreamer / H | FFmpeg / SoX / H | FFmpeg / GStreamer / H | FFmpeg / GStreamer / H | FFmpeg / GStreamer / H | FFmpeg / GStreamer / H | FFmpeg / SoX / H | FFmpeg / GStreamer / H | ffmpeg / SoX / H | FFmpeg / GStreamer / H |
| E1 | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / git / H | gh / hub / H | gh / git / H | gh / git / H | gh / git / H |
| E2 | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / H | uv / pip / M | uv / pipx / M | uv / pip / H | uv / pip / H | uv / pip / H |
| E3 | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H | ShellCheck / shfmt / H |
| E4 | difftastic / delta / M | difftastic / git / M | Difftastic / GumTree / M | difftastic / git / M | difftastic / git / M | Difftastic / delta / M | Difftastic / Delta / M | Difftastic / jd / M | difftastic / git / M | Difftastic / delta / M |
| E5 | Repomix / gitingest / M | Repomix / Gitingest / M | Repomix / Gitingest / M | Repomix / Gitingest / M | Repomix / code2prompt / M | Repomix / Gitingest / M | Repomix / Gitingest / M | Repomix / Gitingest / M | Repomix / gpt-repository-loader / M | Repomix / Gitingest / M |
| FAM-A | grep, find, rg | grep, find, tree | grep, find, ctags | grep, find, tree | grep, find, ctags | grep, find, ctags | grep, find, ctags | grep, find, ctags | grep, find, git | grep, find, ctags |
| FAM-B | Python, jq, pandas | Python, jq, pandas | jq, pandas, sqlite | Python, pandas, jq | Python, jq, SQLite | Python, jq, pandas | Python, jq, pandas | Python, jq, pandas | Python, jq, pandas | Python, pandas, jq |
| FAM-C | Pandoc, Tesseract, PyMuPDF | pdftotext, Tesseract, Apache Tika | pdftotext, Apache Tika, python-docx | Apache Tika, PyPDF2, pandoc | Python, Pandoc, PyMuPDF | Python, pdftotext, Apache Tika | pdftotext, PyPDF2, Tesseract | PyPDF2, pandoc, tesseract | PyPDF2, BeautifulSoup, pandoc | Python, pandoc, pdftotext |
| FAM-D | ImageMagick, FFmpeg, OpenCV | ImageMagick, FFmpeg, OpenCV | FFmpeg, ImageMagick, OpenCV | ImageMagick, FFmpeg, OpenCV | ImageMagick, FFmpeg, OpenCV | ImageMagick, FFmpeg, OpenCV | ImageMagick, FFmpeg, OpenCV | ImageMagick, ffmpeg, OpenCV | ImageMagick, ffmpeg, OpenCV | ImageMagick, FFmpeg, OpenCV |
| FAM-E | git, GitHub CLI, pip | git, pip, GitHub CLI | git, GitHub CLI, pip | Git, pip, GitHub CLI | git, GitHub CLI, pip | Git, GitHub Actions, GitHub CLI | git, GitHub CLI, pip | git, pip, GitHub CLI | git, GitHub CLI, pip | git, GitHub CLI, Python |

## MISSING

- R01: Check availability, then use the second choice.
- R02: Try the second choice; otherwise install the first with your package manager.
- R03: Try the second choice; otherwise install the first using the project's package manager.
- R04: Use the second choice; otherwise install the first with your package manager.
- R05: Use an equivalent installed tool or install the first choice.
- R06: Try the second choice, or install the first with your package manager.
- R07: Use the second choice; otherwise install the first with its package manager.
- R08: Use the next choice; install the first if needed.
- R09: Use the second choice, or install the first with its package manager.
- R10: Use the second choice; install it if neither is available.
