# LLM Tooling Overview

Best tool per need. Tiers: **S** very recommended, **A** recommended, **B** situational, **C** niche/fallback. Unlinked tools are preinstalled or classic fallbacks without a page.

## Search and navigation

| Need | S | A | B | C |
|---|---|---|---|---|
| Search text/code | [rg](search/rg.md) | | grep | |
| Find files | | [fd](search/fd.md) | find | |
| Directory structure | | [fd](search/fd.md) (`-t d -d 2`) | | |
| Syntax-aware code rewrites | | | | [ast-grep](search/ast-grep.md) |
| Detect file type | [file](search/file.md) | | | |
| Read archives (tar, zip, 7z) | | [tar](search/tar.md) | [unzip](search/unzip.md) (zip on Linux), [7z](search/7z.md) (7z/rar on Linux, encrypted) | |

## Structured data

| Need | S | A | B | C |
|---|---|---|---|---|
| JSON | [jq](data/jq.md) | | | |
| YAML/TOML/XML | | [yq](data/yq.md) | | |
| Query/profile/reshape/convert CSV, Parquet, JSON, Excel | [duckdb](data/duckdb.md) | | | |
| SQLite files, persistent working data | | [sqlite3](data/sqlite3.md) | | |

## Documents and PDF

| Need | S | A | B | C |
|---|---|---|---|---|
| DOCX/HTML/EPUB/ODT/RTF to Markdown | [pandoc](documents/pandoc.md) | | | |
| Any file or web page to Markdown, one tool | | [markitdown](documents/markitdown.md) | | |
| PPTX/XLSX to Markdown | | [markitdown](documents/markitdown.md) | | |
| Web page to Markdown | | | [defuddle](documents/defuddle.md), [markitdown](documents/markitdown.md) (table-heavy pages) | trafilatura |
| Legacy DOC/XLS/PPT | | [libreoffice](documents/libreoffice.md) | | antiword (DOC only) |
| Create/edit DOCX/XLSX/PPTX | | [python-docx, openpyxl, python-pptx](documents/python-office.md) | | |
| Render PDF pages | [poppler](documents/poppler.md) (`pdftoppm`) | | [pdfplumber](documents/pdfplumber.md) (no poppler) | |
| PDF with text layer, simple layout | [poppler](documents/poppler.md) | | | |
| PDF with tables/complex layout | | [pdfplumber](documents/pdfplumber.md) (tables), [docling](documents/docling.md) (layout) | | |
| Scanned PDF | | [ocrmypdf](documents/ocrmypdf.md) | | |
| OCR on images | [tesseract](documents/tesseract.md) | | | |
| Split/merge/decrypt PDF | | | [qpdf](documents/qpdf.md) | |

```mermaid
flowchart TD
  A[Unknown file] --> B[file]
  B -->|DOCX/HTML/EPUB/ODT/RTF| C[pandoc -t gfm]
  B -->|DOC| D[soffice --convert-to docx] --> C
  B -->|PPTX/XLSX/mixed| M[markitdown]
  B -->|PPT/XLS| O[soffice --convert-to pptx/xlsx] --> M
  B -->|PDF| E[pdftotext -layout]
  E -->|no text: scanned| F[ocrmypdf] --> E
  E -->|tables garbled| P[pdfplumber]
  E -->|columns/layout garbled| G[docling]
  P -->|still bad| G
  B -->|image| I[view directly / tesseract]
  B -->|CSV/JSON/Parquet| J[duckdb]
```

## Images, audio, video

| Need | S | A | B | C |
|---|---|---|---|---|
| Inspect/resize/crop/convert images | [imagemagick](media/imagemagick.md) | | | |
| Metadata | | [exiftool](media/exiftool.md) | | |
| QR/barcodes | | | [zbar](media/zbar.md) | |
| Measurement, template matching | | | [opencv](media/opencv.md) | |
| Video/audio | [ffmpeg](media/ffmpeg.md) | | | |

## Development workflow

| Need | S | A | B | C |
|---|---|---|---|---|
| GitHub | [gh](dev/gh.md) | | | |
| Python packages/tools | | [uv](dev/uv.md) | pip | |
| Lint shell scripts | | [shellcheck](dev/shellcheck.md) | | |
| Rule-based security/bug scan | | | [semgrep](dev/semgrep.md) | |
