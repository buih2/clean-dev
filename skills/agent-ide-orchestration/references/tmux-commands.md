# Tmux + agy Command Patterns

## Session Lifecycle

```bash
# CREATE session (detached, at project root)
tmux new-session -d -s agy-build -c /root/apps/<project>

# START agy with initial prompt
tmux send-keys -t agy-build 'agy -i "Read AGENTS.md and all context files in docs/context/, then read docs/specs/phase-NN-name.md. Build the spec. Same patterns as prior phases."' Enter

# CHECK progress
tmux capture-pane -t agy-build -p | tail -30

# SEND follow-up instruction
tmux send-keys -t agy-build 'instruction text here' Enter

# INTERRUPT stuck generation
tmux send-keys -t agy-build C-c

# RESTART agy (same session)
tmux send-keys -t agy-build 'agy -i "new prompt"' Enter

# KILL session when done
tmux kill-session -t agy-build
```

## Permission Prompt Sequence

After `agy -i`, expect these prompts in order. Pre-send keys on a timer:

```
sending 'agy -i "..."' Enter
  → wait 2-3s
  → "Trust workspace?" → tmux send-keys -t agy-build Enter
  → wait 5s
  → "Allow file access?" → tmux send-keys -t agy-build Down Enter
  → wait 5s
  → agy starts reading context files
```

## Build Cycle (per phase)

```bash
# 1. Start build
tmux send-keys -t agy-build 'agy -i "Build Phase N: ..."' Enter

# 2. Handle trust prompt
sleep 5 && tmux send-keys -t agy-build Enter

# 3. Preempt plan-approval (agy will create a plan and ask)
sleep 15 && tmux send-keys -t agy-build 'Start coding immediately. NO plans. Go.' Enter

# 4. Wait for build (Phase 2-5 take 2-4 min)
sleep 120

# 5. Check progress
tmux capture-pane -t agy-build -p | tail -20

# 6. Check files created
find src/modules/<channel> -type f | sort

# 7. If agy is waiting for build permission
tmux send-keys -t agy-build Down Down Enter  # "Yes, always allow npm run"

# 8. Wait for completion
sleep 60 && tmux capture-pane -t agy-build -p | tail -15
```

## Fix Cycle (after Pro review)

```bash
# Send fixes to SAME session (agy remembers the build)
tmux send-keys -t agy-build 'Fix N issues from code review:
1. FILE:LINE — what to change
2. FILE:LINE — what to change
Run npm run build after. Report what you fixed.' Enter

# Wait for fixes
sleep 60 && tmux capture-pane -t agy-build -p | tail -15
```

## Monitoring Pattern

```bash
# Polling loop (run manually, not in a loop):
sleep 30 && tmux capture-pane -t agy-build -p | tail -10
sleep 30 && tmux capture-pane -t agy-build -p | tail -10
# ... repeat until "Phase N complete" or "build compiled successfully"
```

## File Verification

```bash
# Check module files created
find /root/apps/<project>/src/modules/<channel> -type f | sort

# Check page files created
find /root/apps/<project>/src/app/dashboard/<channel> -type f | sort

# Verify build
cd /root/apps/<project> && npm run build 2>&1 | tail -5
```

## Common Patterns from Real Session

### agy exploring wrong project
If agy starts reading files from `/root/apps/career-ops` instead of `/root/apps/marketing-hub`, it's indexing the parent directory. Wait — it usually corrects itself after listing the target project. Don't interrupt unless it persists >30s.

### agy shows "Loading..." or "Generating..."
This is normal — agy is thinking/planning/executing. Wait 30-60s before checking again. Only intervene if it shows the same message for >3 minutes.

### agy asks for feedback (0-3 rating)
Type `0` and Enter to skip.
```bash
tmux send-keys -t agy-build '0' Enter
```

### Build says "User declined the tool call"
This means the permission prompt was mis-navigated. Re-send the instruction:
```bash
tmux send-keys -t agy-build 'Run npm run build' Enter
```

### agy creates implementation_plan.md instead of coding
It ignored the "no plans" instruction. Send the imperative override:
```bash
tmux send-keys -t agy-build 'Plan approved. Start coding immediately. NO more plans. NO more asking for approval. Build file by file. Go.' Enter
```
