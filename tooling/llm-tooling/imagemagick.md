# ImageMagick

- **Purpose:** image inspect/resize/crop/convert
- **Tier:** S
- **Use for:** preparing images for vision: downscale, crop/zoom, convert formats; read dimensions
- **Prefer over:** ad-hoc Pillow scripts for simple operations

## Details
- `identify f.png`, `magick f.png -resize 1500x1500\> out.png`, `magick f.png -crop 800x600+100+200 out.png`
- Downscale to ~1500 px long edge: huge images waste tokens or get rejected
- Zoom into a crop to read small text
- v7 command is `magick`; v6 (apt default) uses `convert`/`identify`
- Pillow (Python) is the equivalent in scripts

## Install
- `sudo apt install imagemagick`
- `brew install imagemagick`

## Instruction snippet
```md
- Before viewing large images: `identify <img>`, then downscale (`magick <in> -resize 1500x1500\> <out>`) or crop regions to read details.
```
