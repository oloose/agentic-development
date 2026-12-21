# file

- **Purpose:** detect real file type
- **Tier:** S
- **Use for:** first step on any unknown file; extension may lie
- **Prefer over:** trusting the extension

## Details
- Uses magic bytes: `file -b --mime-type f` for scripting, `file f` for description
- Already on nearly every Linux/macOS system
- Decides which extraction tool to use next

## Install
- `sudo apt install file`
- Preinstalled on macOS

## Instruction snippet
```md
- Run `file <path>` on unknown files before choosing an extraction/reading tool.
```
