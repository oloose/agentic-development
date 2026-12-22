# python-docx, openpyxl, python-pptx

- **Purpose:** create and edit Office files (Python)
- **Tier:** A
- **Use for:** generating or changing DOCX, XLSX, PPTX; reading structure (styles, cells, slides)
- **Prefer over:** converting to text when the Office file itself must change
- **Links:** python-docx [docs](https://python-docx.readthedocs.io/) · [repo](https://github.com/python-openxml/python-docx); openpyxl [docs](https://openpyxl.readthedocs.io/) · [repo](https://foss.heptapod.net/openpyxl/openpyxl); python-pptx [docs](https://python-pptx.readthedocs.io/) · [repo](https://github.com/scanny/python-pptx)

## Details
- `docx.Document()`, `openpyxl.load_workbook()`, `pptx.Presentation()`
- OOXML only: convert legacy DOC/XLS/PPT with LibreOffice first
- openpyxl does not calculate formulas; `data_only=True` returns cached values
- Saving an existing workbook can drop content openpyxl does not read
- Well known to models

## Setup effort
- **Weight:** light
- **Requires:** Python libraries
- **Extra setup:** none

## Install
<details><summary>Linux</summary>

- `uv add python-docx openpyxl python-pptx`
- One-off: `uv run --with python-docx --with openpyxl --with python-pptx script.py`

</details>

<details><summary>macOS</summary>

- `uv add python-docx openpyxl python-pptx`
- One-off: `uv run --with python-docx --with openpyxl --with python-pptx script.py`

</details>

<details><summary>Windows</summary>

- `winget install astral-sh.uv`, then `uv add python-docx openpyxl python-pptx`
- One-off: `uv run --with python-docx --with openpyxl --with python-pptx script.py`

</details>

## Instruction snippet
```md
- Create/edit Office files with `python-docx`, `openpyxl`, `python-pptx` via `uv run --with <pkg>`; work on a copy and reopen it to verify.
```
