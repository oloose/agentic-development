# ShellCheck

- **Purpose:** shell script linting
- **Tier:** A
- **Use for:** checking bash/sh scripts the agent writes
- **Prefer over:** running untested scripts

## Details
- `shellcheck script.sh`, `-f json` for machine output
- Catches quoting and portability bugs; well known to models

## Install
- `sudo apt install shellcheck`
- `brew install shellcheck`

## Instruction snippet
```md
- Run `shellcheck <script>` on every shell script you write or edit.
```
