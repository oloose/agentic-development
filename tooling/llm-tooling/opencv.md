# OpenCV (Python)

- **Purpose:** image analysis and measurement
- **Tier:** B
- **Use for:** edge detection, template matching, measuring objects, pixel-level checks
- **Prefer over:** visual estimation for measurements

## Details
- Use headless build in scripts: `import cv2`
- Pillow covers basic pixel checks; OpenCV for computer-vision operations
- Only needed for measurement/matching tasks

## Install
- `uv pip install opencv-python-headless`

## Instruction snippet
```md
- For exact measurements/template matching in images use Python `cv2` (opencv-python-headless) instead of estimating visually.
```
