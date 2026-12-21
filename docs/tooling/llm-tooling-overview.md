# LLM Tooling Overview: Which Tools Should Be Available to an Agent

Goal: know which tools an LLM agent is most familiar with, and which to install in a given environment so the agent can work with files, the filesystem, search, data, documents and images efficiently.

Source: condensed from the [research log](research-log.md). The claims about what models "know best" are the model's own estimate, not measured from training data. Treat them as a heuristic.

## What LLMs know best

Models are most fluent with whatever appears most in public code, docs and Q&A sites: old, widely used tools with 10 to 25 years of material behind them. They get the flags right reliably.

- **Shell and system:** grep, sed, awk, find, xargs, git, curl, jq, file
- **Documents and media:** pandoc, tesseract, `soffice --convert-to`, pdftotext (poppler), ImageMagick, exiftool, ffmpeg
- **Python:** Pillow, pypdf, pdfplumber, python-docx, openpyxl

Newer tools (docling, marker, markitdown, qsv, ast-grep, and recent Rust CLIs generally) are known less reliably. Models know they exist but are more likely to guess wrong flags or use outdated APIs. Mitigation: have the agent run `--help` first, or put a usage example in `AGENTS.md` / `CLAUDE.md`.

## Recommended toolkit

| Area | Tools |
|---|---|
| Search and navigation | ripgrep (`rg`), fd, ast-grep (`sg`), universal-ctags / tree-sitter CLI, tree, tokei / cloc |
| Structured data | jq, yq, DuckDB (best overall), sqlite3, qsv, Miller (`mlr`), csvkit, jc |
| Documents | file, pandoc, poppler (`pdftotext`, `pdfinfo`), qpdf, LibreOffice headless, tesseract / ocrmypdf, docling (complex PDFs), markitdown |
| Images and media | ImageMagick, exiftool, tesseract, ffmpeg (video frames), pdftoppm, zbar, OpenCV, libvips, rsvg-convert |
| Dev workflow | gh, uv, shellcheck, difftastic, repomix / gitingest |

### Search and navigation

- **ripgrep (rg):** the biggest upgrade over grep. Fast, respects `.gitignore`. Claude Code's own search is built on it.
- **fd:** a saner `find`.
- **ast-grep (sg):** searches and rewrites code by syntax instead of regex, so refactors are safer.
- **universal-ctags / tree-sitter CLI:** symbol lookups without reading whole files.
- **tree, tokei, cloc:** quick repo overview.

### Structured and tabular data

All of these let an agent ask questions of tabular data (CSV, JSON, Parquet, Excel) and get back only the answer, instead of reading a whole file into context or writing a throwaway script.

- **DuckDB:** in-process analytics database that runs SQL directly on files with no import step, for example `duckdb -c "SELECT country, sum(revenue) FROM 'sales.csv' GROUP BY 1"`. Works on CSV, Parquet, JSON and globs like `'logs/*.json'`, and can join across formats. The most powerful option, and models write SQL very well. DuckDB alone covers most needs.
- **SQLite:** embedded database in a single file. Less suited to ad-hoc queries on raw files (import first), but a good working store over many steps. Also, many apps, phones and browsers store data in SQLite files the agent can open directly.
- **Miller (`mlr`):** awk, sed and cut combined, but aware of field names in CSV, TSV and JSON. Best for reshaping and format conversion, for example `mlr --icsv --ojson filter '$age > 30' then sort -f name data.csv`.
- **qsv:** very fast Rust CSV toolkit (successor to xsv) with `stats`, `frequency`, `search`, `sample`, `dedup`. Ideal for a first look at an unknown file, even gigabytes in size.
- **csvkit:** older Python suite (`csvlook`, `csvstat`, `csvcut`, `csvsql`, `in2csv`). Slower, but well documented and very familiar to models. `in2csv` is handy for Excel files.
- **jq / yq:** JSON, and YAML / TOML / XML.
- **jc:** turns the output of `ls`, `ps`, `dig` and similar commands into JSON.

### Documents

| Tool | Needs ML models? | Notes |
|---|---|---|
| file | No | Detects type by magic bytes, not extension. Already on nearly every Linux and macOS system. |
| pandoc | No | Single binary. Converts Markdown, HTML, DOCX, EPUB, LaTeX. Cannot read PDFs. Writing PDFs needs a LaTeX engine (TeX Live, Tectonic) or another PDF engine. |
| LibreOffice (headless) | No | Large install (hundreds of MB). Handles DOC, XLS, PPT, ODT, RTF and converts to DOCX or PDF. Parallel headless runs collide over the shared profile, so give each its own: `-env:UserInstallation=file:///tmp/lo_$$`. |
| poppler-utils | No | `pdftotext`, `pdfinfo`, `pdftoppm`. |
| tesseract | No | Native binary with small trained data files per language. English is often the only default, so install extra packs (e.g. `tesseract-ocr-deu` on Debian/Ubuntu, `tesseract-lang` on macOS). |
| ocrmypdf | No | Wraps tesseract to make scanned PDFs searchable. Also needs Ghostscript. |
| docling (IBM, MIT) | Yes | Needs Python and PyTorch. Layout and table-structure models download from Hugging Face on first run (a few hundred MB). OCR via EasyOCR, RapidOCR or tesseract. Fine on CPU, faster on GPU or Apple Silicon. |
| marker | Yes | Needs Python and PyTorch, uses Surya OCR and layout models (a few GB). Usable on CPU but slow. Optional `--use_llm` mode calls an LLM (cloud or local via Ollama). Model weights carry commercial-use restrictions, so check the current license. |
| markitdown | No (by default) | Plain Python. An LLM is optional, for describing images, and so is Azure Document Intelligence. |

No local LLM is needed anywhere. Only docling and marker use ML models, and they download them automatically.

### Images and media

Modern LLMs can usually look at an image directly, so the main tool is a way to hand the image to the model, such as a file-read tool that accepts PNG or JPG. The CLI tools prepare the image or extract what vision cannot.

- **ImageMagick (`magick`, `identify`):** resize, crop, convert, read dimensions. Downscale to about 1500 px on the long edge, since huge images waste tokens or get rejected. Cropping and zooming helps with small text.
- **Pillow (Python):** the same in a script, plus pixel-level checks.
- **exiftool:** metadata (camera, date, GPS, software).
- **tesseract:** exact, fast, free OCR for clean printed text and large batches. Vision models are often better on messy photos, handwriting and screenshots.
- **ffmpeg:** extract video frames (`-vf fps=1`) to view as images.
- **pdftoppm (poppler):** render PDF pages to PNG so the model sees the page layout.
- **zbar (`zbarimg`):** QR codes and barcodes, which vision models often get wrong.
- **OpenCV (Python):** edge detection, template matching, measurements.
- **libvips:** like ImageMagick, much faster on huge images.
- **rsvg-convert / cairosvg:** render SVG to PNG to check results.
- **oxipng / pngquant:** shrink files before upload.

### Dev workflow

- **gh:** GitHub CLI.
- **uv:** Python package and tool management. Use `uv tool install docling` to keep PyTorch isolated from other projects.
- **shellcheck:** shell script linting.
- **difftastic:** structural diffs.
- **repomix / gitingest:** pack a repo into a single context-friendly file.

## Which tool for which task

| Task | Reach for |
|---|---|
| Unknown file | `file` |
| DOCX, HTML, EPUB | `pandoc -t gfm` |
| Legacy DOC, PPT, XLS, RTF | `soffice --headless --convert-to docx` (or `pdf`), then pandoc |
| PDF with text layer, simple layout | `pdftotext -layout` |
| PDF with tables, columns, complex layout | docling |
| Scanned PDF or images | `ocrmypdf`, then `pdftotext` (docling also works when layout matters) |
| Mixed bag of Office files | markitdown (convenient one-liner) |
| Big CSV or JSON | DuckDB (profile with qsv first) |
| Images | View directly; use ImageMagick, exiftool, tesseract, zbar, OpenCV for resizing, metadata, exact OCR, barcodes, measurements |

Pattern: reach for the well-known, fast tools first and escalate to docling only when the output is visibly messy.

## How agents behave when a tool is missing

A missing tool returns `command not found` (exit code 127). The agent reads it like any other output and works around it, so it usually costs a wasted turn rather than breaking the task.

Typical reactions:

1. **Fall back** to a known tool: `grep -rn` for rg, `find` for fd, a few lines of Python for jq. Most common.
2. **Try to install** via apt, brew, pip, cargo or npm. Depends on permissions: a sudo prompt can hang the command, and a sandbox without network just fails.
3. **Check first** with `command -v rg || which rg`. Well-prompted agents do this in unfamiliar environments.

Some harnesses sidestep this. Claude Code ships its own `rg` binary, so its built-in search works even when `rg` is not on PATH.

Failure modes:

- Clumsy fallbacks: `grep -r` ignores `.gitignore` and can dump `node_modules` or build output into context.
- Unwanted installs of packages nobody asked for.
- Repeated install attempts when one quick "not available" decision would be better.

## Recommendations

- **List installed tools in `AGENTS.md` / `CLAUDE.md`**, along with a rule such as "Do not install packages without asking." Agents default to grep and find unless told that rg, fd and DuckDB exist. Example:
  `Available: rg, fd, jq, duckdb, pandoc. Do not install packages without asking.`
- **Set explicit permission rules** for package managers (apt, brew) instead of relying on the model's judgment.
- **Make setup reproducible** with a Brewfile, devcontainer or Nix flake so every machine or sandbox has the same tools.
- **Prefer non-interactive tools with JSON output.** fzf, less, htop and other TUIs are useless to an agent.
- **Keep output small.** Use `--max-count`, `--limit` or JSON modes. Saving context matters more than saving time.
- **Add usage examples for newer tools** (docling, qsv, ast-grep, markitdown) to `AGENTS.md`, or have the agent run `--help` first.

## Open items

- Turn the toolkit into a one-shot install script per OS (Linux apt, macOS brew) and per workload (code, documents, data).
- Verify the claims above against current tool versions and licenses (notably marker's weights license and docling's current CLI).
