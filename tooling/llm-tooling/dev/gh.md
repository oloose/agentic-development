# GitHub CLI (`gh`)

- **Purpose:** GitHub from the terminal
- **Tier:** S
- **Use for:** PRs, issues, checks, releases, API calls
- **Prefer over:** web scraping or raw `curl` to the GitHub API
- **Links:** [docs](https://cli.github.com/manual/) · [repo](https://github.com/cli/cli)

## Details
- `gh pr view --json title,body,reviews`, `gh pr checks`, `gh issue list --json number,title`, `gh api repos/{owner}/{repo}/...`
- `--json` + `--jq` keeps output small
- Auth via `gh auth login` or `GH_TOKEN`
- Some harnesses restrict subcommands (e.g. only `gh api`): check environment rules

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** authenticate with `gh auth login` or `GH_TOKEN`

## Install
<details><summary>Linux (Debian/Ubuntu)</summary>

- `sudo apt install gh`

</details>

<details><summary>macOS</summary>

- `brew install gh`

</details>

<details><summary>Windows</summary>

- `winget install GitHub.cli`

</details>

## Instruction snippet
```md
- Use `gh` for GitHub tasks with `--json <fields> --jq <expr>` to limit output.
```
