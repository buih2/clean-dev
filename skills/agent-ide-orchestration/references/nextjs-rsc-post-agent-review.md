# Next.js RSC post-agent review note

When an external coding agent implements Next.js App Router UI, do not rely on `next build` alone to catch all Server Component / Client Component boundary mistakes.

## Durable issue observed

A server-rendered route component rendered a `<select>` with an inline `onChange` handler that referenced `window`. `npm run build`, TypeScript, and Vitest all passed, but an Opus review caught that the page would fail at runtime once the select rendered with real data:

- Server Components cannot pass arbitrary event handlers to client DOM props.
- `window` is unavailable in Server Components.
- The bug may only surface for non-empty data states, so tests/build can miss it.

## Review checklist addition

For Next.js App Router UI diffs, manually inspect touched `app/**/page.tsx` and server components for:

- `onClick`, `onChange`, `onSubmit`, etc. in files without `'use client'`.
- `window`, `document`, `navigator`, `localStorage`, or clipboard APIs in server components.
- Inline URL mutation/navigation code inside server components.

## Preferred fixes

- For simple filters/search, use a plain GET `<form>` with query params.
- For interactive controls, extract a tiny focused `'use client'` component and pass only serializable props.

## Orchestration lesson

When a reviewer returns `CHANGES_REQUIRED`, send the exact findings back to the same module-owner family for fixes, then run a fresh reviewer pass. Keep the module as one coherent commit when safe via amend; otherwise use a small fix commit.