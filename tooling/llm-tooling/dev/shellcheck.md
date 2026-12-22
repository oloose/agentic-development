# ShellCheck

- **Purpose:** shell script linting
- **Tier:** A
- **Use for:** checking bash/sh scripts the agent writes
- **Prefer over:** running untested scripts
- **Links:** [docs](https://www.shellcheck.net/wiki/) · [repo](https://github.com/koalaman/shellcheck)

## Details
- `shellcheck script.sh`, `-f json` for machine output
- Catches quoting and portability bugs; well known to models

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install shellcheck`

</details>

<details><summary>macOS</summary>

- `brew install shellcheck`

</details>

<details><summary>Windows</summary>

- `winget install koalaman.shellcheck`

</details>

## Instruction snippet
```md
- Run `shellcheck <script>` on every shell script you write or edit.
```
