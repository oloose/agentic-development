# ImageMagick

- **Purpose:** image inspect/resize/crop/convert
- **Tier:** S
- **Use for:** preparing images for vision: downscale, crop/zoom, convert formats; read dimensions
- **Prefer over:** ad-hoc Pillow scripts for simple operations
- **Links:** [docs](https://imagemagick.org/) · [repo](https://github.com/ImageMagick/ImageMagick)

## Details
- `identify f.png`, `magick f.png -resize 1500x1500\> out.png`, `magick f.png -crop 800x600+100+200 out.png`
- Downscale to ~1500 px long edge to save tokens; Claude 4.7 and later process up to 2576 px, use that when detail matters (older models: 1568 px)
- Claude downscales larger images itself and rejects images over 8000 px per side
- Zoom into a crop to read small text
- v7 command is `magick`; v6 uses `convert`/`identify` (apt: v6 on Ubuntu 24.04, v7 on 26.04)
- Pillow (Python) is the equivalent in scripts

## Setup effort
- **Weight:** light
- **Requires:** system package
- **Extra setup:** check the version: v6 uses `convert`, v7 `magick`

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install imagemagick`

</details>

<details><summary>macOS</summary>

- `brew install imagemagick`

</details>

<details><summary>Windows</summary>

- `winget install ImageMagick.ImageMagick`

</details>

## Instruction snippet
```md
- Before viewing large images: `identify <img>`, then downscale (`magick <in> -resize 1500x1500\> <out>`; on v6 `convert` instead of `magick`) or crop regions to read details.
```
