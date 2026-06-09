# Claude Code Opus/Haiku Spec Cycle

Use this when the user explicitly wants Claude Code model separation: Opus for planning/QA/review and Haiku for coding.

## Roles

- **Hermes conductor**: writes prompts, starts tmux/Claude Code jobs, verifies outputs independently, and decides whether to iterate.
- **Opus planner**: read-only. Reviews current diffs/files and produces exact spec changes, target files, tests, and acceptance criteria.
- **Haiku builder**: edits only the planned files, runs the requested tests, and does not commit/push/install.
- **Opus QA/post-build reviewer**: read-only. Reviews the actual final diff and fresh verification evidence for blockers.

## Prompt pattern

### 1. Opus plan

```bash
claude -p --model opus --effort high --no-session-persistence \
  --allowedTools "Read,Bash(git *),Bash(node *),Bash(python3 *)" \
  --add-dir /path/to/second/repo --max-turns 20 < /tmp/opus_plan_prompt.md
```

Plan prompt should say:
- do not modify files
- list target repos/files
- enumerate each spec change
- require acceptance criteria and verification commands

### 2. Haiku build

```bash
claude -p --model haiku --effort medium \
  --allowedTools "Read,Edit,Write,Bash(git *),Bash(node *),Bash(python3 *)" \
  --add-dir /path/to/second/repo --max-turns 30 < /tmp/haiku_build_prompt.md
```

Build prompt should say:
- implement only the Opus plan
- do not commit/push/install
- if verification fails, fix only that failure and rerun

### 3. Hermes verification

Run the verification commands yourself. Required minimums for code cleanup:
- `git diff --check`
- focused tests for touched behavior
- repo quick/full test suite as appropriate
- language syntax/compile checks for touched Python/JS/Go/etc.

Do not claim success from Claude Code's summary alone.

### 4. Opus QA

```bash
claude -p --model opus --effort high --no-session-persistence \
  --allowedTools "Read,Bash(git *),Bash(node *),Bash(python3 *)" \
  --add-dir /path/to/second/repo --max-turns 20 < /tmp/opus_qa_prompt.md
```

QA prompt should include:
- the planned requirements
- fresh verification output summaries
- instruction to return blockers, non-blocking suggestions, and safe-to-commit recommendation

## Pitfalls

- **Print mode can say only `Error: Reached max turns` even after edits occurred.** Inspect `git diff` and run verification before rerunning or declaring failure.
- **Builder reports are self-reports.** Always verify with Hermes tools.
- **Environment toolchain failures are caveats, not skill rules.** If a full test fails because a compiler/binary is missing, identify the exact missing tool and separate it from code regressions.
- **Document deployment-breaking defaults.** If a security fix changes a bind host from `0.0.0.0` to `127.0.0.1`, ensure the commit/summary names the env var for public deployments.
- **`git add` on files under gitignored dirs fails silently.** When committing files like `output/dashboard/server.py` under a gitignored `output/dashboard/`, use `git add -u <file>` instead of `git add <file>` — `-u` stages modifications to already-tracked files regardless of gitignore rules.
- **Upstream updates don't destroy local commits on the same branch.** If the spec cycle operates on a repo that also pulls upstream updates (e.g. career-ops `update-system.mjs apply`), local commits on the branch survive the update. Verify with `git log -1 --oneline` after the update before committing further changes.
