# markitdown

- **Purpose:** quick any-file to Markdown
- **Tier:** B (vs. pandoc: S for text docs, docling: A for PDFs)
- **Use for:** one-liner over mixed Office files (DOCX, PPTX, XLSX), HTML, etc.
- **Prefer over:** nothing for PDFs with complex layout; pandoc for DOCX/HTML

## Details
- `markitdown f.pptx > f.md`
- Microsoft, plain Python, no models by default
- LLM (image descriptions) and Azure Document Intelligence optional
- Newer tool: run `markitdown --help` first
- Covers PPTX/XLSX where pandoc is weak

## Install
- `uv tool install 'markitdown[all]'`

## Instruction snippet
```md
- Quick conversion of PPTX/XLSX/mixed files: `markitdown <file> > <out>.md`. Prefer pandoc for DOCX/HTML.
```
