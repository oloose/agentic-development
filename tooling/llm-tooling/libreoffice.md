# LibreOffice (headless)

- **Purpose:** Office format conversion
- **Tier:** A
- **Use for:** legacy/complex Office (DOC, XLS, PPT, ODT, RTF) to DOCX/PDF/CSV, then pandoc
- **Prefer over:** nothing comparable; only option for legacy binary formats

## Details
- `soffice --headless --convert-to docx --outdir out f.doc`
- Parallel runs collide on the profile: add `-env:UserInstallation=file:///tmp/lo_$$`
- Large install (hundreds of MB), slow startup
- Install only if Office files are in scope

## Install
- `sudo apt install libreoffice-core libreoffice-writer libreoffice-calc libreoffice-impress`
- `brew install --cask libreoffice`

## Instruction snippet
```md
- Convert Office files with `soffice -env:UserInstallation=file:///tmp/lo_$$ --headless --convert-to <docx|pdf|csv> --outdir <dir> <file>`, then use pandoc/pdftotext.
```
