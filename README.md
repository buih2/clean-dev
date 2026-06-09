# clean-dev

Clean, reusable software development skills for AI coding agents (Hermes Agent, Claude Code, Codex CLI, etc.).

## What's inside

**18 skills** covering the full software development lifecycle:

| Skill | What it does |
|---|---|
| `agent-ide-orchestration` | Orchestrate external agent IDEs (agy, Claude Code, Codex) |
| `agentic-coding-patterns` | Practical prompt patterns for coding with agents |
| `context-files-bootstrap` | Bootstrap the six-file context system for new projects |
| `debugging-hermes-tui-commands` | Debug Hermes TUI slash commands |
| `hermes-agent-skill-authoring` | Author SKILL.md files with validator and structure |
| `hermes-s6-container-supervision` | Modify/debug s6-overlay supervision in Hermes containers |
| `node-inspect-debugger` | Debug Node.js via Chrome DevTools Protocol |
| `plan` | Write implementation plans in markdown |
| `python-debugpy` | Debug Python with pdb REPL + debugpy remote |
| `requesting-code-review` | Pre-commit review with security scan and quality gates |
| `six-file-context-system` | The six-file context system for app development |
| `skill-library-maintenance` | Audit, update, and curate skill libraries |
| `spec-driven-workflow` | Build production apps with AI using spec-driven methodology |
| `spike` | Throwaway experiments to validate ideas before building |
| `subagent-driven-development` | Execute plans via delegate_task subagents with 2-stage review |
| `systematic-debugging` | 4-phase root cause debugging |
| `test-driven-development` | TDD: RED-GREEN-REFACTOR, tests before code |
| `writing-plans` | Write bite-sized implementation plans with paths and code |

## Install

One-liner:

```bash
git clone https://github.com/buih2/clean-dev.git /tmp/clean-dev && \
  mkdir -p ~/.hermes/skills/software-development && \
  cp -r /tmp/clean-dev/skills/* ~/.hermes/skills/software-development/ && \
  rm -rf /tmp/clean-dev
```

Or keep the repo around and symlink for live updates:

```bash
git clone https://github.com/buih2/clean-dev.git ~/clean-dev
mkdir -p ~/.hermes/skills/software-development
for skill in ~/clean-dev/skills/*/; do
  ln -s "$(realpath "$skill")" ~/.hermes/skills/software-development/
done
```

Restart Hermes Agent to pick up new skills.

## Skill format

Each skill lives in its own directory under `skills/`:

```
skills/agent-ide-orchestration/
├── SKILL.md              # Main skill file (YAML frontmatter + markdown)
└── references/           # Supporting docs, templates, scripts
    ├── tmux-commands.md
    └── ...
```

Skills are compatible with Hermes Agent's native skill loader. Drop them into any `~/.hermes/skills/<category>/` directory and they're automatically discovered.

## Contributing

These skills are extracted from a working Hermes Agent setup. PRs welcome for improvements, new skills, or fixes.
