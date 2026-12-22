# unzip

- **Purpose:** list and unpack zip archives
- **Tier:** B
- **Use for:** zip files on Linux, where GNU `tar` cannot read zip
- **Prefer over:** Python `zipfile` one-liners
- **Links:** [Info-ZIP](https://infozip.sourceforge.net/UnZip.html)

## Details
- `unzip -l <file.zip>` to list, `unzip -q <file.zip> -d out` to unpack into a new directory
- Password: `-P <pw>`; legacy zip encryption only, AES zips need [7z](7z.md)
- macOS and Windows: not needed, `tar -xf <file.zip> -C out` ([tar](tar.md)) covers zip

## Setup effort
- **Weight:** light
- **Requires:** system package on Linux (missing in minimal images), preinstalled on macOS
- **Extra setup:** none

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install unzip`

</details>

<details><summary>macOS</summary>

- Preinstalled

</details>

<details><summary>Windows</summary>

- **No usable install:** only ships with Git for Windows, in Git Bash only
- **Replacement:** `tar -xf <file.zip> -C out` or `Expand-Archive <file.zip> out`

</details>

## Instruction snippet
```md
- Zip on Linux: `unzip -l <file>` first, then `unzip -q <file> -d <empty dir>`.
```
