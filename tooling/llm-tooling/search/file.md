# file

- **Purpose:** detect real file type
- **Tier:** S
- **Use for:** first step on any unknown file; extension may lie
- **Prefer over:** trusting the extension
- **Links:** [docs](https://www.darwinsys.com/file/) · [repo](https://github.com/file/file)

## Details
- Uses magic bytes: `file -b --mime-type f` for scripting, `file f` for description
- Already on nearly every Linux/macOS system
- Decides which extraction tool to use next

## Setup effort
- **Weight:** light
- **Requires:** preinstalled on Linux/macOS
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install file`

</details>

<details><summary>macOS</summary>

- Preinstalled

</details>

<details><summary>Windows</summary>

- **No usable install:** `file` ships only with Git for Windows and runs in Git Bash only; agents run PowerShell/cmd, so it is not on their PATH
- **Replacement:** [exiftool](../media/exiftool.md) detects the type by content: `exiftool -s3 -FileType -MIMEType <file>`; install: `winget install OliverBetz.ExifTool`
- No install possible: `Format-Hex -Count 16 <file>` shows the magic bytes
- Only if the agent terminal is explicitly configured to Git Bash: `winget install Git.Git`

</details>

## Instruction snippet
```md
- Run `file <path>` on unknown files before choosing an extraction/reading tool.
```
