# Claude Code cron watchdog completion pattern

Use when a scheduled Hermes cron job is supervising a Claude Code-owned module after a real session/rate/token limit and the user asked for silent/local-only continuation.

## Pattern

1. **Anti-overlap first**
   - In the repo, check for existing tmux sessions or Claude processes for that project.
   - If one is active, capture local status/logs only and stop. Do not launch a second agent in the same worktree.

2. **Reconcile durable state**
   - Inspect `git status --short`, latest commits, and `context/progress-tracker.md`.
   - Treat dirty files recorded in the tracker as preserved agent work, not artifacts to clean.
   - Identify the exact next unfinished plan task from the plan/tracker, not from an agent summary alone.

3. **Probe availability without starting work**
   - `claude --version` and `claude auth status --text` can confirm the CLI/auth state after a prior session-limit window.
   - If the latest Claude run returns an explicit session/rate/token reset message, preserve dirty work and stop silently when the job is configured as silent.

4. **Resume the same module with Claude Code**
   - Prefer `claude -p --continue` in the target repo.
   - In unattended root/cron runs, use `--permission-mode dontAsk` and a tight `--allowedTools` whitelist; do not use bypass permissions as root.
   - Add strong automation guardrails: no clarifying questions, no skills/plan mode/web, implement exactly the next task, update the progress tracker, run relevant verification, commit a coherent unit, and stop before the next phase.
   - For long prompts, write the prompt to a temp file and launch Claude via a small Python `subprocess.run([...])` argv list so Markdown backticks and shell metacharacters are preserved.

5. **Independently verify agent output**
   - Do not trust Claude's success report. Check `git status --short`, latest commit(s), changed files, and the relevant progress-tracker section.
   - Run the task-specific verification commands yourself.
   - If the user explicitly asked the watchdog to complete the whole phase and the only remaining task is final verification/docs, Hermes may run the final gates and make a docs-only completion commit. Do not implement product code manually for the agent-owned module.

6. **Final reporting rules**
   - If nothing changed and the job is silent, output exactly `[SILENT]`.
   - If the module/phase becomes complete, report commits, changed files, tests run/results, final status, and any remaining processes or caveats.

## Pitfalls

- A cleared auth/session status is not evidence that work is complete; it only means Claude can be resumed.
- Claude may be denied harmless commands if the allowedTools whitelist is tight. Hermes should run its own `git status`, diffs, and verification afterward rather than treating those denials as task failure.
- Do not switch agent families mid-module after a limit unless the latest explicit user instruction changes ownership and doing so does not violate full-module ownership.
- Do not create nested cron jobs from inside a cron continuation unless the user explicitly requested that pattern for the current run.
