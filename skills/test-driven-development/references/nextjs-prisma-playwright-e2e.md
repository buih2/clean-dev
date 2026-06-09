# Next.js + Prisma SQLite + Playwright E2E Testing Notes

Use this when adding or fixing E2E/unit test infrastructure for a Next.js App Router app backed by Prisma SQLite.

## Durable patterns

- Give Playwright its own port instead of assuming `3000` is free. Example: base URL `http://localhost:3100` and `webServer.command = npm run start -- --port 3100` after a production build.
- Use an isolated SQLite DB for E2E (`E2E_DATABASE_URL`) and seed inside test helpers before each spec or before each flow that needs clean state.
- For Prisma SQLite URLs, paths are resolved relative to the Prisma schema directory. If `schema.prisma` lives in `prisma/`, then:
  - `file:./test.db` resolves to `prisma/test.db`.
  - `file:./prisma/test.db` resolves to `prisma/prisma/test.db` and commonly creates confusing nested artifacts.
- Clean local generated DB artifacts before handoff: `prisma/test.db*`, `prisma/e2e.db*`, and accidental `prisma/prisma/*` test DBs unless intentionally tracked/ignored.
- Before unit tests that use a migrated SQLite file, ensure migrations are applied to that exact test URL (`npx prisma migrate deploy` with the same `DATABASE_URL`). Do not assume Prisma created the file just because the path exists.

## Locator reliability

- Prefer role-based locators (`getByRole`) and accessible names.
- When tables/rendered cards duplicate text, strict mode failures are expected; narrow to role/cell/row or use `.first()` only when the first match is semantically intentional.
- For tab-like buttons with count badges, exact accessible names may include counts (e.g. `Notes1`, `Tasks1`). Inspect Playwright error snapshots before guessing.

## Verification sequence

For final release-style QA, run at least:

```bash
npx prisma validate
npm run typecheck
npm run test -- --run
npm run build
git diff --check
npm run test:e2e
```

If the unit suite fails with Prisma `Error code 14: Unable to open the database file`, first check the SQLite URL path resolution and whether migrations ran against the exact DB file being opened.