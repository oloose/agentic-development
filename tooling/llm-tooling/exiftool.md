# exiftool

- **Purpose:** file metadata
- **Tier:** A
- **Use for:** camera, date, GPS, software, document/PDF metadata
- **Prefer over:** guessing from filenames

## Details
- `exiftool f.jpg`, `exiftool -json f.jpg`, `exiftool -GPSPosition -DateTimeOriginal f.jpg`
- Works on images, video, PDFs, Office files
- Fastest answer to "where/when was this taken"

## Install
- `sudo apt install libimage-exiftool-perl`
- `brew install exiftool`

## Instruction snippet
```md
- Read metadata with `exiftool -json <file>` (select tags with `-<Tag>` to keep output small).
```
