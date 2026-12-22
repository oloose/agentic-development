# tesseract

- **Purpose:** OCR
- **Tier:** S
- **Use for:** exact text from clean printed scans/images, batch OCR
- **Prefer over:** vision model for large batches; vision is better for messy photos, handwriting, screenshots
- **Links:** [docs](https://tesseract-ocr.github.io/) · [repo](https://github.com/tesseract-ocr/tesseract)

## Details
- `tesseract img.png - -l eng+deu`; `--psm 6` for blocks, `--psm 11` sparse text
- Native binary, no LLM; needs language packs (English only by default)
- Add German: `tesseract-ocr-deu` / `tesseract-lang`
- Preprocess (grayscale, upscale, threshold) via ImageMagick for poor input

## Setup effort
- **Weight:** light
- **Requires:** binary plus language data
- **Extra setup:** install language packs beyond English

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install tesseract-ocr tesseract-ocr-deu`

</details>

<details><summary>macOS</summary>

- `brew install tesseract tesseract-lang`

</details>

<details><summary>Windows</summary>

- `winget install UB-Mannheim.TesseractOCR`
- Select German in the installer; add `C:\Program Files\Tesseract-OCR` to PATH

</details>

## Instruction snippet
```md
- OCR with `tesseract <img> - -l eng+deu`. For photos/handwriting prefer viewing the image directly.
```
