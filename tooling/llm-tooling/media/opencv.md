# OpenCV (Python)

- **Purpose:** image analysis and measurement
- **Tier:** B
- **Use for:** edge detection, template matching, measuring objects, pixel-level checks
- **Prefer over:** visual estimation for measurements
- **Links:** [docs](https://docs.opencv.org/) · [repo](https://github.com/opencv/opencv)

## Details
- Use headless build in scripts: `import cv2`
- Pillow covers basic pixel checks; OpenCV for computer-vision operations
- Only needed for measurement/matching tasks

## Setup effort
- **Weight:** medium
- **Requires:** Python, NumPy
- **Extra setup:** use the headless build

## Install
<details><summary>Linux</summary>

- `uv pip install opencv-python-headless`

</details>

<details><summary>macOS</summary>

- `uv pip install opencv-python-headless`

</details>

<details><summary>Windows</summary>

- `winget install astral-sh.uv`, then `uv pip install opencv-python-headless`

</details>

## Instruction snippet
```md
- For exact measurements/template matching in images use Python `cv2` (opencv-python-headless) instead of estimating visually.
```
