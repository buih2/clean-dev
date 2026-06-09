# Parallel phase agent worktrees + stale watchdog cleanup

Use this when a user asks Hermes to continue a multi-phase build and explicitly permits multiple agent IDEs (for example Claude Code + AGY) to work simultaneously if phases/workstreams are independent.

## Durable workflow

1. **Remove obsolete continuation watchdogs first.**
   - If a cron watchdog was created for a completed phase, list cron jobs, remove the exact job, and list again to verify it is gone.
   - Do not leave a completed-phase watchdog enabled while activating the next phase; it can wake up with stale instructions.

2. **Reconcile live state before launching agents.**
   - Read the progress tracker and source plan/spec.
   - Decide whether tasks are independent enough for parallel work. Parallel is safe only if each agent has disjoint ownership paths or a clean protocol boundary.
   - If sequential dependencies exist, use one agent family only and do not split.

3. **Make a docs/context activation commit from the main worktree.**
   - Update `AGENTS.md`, `CLAUDE.md`, `context/specs/00-build-plan.md`, the new phase spec, and `context/progress-tracker.md` so external agents start from unambiguous active-plan context.
   - Commit this activation before creating worktrees. This gives every worktree the same clean base.

4. **Create one git worktree per agent/workstream from the clean activation commit.**
   - Use descriptive paths and branches, e.g.:
     - `/root/apps/<project>-p3-backend-claude` on `p3-backend-claude`
     - `/root/apps/<project>-p3-seed-gui-agy` on `p3-seed-gui-agy`
   - The prompt must state ownership boundaries, forbidden paths, stop conditions, verification commands, and commit message.
   - Do not let either agent edit the other worktree or merge to `master`.

5. **Use independent dependency setup per worktree.**
   - Worktrees do not automatically include ignored local state such as `.venv` or `node_modules`.
   - Prefer installing/bootstrap commands in the relevant worktree, or use symlinks only if `.gitignore` safely excludes them and `git status --short` stays clean.
   - This is setup hygiene, not a project rule; verify in the live repo.

6. **Monitor and verify each agent independently.**
   - AGY: run in tmux for complex desktop/UI work; skip feedback prompts with `0 Enter` and capture panes periodically.
   - Claude Code: if run through a background wrapper, keep a log and poll the process; do not trust self-reports.
   - For every completed workstream, record commit hash, changed files, verification outputs, and blockers.

7. **Merge only after all parallel workstreams stop.**
   - Inspect each branch diff and commit list.
   - Merge one branch at a time into the main branch, resolving only expected protocol/docs conflicts.
   - Run full project gates after the combined merge.
   - Update progress tracking and commit final docs/progress.

## Prompt pattern for parallel agents

Each agent prompt should include:

- Repo/worktree path and branch
- Files to read first
- Exact workstream scope
- Allowed and forbidden file ownership
- Existing protocol/API boundary to respect
- Stop conditions if backend/frontend boundary is insufficient
- Verification commands
- Required commit message
- Final report fields: commit hash, changed files summary, verification outputs, blockers

## Pitfalls

- **Stale cron overlap:** a completed-phase watchdog can resume stale instructions. Remove it before next-phase activation.
- **Dirty worktree base:** never create parallel worktrees from a dirty main worktree. Commit the activation docs first.
- **Hidden shared state:** ignored `.venv` and `node_modules` may not exist in new worktrees. Bootstrap or verify symlinks before assuming tests can run.
- **Self-report drift:** external agents may say they are done while still in a feedback prompt or while a backend process is still running. Verify with process/tmux status and `git status --short`.
