# libvips (`vips`)

- **Purpose:** fast image processing
- **Tier:** C (vs. imagemagick: S)
- **Use for:** very large images or bulk resizing where ImageMagick is too slow/heavy
- **Prefer over:** ImageMagick only for huge images

## Details
- `vipsthumbnail in.tif -s 1500 -o out.jpg`
- Less known to models than ImageMagick

## Install
- `sudo apt install libvips-tools`
- `brew install vips`

## Instruction snippet
```md
- For very large images: `vipsthumbnail <in> -s 1500 -o <out>.jpg`.
```
