# AGY long-running continuation + Prisma PTY notes

Session-derived pattern for replacing a Claude Code continuation loop with AGY while preserving a builder/reviewer split.

## AGY continuation in tmux

Use one named tmux session per long-running build and make scheduled continuations anti-overlap:

```bash
# Start once
cd /root/apps/<project>
tmux kill-session -t <project>-agy 2>/dev/null || true
tmux new-session -d -s <project>-agy -c /root/apps/<project> '/tmp/start_<project>_agy.sh'

# Later cron tick: do not start another if AGY is active
tmux has-session -t <project>-agy 2>/dev/null && tmux capture-pane -t <project>-agy -p -S -60
```

Cron prompt rule: if the tmux session already exists and has an active AGY process, return `[SILENT]` unless there is a user-actionable blocker, limit, or completion. This prevents duplicate builders editing the same repo.

## Model-role substitution

When a user asks to replace Claude Code Opus/Haiku with Gemini models under AGY, encode the roles explicitly in the AGY prompt:

- Gemini Pro 3.1 = planner / reviewer / QA gate.
- Gemini Flash 3.5 = builder / implementation role.
- One ticket at a time; reviewer must APPROVE before tracker is marked DONE.
- If AGY does not expose direct model switching, still instruct the role split conceptually and report that limitation.

## Prisma migrate in AGY / tmux

AGY may run shell commands with `TERM=dumb`, which can make Prisma report that `migrate dev` is non-interactive even inside tmux.

Preferred fixes:

```bash
TERM=xterm-256color npx prisma migrate dev --name <migration_name>
```

If Prisma still refuses, run it through a real PTY wrapper from the tmux shell:

```bash
script -q /dev/null -c "npx prisma migrate dev --name <migration_name>"
```

Avoid adding project helper scripts that monkeypatch `process.stdin.isTTY` / `process.stdout.isTTY` just to fool Prisma. If an agent creates such scripts during exploration, tell it to delete them before committing.

## Prompt snippet

```text
Use AGY. Gemini Flash 3.5 is the builder role; Gemini Pro 3.1 is the reviewer/QA role. Continue one ticket at a time until usage/session/rate limit, real blocker, or phase completion. Do not ask for implementation-plan approval. If a plan artifact is created, consider it approved and immediately code/review through the checklist. Before starting, read AGENTS.md, docs/context/*.md, the phase plan, progress tracker, git status, and recent commits. If a tmux AGY session is already active, do not start another.
```
