# Full-module agent ownership + reset-safe continuation

Use this reference when the user wants AGY, Claude Code, Codex, or OpenCode to build a complex solution across many tickets/phases, especially when they explicitly say each agent should handle a full module.

## Core contract

- Hermes is the orchestrator/conductor.
- Each external agent family owns a complete module/stage, not a fragment of it.
- Do not mix builder/reviewer families inside a module. Examples:
  - AGY/Gemini module: Gemini Flash builds; Gemini Pro or Hermes/reviewer QA stays within the AGY/Gemini family where possible.
  - Claude Code module: Haiku/Sonnet builds; Opus reviews.
  - OpenCode module: keep OpenCode builder/reviewer roles within that module.
- Handoff only at a clean module boundary after build, review, fixes, verification, progress tracker update, and commit.
- Hermes performs final cross-module QA and either approves or gives specific feedback/fix tickets.

## Continuation cron pattern

For long builds that may hit token/session limits, create or update one recurring continuation job rather than relying on a single chat turn.

The cron prompt must be self-contained and include:

1. Repo path and active workdir.
2. Current completed commit/ticket/module.
3. Current module owner and next module owner.
4. Anti-overlap checks:
   - `cd` to the target repo first;
   - inspect tmux sessions/processes for AGY/Claude/OpenCode whose cwd or command targets that repo/workdir;
   - do not block or kill unrelated AGY/Claude/OpenCode agents running in other projects/repos/workdirs;
   - if an agent is already active in the repo, capture the last pane/log status and do not start another; report only blockers, quota/reset messages, or completed work that needs orchestration;
   - inspect `git status --short`; do not start a second agent on a dirty tree from an active session.
5. Token/session limit handling:
   - true quota/reset messages: stop safely and let the next scheduled run resume after reset;
   - local max-turns limits: inspect diff and continue the same ticket/session if appropriate.
6. Verification expectations after each ticket/module.
7. A rule that cron runs must be self-contained and must not create more cron jobs.

Suggested cadence: every 30 minutes with a finite repeat count large enough to span resets and remaining scope.

## Prompt shape for module owner

Tell the active agent:

- You own the full remaining `<module/stage>`.
- Do not start the next module.
- Commit after each ticket or coherent sub-scope.
- Update the progress tracker after meaningful changes.
- If token/session quota exhausts, state the blocker/reset clearly and stop safely.
- Final output must list changed files, commits, verification commands/results, and what remains.

## Hermes final QA

Before claiming full completion, Hermes must independently verify:

- `git status --short` is clean except intentional artifacts.
- Relevant schema validation/migrations pass.
- Focused tests for new behavior pass.
- Full test/build gates pass where practical.
- Invariant greps pass, e.g. forbidden API calls, forbidden provider automation, append-only model mutation bans.
- Final UI/route structure matches the plan.

Do not trust external agent self-reports without reading the diff and running verification.

## Pitfalls

- Starting Claude while AGY is still running in the same repo causes file/migration collisions.
- Switching reviewer families mid-module weakens ownership and can create conflicting standards.
- A cron job that starts a new agent every tick without checking tmux/processes will corrupt long builds.
- Completed-but-idle tmux sessions can falsely block later continuations. If the pane/log shows the module is complete, the process is idle, and Hermes has captured the final status/verification handoff, clean up the named session so the next cron run can advance.
- `Error: Reached max turns` is not the same as token exhaustion; inspect the working tree before deciding. For Claude Code, continue the same ticket with `--continue` when the diff is plausible and no true rate/session reset is present.
- When repo-wide gates have known pre-existing failures, compare against the parent/baseline and reject net-new failures in touched files or the ticket diff; report unrelated baseline failures separately rather than letting them mask module completion.