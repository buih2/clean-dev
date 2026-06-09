---
name: agent-ide-orchestration
description: "Orchestration pattern for using external agent IDEs (agy, Claude Code, Codex, OpenCode) as builders, with Hermes as conductor. MUST load this skill whenever the user says 'use agy', 'use claude', 'use codex', or 'use opencode' to build something."
version: 2.0.0
metadata:
  hermes:
    tags: [orchestration, agents, workflow, build]
---

# Agent IDE Orchestration Pattern

**Load this skill whenever the user says to use any external agent IDE (agy, claude, codex, opencode) to build/plan/create something.**

## The Pattern

```
HERMES = Orchestrator/Conductor
  ├── Creates & maintains 6-file context system
  ├── Manages phases, enforces structure
  ├── Verifies nothing in context files is violated
  ├── Keeps context <250k, delegates heavy work
  │
  ├── AGENT IDE (page mode by size):
  │   ├── Print mode: agy -p "..." for small tasks (≤4 files)
  │   └── tmux + interactive: agy -i "..." for complex phases
  │
  └── delegate_task (reviewer model, e.g. Gemini Pro) = QA
      └── Reviews code after each build, catches violations, enforces standards
```

## Rules

1. **Hermes creates the 6 context files first** (project-overview, architecture, code-standards, ai-workflow-rules, ui-context, progress-tracker)
2. **Each phase follows:** Hermes writes phase spec → Agent IDE builds → Reviewer QA's → Hermes verifies → advance
3. **Large phases (>4 files): tmux + interactive mode ONLY** — print mode hangs on multi-file builds. Small fixes (1-2 files): print mode OK but watch for silent hangs.
4. **Phases are sequential** — no file collisions between subagents. Write next phase spec while Pro reviewer runs to save time.
5. **Reviewer model** defaults to Gemini Pro 3.1 (or best available reasoning model) for code review
6. **Builder model** defaults to Gemini Flash 3.5 (or best available fast model) for coding
7. **Progress tracker updated religiously** after every meaningful unit of work
8. **Context management:** if Hermes context >250k tokens, compact or start new session
10. **Full-module ownership for complex multi-agent builds:** When the user asks to use AGY, Claude Code, OpenCode, or Codex for a complex solution, assign each agent family a full module/stage. Do not split a module between agent families or mix builder/reviewer families inside that module. If tokens/session quota exhaust, schedule or rely on a reset-safe continuation rather than changing ownership mid-module. Hermes performs final cross-module QA and approves or gives feedback. See `references/full-module-agent-ownership-and-continuation.md`.

## Per-Phase Rhythm

1. Hermes: Read progress-tracker.md, determine next phase
2. Hermes: Write phase spec (goal, files, done checklist)
3. **WHILE Pro reviews current phase:** Write next phase spec (parallelize)
4. Agent IDE: Execute the build via tmux
5. Hermes: Read the output, verify basic correctness
6. Hermes: Spawn reviewer subagent (Pro model) to QA the code
7. Hermes: If issues found, send fixes to same tmux session
8. Hermes: Verify progress-tracker.md was updated
9. Advance to next phase

### One-unit Claude Code management loop

When the user asks Hermes to manage Claude Code one phase/task at a time in the main worktree:
1. First reconcile stale six-file context before launching Claude: `CLAUDE.md`/`AGENTS.md`, `context/specs/00-build-plan.md`, and `context/progress-tracker.md` must name the active plan and next unit. Commit this docs-only activation if it changes the agent entry point.
2. Prompt Claude Code to implement exactly one numbered plan task/unit, stop afterward, update `context/progress-tracker.md`, run the task's verification command, and commit only that unit. Explicitly say not to start the next task.
3. Prefer continuing the same Claude Code session with `--continue` for adjacent units so it keeps local project context, but still require a fresh prompt that names the single next task and stop condition.
4. After Claude reports success, Hermes must independently verify before continuing: check `git status --short`, inspect the commit/file list, read any new core files and `context/progress-tracker.md`, run the task-specific test/ruff command, and usually run the full test suite when it is cheap.
5. If a context compaction/handoff says one agent family but the latest live user message names another, reconcile before launching: latest live user direction wins unless switching would violate full-module ownership. Update `context/progress-tracker.md` and the one-unit prompt to reflect the chosen agent family rather than silently continuing the stale one.
6. Only after Hermes verification passes should the next one-unit prompt be sent. If an explicit Claude token/session/rate reset appears, stop and create the requested reset-safe continuation instead of switching agent families or implementing the code manually.

## Project Delivery

After all phases complete, deploy. See `references/production-deployment.md` for the pm2 + VPS pattern. Vercel alternative also documented there.

## Agent IDE Commands

**Full tmux command reference:** see `references/tmux-commands.md` — exact shell commands, prompt sequences, polling patterns, and troubleshooting from a real build session.

**Alternating AGY/Claude Code module-boundary reference:** see `references/alternating-agent-module-boundaries.md` — how to alternate agent families without mixing reviewer/builder ownership inside one module.

**AGY scheduled continuation / Prisma PTY reference:** see `references/agy-cron-continuation-and-prisma-pty.md` — anti-overlap cron pattern for long AGY tmux runs, Gemini Pro/Flash role substitution, and Prisma `migrate dev` fixes when AGY shells expose `TERM=dumb`.

**AGY model quota recovery:** see `references/agy-model-quota-recovery.md` — how to identify the blocked AGY model, switch settings to a known alternate model without inventing labels, continue the same tmux/worktree safely, and verify progress despite stale TUI footer labels.

**Full-module agent ownership / reset-safe continuation:** see `references/full-module-agent-ownership-and-continuation.md` — durable workflow for AGY/Claude Code/OpenCode complex builds where each agent family owns a whole module, cron resumes after token resets, and Hermes does final QA.

**Next.js RSC post-agent review:** see `references/nextjs-rsc-post-agent-review.md` — build/tests may miss Server Component event handlers or `window` usage; inspect touched App Router UI manually during reviewer passes.

**Final delivery QA after agent builds:** see `references/final-delivery-qa-after-agent-builds.md` — anti-overlap checks, independent verification gates, Prisma schema-relative SQLite DB paths, generated DB artifact cleanup, and final commit/report expectations.

**One-unit phase verification:** see `references/one-unit-agent-phase-verification.md` — progress-tracker activation commits, exact one-task prompts, independent Hermes verification, and the rule that the latest live user agent choice wins over stale handoff summaries unless it would break module ownership.

**Claude Code cron watchdog completion:** see `references/claude-cron-watchdog-completion.md` — anti-overlap checks, session-limit retry, `claude -p --continue` with unattended-safe permissions, preserved dirty work, independent Hermes verification, and final docs-only completion commits.

**Parallel independent task worktree:** see `references/parallel-independent-task-worktree.md` — how to safely start a later independent task with another agent while the current task is blocked/dirty, then verify and fast-forward merge back.

**Parallel phase agent worktrees + stale watchdog cleanup:** see `references/parallel-phase-agent-worktrees-and-cron-cleanup.md` — remove obsolete phase watchdog cron jobs, create a docs/context activation commit, split independent phase work into separate Claude Code/AGY worktrees, and merge only after each workstream is independently verified.

### Small tasks (≤4 files, simple): Print mode
```
agy -p "prompt" --print-timeout 5m
```

### Large tasks (>4 files, complex): tmux + interactive mode (PREFERRED)
Print mode hangs on large prompts (>~2000 words) with zero output. Use tmux for anything substantial:

```bash
# 1. Start detached tmux session
tmux new-session -d -s agy-build -c /root/apps/<project>

# 2. Launch agy interactively with the prompt
tmux send-keys -t agy-build 'agy -i "initial prompt here"' Enter

# 3. Monitor progress (repeat as needed)
tmux capture-pane -t agy-build -p | tail -30

# 4. Send follow-up instructions
tmux send-keys -t agy-build 'instruction text' Enter

# 5. Clean up when done
tmux kill-session -t agy-build
```

### Other agent IDEs (same pattern)
- **Claude Code interactive:** `claude` then send keys
- **OpenCode interactive:** `opencode` then send keys
- **Print mode** for all works the same way but has the same size limits

## Permission Prompt Handling

agy in interactive mode asks multiple permission prompts. Handle them via tmux send-keys:

**Workspace trust:** `Enter` (selects "Yes, I trust this folder")
**File access:** `Down Enter` (selects "Yes, and always allow non-workspace access" — option 2)
**Command execution:** `Down Down Down Enter` (selects "Yes, and always allow... Persist to settings.json" — option 3 for build commands)
**Feedback prompts (0-3):** `0 Enter` (skip immediately)
**Implementation plans:** Tell agy "NO plans. NO asking for approval. Just code file by file through the checklist." or it will create plans and wait at every step.
**When agy says "Ready to proceed" or "Let me know if you approve":** Immediately respond "Approved. Start coding. Do not wait."

## Pitfalls

### Long AGY cron continuations must be anti-overlap
When a user asks AGY to keep building until a limit, especially via cron, use one named tmux session and make every scheduled continuation check for an active session before starting another. If the AGY session is already running, capture a short status for logs and return `[SILENT]` unless there is a real blocker, limit, or completion. Duplicate AGY sessions in the same repo can collide on files, migrations, and commits.

### Isolated next-phase work can run in a git worktree if the user permits it
If the current agent is blocked by quota/tokens but owns only the current stage/module, and the user explicitly permits starting the next isolated phase, create a separate git worktree from the last clean committed boundary (not from the dirty active worktree). Put the next agent on a separate branch/session, forbid it from reading/writing the active agent's worktree, and encode non-overlap in the prompt: no touching dirty paths, no depending on uncommitted files, and stop if the next phase requires current-stage outputs. This preserves module ownership while letting a genuinely independent next phase proceed.

### Parallel independent phase work needs a clean activation boundary
When the user explicitly says to use multiple agent IDEs simultaneously if phases are unrelated, first verify independence from the source plan/progress tracker. If safe, remove any completed-phase watchdog cron job, make a docs/context activation commit, then create one git worktree per agent/workstream from that clean commit. Each prompt must state allowed/forbidden paths, protocol boundaries, stop conditions, verification commands, and commit message. Do not merge to the main branch until every parallel workstream has stopped and Hermes has independently inspected commits, diffs, process/tmux state, and verification output. See `references/parallel-phase-agent-worktrees-and-cron-cleanup.md`.

### Alternating agent families must happen only at module boundaries
If the user wants AGY and Claude Code alternated across a long build, do not mix reviewer/builder pairs within one module. Keep the current module owned by one family until its build, verification, review, fixes, and progress-tracker update are complete. Then hand off the next module explicitly to the other family. Example: Claude Code Haiku builds and Opus reviews a Claude-owned module; Gemini Pro should not approve that same module just because the next AGY/Gemini phase is coming. See `references/alternating-agent-module-boundaries.md`.

### Clean generated local DB artifacts after migration-heavy tickets
External agents may run Prisma migrations/tests that leave `prisma/dev.db`, `prisma/dev.db-journal`, or similar generated local artifacts dirty after the real code/migration commit. Before claiming a clean handoff, independently run `git status --short` and restore or remove uncommitted generated DB artifacts unless the project intentionally tracks them.

### Model-role swaps and quota recovery must be explicit
If a user says to replace a previous Claude Code Opus/Haiku workflow with AGY + Gemini models, explicitly rewrite the workflow language: Gemini Pro 3.1 is reviewer/planner/QA, Gemini Flash 3.5 is builder/implementation. If the CLI does not expose model switching, still preserve the role split conceptually and report the limitation rather than silently falling back to the old model names.

When AGY is blocked by a model quota, identify the blocked model from the pane/footer/settings, discover known alternate model labels from AGY logs/settings, patch the AGY settings if an alternate is available, and first try continuing in the same tmux session/worktree. The TUI footer may keep showing the old model label after settings change, so verify by file/task progress rather than footer text alone. See `references/agy-model-quota-recovery.md`.

### Prisma migrate may mis-detect AGY shells as non-interactive
In AGY/tmux, shell commands may run with `TERM=dumb`, causing `npx prisma migrate dev` to refuse with a non-interactive-environment error. Try `TERM=xterm-256color npx prisma migrate dev --name <name>` first; if needed, run through a real PTY wrapper: `script -q /dev/null -c "npx prisma migrate dev --name <name>"`. Do **not** pipe `yes` into Prisma migrate: it can blindly approve destructive database reset prompts. If Prisma asks for reset confirmation inside AGY, approve only the explicit expected prompt via the TUI/task input after reading the message. Do **not** let the agent commit temporary TTY monkeypatch scripts (for example scripts that override `process.stdin.isTTY`); delete them before committing.

### Print mode hangs on large prompts
agy `-p` (print mode) can hang with zero output for 49+ minutes on complex prompts (>8 files, multiple modules). The prompt is too large for its single-shot processing. **Always use tmux + interactive mode** (`agy -i`) for tasks involving more than 4 files. Print mode is only safe for simple single-file edits or one-tool queries.

### agy creates implementation plans repeatedly
agy in interactive mode creates an implementation plan artifact and waits for approval before coding, even when told not to. When this happens, send: `'Plan approved. Start coding immediately. No more plans — just build through the checklist.'` It may need this reminder more than once in a session.

### Standard prompt sequence (after `agy -i "..."`):
```
# Prompt 1: Trust workspace → "Yes" (Enter)
tmux send-keys -t agy-build Enter

# Prompt 2: File access (reading .env, etc.) → "Yes, always allow" (Down, Enter)
tmux send-keys -t agy-build Down Enter

# Prompt 3: Command execution (npm run build) → "Yes, always allow" (Down, Down, Enter)
tmux send-keys -t agy-build Down Down Enter
```

### To skip all permissions (use ONLY for trusted projects):
```bash
agy -i "prompt" --dangerously-skip-permissions
```

### Key sequence reference (for navigating agy's TUI menus):
| Action | Keys |
|--------|------|
| Select option 1 | `Enter` |
| Select option 2 | `Down Enter` |
| Select option 3 | `Down Down Enter` |
| Select option 4 | `Down Down Down Enter` |
| Dismiss feedback prompt | `0 Enter` |
| Interrupt generation | `C-c` (Ctrl+C) |

## Pitfalls

### Print mode hangs on large prompts
`agy -p` with prompts >~1500 words or tasks spanning >4 files often produces zero output and hangs indefinitely (exit code 143 on kill). The prompt itself isn't too large for the model — it's that print mode's internal dispatch breaks down on complex multi-file tasks. **Always use tmux + interactive mode for anything beyond trivial edits.**

### Agent summaries can drift from the source plan
When an IDE agent reports "next task" or phase numbering, treat it as a self-report, not authoritative. Re-open the source plan/progress tracker before prompting the next unit. If the agent's summary says a different task title/number than the plan, reconcile it in the prompt and progress tracker before launch. This avoids continuing a stale label (for example, an agent may say "Task 14: integration test" while the plan's Task 14 is actually final docs/security/full verification).

### AGY print-mode "read-only" QA can still modify files
Even if the prompt says "read-only" or "do not edit", AGY print mode may continue from analysis into implementation steps and apply changes. For QA/planning passes:
1. Prefer an isolated git worktree or snapshot a baseline with `git status --short` before running AGY.
2. Make the prompt termination explicit: "Produce the report and then STOP. Do not run implementation commands. Do not modify files."
3. Immediately inspect `git status --short` and `git diff --stat` after AGY returns.
4. Treat any file modifications as untrusted until Hermes reviews the diff and independently verifies.
5. Clean generated artifacts/DB mutations before claiming a handoff.

### AGY planning handoffs may try to delete superseded tracked docs
When AGY formalizes a new plan/spec that overlaps an existing tracked plan, it may ask to `rm` the older tracked file even if the user only asked to create/update the active plan. Do not approve deletion of tracked documentation or context files unless the user explicitly requested consolidation/deletion. First inspect `git status --short` and `git ls-files <path>`; if the file is tracked, decline the rm and send a follow-up like: "Do not delete `<path>` because it is a tracked existing file. Continue using the requested new active plan path and preserve existing tracked files unless deliberately superseded in context." Afterward, verify active-plan references with `grep -R <new-plan-path> AGENTS.md CLAUDE.md context/` and note any overlapping plans in the final report for curator/consolidation follow-up.

### agy ignores "no plans" instructions
agy creates an `implementation_plan.md` artifact and asks for approval before coding, even when told not to. Polite phrasing ("Do not wait for approval") is often ignored. **Imperative all-caps works:** `"Start coding immediately. NO more plans. NO more asking for approval. Just build file by file through the checklist. Go."` Send this right after the initial prompt.

### Foreground timeout ceiling
`terminal()` foreground timeout is capped at 600s. For long builds, use `background=true` with `notify_on_complete=true`, or use the tmux pattern which runs detached.

### Permission prompt deadlocks
In interactive mode, agy asks 3+ permission prompts (workspace trust, file access, command execution). If unattended, these pile up and the session appears hung. **Check the tmux pane every 15-30 seconds during active building.** Send preemptive approval keys when you know a prompt is coming (after starting agy, after it reads .env, before npm commands).

## Review-Then-Fix Cycle

After an external agent applies changes, run Hermes' independent post-change review before claiming the code is ready or safe to commit. Use `references/post-agent-change-review.md` for the checklist: inventory diffs, read changed files, run tests plus `git diff --check`, use an independent reviewer, and call out user-layer/config changes separately.

### Claude Code Opus/Haiku split for spec-driven cleanup

When the user asks for Claude Code with stronger model separation (for example: "Opus to plan/QA/post-build review, Haiku to code"), follow the model-role split in `references/claude-opus-haiku-spec-cycle.md`:
1. **Opus plan pass** (`claude -p --model opus --effort high`) is read-only: inspect diffs/files, produce spec changes and verification commands.
2. **Haiku build pass** (`claude -p --model haiku`) implements only the Opus plan; no commits/pushes/installs.
3. **Hermes verification** runs the commands independently; do not trust the builder's success report.
4. **Opus QA/post-build review** is read-only and reviews the actual diffs plus fresh verification evidence.
5. If Opus finds small non-blocking quality improvements worth taking, send a narrow Haiku follow-up, then rerun Hermes verification and a final Opus sanity review.

If Claude Code print mode returns only `Error: Reached max turns`, do not assume no work happened. Inspect `git diff`, run the requested verification, and only rerun with a higher turn limit if the diff is incomplete or verification fails.

After each phase completes and the Pro reviewer finds issues, **send fix instructions to the SAME tmux session** — don't start a new agy process. The existing session retains context of what it built, making fixes faster and more accurate.

```bash
# After Pro review finds issues, send fixes to the same session:
tmux send-keys -t agy-build 'Fix 3 issues from code review: 1. ... 2. ... 3. ... Run npm run build after.' Enter
```

This is faster than starting a new `agy -i` because:
1. agy already has the project loaded and indexed
2. It remembers the files it created and their structure
3. No permission prompts to re-navigate
4. Fixes are applied and verified in ~60s instead of 3-5 minutes
