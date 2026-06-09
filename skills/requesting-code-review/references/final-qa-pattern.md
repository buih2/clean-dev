# Final QA Pattern: Dual-Pass Independent Review

When doing a comprehensive final QA pass on a project (post-merge or pre-release),
use a **two-pass delegate_task review** instead of a single reviewer. A second
fresh agent context catches regressions introduced by the first round of fixes.

## When to Use

- Final QA sweep across an entire project (not per-commit review)
- Post-merge verification of a completed phase
- User asks "final QA," "make sure no bugs," or "sweep for issues"

## Pattern

### Pass 1 — Discovery

Delegate a read-only review with full context about what was built, the diff range,
and gate results already run by the parent.

```
delegate_task(
    goal="Perform an independent final QA/code review. Do not modify files. Return JSON verdict.",
    context="Repo path, branch, diff range, gate results, what was built",
    toolsets=["terminal", "file"]
)
```

The subagent returns: `{passed, blocking_issues[], nonblocking_findings[], summary}`.

### Fix Phase

Parent fixes all blocking issues and any nonblocking items that are worth the
effort. Patch directly — don't delegate fixes for privacy/security issues where
precision matters.

### Pass 2 — Verification

Delegate a **different** subagent with fresh context. Include what was fixed
and the prior reviewer's findings. The second reviewer verifies:

- Each prior blocker is actually resolved
- No regressions introduced
- Escape hatches (`include_deleted=True`, etc.) work consistently

```
delegate_task(
    goal="Final read-only QA review of the latest uncommitted diff. Verify prior blockers resolved.",
    context="Prior findings, what was fixed, new gate results",
    toolsets=["terminal", "file"]
)
```

### Commit

Only commit after Pass 2 returns `passed: true` with all gates green.

## High-Yield Bug Categories (Privacy/Security-Focused Projects)

These categories were the most productive during a real final QA; scan for them
explicitly:

| Category | What to check | Example signal |
|----------|--------------|----------------|
| **Soft-delete leaks** | `SELECT` methods that don't filter `deleted_at IS NULL` | `get_call()` returns soft-deleted rows |
| **Cascading visibility** | Does hiding a parent row also hide child rows? (utterances, cards, events for a deleted call) | Deleted call still searchable via FTS |
| **Non-recursive redaction** | `redact()` called on top-level strings only — nested dicts/lists pass through raw | `card["opener"]["headline"]` contains PII |
| **Escape hatches** | If you add `include_deleted=True` to one method, add it to ALL affected methods | Only `get_call` gets the kwarg, `get_utterances` doesn't |
| **innerHTML XSS** | Any use of `innerHTML` with dynamic data, especially in Electron/renderer code | `div.innerHTML = userText` |
| **Dead command wiring** | Frontend builds a command object that the backend has no handler for | `exportCommand` in review-reducer with no WS handler |
| **Regex coverage** | Security regexes that miss real-world token shapes | `{20,}` minimum misses `sk-abc...wxyz` |

## Pitfalls

- **Subagent vitest filter syntax**: Subagents may use wrong vitest CLI flags.
  The correct invocation is `npm test -- tests/path.test.ts` (no `--run` needed
  if default config has `run: true`; never `--runInBand` which doesn't exist).
- **Stale diff review**: If you fix issues and DON'T run Pass 2 with a fresh
  agent, you ship fix-introduced regressions. Always do both passes.
