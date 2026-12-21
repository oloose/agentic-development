# zbar (`zbarimg`)

- **Purpose:** QR code and barcode decoding
- **Tier:** B
- **Use for:** exact decoding where vision models are unreliable
- **Prefer over:** reading codes visually

## Details
- `zbarimg --raw img.png`
- Only needed if codes are in scope

## Install
- `sudo apt install zbar-tools`
- `brew install zbar`

## Instruction snippet
```md
- Decode QR/barcodes with `zbarimg --raw <img>` instead of reading them visually.
```
