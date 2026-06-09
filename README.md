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

## Attribution

5 skills are adapted forks of [obra/superpowers](https://github.com/obra/superpowers) (MIT-licensed), extended with additional references, pitfalls, and recipes:

| Skill | Origin | clean-dev additions |
|---|---|---|
| `writing-plans` | superpowers `writing-plans` | Extended with bite-sized task structure, code examples, DRY/YAGNI/TDD principles |
| `subagent-driven-development` | superpowers `subagent-driven-development` | Added 2-stage review gates (spec compliance + code quality), gates taxonomy reference |
| `test-driven-development` | superpowers `test-driven-development` | Added provider-filter regression patterns, Next.js/Prisma/Playwright e2e reference |
| `systematic-debugging` | superpowers `systematic-debugging` | Added static dashboard state regeneration pattern |
| `requesting-code-review` | superpowers `requesting-code-review` | Added security scan pipeline, final QA pattern reference |

The remaining 10 skills are original clean-dev work.

## How clean-dev complements Superpowers

Superpowers provides the **operating system for AI agents** — task isolation, parallel dispatch, verification discipline. clean-dev provides **specialized development methodologies** — how to plan, build, test, debug, and review code.

### Superpowers gaps that clean-dev fills

| Superpower skill | What it does | clean-dev extends it with |
|---|---|---|
| `brainstorming` | Designs features, asks clarifying questions, bridges to `writing-plans` | `spec-driven-workflow` — full spec→plan→build pipeline with architecture, data flow, and component decomposition. `spike` — throwaway validation before committing to a design |
| `executing-plans` | Reviews and executes bite-sized plans task-by-task | `subagent-driven-development` — 2-stage review (spec compliance then code quality) for higher assurance per task |
| `dispatching-parallel-agents` | Dispatches agents to independent problem domains in parallel | `agent-ide-orchestration` — manages external agent IDEs (Claude Code, Codex, agy) with tmux sessions, worktrees, and cron continuation |
| `finishing-a-development-branch` | Verifies tests pass, presents merge/PR/cleanup options | `requesting-code-review` — adds automated security scanning and quality gates before the branch-finish decision |
| `using-git-worktrees` | Creates isolated worktrees for parallel work | `test-driven-development` + `spike` — what to do inside the worktree once it's set up |
| `verification-before-completion` | Enforces "evidence before claims" discipline for any completion assertion | `test-driven-development` — the test suite to run. `systematic-debugging` — 4-phase methodology when verification fails |

### clean-dev gaps that Superpowers fills

| clean-dev skill | What it does | Superpowers extends it with |
|---|---|---|
| `writing-plans` | Creates bite-sized implementation plans with exact paths and code | `executing-plans` — executes them. `dispatching-parallel-agents` — runs independent tasks concurrently |
| `spec-driven-workflow` | Full spec→plan→build methodology | `using-git-worktrees` — isolated workspaces per phase. `brainstorming` — front-loaded design exploration |
| `subagent-driven-development` | Structures subagent work with review gates | `dispatching-parallel-agents` — parallel dispatch when tasks are independent |
| `test-driven-development` | RED-GREEN-REFACTOR cycle | `verification-before-completion` — iron law of evidence before claims |
| `systematic-debugging` | 4-phase root cause analysis | `brainstorming` — structured ideation when the root cause isn't obvious |
| `requesting-code-review` | Pre-commit security scan + quality gates | `finishing-a-development-branch` — structured merge/PR/cleanup workflow after review passes |
| `agent-ide-orchestration` | Orchestrates external agent IDEs | `using-git-worktrees` — keeps each agent's work isolated from others |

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
