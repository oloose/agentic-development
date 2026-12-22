# exiftool

- **Purpose:** file metadata
- **Tier:** A
- **Use for:** camera, date, GPS, software, document/PDF metadata
- **Prefer over:** guessing from filenames
- **Links:** [docs](https://exiftool.org/) · [repo](https://github.com/exiftool/exiftool)

## Details
- `exiftool f.jpg`, `exiftool -json f.jpg`, `exiftool -GPSPosition -DateTimeOriginal f.jpg`
- Works on images, video, PDFs, Office files
- Fastest answer to "where/when was this taken"

## Setup effort
- **Weight:** light
- **Requires:** Perl-based package
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install libimage-exiftool-perl`

</details>

<details><summary>macOS</summary>

- `brew install exiftool`

</details>

<details><summary>Windows</summary>

- `winget install OliverBetz.ExifTool`

</details>

## Instruction snippet
```md
- Read metadata with `exiftool -json <file>` (select tags with `-<Tag>` to keep output small).
```
