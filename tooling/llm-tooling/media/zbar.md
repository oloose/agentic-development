# zbar (`zbarimg`)

- **Purpose:** QR code and barcode decoding
- **Tier:** B
- **Use for:** exact decoding where vision models are unreliable
- **Prefer over:** reading codes visually
- **Links:** [repo and docs (maintained fork)](https://github.com/mchehab/zbar)

## Details
- `zbarimg --raw img.png`
- Only needed if codes are in scope

## Setup effort
- **Weight:** light
- **Requires:** system package
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install zbar-tools`

</details>

<details><summary>macOS</summary>

- `brew install zbar`

</details>

<details><summary>Windows</summary>

- `winget install mchehab.zbar`

</details>

## Instruction snippet
```md
- Decode QR/barcodes with `zbarimg --raw <img>` instead of reading them visually.
```
