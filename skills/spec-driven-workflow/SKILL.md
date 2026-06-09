---
name: spec-driven-workflow
description: Master methodology for building production apps with AI agents. Combines the six-file context system (project foundation) with Superpowers execution discipline (TDD, subagents, systematic debugging). Use when starting any new project, planning a feature, or when the user asks about AI-driven development workflows.
version: 2.1.0
author: Adapted from JS Mastery spec-driven methodology + Superpowers execution discipline
tags: [spec-driven, ai-development, architecture, context-files, unit-planning, build-workflow, superpowers, orchestrator]
related_skills: [context-files-bootstrap, agentic-coding-patterns, test-driven-development, subagent-driven-development, systematic-debugging, writing-plans]
---

# Spec-Driven Agentic Development (with Superpowers)

Complete methodology for building production-ready applications with AI coding agents. Merges two complementary systems:

- **Foundation Layer (this skill + context-files-bootstrap):** Six context files, spec files, unit decomposition, UI coherence, prompt patterns, deployment. Answers "what are we building and what are the rules?"
- **Discipline Layer (Superpowers skills):** TDD enforcement, subagent-driven development with two-stage review, systematic debugging, git worktree isolation. Answers "how do we build it with rigor?"

**Core principle:** You are the architect. The AI is the implementation engine. The thinking stays with you — the AI executes at speed. Context files give the agent the map. Superpowers gives it the method.

## When to Use This Skill

Load this skill when:
- Starting a new project the user wants built with AI
- The user describes an idea and wants to build it
- Planning features for an existing AI-built project
- The user asks about "how to build with AI agents" or "spec-driven development"
- Debugging why an AI-built project is falling apart (context drift)

**Also load these companion skills at the right moments:**
- `context-files-bootstrap` — when setting up project foundation files
- `agentic-coding-patterns` — when actively building (prompt patterns, deployment, anti-patterns)
- `test-driven-development` — during implementation (RED-GREEN-REFACTOR)
- `subagent-driven-development` — when executing plans with delegate_task
- `systematic-debugging` — when something breaks (4-phase root cause)
- `writing-plans` — when the spec needs breaking into micro-tasks

## The Unified Workflow

```
FOUNDATION LAYER (this skill + context-files-bootstrap)
  1. Architectural Conversation → planning AI, Socratic refinement
  2. Six Context Files → project-overview, architecture, code-standards,
     ai-workflow-rules, ui-context, progress-tracker
  3. Unit Decomposition → numbered, scoped, verifiable units
  4. Spec Files → one per unit with goal, design, implementation, verification

DISCIPLINE LAYER (Superpowers skills)
  5. Build Loop per unit:
     a. writing-plans → break spec into 2-5 min micro-tasks
     b. subagent-driven-development → execute via delegate_task
        with two-stage review (spec compliance, then code quality)
     c. test-driven-development → RED-GREEN-REFACTOR on every task
     d. agentic-coding-patterns → imprint after UI, remember at session end
  6. When things break → systematic-debugging (4-phase root cause)
  7. Deployment → agentic-coding-patterns deployment checklist
```

---

## Part 1: Foundation Layer

### 1. Architectural Conversation (before any code)

Open a **planning AI** (not a coding agent). Talk through the idea until the system is clear. Push back on answers. Cover:

- What does this thing actually do?
- Who uses it and what do they need?
- What are the core user flows from start to finish?
- What are the most complex parts technically?
- What could go wrong?
- What are the technology decisions and why?
- What is explicitly OUT of scope?

**Starter prompt:**
```
I have an idea for an application. I want you to help me think it
through before I start building. Here's the idea: [2-3 sentences]
Ask me questions one at a time to help me clarify: core user flows,
most technically complex parts, data and storage requirements,
auth and access model, what's in scope vs out of scope, technology
decisions and why. Push back when something is vague or you see a
potential problem.
```

### 2. Write Six Context Files

After the conversation, organize the output into six Markdown files in a `context/` folder. These travel with the project for its entire life.

Files: `project-overview.md`, `architecture.md`, `code-standards.md`, `ai-workflow-rules.md`, `ui-context.md`, `progress-tracker.md`

Plus an entry point file (`CLAUDE.md` / `AGENTS.md` / `.cursorrules`) that tells the agent to read these files before doing anything.

**Load `context-files-bootstrap` skill for full templates and AI generation prompts for each file.**

### 3. Decompose Into Units

Break the entire build into numbered, scoped, verifiable units BEFORE writing code. Not vague phases like "build the dashboard" — concrete units like "Build the project sidebar with My Projects and Shared tabs, empty placeholder states, and open/close behavior. No API calls yet."

**Rules for a good unit:**
- Produces ONE visible, verifiable result
- Stays within ONE system boundary (don't mix UI + database + background tasks)
- Has a checklist of conditions for "done"
- Buildable in a single focused session
- Dependencies introduced just-in-time, not upfront

**Decomposition prompt:**
```
I'm building [app]. My context files define the full architecture and
feature set. Help me break the entire build into units:
- Each unit produces one visible result
- Each unit stays within one system boundary
- Dependencies introduced just in time
- Units always done together should be merged
- Units with no standalone result should merge with adjacent units
Output numbered list with: unit number, name, what it builds, dependencies.
```

Save as `context/specs/00-build-plan.md`.

**Unit ordering rules:**
- Dependencies first (B requires A → A comes first)
- Security before functionality (auth always before protected features)
- Backend before frontend wiring (API routes first, then UI connection)
- UI shells before real data (components with placeholders, then connect)
- Install dependencies just-in-time (not all upfront)

### 4. Write Spec Files (one per unit)

Each unit gets a spec file: `context/specs/NN-feature-name.md`

**Spec file structure:**
```markdown
# Unit NN: [Feature Name]

## Goal
One or two sentences. Concrete output of this unit.

## Design
Visual and structural decisions. Reference ui-context.md tokens.
Prevents the agent from guessing visually.

## Implementation
### [Component/Sub-section Name]
Detailed description. No ambiguity about what done looks like.

### [Next sub-section]
Description.

## Dependencies
- package-name (reason)

## Verify when done
- [ ] Condition one
- [ ] Condition two
- [ ] No TypeScript errors
- [ ] No console errors
- [ ] Responsive at mobile and desktop
- [ ] npm run build passes
```

**Generate via planning AI:**
```
Here is my project overview: [paste]
Here is my architecture: [paste]
I want to implement: [describe feature]
Write a detailed spec file with Goal, Design, Implementation, Dependencies,
and Verification checklist. Be as specific as possible.
```

---

## Part 2: Discipline Layer (Superpowers Integration)

### 5. Build Loop (per unit)

This is where Superpowers skills kick in. For each unit:

**Step A — Break spec into micro-tasks with `writing-plans`:**
Load `writing-plans`. Feed it the spec file. It produces 2-5 minute tasks with exact file paths, complete code stubs, and verification steps. Each task is small enough that a subagent can execute it without drifting.

**Step B — Execute with `subagent-driven-development`:**
Load `subagent-driven-development`. Use `delegate_task` to dispatch each micro-task to a fresh subagent. Two-stage review per task:
1. Spec compliance — does the output match what was asked?
2. Code quality — is the implementation clean, consistent, and following code-standards.md?

**Step C — Enforce TDD with `test-driven-development`:**
Load `test-driven-development`. Every task follows RED-GREEN-REFACTOR:
1. Write failing test → watch it fail → write minimal code → watch it pass → commit
2. Delete any code written before tests exist
3. Never skip tests for "simple" changes

**Step D — Apply session patterns from `agentic-coding-patterns`:**
- After UI work → run imprint (capture component patterns, check consistency)
- At session end → run remember (compress decisions, update progress-tracker.md)
- Use the six prompt patterns (unit implementation, focused correction, close-out, analysis-before-fixing, drift correction, spec-driven)

**Standard implementation prompt (when not using subagents):**
```
Read context/specs/NN-feature-name.md.
Update context/progress-tracker.md to mark this as in progress.
Implement it exactly as specified.
Do not go beyond the scope of this unit.
```

### 6. When Things Break

**Load `systematic-debugging`** — 4-phase root cause process: understand the bug before touching code. Never guess at fixes.

**Also use the analysis-before-fixing pattern:**
```
When I [action], I get this error: [paste full error].
Analyze it by following best practices from [relevant docs].
Provide your reasoning and what you think is wrong.
Do NOT fix yet — let me review your analysis first.
```

This prevents context pollution and lets you vet the approach.

### 7. Deployment

From `agentic-coding-patterns`:
- Switch all services from dev to production keys
- Add `"postinstall": "prisma generate"` to package.json (if using Prisma)
- Expect first deploy to fail — iterate: inspect → fix one thing → push → repeat
- Common culprits: package-lock.json drift, missing Prisma generate, env var mismatch

---

## Why AI Projects Fail (two failure modes)

**Failure Mode 1: Vibe Coding Collapse**
Opening the agent, describing what you want in broad strokes, reacting to whatever comes out. First hour feels incredible. Then adding features breaks things. The agent contradicts earlier decisions. Codebase fights you.

**Root cause:** The agent had no foundation — every decision was a guess, and guesses compound.

**Failure Mode 2: Feature Drift**
Initial build works. Two weeks later, new feature breaks everything. Agent forgot architectural decisions, naming conventions, why logic was written that way. "Fixes" things that weren't broken.

**Root cause:** AI agents have no memory between sessions. Without documented context, every session starts from zero.

**Both fixed by:** Writing the system down before building it (Foundation Layer). Then enforcing discipline during execution (Superpowers Layer).

## The Two-Prompt Contrast

**Bad (vibe coder):**
> "Build me a SaaS app with authentication and a real-time canvas."

**Good (spec-driven + Superpowers):**
> "I'm adding a Liveblocks room provider to the workspace route. Auth is already handled by Clerk middleware. The canvas uses React Flow. Room tokens should be issued only after verifying project membership. Wire the provider into the existing workspace layout without touching the sidebar or navbar."

The AI isn't smarter in the second case — the developer is. They know their auth layer, understand component boundaries, and communicate *decisions* not *wishes*.

## Skill Loading Guide

During a build, load skills in this order depending on the phase:

| Phase | Skills to Load |
|-------|---------------|
| Starting a new project | `spec-driven-workflow` + `context-files-bootstrap` |
| Planning a feature | `spec-driven-workflow` + `writing-plans` |
| Implementing a feature | `test-driven-development` + `subagent-driven-development` + `agentic-coding-patterns` |
| Something broke | `systematic-debugging` + `agentic-coding-patterns` |
| Deploying | `agentic-coding-patterns` |
| After UI work | `agentic-coding-patterns` (imprint pattern) |
| End of session | `agentic-coding-patterns` (remember pattern) |

---

## Orchestrator Mode

This skill supports two operating modes. Choose based on whether you have access to external coding agents (Claude Code, Codex CLI, OpenCode) or need to build directly.

### Mode A: Builder Mode (Hermes writes the code)

You execute everything yourself. Load all skills. Write code, run tests, debug. Best when no external coding agents are available.

### Mode B: Orchestrator Mode (you design, sub-agents build)

You NEVER write code. Your entire job is:
1. **Architect** — run the architectural conversation, produce context files
2. **Plan** — decompose into units, write spec files
3. **Dispatch** — send each unit to a coding agent via `delegate_task`
4. **Review** — verify sub-agent output against the spec, approve or send corrective feedback
5. **Track** — update progress-tracker.md after each completed unit

The sub-agents handle all implementation. They read the context files you created and execute the spec you gave them.

### Orchestrator Workflow

```
USER describes idea
      │
      ▼
YOU (Hermes)                    YOU (Hermes)                    SUB-AGENT
─────────────                   ─────────────                   ─────────
│                               │                               │
├─ Architectural conversation   │                               │
│  (with user, Socratic)       │                               │
│                               │                               │
├─ Context files (6 files)     │                               │
│  + CLAUDE.md entry point     │                               │
│                               │                               │
├─ Unit decomposition          │                               │
│  (00-build-plan.md)          │                               │
│                               │                               │
├─ Spec files                  │                               │
│  (one per unit)              │                               │
│                               │                               │
│                               ├─ dispatch unit NN ────────────→ reads context/
│                               │   delegate_task(              │ reads spec file
│                               │     goal, context,            │ follows TDD
│                               │     toolsets                  │ implements
│                               │   )                           │ returns summary
│                               │                               │
│                               ←── review output ──────────────┤
│                               │   against spec checklist      │
│                               │                               │
│                               ├─ if FAILS:                    │
│                               │   corrective prompt ──────────→ fixes specific issue
│                               │   (Pattern 2: focused fix)   │
│                               │                               │
│                               ├─ if PASSES:                   │
│                               │   mark complete in progress   │
│                               │   tracker, next unit          │
│                               │                               │
├─ Imprint (after UI units)    │                               │
├─ Remember (session end)      │                               │
│                               │                               │
├─ Deployment                  │                               │
```

### delegate_task Templates for Orchestrator Mode

**Standard implementation dispatch:**
```
goal: "Implement unit NN from context/specs/NN-feature-name.md.
  Read the full spec file. Follow RED-GREEN-REFACTOR (write failing
  test first, minimal code to pass, commit). Do not exceed scope."
context: "Project: [name]. Stack: [from architecture.md].
  Context files at context/ in project root — read them first.
  Architecture invariants: [key rules from architecture.md].
  Code standards: [key rules from code-standards.md]."
toolsets: ["terminal", "file", "web"]
```

**Bug fix dispatch:**
```
goal: "Debug and fix: [paste error/symptom].
  Follow systematic-debugging: reproduce → isolate → root cause → fix.
  Context files at context/. Do not fix without finding root cause."
context: "Project: [name]. Stack: [from architecture.md].
  Recent changes: [from progress-tracker.md session notes]."
toolsets: ["terminal", "file", "web"]
```

**UI component dispatch:**
```
goal: "Implement UI for [component] from context/specs/NN-name.md.
  Follow ui-context.md for colors, typography, spacing, border radius.
  Follow layout patterns. Use named color tokens — no hardcoded hex."
context: "Design tokens in context/ui-context.md.
  Component library: [shadcn/ui, etc.].
  Layout patterns: [from ui-context.md]."
toolsets: ["terminal", "file", "web"]
```

### Review Checklist (approve/reject sub-agent output)

Before marking a unit complete, verify:
- [ ] Output matches every item in the spec's verification checklist
- [ ] No scope creep — agent did not add unrequested features
- [ ] Code follows code-standards.md conventions
- [ ] No architecture.md invariants violated
- [ ] Tests exist and pass (if TDD was required)
- [ ] UI matches ui-context.md tokens (if UI unit)
- [ ] `npm run build` passes (or equivalent)

If any check fails → send a focused corrective prompt. Never fix it yourself — send it back to the sub-agent.

### Skill Loading in Orchestrator Mode

| Phase | Skills to Load |
|-------|---------------|
| Starting / Planning | `spec-driven-workflow` + `context-files-bootstrap` |
| Dispatching units | `agentic-coding-patterns` (Pattern 7: Subagent Dispatch) |
| Reviewing output | `agentic-coding-patterns` (Pattern 4: Analysis Before Fixing) |
| Debugging failures | `systematic-debugging` + `agentic-coding-patterns` |
| After UI units | `agentic-coding-patterns` (imprint pattern) |
| End of session | `agentic-coding-patterns` (remember pattern) |

**Key difference from Builder Mode:** You never load `test-driven-development`, `subagent-driven-development`, or `writing-plans` yourself — those are for the sub-agents. You focus on architecture, specs, dispatch, and review.

### Why Orchestrator Mode Is More Effective

1. **Fresh context per task** — each sub-agent starts clean, reads context files, executes one thing. No drift from long sessions.
2. **Parallel execution** — dispatch 2-3 independent units simultaneously via `delegate_task` batch mode.
3. **You stay at the right level** — architectural thinking, not implementation details. Exactly what senior engineers do.
4. **Verifiable, not hopeful** — every unit has a checklist. You accept or reject based on evidence.
5. **The sub-agents already have Superpowers** — Claude Code, Codex, and OpenCode can load TDD, systematic debugging, and subagent-driven-development natively via their plugin systems. You just give them the map.

## Mindset

> "Senior engineers at Google, Amazon, and Netflix sometimes go months without writing production code. They're designing systems, making architectural decisions, reviewing what others ship. Software engineering has never been about typing the most lines per day. It's always been about thinking clearly about what should exist before you build it. AI didn't invent that discipline — it just made it the most important skill in the room."

> "The gap isn't between developers who use AI and developers who don't. It's between developers with a system and developers without one." — Combined wisdom from JS Mastery & Superpowers