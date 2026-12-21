# marker

- **Purpose:** PDF to Markdown (ML-based)
- **Tier:** C (vs. docling: A)
- **Use for:** only if docling fails on specific PDFs
- **Prefer over:** nothing; docling first

## Details
- `marker_single f.pdf --output_dir out/`
- Python + PyTorch, Surya models (a few GB); slow on CPU, GPU recommended
- Optional `--use_llm` (cloud or local via Ollama) cleans tables/forms
- Model weights have commercial-use restrictions: check current license

## Install
- `uv tool install marker-pdf`

## Instruction snippet
```md
- If `docling` mangles a PDF, try `marker_single <file> --output_dir <dir>`.
```
