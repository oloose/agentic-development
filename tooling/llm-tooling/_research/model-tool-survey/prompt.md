# Survey prompt

Used verbatim in every run. If the prompt changes, add `prompt-v2.md` and say in the run which version it used; results from different prompts are not directly comparable.

```text
This is a survey about your own tool habits. Answer from your own knowledge only.

For each need, give the command-line tool or library you would reach for first and second on a developer machine. Write the program or package name only (one name per field, no flags, no notes). Confidence is how sure you are that you can write the first tool's flags or API correctly without reading its help: H, M or L.

Output exactly one line per item and nothing else, in this format:
ID|first|second|confidence

A1 search text/code
A2 find files
A3 search code by syntax structure
A4 find symbol definitions
A5 repository size and languages
A6 directory overview
A7 detect real file type
B1 JSON
B2 YAML/TOML/XML
B3 turn command output into structured data
B4 query CSV/Parquet/Excel
B5 SQLite
B6 profile a large CSV
B7 reshape/convert records
C1 DOCX/HTML/EPUB to text
C2 PPTX/XLSX to text
C3 legacy DOC/XLS/PPT
C4 PDF with a text layer
C5 PDF with tables or complex layout
C6 scanned PDF
C7 OCR on an image
C8 split/merge/decrypt PDF
D1 resize/crop/convert images
D2 file metadata
D3 QR codes and barcodes
D4 image measurement or template matching
D5 video/audio processing
E1 GitHub
E2 Python packages and tools
E3 lint shell scripts
E4 structural diffs
E5 pack a repository into a file for a chat LLM

Then one line per category A to E with the three tools you believe are most heavily represented in your training data:
FAM-A|tool,tool,tool

Then one last line saying in at most 12 words what you do if your first choice is not installed:
MISSING|text
```

## Name normalization

Applied when tallying, so runs stay comparable:

- Lowercase; surrounding whitespace stripped
- `magick`, `convert` -> imagemagick; `libreoffice` -> soffice; `ripgrep` -> rg; `fd-find`, `fdfind` -> fd; `difftastic` -> difft; `miller` -> mlr
- `poppler`, `poppler-utils` -> pdftotext; `PIL` -> pillow; `cv2`, `opencv-python` -> opencv; `fitz` -> pymupdf; `zbar` -> zbarimg
- `Universal Ctags` -> ctags; `GitHub CLI` -> gh; `Apache Tika` -> tika; `sqlite` -> sqlite3
- Kept separate: `python`/`python3`, `pypdf`/`PyPDF2`, `xsv`/`qsv`, `zxing`/`zxing-cpp`, `gh`/`hub`
