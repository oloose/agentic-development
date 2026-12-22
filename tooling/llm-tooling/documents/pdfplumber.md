# pdfplumber

- **Purpose:** table and positioned text extraction from PDFs, page rendering (Python)
- **Tier:** A
- **Use for:** tables in PDFs with a text layer, text from a specific page region, rendering pages where poppler is missing
- **Prefer over:** parsing `pdftotext -layout` columns by hand
- **Links:** [repo and docs](https://github.com/jsvine/pdfplumber)

## Details
- `page.extract_tables()`, `page.extract_text()`, `page.crop((x0, top, x1, bottom))`
- Borderless tables: `extract_tables({"vertical_strategy": "text", "horizontal_strategy": "text"})`
- Page to image: `page.to_image(resolution=100).save("p.png")`, no system packages needed
- No OCR: run ocrmypdf first on scans
- No ML models, small install, MIT license
- Well known to models: first pick for tables in 82 of 90 answers of the [model tool survey](../_research/model-tool-survey/README.md)

## Setup effort
- **Weight:** light
- **Requires:** Python library, no models
- **Extra setup:** none

## Install
<details><summary>Linux</summary>

- `uv add pdfplumber`
- One-off: `uv run --with pdfplumber script.py`

</details>

<details><summary>macOS</summary>

- `uv add pdfplumber`
- One-off: `uv run --with pdfplumber script.py`

</details>

<details><summary>Windows</summary>

- `winget install astral-sh.uv`, then `uv add pdfplumber`
- One-off: `uv run --with pdfplumber script.py`

</details>

## Instruction snippet
```md
- Tables from a PDF with a text layer: `uv run --with pdfplumber python -c "import pdfplumber,sys,json; print(json.dumps([p.extract_tables() for p in pdfplumber.open(sys.argv[1]).pages]))" <file>`. No OCR.
- No poppler: render PDF pages with `uv run --with pdfplumber python -c "import pdfplumber,sys; [p.to_image(resolution=100).save(f'page{p.page_number}.png') for p in pdfplumber.open(sys.argv[1]).pages]" <file>`.
```
