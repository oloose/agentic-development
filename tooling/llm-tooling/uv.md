# uv

- **Purpose:** Python package, environment and tool manager
- **Tier:** A
- **Use for:** isolated CLI installs (`uv tool install`), throwaway scripts (`uv run --with <pkg>`), venvs
- **Prefer over:** global `pip install` (dependency clashes, PyTorch in project envs)

## Details
- `uv tool install docling`, `uv run --with pandas script.py`, `uv venv`, `uv add <pkg>`
- Very fast; newer than pip, so models sometimes suggest pip/venv instead: state it in instructions

## Install
- `curl -LsSf https://astral.sh/uv/install.sh | sh`
- `brew install uv`

## Instruction snippet
```md
- Python: use `uv` (`uv run`, `uv add`, `uv tool install`); never `pip install` globally.
```
