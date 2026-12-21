# Research Log: Tooling for AI Agents Working With Files

Original discussion with an LLM, kept as the source for the [overview](llm-tooling-overview.md). The answers are the model's own view, not verified against training data or current tool docs.

---

## Question 1: Context

I am looking into tooling for AI that optimizes how an AI agent works with files, filesystem, file types, search, lookups etc.
I already discovered that LLMs are trained on certain tools like grep and that tools like jq support depends on the operating system and setup. I also looked into markitdown for text extraction from the most common file types.
What other tools do you know that are very helpful to have installed on one's system so an LLM can use them to get stuff done? What tools are you and other LLMs most trained on to optimize an LLM's workflow?

### Answer

Models are most fluent with whatever shows up most in public code, docs and Q&A sites. That means POSIX coreutils (grep, sed, awk, find, xargs), git, curl, jq and Python. Newer tools with lots of online usage are also well known. I can't see my exact training mix, but these are the tools I and other agents reach for reliably.

**Search and navigation**

- ripgrep (rg): the biggest upgrade. It's fast, respects .gitignore, and Claude Code's own search is built on it.
- fd: a saner find.
- ast-grep (sg): searches and rewrites code by syntax rather than regex, so it's safer for refactors.
- universal-ctags / tree-sitter CLI: symbol lookups without reading whole files.
- tree, tokei or cloc: a quick overview of a repo.

**Structured data**

- jq, plus yq for YAML, TOML and XML.
- DuckDB: SQL straight over CSV, Parquet and JSON files. It's very effective for agents, because one query replaces pages of output.
- sqlite3, miller (mlr), qsv or csvkit.
- jc: turns the output of ls, ps, dig and similar commands into JSON.

**Documents and media**

- pandoc: converts between nearly any two document formats.
- poppler-utils (pdftotext, pdfinfo) and qpdf for PDFs.
- docling or marker: better than markitdown on complex PDFs (tables, layout).
- tesseract / ocrmypdf for scanned files.
- LibreOffice headless (soffice --convert-to) for Office formats.
- ffmpeg, ImageMagick, exiftool.
- file: detects what a file really is.

**Dev workflow**

- gh (GitHub CLI), uv for Python, shellcheck.
- difftastic for structural diffs.
- repomix or gitingest: packs a repo into a single context-friendly file.

**Tips that matter as much as the tools**

- List the tools in AGENTS.md or CLAUDE.md. Agents default to grep and find unless told that rg, fd and DuckDB are installed.
- Prefer non-interactive tools with JSON output. fzf, less, htop and TUIs are useless to an agent.
- Watch output size. Tools with --max-count, --limit or a JSON mode keep context lean, and that saves more tokens than speed does.

If you tell me your OS and the main kinds of work (code, documents, data), I can turn this into a one-shot install script.

---

## Question 2: Missing tools

Great list. What does an LLM do if it looks for a tool like rg but discovers it's not installed?

### Answer

Usually the shell returns `rg: command not found` (exit code 127). The agent reads that error like any other output and works around it, so a missing tool costs a wasted turn but rarely breaks the task.

**What usually happens next**

- Falls back to a tool it knows exists: `grep -rn` for rg, `find` for fd, or a few lines of Python for jq. This is the most common path.
- Tries to install it with apt, brew, pip, cargo or npm, depending on the OS it detects. Whether that works depends on permissions. A sudo password prompt can hang the command, and in a sandbox without network access the install simply fails.
- Checks first. Well-prompted agents run `command -v rg || which rg` before relying on a tool, especially in an unfamiliar environment.

Some harnesses avoid the problem entirely. Claude Code, for example, ships its own rg binary, so its built-in search tool works even when rg isn't on your PATH.

**Where it goes wrong**

- Fallbacks can be clumsy. `grep -r` doesn't respect .gitignore, so it can dump node_modules or build output into the context window.
- Unwanted installs. The agent may install packages you didn't ask for, unless your permission settings require approval.
- Repeated attempts. It can retry several install methods when one quick "not available" decision would be better.

**How to make it smooth**

- Write down what's installed. One line in AGENTS.md or CLAUDE.md does it, e.g. "Available: rg, fd, jq, duckdb, pandoc. Do not install packages without asking." This prevents both the guessing and the unwanted installs.
- Set permission rules. Allow or deny apt and brew explicitly rather than relying on the model's judgment.
- Keep setup reproducible with a Brewfile, a devcontainer or a Nix flake, so every machine or sandbox has the same tools.

---

## Question 3: Tabular data tools

In what way do duckdb, sqlite, miller, qsv, csvkit help, what do they do?

### Answer

All five let an agent ask questions of tabular data (CSV, JSON, Parquet, Excel) with one command and get back only the answer. Without them, the agent has to read the whole file into its context or write a throwaway Python script. Reading a 50 MB CSV is impossible and slow even when it fits, while a query returns a few rows.

- **DuckDB** is an in-process analytics database that runs SQL directly on files, with no import step. `duckdb -c "SELECT country, sum(revenue) FROM 'sales.csv' GROUP BY 1"` works on CSV, Parquet, JSON and even globs like `'logs/*.json'`. It's fast on large files and can join across formats. It's the most powerful of the five, and models write SQL very well.
- **SQLite** is the classic embedded database: a single file holding persistent tables. It's less suited to ad-hoc queries on raw files (you import first), but it's great as a working store. An agent can load data once, then query, update and index it over many steps. It's also everywhere: phones, browsers and many apps store their data in SQLite files the agent can open directly.
- **Miller (mlr)** is like awk, sed and cut combined, but it understands field names in CSV, TSV and JSON. For example, `mlr --icsv --ojson filter '$age > 30' then sort -f name data.csv` filters, sorts and converts to JSON in one step. It's best for reshaping and converting rather than analysis.
- **qsv** is a very fast CSV toolkit written in Rust (a successor to xsv). It has commands like `qsv stats`, `qsv frequency`, `qsv search`, `qsv sample` and `qsv dedup`. It's ideal for a first look at an unknown file: `qsv stats` gives column types, min/max and null counts in seconds, even on gigabyte files.
- **csvkit** is an older Python suite: csvlook, csvstat, csvcut, csvsql, and in2csv, which converts Excel or JSON to CSV. It's slower but well documented and very familiar to models.

In practice: DuckDB alone covers most needs. Add qsv for quick profiling of big files and Miller for format juggling. csvkit is optional if you already have the other two, though in2csv is handy for Excel files.

---

## Question 4: Document toolkit requirements

So for documents I would use pandoc, docking, marker, file, libre office and tesseract? What are their requirements, do they need any local model or something else?

### Answer

Yes, that's a solid document toolkit (you mean docling). Only docling and marker use machine-learning models, and they download them automatically. No LLM is needed for any of them, and nothing has to be set up separately.

**No models needed**

- **file** is a tiny utility already on nearly every Linux and macOS system. It identifies files by their content ("magic bytes"), not their extension.
- **pandoc** is a single binary, typically from a package manager or as a download. It converts Markdown, HTML, DOCX, EPUB, LaTeX and more between each other. Two catches: it can't read PDFs, and writing PDFs needs a LaTeX engine (e.g. TeX Live or the lighter Tectonic) or another PDF engine.
- **LibreOffice** runs headless with no model, but it's a big install (hundreds of MB). It handles DOC, XLS, PPT, ODT and RTF, and converts them to DOCX or PDF. One gotcha: parallel headless runs collide over the shared user profile, so give each run its own profile with `-env:UserInstallation=file:///tmp/lo_$$`.
- **tesseract** is a native binary with no LLM. It ships small trained data files for each language, and English is often the only default. In Germany you'll want the German pack, e.g. `tesseract-ocr-deu` on Debian/Ubuntu or `tesseract-lang` on macOS. ocrmypdf, which wraps tesseract to make scanned PDFs searchable, also needs Ghostscript.

**Uses local models (Python)**

- **docling** (IBM, MIT license) needs Python and PyTorch. It runs a layout-detection model and a table-structure model, which download from Hugging Face on first run (a few hundred MB). OCR runs through an engine like EasyOCR, RapidOCR or tesseract. It runs fine on a CPU, while a GPU or Apple Silicon makes it much faster. Optional vision-language models (e.g. granite-docling) give better results on hard layouts.
- **marker** needs Python and PyTorch and uses the Surya OCR and layout models, which are larger, around a few GB. It's usable on a CPU but slow, so a GPU is recommended. An optional `--use_llm` mode calls an LLM (cloud, or local via Ollama) to clean up tables and forms. Its model weights carry commercial-use restrictions, so check its current license if this is for business use.
- **markitdown** is plain Python with no models by default. An LLM is optional, for describing images, and so is Azure Document Intelligence.

**Practical setup:** Install file, pandoc, LibreOffice, tesseract (plus German) and ocrmypdf through your package manager. Put docling or marker in their own environment with `uv tool install docling`, so PyTorch doesn't clash with other Python projects. Most people need only one of the two. Start with docling for its license and lighter footprint, and add marker only if docling struggles with your PDFs.

---

## Question 5: What do LLMs know best for document extraction?

Which one of those is an LLM most trained on, which would it prefer to use for document extraction purposes?

### Answer

The ones I and other LLMs know best are the old, widely used tools: file, pandoc, tesseract, LibreOffice's `soffice --convert-to`, and pdftotext from poppler. They've been around for 10-25 years, with huge amounts of Stack Overflow answers, scripts and docs behind them, so models get their flags right reliably. Python libraries like pypdf, pdfplumber, python-docx and openpyxl belong in the same category.

docling, marker and markitdown are recent (2024 onward), so they show up much less in training data. Models know they exist and roughly what they do, but are more likely to guess wrong flags or use outdated APIs, especially since these tools still change quickly. An agent should run `--help` first, or you can put a usage example in your AGENTS.md.

What I'd pick depends on the document:

- Unknown file: `file` first, to see what it really is.
- DOCX, HTML, EPUB: `pandoc -t gfm`. It's fast and keeps headings and lists.
- Legacy DOC, PPT, XLS, RTF: `soffice --headless --convert-to docx` (or pdf), then pandoc.
- PDF with a text layer, simple layout: `pdftotext -layout`. It's instant and good enough most of the time.
- PDF with tables, columns or complex layout: docling. It's slower, but its structure and tables come out far better.
- Scanned PDF or images: ocrmypdf to add a text layer, then pdftotext. docling also works if the layout matters.
- Mixed bag of Office files: markitdown is a convenient one-liner.

So the pattern is to reach for the well-known, fast tools first and escalate to docling only when the output is visibly messy. That's what an agent with all of these installed will naturally tend to do too.

---

## Question 6: Image analysis

What for image analysis which tools do LLMs prefer?

### Answer

Modern LLMs can usually look at an image directly, so the main tool is a way to hand the image to the model, such as a file-read tool that accepts PNG or JPG. The CLI tools are for preparing the image or extracting what vision can't.

**Most familiar to models**

- **ImageMagick** (magick, identify): resize, crop, convert, and read dimensions and format. Resizing matters because huge images waste tokens or get rejected, so downscale to about 1500 px on the long edge. Cropping into a region and zooming helps with small text.
- **Pillow** (Python): the same tasks in a script, plus pixel-level checks.
- **exiftool**: metadata such as camera, date, GPS and software. It's often the quickest way to answer "where and when was this taken?"
- **tesseract**: OCR for clean printed text. Vision models are often better on messy photos, handwriting and screenshots, but tesseract is exact, fast and free for large batches.
- **ffmpeg**: pulls frames from video (`-vf fps=1`) so the model can view them as images.
- **pdftoppm** (poppler): renders PDF pages to PNG, so the model can see the layout of a page directly.

**Less common but useful**

- **OpenCV** (Python): edge detection, template matching and measuring things in images.
- **rsvg-convert** or **cairosvg**: render SVGs to PNG so the model can check the result.
- **zbar** (zbarimg): reads QR codes and barcodes, which vision models often get wrong.
- **libvips** (vips): like ImageMagick but much faster on huge images.
- **oxipng** or **pngquant**: shrink files before upload.

**Typical agent workflow**

1. Run `identify` or `exiftool` to learn the size, format and metadata.
2. Downscale or crop with ImageMagick if needed.
3. Look at the image directly.
4. Use tesseract, zbar or OpenCV only for exact text, codes or measurements.

The same rule applies as with documents: the agent reaches for ImageMagick, exiftool and tesseract first because they have decades of examples online. A line in AGENTS.md saying which are installed saves guesswork.

---

## Question 7: Consolidated summary

Review what we talked about so far and what tools are useful for an LLM and what an LLM knows most about and create me a concise overview of it again.

### Answer

**What LLMs know best**

The old, widely used tools: grep, sed, awk, find, xargs, git, curl, jq, file, pandoc, tesseract, soffice --convert-to, pdftotext, ImageMagick, exiftool, ffmpeg and Python (Pillow, pypdf, pdfplumber, python-docx, openpyxl). They have 10 to 25 years of docs and Q&A behind them, so models get the flags right. Newer tools (docling, marker, markitdown, qsv, ast-grep) are known less reliably, so an agent should run `--help` first.

**Recommended toolkit**

| Area | Tools |
|---|---|
| Search and navigation | ripgrep, fd, ast-grep, ctags, tree, tokei |
| Structured data | jq, yq, DuckDB (best overall), sqlite3, qsv, Miller, csvkit, jc |
| Documents | file, pandoc, poppler (pdftotext), LibreOffice headless, tesseract / ocrmypdf, docling (complex PDFs), markitdown |
| Images | ImageMagick, exiftool, tesseract, ffmpeg (video frames), pdftoppm, zbar, OpenCV |
| Dev workflow | gh, uv, shellcheck, difftastic, repomix |

**Requirements**

- Only docling and marker use ML models. They need Python and PyTorch, and they download a few hundred MB to a few GB on first run. A CPU works, but a GPU is faster.
- Everything else is a plain binary with no models. LibreOffice is a large install, pandoc needs LaTeX for PDF output, and tesseract needs language packs (add German).
- No local LLM is needed anywhere. markitdown and marker's `--use_llm` mode are optional.

**Which tool for which task**

- Unknown file: `file`.
- DOCX, HTML, EPUB: `pandoc -t gfm`.
- Legacy Office files: `soffice --headless --convert-to`, then pandoc.
- Simple PDF: `pdftotext -layout`.
- PDF with tables or complex layout: docling.
- Scans: ocrmypdf, then pdftotext.
- Big CSV or JSON: DuckDB (profile with qsv first).
- Images: look at the image directly, and use the tools above for resizing, metadata, exact OCR, barcodes and measurements.

**How agents behave and how to help them**

- If a tool is missing (command not found), the agent falls back to something like `grep -r`, tries to install it, or checks `command -v` first.
- List the installed tools in AGENTS.md or CLAUDE.md, along with a rule like "don't install packages without asking".
- Prefer non-interactive tools with JSON output, and avoid TUIs like fzf or htop.
- Keep output small with limits, since saving context matters more than speed.
- Make setup reproducible with a Brewfile, devcontainer or Nix flake.
