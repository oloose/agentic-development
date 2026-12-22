# LibreOffice (headless)

- **Purpose:** Office format conversion
- **Tier:** A
- **Use for:** legacy Office to OOXML: DOC to DOCX (then pandoc), PPT/XLS to PPTX/XLSX (then markitdown); Office to PDF/CSV
- **Prefer over:** nothing comparable; only option for legacy binary formats
- **Links:** [docs](https://help.libreoffice.org/) · [repo (mirror)](https://github.com/LibreOffice/core)

## Details
- `soffice --headless --convert-to docx --outdir out f.doc`
- Parallel runs collide on the profile: add `-env:UserInstallation=file:///tmp/lo_$$`
- Large install (hundreds of MB), slow startup
- Install only if Office files are in scope

## Setup effort
- **Weight:** heavy
- **Requires:** office suite, hundreds of MB
- **Extra setup:** separate user profile per parallel run

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install libreoffice-core libreoffice-writer libreoffice-calc libreoffice-impress`

</details>

<details><summary>macOS</summary>

- `brew install --cask libreoffice`

</details>

<details><summary>Windows</summary>

- `winget install TheDocumentFoundation.LibreOffice`
- `soffice` is not on PATH: add `C:\Program Files\LibreOffice\program`

</details>

## Instruction snippet
```md
- Convert Office files with `soffice -env:UserInstallation=file:///tmp/lo_$$ --headless --convert-to <docx|pptx|xlsx|pdf|csv> --outdir <dir> <file>`, then use pandoc (DOCX), markitdown (PPTX/XLSX) or pdftotext (PDF).
```
