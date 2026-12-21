# OCRmyPDF

- **Purpose:** make scanned PDFs searchable
- **Tier:** A
- **Use for:** scanned PDFs: adds text layer, then `pdftotext`
- **Prefer over:** manual `pdftoppm` + tesseract loops

## Details
- `ocrmypdf -l eng+deu --skip-text in.pdf out.pdf`
- Wraps tesseract; needs Ghostscript
- Output keeps the original look plus text layer

## Install
- `sudo apt install ocrmypdf`
- `brew install ocrmypdf`

## Instruction snippet
```md
- Scanned PDF (no text from `pdftotext`): `ocrmypdf -l eng+deu --skip-text in.pdf out.pdf`, then `pdftotext -layout out.pdf -`.
```
