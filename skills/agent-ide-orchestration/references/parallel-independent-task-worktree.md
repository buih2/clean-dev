# Parallel independent task worktree while another agent is blocked

Use this pattern when one coding agent is blocked mid-task (quota/session reset, waiting on continuation, dirty partial files) and the user asks to start a later task with another agent.

## Preconditions

- Re-open the source plan and confirm the later task does not depend on outputs from the blocked task.
- Check the active worktree status. If the blocked task has untracked/dirty files, do not let the new agent work there.
- Prefer a clean committed boundary as the base, usually `HEAD` after the last completed/activation commit.
- Encode non-overlap explicitly in the prompt: do not read/write the blocked worktree, do not touch the blocked task files, do not start subsequent tasks.

## Workflow

1. Create an isolated branch/worktree from the clean boundary:
   ```bash
   git worktree add -b <task-branch> /root/apps/<project>-<task>-<agent> HEAD
   ```
2. Patch `context/progress-tracker.md` in the new worktree to state:
   - the blocked task and its owner/continuation path
   - the independent task and its new owner
   - the isolated worktree path
   - the no-touch boundaries
3. Commit the docs-only activation in the worktree before launching the agent.
4. Prompt the agent with:
   - repo/worktree path and branch
   - exact numbered task only
   - dependency rationale
   - forbidden paths/tasks
   - verification commands
   - stop-before-next-task rule
5. Monitor via tmux/interactive mode for AGY-sized tasks.
6. Independently verify in the worktree:
   - targeted tests
   - full cheap test suite
   - lint
   - `git diff --check HEAD~1..HEAD`
   - `git status --short`
   - no forbidden files touched
7. If the agent committed trailing whitespace or minor formatting errors, fix them and amend before merge.
8. Optionally use a reviewer subagent for blocking issues only.
9. Fast-forward merge the task branch back into the main worktree only after verification:
   ```bash
   git merge --ff-only <task-branch>
   ```
10. Re-run at least targeted verification in the main worktree. Dirty files from the blocked task may still be present; call them out explicitly instead of claiming a fully clean tree.

## Pitfalls

- Do not infer independence from task numbering alone. Read the plan and inspect task requirements.
- Do not merge if the isolated task modified files owned by the blocked task.
- Do not let the later-task agent implement CLI or integration surfaces that are explicitly assigned to a future task.
- When `git diff --check` is run after a commit, use `git diff --check HEAD~1..HEAD`; plain `git diff --check` only checks unstaged/uncommitted changes.
