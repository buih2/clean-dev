# Final Delivery QA After Agent-Orchestrated Builds

Use this when a multi-stage build has been delegated across AGY / Claude Code / OpenCode / Codex and Hermes must approve delivery.

## Workflow

1. **Anti-overlap check first**
   - In the project workdir, check tmux sessions and processes for the repo path and agent commands (`agy`, `claude`, `opencode`, `codex`).
   - If an agent is actively running in the same repo/workdir, do not start another builder. Capture concise status only, unless there is a blocker/reset/completion needing orchestration.
   - Agents running in other repos/workdirs are not blockers.

2. **Read current state, not just agent reports**
   - Inspect `git status --short`, recent commits, and the progress tracker / phase plan.
   - If there are dirty changes from an active agent, stop rather than overlapping.
   - If the tracker/commits show the requested phase is already complete, do not start another builder. Treat the run as Hermes final QA: verify the completed state, clean generated artifacts, and report evidence/commit hashes.
   - If this is final QA, review the route/module surface and acceptance criteria, not just the test suite.

3. **Run fresh verification evidence before delivery claims**
   - Typical Next.js + Prisma gate:
     - `npx prisma validate`
     - `npm run typecheck`
     - `npm run test -- --run`
     - `npm run build`
     - `npm run lint`
     - `git diff --check`
     - `npm run test:e2e` when E2E exists
   - Read exit codes and material output. Do not trust agent self-reports.

4. **Normalize test database paths carefully**
   - Prisma SQLite URLs are relative to the Prisma schema location, not necessarily the repo root.
   - For a schema in `prisma/schema.prisma`, a test URL of `file:./test.db` creates/uses `prisma/test.db`; `file:./prisma/test.db` can accidentally create nested `prisma/prisma/test.db` artifacts.
   - E2E DB URLs should be explicit and ignored by git; remove generated DB/journal/WAL/SHM files unless intentionally tracked.

5. **Commit only after cleanup and verification**
   - Remove or restore generated DB artifacts before declaring a clean handoff.
   - Commit E2E tests, config normalization, docs/progress tracker updates, and small verification fixes together when they are all part of final delivery QA.
   - Report commit hash, commands run, pass/fail counts, remaining warnings/risks, and next module owner or release state.

## Pitfalls

- Lint config normalization can be acceptable for delivery only if documented as cleanup debt and lint exits with 0 errors. Do not present warnings as fully cleaned code.
- E2E runs can regenerate ignored DB artifacts after an otherwise clean build; check `git status --short` again after E2E.
- A tracked local DB file is different from an untracked/generated artifact. Restore tracked DBs if deleted accidentally unless the project intentionally removes them.
- Do not create continuation cron jobs from a scheduled continuation job unless the user explicitly asks for new scheduling.
- Invariant greps should distinguish production code from test cleanup. For append-only tables such as `Touchpoint`, `deleteMany` in `tests/` or shared test setup can be acceptable cleanup; destructive mutations in `src/`, `scripts/` runtime paths, or Prisma business logic are the release blocker.
