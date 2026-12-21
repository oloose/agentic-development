# poppler-utils

- **Purpose:** PDF text extraction, info, page rendering
- **Tier:** S (simple PDFs; vs. docling: A for complex layouts)
- **Use for:** PDFs with a text layer; `pdftoppm` to render pages as images for vision
- **Prefer over:** docling/marker when layout is simple (instant)

## Details
- `pdftotext -layout f.pdf -` (stdout), `-f 1 -l 5` page range
- `pdfinfo f.pdf` (pages, metadata), `pdftoppm -png -r 100 -f 1 -l 1 f.pdf out` (page to PNG)
- No text output means scanned PDF: use ocrmypdf
- Poor on tables/multi-column: escalate to docling

## Install
- `sudo apt install poppler-utils`
- `brew install poppler`

## Instruction snippet
```md
- PDFs: `pdfinfo` then `pdftotext -layout <f> -` (use `-f/-l` for page ranges). If empty, it is scanned: use `ocrmypdf`. If tables/columns are garbled, use `docling`.
```
