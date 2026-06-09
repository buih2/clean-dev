# clean-dev

Clean, reusable software development skills for AI coding agents — works with Claude Code, Codex CLI, OpenCode, Hermes Agent, and any agent that loads markdown skill files.

## What's inside

**10 skills** — all original, no forks:

### Planning & Design

| Skill | What it does |
|---|---|
| `spec-driven-workflow` | Build production apps with AI using spec→plan→build methodology *(adapted from JS Mastery)* |
| `plan` | Plan-first discipline: stop, design, get approval before coding |
| `spike` | Throwaway experiments to validate ideas before building |

### Building

| Skill | What it does |
|---|---|
| `agent-ide-orchestration` | Orchestrate external agent IDEs (Claude Code, Codex, agy) with tmux, worktrees, and cron |
| `agentic-coding-patterns` | Practical prompt patterns for getting quality code from agents |
| `six-file-context-system` | Context system for app development (project overview, architecture, standards, progress tracking) |
| `context-files-bootstrap` | Bootstrap the six-file context system for new projects |

### Quality & Debugging

| Skill | What it does |
|---|---|
| `python-debugpy` | Debug Python with pdb REPL, debugpy remote attach, and remote-pdb |
| `node-inspect-debugger` | Debug Node.js via `--inspect` CLI and Chrome DevTools Protocol scripting |

### Maintenance

| Skill | What it does |
|---|---|
| `skill-library-maintenance` | Audit, update, and curate skill libraries |

## Install

These are plain markdown files. Clone the repo and point your agent at the `skills/` directory:

**Claude Code** — reference in `CLAUDE.md` or copy to `.claude/skills/`:
```bash
git clone https://github.com/buih2/clean-dev.git ~/clean-dev
echo "Load skills from ~/clean-dev/skills/" >> CLAUDE.md
```

**Codex CLI** — copy to `.codex/skills/`:
```bash
git clone https://github.com/buih2/clean-dev.git ~/clean-dev
cp -r ~/clean-dev/skills/* .codex/skills/
```

**OpenCode** — copy to `.opencode/skills/`:
```bash
git clone https://github.com/buih2/clean-dev.git ~/clean-dev
cp -r ~/clean-dev/skills/* .opencode/skills/
```

**Hermes Agent** — copy to `~/.hermes/skills/software-development/`:
```bash
git clone https://github.com/buih2/clean-dev.git /tmp/clean-dev && \
  mkdir -p ~/.hermes/skills/software-development && \
  cp -r /tmp/clean-dev/skills/* ~/.hermes/skills/software-development/ && \
  rm -rf /tmp/clean-dev
```

**Other agents** — if your agent can read markdown files, point it at `skills/`. The files use YAML frontmatter + markdown body (standard format).

## Skill format

Each skill is a self-contained markdown file:

```
skills/spec-driven-workflow/
├── SKILL.md              # YAML frontmatter + markdown body
└── references/           # Supporting docs, checklists, patterns
    └── ...
```

Skills use standard YAML frontmatter (`name`, `description`, `version`) and are framework-agnostic — no hardcoded paths, no tool-specific assumptions beyond what the methodology requires.

## How clean-dev complements Superpowers

[Superpowers](https://github.com/obra/superpowers) provides the **operating system for AI agents** — task isolation (`using-git-worktrees`), parallel dispatch (`dispatching-parallel-agents`), and verification discipline (`verification-before-completion`). It also includes development methodologies like `writing-plans`, `test-driven-development`, `subagent-driven-development`, `systematic-debugging`, and `requesting-code-review`.

clean-dev fills the gaps superpowers doesn't cover:

| Superpowers has | clean-dev adds |
|---|---|
| `brainstorming` — design exploration | `spec-driven-workflow` — full spec→plan→build pipeline with architecture and component decomposition |
| `writing-plans` — bite-sized task plans | `plan` — lightweight "stop and plan first" discipline. `spike` — validate before committing |
| `dispatching-parallel-agents` — parallel agent dispatch | `agent-ide-orchestration` — manages external agent IDEs with tmux, worktrees, cron continuation |
| (no equivalent) | `agentic-coding-patterns` — prompt craft for quality agent output |
| (no equivalent) | `six-file-context-system` — structured project context that any agent can load |
| (no equivalent) | `context-files-bootstrap` — one-shot project context setup |
| (no equivalent) | `python-debugpy` — Python debugging with pdb, debugpy, remote-pdb |
| (no equivalent) | `node-inspect-debugger` — Node.js debugging with --inspect and CDP |
| (no equivalent) | `skill-library-maintenance` — keep your skill library healthy |

Use both together: superpowers for agent discipline, clean-dev for specialized methodologies.

## Contributing

PRs welcome for improvements, new skills, or fixes. Skills should be platform-agnostic — no hardcoded paths or tool-specific assumptions.
