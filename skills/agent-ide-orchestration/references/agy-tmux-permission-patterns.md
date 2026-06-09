# agy Permission Prompt Patterns

When running agy in interactive mode via tmux (preferred for complex builds), agy asks several permission prompts. Handle them proactively.

## Workspace Trust
```
> Yes, I trust this folder
  No, exit
```
**Action:** `tmux send-keys -t <session> Enter` (first option selected by default)

## File Access Outside Workspace
```
Allow access to this file?
> 1. Yes, allow access
  2. Yes, and always allow non-workspace access
  3. No, deny access
```
**Action:** `tmux send-keys -t <session> Down Enter` (selects option 2 — always allow)

## Command Execution (npm run build, etc.)
```
Do you want to proceed?
> 1. Yes
  2. Yes, and always allow in this conversation for commands that start with 'npm run'
  3. Yes, and always allow for commands that start with 'npm run' (Persist to settings.json)
  4. No
```
**Action:** `tmux send-keys -t <session> Down Down Enter` (selects option 3 — persist to settings)
- **Pitfall:** Option 3 may fail silently if agy can't write settings.json. If the build is declined, fall back to option 1 (`tmux send-keys -t <session> Enter`) for individual approvals.

## Feedback Survey
```
How's the CLI experience so far? Help us improve:
[1] Good  [2] Fine  [3] Bad  [0] Skip
```
**Action:** `tmux send-keys -t <session> '0' Enter` (skip)

## agy Creating Implementation Plans
agy in interactive mode often creates an implementation plan artifact and waits for approval:
```
I have created the implementation plan. Please review and let me know if you approve.
```
**Action:** `tmux send-keys -t <session> 'Plan approved. Start coding immediately. No more plans — just build through the checklist.' Enter`

This is persistent behavior — agy may do this again later in the same session. Re-send the "no more plans" instruction if it happens again.

## Monitoring Without Spamming
- Check progress with `sleep <seconds> && tmux capture-pane -t <session> -p | tail -<lines>`
- For long builds, check every 60-120 seconds
- If capture-pane shows it's waiting on a build task, wait longer before checking
- If no progress for 5+ minutes with zero output, kill and retry with a smaller prompt
