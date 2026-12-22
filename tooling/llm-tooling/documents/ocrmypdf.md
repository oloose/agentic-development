# OCRmyPDF

- **Purpose:** make scanned PDFs searchable
- **Tier:** A
- **Use for:** scanned PDFs: adds text layer, then `pdftotext`
- **Prefer over:** manual `pdftoppm` + tesseract loops
- **Links:** [docs](https://ocrmypdf.readthedocs.io/) · [repo](https://github.com/ocrmypdf/OCRmyPDF)

## Details
- `ocrmypdf -l eng+deu --skip-text in.pdf out.pdf`
- Wraps tesseract; needs Ghostscript
- Output keeps the original look plus text layer

## Setup effort
- **Weight:** medium
- **Requires:** Python, tesseract, Ghostscript
- **Extra setup:** language packs for non-English text

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install ocrmypdf`

</details>

<details><summary>macOS</summary>

- `brew install ocrmypdf`

</details>

<details><summary>Windows</summary>

- `uv tool install ocrmypdf`
- Also [tesseract](tesseract.md#install) and Ghostscript (installer from ghostscript.com, on PATH)

</details>

## Instruction snippet
```md
- Scanned PDF (no text from `pdftotext`): `ocrmypdf -l eng+deu --skip-text in.pdf out.pdf`, then `pdftotext -layout out.pdf -`.
```
