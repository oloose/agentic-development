# poppler-utils

- **Purpose:** PDF text extraction, info, page rendering
- **Tier:** S
- **Use for:** PDFs with a text layer; `pdftoppm` to render pages as images for vision
- **Prefer over:** docling when layout is simple (instant)
- **Links:** [docs](https://poppler.freedesktop.org/) · [repo](https://gitlab.freedesktop.org/poppler/poppler)

## Details
- `pdftotext -layout f.pdf -` (stdout), `-f 1 -l 5` page range
- `pdfinfo f.pdf` (pages, metadata), `pdftoppm -png -r 100 -f 1 -l 1 f.pdf out` (page to PNG)
- No text output means scanned PDF: use ocrmypdf
- Poor on tables/multi-column: escalate to pdfplumber (tables) or docling (layout)

## Setup effort
- **Weight:** light
- **Requires:** system package
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install poppler-utils`

</details>

<details><summary>macOS</summary>

- `brew install poppler`

</details>

<details><summary>Windows</summary>

- `winget install oschwartz10612.Poppler`

</details>

## Instruction snippet
```md
- PDFs: `pdfinfo` then `pdftotext -layout <f> -` (use `-f/-l` for page ranges). If empty, it is scanned: use `ocrmypdf`. If tables are garbled use `pdfplumber`; if columns/layout are garbled use `docling`.
```
