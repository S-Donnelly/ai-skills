# AI skills and instructions

This repository is the source of truth for reusable `AGENTS.md` instructions and skills.

| Directory | Purpose |
| --- | --- |
| [`global/`](global/) | Shared personal instructions and skills for all projects. Edit the shared versions here. |
| [`local/`](local/) | Starter instructions and a skill template to copy and adapt for an individual project. |

## Link the global files

In your agent's config directory, link `AGENTS.md` to `global/AGENTS.md` in this checkout. Keep `skills/` as a regular directory and link the `bash-guidelines`, `daily-status`, `go-guidelines`, and `python-guidelines` directories individually from `global/skills/`. This keeps `global-template` and any future additions from being installed automatically.

| Agent | Config directory |
| --- | --- |
| OpenCode | `$XDG_CONFIG_HOME/opencode` when set, otherwise `~/.config/opencode` |
| Pi | `~/.pi/agent` by default |
| oh-my-pi | `~/.omp/agent` by default |

Use absolute paths to this checkout. If a destination already exists, check whether it is a symlink or a regular file and preserve any local changes before replacing it. Leave models, credentials, and other settings in place. On this machine the container OpenCode config at `/.jbdevcontainer/config/opencode/` uses the same shared targets.

To verify the links, check that `AGENTS.md` and each linked directory's `SKILL.md` are readable. In OpenCode, check the skill list or run `opencode api GET /api/skill`.

## Set up a project

Copy `local/AGENTS.md` to the project root and adapt it. To add a project skill, copy `local/skills/local-template/` into your agent's project skill directory (for example, `.opencode/skills/` for OpenCode or `.omp/skills/` for oh-my-pi) under a new name. Update the `name` and `description` in `SKILL.md` and keep supporting files alongside it.
