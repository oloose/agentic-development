# pandoc

- **Purpose:** document format conversion
- **Tier:** S
- **Use for:** DOCX, HTML, EPUB, ODT, LaTeX, RTF to Markdown; Markdown to other formats
- **Prefer over:** custom parsing scripts
- **Links:** [docs](https://pandoc.org/MANUAL.html) · [repo](https://github.com/jgm/pandoc)

## Details
- `pandoc -t gfm f.docx -o f.md`, `--extract-media=./media` for images
- Cannot read PDFs
- Writing PDF needs a PDF engine (TeX Live, Tectonic, Typst, WeasyPrint)
- Fast, single binary, flags well known
- PPTX/XLSX input needs pandoc 3.8.3 or later (apt: 3.1.3 on Ubuntu 24.04, 3.7 on 26.04); prefer markitdown: pandoc 3.9 dropped speaker notes and failed on an openpyxl-generated XLSX
- Legacy DOC: convert to DOCX with LibreOffice first; PPT/XLS: convert to PPTX/XLSX, then markitdown

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** PDF output needs a PDF engine (TeX Live is heavy)

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install pandoc`

</details>

<details><summary>macOS</summary>

- `brew install pandoc`

</details>

<details><summary>Windows</summary>

- `winget install JohnMacFarlane.Pandoc`

</details>

## Instruction snippet
```md
- Convert DOCX/HTML/EPUB/ODT to Markdown with `pandoc -t gfm <file> -o <out>.md`. Not for PDFs.
```
