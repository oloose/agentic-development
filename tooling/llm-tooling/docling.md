# docling

- **Purpose:** PDF/document to Markdown with layout and tables
- **Tier:** A (vs. marker: C, markitdown: B)
- **Use for:** PDFs with tables, columns, complex layout; escalate here when `pdftotext` output is messy
- **Prefer over:** marker (lighter, MIT license)

## Details
- `docling f.pdf --to md --output out/`
- IBM, MIT license; Python + PyTorch
- Downloads layout and table models from Hugging Face on first run (few hundred MB)
- OCR via EasyOCR/RapidOCR/tesseract; CPU works, GPU/Apple Silicon faster
- Slower than poppler; newer tool, run `docling --help` first
- Install isolated so PyTorch does not clash with project environments

## Install
- `uv tool install docling`

## Instruction snippet
```md
- For PDFs with tables/complex layout: `docling <file> --to md --output <dir>` (slow, downloads models on first run). Try `pdftotext -layout` first for simple PDFs.
```
