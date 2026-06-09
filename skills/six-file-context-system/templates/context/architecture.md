# Architecture Context

## Stack

| Layer | Technology | Role |
| --- | --- | --- |
| Framework | [e.g. Next.js + TypeScript] | [Role] |
| UI | [e.g. Tailwind + shadcn/ui] | [Role] |
| Auth | [e.g. Clerk] | [Role] |
| Database | [e.g. Prisma + PostgreSQL] | [Role] |
| [Layer] | [Technology] | [Role] |

## System Boundaries

- `[folder]` — [What this folder owns and is responsible for]
- `[folder]` — [What this folder owns and is responsible for]
- `[folder]` — [What this folder owns and is responsible for]
- `[folder]` — [What this folder owns and is responsible for]

## Storage Model

- **[Storage type e.g. Database]**: [What lives here — e.g. metadata, ownership, relationships]
- **[Storage type e.g. Blob/File Storage]**: [What lives here — e.g. generated files, media, large artifacts]
- **[Storage type e.g. Cache/Queue]**: [What lives here and why]

## Auth and Access Model

- [How authentication works]
- [How ownership works]
- [How access control works]
- [What must be checked before mutation]

## Background / AI Task Model

- [Where long-running work happens]
- [What request handlers are allowed/not allowed to do]
- [How job status is stored and surfaced]

## Invariants

1. [Rule the codebase must never violate — e.g. Request handlers do not run long-lived background work]
2. [Invariant two]
3. [Invariant three]
4. [Invariant four]
