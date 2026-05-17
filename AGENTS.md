## Cursor Cloud specific instructions

This is a pure-content repository (Markdown agent personality files + Bash utility scripts). There are no runtime services, databases, package managers, or application servers.

### Key scripts (all in `scripts/`)

| Command | Purpose |
|---------|---------|
| `./scripts/lint-agents.sh` | Lint all agent `.md` files (frontmatter + structure). Exit 1 on errors, warnings are non-blocking. |
| `./scripts/lint-agents.sh <file> ...` | Lint specific files only. |
| `./scripts/convert.sh` | Generate integration files for all supported tools (output in `integrations/`). |
| `./scripts/convert.sh --tool <name>` | Generate for a single tool (e.g. `cursor`, `aider`, `kimi`). |
| `./scripts/install.sh` | Interactive installer — copies converted files to local tool config dirs. Not useful in CI/cloud. |

### Gotchas

- Scripts require only standard Unix tools (`bash`, `awk`, `grep`, `find`, `sed`, `head`, `wc`). No external dependencies to install.
- Generated integration files under `integrations/` are gitignored — run `convert.sh` locally to produce them.
- The CI workflow (`.github/workflows/lint-agents.yml`) runs `lint-agents.sh` only on changed agent files in PRs.
- `install.sh` is interactive by default; use `--no-interactive --tool <name>` for non-interactive usage.
- Agent `.md` files must start with `---` YAML frontmatter containing `name`, `description`, and `color` fields.
