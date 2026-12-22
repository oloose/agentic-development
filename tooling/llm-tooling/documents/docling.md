# docling

- **Purpose:** PDF/document to Markdown with layout and tables
- **Tier:** A
- **Use for:** PDFs with tables, columns, complex layout; escalate here when `pdftotext` or `pdfplumber` output is messy
- **Prefer over:** nothing by default; try `pdftotext` and `pdfplumber` first (faster, no models)
- **Links:** [docs](https://docling-project.github.io/docling/) · [repo](https://github.com/docling-project/docling)

## Details
- `docling f.pdf --to md --output out/`
- IBM, MIT license; Python + PyTorch
- Downloads layout and table models from Hugging Face on first run (few hundred MB)
- OCR via EasyOCR/RapidOCR/tesseract; CPU works, GPU/Apple Silicon faster
- Slower than poppler; newer tool, run `docling --help` first
- Install isolated so PyTorch does not clash with project environments

## Setup effort
- **Weight:** heavy
- **Requires:** Python, PyTorch, a few hundred MB of models
- **Extra setup:** models download on first run (network); install isolated

## Install
<details><summary>Linux</summary>

- `uv tool install docling`

</details>

<details><summary>macOS</summary>

- `uv tool install docling`

</details>

<details><summary>Windows</summary>

- `winget install astral-sh.uv`, then `uv tool install docling`

</details>

## Instruction snippet
```md
- For PDFs with tables/complex layout: `docling <file> --to md --output <dir>` (slow, downloads models on first run). Try `pdftotext -layout` first for simple PDFs.
```
