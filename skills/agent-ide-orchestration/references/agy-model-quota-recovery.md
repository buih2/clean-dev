# AGY model quota recovery and reset-safe continuation

Use this when an AGY tmux build appears blocked on a model quota, especially while dirty work already exists in the active worktree.

## Situation pattern

- AGY TUI footer shows a quota message such as `Individual quota reached... Resets in ...`.
- The footer identifies the currently blocked model, e.g. `Gemini 3.5 Flash (Medium)`.
- The repo has uncommitted/dirty work owned by the AGY session.
- The user asks whether another Gemini model can be used instead of waiting.

## Safe recovery steps

1. **Do not start a duplicate AGY session in the same worktree.** First preserve the single-owner rule for the module/stage.
2. **Inspect the active pane and settings.** Capture the tmux pane to identify the blocked model and read AGY settings, usually `/root/.gemini/antigravity-cli/settings.json`.
3. **Discover known alternate model labels from logs/settings rather than guessing.** Search AGY transcripts/logs for prior model names. In a real session, `Gemini 3.1 Pro` was seen while `Gemini 3.1 Flash` was not.
4. **Patch the AGY settings to the known alternate model.** Example setting:
   ```json
   "model": "Gemini 3.1 Pro"
   ```
5. **Try in-session continuation before restart.** Send a concise tmux instruction to the same AGY pane telling it the model setting was changed and to continue the same stage from the current dirty tree. This avoids losing continuity and respects module ownership.
6. **Verify actual progress, not just the footer.** The AGY footer may continue to display the old model label for the already-running session. Treat file reads, creates/edits, tests/builds, git status changes, and task logs as evidence of progress.
7. **Restart only if still blocked.** If AGY states the same exact blocker after the settings change and no file/task progress occurs, then consider stopping/restarting AGY with the new settings, after checking dirty files and preserving context.

## Prompt snippet for same-pane continuation

```text
The previous model quota appears blocked. I changed AGY settings to <alternate model>. Continue the SAME <stage/module> from the current dirty working tree. Do not start the next stage. Finish the remaining tickets, run verification, commit coherent work, update docs/context/progress-tracker.md, and stop at the stage boundary. If the model/quota is still unavailable, state the exact blocker/reset in the pane.
```

## Pitfalls

- **Footer labels can be stale.** A running AGY session may still show the original model in the TUI footer after settings change; confirm with behavior and logs.
- **Do not assume user-proposed model names exist.** If the user says "Gemini Flash 3.1", search existing settings/logs first. Use a known label rather than inventing one.
- **Do not break module ownership to bypass quota.** If starting another agent, use an isolated git worktree only for a genuinely independent next module and only when permitted by the user.
