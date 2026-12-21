# pandoc

- **Purpose:** document format conversion
- **Tier:** S (vs. markitdown: B)
- **Use for:** DOCX, HTML, EPUB, ODT, LaTeX, RTF to Markdown; Markdown to other formats
- **Prefer over:** custom parsing scripts

## Details
- `pandoc -t gfm f.docx -o f.md`, `--extract-media=./media` for images
- Cannot read PDFs
- Writing PDF needs a PDF engine (TeX Live, Tectonic, wkhtmltopdf)
- Fast, single binary, flags well known
- Legacy DOC/PPT/XLS: convert with LibreOffice first

## Install
- `sudo apt install pandoc`
- `brew install pandoc`

## Instruction snippet
```md
- Convert DOCX/HTML/EPUB/ODT to Markdown with `pandoc -t gfm <file> -o <out>.md`. Not for PDFs.
```
