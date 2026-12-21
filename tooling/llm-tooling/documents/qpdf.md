# qpdf

- **Purpose:** PDF structure operations
- **Tier:** B
- **Use for:** split/merge/rotate/decrypt/repair PDFs, page selection
- **Prefer over:** Python PDF scripts for simple operations
- **Links:** [docs](https://qpdf.readthedocs.io/) · [repo](https://github.com/qpdf/qpdf)

## Details
- `qpdf in.pdf --pages . 1-5 -- out.pdf`, `qpdf --decrypt in.pdf out.pdf`
- Not for text extraction

## Setup effort
- **Weight:** light
- **Requires:** system package
- **Extra setup:** none

## Install
- `sudo apt install qpdf`
- `brew install qpdf`

## Instruction snippet
```md
- Split/merge/decrypt PDFs with `qpdf` (e.g. `qpdf in.pdf --pages . 1-5 -- out.pdf`).
```
