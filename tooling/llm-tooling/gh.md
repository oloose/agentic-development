# GitHub CLI (`gh`)

- **Purpose:** GitHub from the terminal
- **Tier:** S
- **Use for:** PRs, issues, checks, releases, API calls
- **Prefer over:** web scraping or raw `curl` to the GitHub API

## Details
- `gh pr view --json title,body,reviews`, `gh pr checks`, `gh issue list --json number,title`, `gh api repos/{owner}/{repo}/...`
- `--json` + `--jq` keeps output small
- Auth via `gh auth login` or `GH_TOKEN`
- Some harnesses restrict subcommands (e.g. only `gh api`): check environment rules

## Install
- `sudo apt install gh`
- `brew install gh`

## Instruction snippet
```md
- Use `gh` for GitHub tasks with `--json <fields> --jq <expr>` to limit output.
```
