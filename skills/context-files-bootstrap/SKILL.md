---
name: context-files-bootstrap
description: Bootstrap the six-file context system for any new project. Contains blank templates, AI generation prompts, and the CLAUDE.md/AGENTS.md entry point pattern. Use when starting a new project, initializing a codebase for AI-driven development, or when the user wants to set up context files.
version: 1.0.0
tags: [context-files, project-setup, architecture, ai-development, templates]
related_skills: [spec-driven-workflow, agentic-coding-patterns]
---

# Six-File Context System

Bootstraps any project for AI-driven development. Six files that give an AI coding agent complete knowledge of your project before it writes a single line of code. Without them, the agent guesses. With them, it executes.

## The Six Files

```
context/
├── project-overview.md    — product definition, goals, features, scope
├── architecture.md        — system structure, boundaries, storage, invariants
├── code-standards.md      — TypeScript, framework, API route, file organization rules
├── ai-workflow-rules.md   — agent behavior rules, scoping, handling ambiguity
├── ui-context.md          — theme, colors, typography, component conventions
└── progress-tracker.md    — current phase, completed work, decisions, session notes
```

Plus an entry point file at project root (`CLAUDE.md` or `AGENTS.md` or `.cursorrules`) that instructs the agent to read these files in order.

---

## Step-by-Step Bootstrap Process

### Step 1: Create the entry point file

Create `CLAUDE.md` (or `AGENTS.md` for Copilot/Codex, or `.cursorrules` for Cursor) at project root:

```markdown
## Application Building Context

Read the following files in order before implementing
or making any architectural decision:

1. `context/project-overview.md` — product definition, goals, features, and scope
2. `context/architecture.md` — system structure, boundaries, storage model, and invariants
3. `context/ui-context.md` — theme, colors, typography, and component conventions
4. `context/code-standards.md` — implementation rules and conventions
5. `context/ai-workflow-rules.md` — development workflow, scoping rules, and delivery approach
6. `context/progress-tracker.md` — current phase, completed work, open questions, and next steps

Update `context/progress-tracker.md` after each meaningful implementation change.

If implementation changes the architecture, scope, or standards documented
in the context files, update the relevant file before continuing.
```

### Step 2: Generate each file via planning AI

Use a **planning AI** (not the coding agent) with the prompts below. Feed it the output from the architectural conversation (see `spec-driven-workflow` skill). Review and refine each file.

---

### File 1: project-overview.md

**What it does:** Defines what you're building and why. Goals, core user flow, features, scope boundaries, success criteria.

**Why it matters:** When a spec is ambiguous, the agent resolves against this file instead of guessing. The out-of-scope section prevents the agent from building features you didn't ask for.

**AI prompt to generate:**
```
Based on our conversation about my project, help me write a
project-overview.md file. It should include:

- A one-paragraph overview of what the application does
- A numbered list of goals (measurable, not aspirational)
- A step-by-step core user flow from start to finish
- A features section broken down by category
- An in-scope section listing what we are building
- An out-of-scope section listing what we are NOT building
- A success criteria section (verifiable conditions)

My project: [paste your idea and key decisions]
Write it in plain Markdown. Be specific and concrete.
Avoid vague language.
```

**Template structure:**
```markdown
# [Project Name]

## Overview
[One paragraph]

## Goals
1. [Goal — specific and measurable]
2. [Goal]
3. [Goal]

## Core User Flow
1. [Step one]
2. [Step two]
3. ...

## Features
### [Feature Category One]
- [Feature description]
- [Feature description]

## Scope
### In Scope
- [What you are building]
### Out of Scope
- [What you are explicitly NOT building]

## Success Criteria
1. [Specific, verifiable condition]
2. [Condition]
3. [Condition]
```

---

### File 2: architecture.md

**What it does:** Full tech stack, system boundaries, storage model, auth model, and invariants the codebase must never violate.

**Why it matters:** THE most important file. Without it, the agent makes architectural decisions that slowly corrupt the codebase. The invariants section is what separates good from great — violations become immediately visible.

**AI prompt to generate:**
```
Help me write an architecture.md file. Include:

- A stack table with each layer, technology, and its role
- System boundaries — which folder owns which responsibility
- Storage model — what goes in database vs file storage vs cache
- Auth and access model — how authentication and ownership work
- Any AI or background task models if relevant
- Invariants — rules the codebase must never violate (at least 4)

My stack and key decisions: [paste from architectural conversation]
Write in plain Markdown with tables where appropriate.
Be specific.
```

**Template structure:**
```markdown
# Architecture Context

## Stack
| Layer     | Technology             | Role   |
|-----------|------------------------|--------|
| Framework | [Next.js + TypeScript] | [Role] |
| UI        | [Tailwind + shadcn/ui] | [Role] |
| Auth      | [Clerk]                | [Role] |
| Database  | [Prisma + PostgreSQL]  | [Role] |
| [Layer]   | [Technology]           | [Role] |

## System Boundaries
- `[folder]/` — [Responsibility]
- `[folder]/` — [Responsibility]

## Storage Model
- **Database**: [What lives here]
- **Blob/File Storage**: [What lives here]
- **Cache**: [What lives here — if applicable]

## Auth and Access Model
- [How auth works]
- [How ownership works]
- [How access control works]

## Invariants
1. [Rule the codebase must never violate]
2. [Invariant two]
3. [Invariant three]
4. [Invariant four]
```

---

### File 3: code-standards.md

**What it does:** TypeScript conventions, framework patterns, API route structure, file organization, styling rules.

**Why it matters:** Without it, the pattern in unit 5 looks different from unit 20. Types handled inconsistently. Components structured differently. Small inconsistencies that individually look fine — but together create an unreadable, unmaintainable codebase.

**AI prompt to generate:**
```
Help me write a code-standards.md file. Include:

- General principles (keep modules small, fix root causes, don't mix concerns)
- TypeScript rules (strict mode, avoid any, validate external input)
- [Framework] conventions (server components, client boundaries, route handlers)
- Styling rules (use tokens, no hardcoded hex, follow border radius scale)
- API route rules (validate input, enforce auth, consistent response shapes)
- Data and storage rules (metadata in DB, large content in blob storage)
- File organization (what lives in each folder)

Write as imperative rules, not suggestions. Use this stack:
[paste your stack from architecture.md]
```

**Template:**
```markdown
# Code Standards

## General
- [Principle]
- [Principle]

## TypeScript
- [Rule]
- [Rule]

## [Framework]
- [Convention]
- [Convention]

## Styling
- [Rule]
- [Rule]

## API Routes
- [Rule]
- [Rule]

## Data and Storage
- [Rule]
- [Rule]

## File Organization
- `[folder]/` — [What belongs here]
- `[folder]/` — [What belongs here]
```

---

### File 4: ai-workflow-rules.md

**What it does:** Defines how the agent should behave while building — scoping rules, when to split work, handling missing requirements, and verification.

**Why it matters:** Makes the agent disciplined. Without it, the agent goes too broad, combines unrelated concerns, makes assumptions, and skips verification.

**AI prompt to generate:**
```
Help me write an ai-workflow-rules.md file. Define how an AI coding
agent should behave while building this project. Include:

- Overall approach (spec-driven, incremental)
- Scoping rules (one unit at a time, no speculative changes)
- When to split work into smaller steps
- How to handle missing or ambiguous requirements
- Which files should not be modified without explicit instruction
- How to keep documentation in sync
- Verification checklist before moving to next unit

Write as direct instructions. Not guidelines — rules.
Use imperative language.
```

**Template:**
```markdown
# AI Workflow Rules

## Approach
[Overall development approach description]

## Scoping Rules
- Work on one feature unit at a time
- Prefer small, verifiable increments over large speculative changes
- Do not combine unrelated system boundaries in one step

## When to Split Work
Split if it combines:
- [Concern one]
- [Concern two]
- [Concern three]
If a change cannot be verified end to end quickly, the scope is too broad.

## Handling Missing Requirements
- Do not invent product behavior not defined in context files
- If ambiguous, resolve in the relevant context file before implementing
- If missing, add as open question in progress-tracker.md before continuing

## Protected Files
Do not modify without explicit instruction:
- [e.g. components/ui/* — generated UI library components]
- [e.g. Third-party library internals]

## Keeping Docs in Sync
Update the relevant context file whenever implementation changes:
system architecture, storage model, code conventions, feature scope.

## Before Moving to Next Unit
1. Current unit works end to end within its defined scope
2. No invariant in architecture.md was violated
3. progress-tracker.md reflects completed work
4. npm run build passes
```

---

### File 5: ui-context.md

**What it does:** Visual language — color tokens, typography, border radius scale, component library conventions, layout patterns, icon usage.

**Why it matters:** Without it, the agent uses raw hex values, inconsistent border radii, and mixes component patterns. The UI looks like ten different developers built it.

**How to create:** Design first, then document. Start with a conversation:
```
I'm building [describe app]. Help me design a color token system.
The aesthetic I want: [describe feel — dark/light, technical/friendly, etc.]
Generate:
- Complete color palette with semantic token names and hex values
- Typography recommendations
- Border radius scale
Give me output as a Markdown table I can paste into ui-context.md.
```

**Template:**
```markdown
# UI Context

## Theme
[Describe overall visual language]

## Colors
| Role            | CSS Variable       | Value    |
|-----------------|--------------------|----------|
| Page background | `--bg-base`        | `#[hex]` |
| Surface         | `--bg-surface`     | `#[hex]` |
| Primary text    | `--text-primary`   | `#[hex]` |
| Muted text      | `--text-muted`     | `#[hex]` |
| Primary accent  | `--accent-primary` | `#[hex]` |
| Border          | `--border-default` | `#[hex]` |
| Error           | `--state-error`    | `#[hex]` |
| Success         | `--state-success`  | `#[hex]` |

## Typography
| Role      | Font         | Variable      |
|-----------|-------------|---------------|
| UI text   | [Font Name] | `--font-sans` |
| Code/mono | [Font Name] | `--font-mono` |

## Border Radius
| Context           | Class            |
|-------------------|------------------|
| Inline / small UI | `rounded-[size]` |
| Cards / panels    | `rounded-[size]` |
| Modals / overlays | `rounded-[size]` |

## Component Library
[Library name and conventions]

## Layout Patterns
- [Pattern — e.g. Editor: full-viewport split]
- [Pattern — e.g. Sidebars: fixed width with border separator]

## Icons
[Library name, style, sizes]
```

---

### File 6: progress-tracker.md

**What it does:** Tracks current phase, what's complete, what's in progress, what's next, open questions, architecture decisions, and session notes.

**Why it matters:** AI agents have no memory between sessions. This is how you restore full context in a single prompt. Without it, you spend 15 minutes every session re-explaining your project. With it, you're back in motion in seconds.

**This file STARTS EMPTY and is updated constantly.** It's the only file that changes throughout the build.

**Template:**
```markdown
# Progress Tracker

Update this file after every meaningful implementation change.

## Current Phase
- [e.g. Not started / In progress / Complete]

## Current Goal
- [What you are building right now]

## Completed
- None yet.

## In Progress
- None yet.

## Next Up
- [First unit to build]

## Open Questions
- [Any unresolved product or technical decisions]

## Architecture Decisions
- [Decisions made that affect system design — include WHY]

## Session Notes
- [Context needed to resume work in next session]
```

---

## Quick Bootstrap (copy-paste into project)

When initializing a new project for the user:

1. Create `context/` folder with all 6 blank templates
2. Create `CLAUDE.md` entry point at project root
3. Use a planning AI (or your own knowledge) to fill in each file based on the architectural conversation
4. Review all files for accuracy before the coding agent touches anything

**Remember:** The templates give the structure. The architectural conversation gives the content. Review and refine until each file accurately represents the system. These files will evolve — start with what you know and update as decisions are made.