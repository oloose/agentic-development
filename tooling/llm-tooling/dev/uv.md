# uv

- **Purpose:** Python package, environment and tool manager
- **Tier:** A
- **Use for:** isolated CLI installs (`uv tool install`), throwaway scripts (`uv run --with <pkg>`), venvs
- **Prefer over:** global `pip install` (dependency clashes, PyTorch in project envs)
- **Links:** [docs](https://docs.astral.sh/uv/) · [repo](https://github.com/astral-sh/uv)

## Details
- `uv tool install docling`, `uv run --with pandas script.py`, `uv venv`, `uv add <pkg>`
- Very fast; newer than pip, so models sometimes suggest pip/venv instead: state it in instructions

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** none; downloads Python and packages on demand (network)

## Install
<details><summary>Linux</summary>

- `curl -LsSf https://astral.sh/uv/install.sh | sh`

</details>

<details><summary>macOS</summary>

- `brew install uv`
- `curl -LsSf https://astral.sh/uv/install.sh | sh`

</details>

<details><summary>Windows</summary>

- `winget install astral-sh.uv`

</details>

## Instruction snippet
```md
- Python: use `uv` (`uv run`, `uv add`, `uv tool install`); never `pip install` globally.
```
