# clean-dev

Clean, reusable software development skills for AI coding agents (Hermes Agent, Claude Code, Codex CLI, etc.).

## What's inside

**15 skills** covering the full software development lifecycle:

### Planning & Design

| Skill | What it does |
|---|---|
| `spec-driven-workflow` | Build production apps with AI using spec-driven methodology |
| `plan` | Plan-first discipline: stop, design, get approval before coding |
| `writing-plans` | Write bite-sized implementation plans with exact paths and code |
| `spike` | Throwaway experiments to validate ideas before building |

### Building

| Skill | What it does |
|---|---|
| `test-driven-development` | TDD: RED-GREEN-REFACTOR, tests before code |
| `subagent-driven-development` | Execute plans via subagents with 2-stage review (spec + code quality) |
| `agent-ide-orchestration` | Orchestrate external agent IDEs (agy, Claude Code, Codex) |
| `agentic-coding-patterns` | Practical prompt patterns for coding with agents |
| `six-file-context-system` | Context system for app development (project overview, architecture, standards) |
| `context-files-bootstrap` | Bootstrap the six-file context system for new projects |

### Quality & Debugging

| Skill | What it does |
|---|---|
| `requesting-code-review` | Pre-commit review with security scan and quality gates |
| `systematic-debugging` | 4-phase root cause debugging |
| `node-inspect-debugger` | Debug Node.js via Chrome DevTools Protocol |
| `python-debugpy` | Debug Python with pdb REPL + debugpy remote |

### Maintenance

| Skill | What it does |
|---|---|
| `skill-library-maintenance` | Audit, update, and curate skill libraries |

## How clean-dev complements Superpowers

[Superpowers](https://github.com/obra/superpowers) provides the "how to be" for AI agents — task isolation, verification discipline, parallel dispatch. clean-dev provides the "what to do" — the actual development methodologies.

### Superpowers gaps that clean-dev fills

| Superpower skill | Gap | clean-dev fills it with |
|---|---|---|
| `brainstorming` | Designs features but doesn't provide the methodology to build them | `spec-driven-workflow` — full spec→plan→build pipeline. `writing-plans` — translates designs into actionable task lists |
| `executing-plans` | Executes plans but needs good plans to execute | `writing-plans` — creates the bite-sized plans it runs. `subagent-driven-development` — adds 2-stage review for higher quality |
| `dispatching-parallel-agents` | Dispatches agents but doesn't define what each should do | `subagent-driven-development` — structures agent work with gates. `agent-ide-orchestration` — manages external agent IDEs |
| `finishing-a-development-branch` | Wraps up branches but doesn't cover what to check | `requesting-code-review` — security scan + quality gates. `systematic-debugging` — catches remaining issues before merge |
| `using-git-worktrees` | Isolates work but doesn't guide the work itself | `test-driven-development` + `spike` — what to do inside the worktree |
| `verification-before-completion` | Demands verification but doesn't define what to verify | `test-driven-development` — the test suite to run. `requesting-code-review` — pre-commit checks to enforce |

### clean-dev gaps that Superpowers fills

| clean-dev skill | Gap | Superpowers fills it with |
|---|---|---|
| `writing-plans` | Creates plans but doesn't execute them | `executing-plans` + `dispatching-parallel-agents` — run the plans |
| `spec-driven-workflow` | Full methodology but needs isolation | `using-git-worktrees` — isolated workspaces per phase |
| `subagent-driven-development` | Structures agents but doesn't dispatch them | `dispatching-parallel-agents` — parallel dispatch pattern |
| `test-driven-development` | TDD cycle but no verification discipline | `verification-before-completion` — evidence before claims |
| `systematic-debugging` | Debugs but doesn't brainstorm approach | `brainstorming` — structured ideation before diving in |
| `requesting-code-review` | Reviews code but no branch workflow | `finishing-a-development-branch` — PR/push workflow |
| `agent-ide-orchestration` | Orchestrates IDEs but no work isolation | `using-git-worktrees` — keeps agent work isolated |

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
