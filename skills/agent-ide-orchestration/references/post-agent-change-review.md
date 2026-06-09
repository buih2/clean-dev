# Post-agent change review checklist

Use this after Claude Code, AGY, Codex, OpenCode, or another external coding agent has applied changes and before telling the user the work is safe to commit.

## Goal

Treat the external agent's report as untrusted. Hermes must independently inspect, verify, and summarize the actual repository state.

## Checklist

1. **Inventory changes per repo**
   - `git status --short`
   - `git diff --stat`
   - Include ignored/user-layer files separately when known or visible.

2. **Read the modified code, not just the agent summary**
   - Inspect each changed production file around the changed functions.
   - Inspect new/changed tests and confirm they assert the intended behavior.
   - Look for side effects outside git-tracked files, especially config/data files.

3. **Run correctness checks**
   - Project test suite or targeted tests.
   - Language syntax/compile checks where applicable.
   - `git diff --check` in every changed repo to catch whitespace/conflict markers.

4. **Run a review pass independent of the builder**
   - Use `delegate_task` or a separate reviewer agent with the actual file paths and concerns.
   - Ask for correctness, security, maintainability, and test-quality issues.
   - Do not accept “tests pass” as sufficient evidence.

5. **Check common external-agent pitfalls**
   - File descriptor/resource leaks after adding logging or subprocess handling.
   - Async/sync boundary mismatches: tests often fake an async implementation even when the real backend is synchronous. If an agent wires a background protocol to `asyncio.create_task(controller.start(...))`, verify whether production `start` is sync; sync work should run in an executor with a thread-safe event/broadcast bridge.
   - Tests mutating real user data instead of temp fixtures.
   - Security fixes that only handle the obvious string case instead of canonical parsing/normalization.
   - Protocol parsers that assume JSON field types: malformed-but-valid JSON such as `{"cmd": ["x"]}` or `{"cmd": {}}` must return an error response, not crash a socket/handler because an unhashable value reached set membership.
   - Hardcoded host/path changes that improve security but break the user's deployment topology.
   - User-layer config changes that are gitignored and easy to miss.

6. **Report with a commit recommendation**
   - Separate: keep, patch-before-commit, optional/nice-to-have, and user-decision items.
   - Include exact verification results.
   - If recommending patches, be explicit that no modifications were made unless the user requested them.

## Concrete review heuristics

- For URL validation, prefer parser-based checks (`new URL()`, protocol allowlist) over raw prefix checks.
- For timing-safe comparisons, normalize both sides to fixed length before `timingSafeEqual` (e.g., hash both values first), then still test valid/missing/wrong tokens.
- For child process log redirection, close parent-owned file descriptors after `spawn`; the child inherits/duplicates what it needs.
- Tests should use temp directories or injectable paths, not delete/restore live project data files.
- Binding services to `127.0.0.1` is safer by default, but make host configurable when the user relies on remote dashboards or reverse-proxy/VPS access.
- For WebSocket/JSON command protocols, add regression probes for both malformed JSON and valid JSON with wrong field types (non-string command names, unhashable list/dict values, missing IDs). The server should send a structured error and keep the connection alive.
- For background task controllers, test with a slow synchronous fake as well as an async fake. The acknowledgement should return immediately, sync work should not block the event loop, and cross-thread publish/broadcast should use an explicit thread-safe bridge.
