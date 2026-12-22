# Instruction file handling: Copilot and Claude

The **harness** (Copilot or Claude) decides which files load, not the model. Picking a Claude model inside Copilot still uses Copilot's rules.

## File locations

| Scope | Copilot harness | Claude Code / Claude harness |
|---|---|---|
| Personal (all repos) | `~/.copilot/copilot-instructions.md` | `~/.claude/CLAUDE.md` |
| Personal, split into files | `~/.copilot/instructions/**/*.instructions.md` | `~/.claude/rules/*.md` |
| Repo-wide | `.github/copilot-instructions.md` or `AGENTS.md` | `CLAUDE.md`, `.claude/CLAUDE.md`, or `AGENTS.md` (only if no `CLAUDE.md`) |
| Personal per repo | – | `CLAUDE.local.md` (add to `.gitignore`) |
| Path-specific | `.github/instructions/**/*.instructions.md` with `applyTo` | `.claude/rules/*.md` with `paths` |

## Activation
- Copilot `applyTo`
  - glob relative to the repo/workspace root, not the instructions folder
  - `**` = all files at any depth; `*` = root-level files only
  - no `applyTo` = no automatic activation
- Claude `paths`
  - no `paths` = always loaded
  - with `paths` = loaded when Claude reads/edits a matching file
  - file changes through shell commands (e.g. `sed -i`) don't trigger it
- Multiple sources are combined; there is no precedence order, so avoid conflicting rules

## Multi-root workspaces
- Copilot (VS Code): `.github/instructions` is found in every open root; an `applyTo: '**'` file from one root also applied to work in another root (seen in a 2-root workspace)
  - the file is only found if its root is open in the workspace
- Claude: loads `CLAUDE.md`/`AGENTS.md` from the working directory and its parent folders
  - subfolders load on demand
  - extra folders (`--add-dir`) are not loaded unless `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`

## `AGENTS.md`
- shared format for repo instructions across agents, not a custom agent
- Copilot: read at repo root, working dir, folders in between, and along paths to edited files
- Claude: read only when no `CLAUDE.md`/`CLAUDE.local.md` exists in the working dir or above; otherwise add `@AGENTS.md` to `CLAUDE.md`
- different from `*.agent.md` (custom agent definition: role, tools, model)

## `~/.agents`
- shared location for **skills** (`~/.agents/skills`) and hooks
- no instructions file is documented there; Claude ignores `.agents/` entirely

## One source for both tools
- keep the content in `~/.copilot/copilot-instructions.md`
- `~/.claude/CLAUDE.md` contains: `@~/.copilot/copilot-instructions.md`
  - imports from your personal `CLAUDE.md` load without an approval prompt
  - use `/` in import paths; `\` breaks them on Windows

## Verify
- Copilot (VS Code): `Chat: Open Customizations` > Instructions shows what was found
  - the References section of a reply shows what was included
- Copilot CLI: `/instructions`
- Claude Code: `/context all` > Memory files
- edits apply only to new sessions

## Sources
- https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
- https://code.claude.com/docs/en/memory