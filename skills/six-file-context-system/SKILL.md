---
name: six-file-context-system
description: "Use when starting, planning, or continuing any app/software build with AI agents. Establishes the six-file context methodology, entry-point files, phase specs, build-plan decomposition, implementation prompts, and progress-tracker discipline so agents build from durable project context instead of guessing."
version: 3.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [planning, workflow, context, architecture, spec-driven-development, ai-agents, templates]
    related_skills: [agent-ide-orchestration, writing-plans, subagent-driven-development]
---

# Six-File Context System

## Overview

Use this skill to set up or operate the **Six-File Context System** for AI-assisted software development. The method comes from the uploaded JavaScript Mastery playbook and user's notes on the full-stack systems architecture app build.

Core mindset: **the human/Hermes is the architect; the coding agent is the implementation engine.** Do the thinking before prompting. Give every agent durable context before it writes code.

The system prevents two common failure modes:

1. **Vibe-coding collapse** — the agent starts fast but compounds guesses because architecture, scope, and rules were never defined.
2. **Feature drift** — future sessions forget decisions and contradict earlier work because there is no persistent project context.

## When to Use

Use this skill for:

- Starting a new app or software project.
- Asking Claude Code, Codex, agy, OpenCode, Cursor, Windsurf, or another agent IDE to build features.
- Creating project context before implementation.
- Converting a vague idea into scoped build units.
- Resuming a long-running build across sessions.
- Fixing a project where the coding agent is drifting, making assumptions, or violating architecture.
- Building a full-stack app where product, architecture, UI, workflow, and progress need to stay synchronized.

Do not use this as a substitute for actual feature specs or code review. This skill creates and maintains the context system; implementation still needs plan/spec execution and verification.

## Required Project Files

Create an entry-point file at the project root plus six context files.

Preferred layout:

```text
AGENTS.md                     # or CLAUDE.md / .cursorrules depending on agent
context/
  project-overview.md
  architecture.md
  ui-context.md
  code-standards.md
  ai-workflow-rules.md
  progress-tracker.md
  specs/
    00-build-plan.md
    01-first-unit.md
```

The six files:

1. `project-overview.md` — what the product is, who it serves, core flows, features, in/out of scope, success criteria.
2. `architecture.md` — tech stack, system boundaries, storage model, auth/access model, and invariants the codebase must never violate.
3. `ui-context.md` — visual language, design tokens, typography, components, layout patterns, icon rules.
4. `code-standards.md` — language/framework conventions, API/data/styling rules, file organization.
5. `ai-workflow-rules.md` — how agents should scope work, split units, handle ambiguity, keep docs in sync, and verify.
6. `progress-tracker.md` — current phase, goal, completed/in-progress/next work, open questions, architecture decisions, session notes.

The entry-point file tells the agent to read the six files before implementing or making architectural decisions.

## Setup Workflow

### 0. Locate and inspect the target project

Before creating or editing files, verify the target project root:

- If the user names a project, search likely app roots (for this user's projects, often `/root/apps/`) instead of assuming the current working directory.
- Confirm with `git rev-parse --show-toplevel`, `git status --short`, and the presence of project docs/source files.
- Use absolute paths for reads/writes once the repo is identified.
- Check whether `AGENTS.md`, `CLAUDE.md`, `context/`, or `docs/superpowers/` already exist so you update/complete the context rather than duplicating it.

When a Superpowers plan/spec already exists, keep it as the detailed tactical plan and create a short `context/specs/NN-*.md` wrapper that points to it, names boundaries/dependencies, and states that the detailed plan wins unless it violates context invariants.

### 1. Have the architecture conversation first

Before creating files or opening a coding agent, clarify:

- What does this app do in one sentence?
- Who uses it and what do they need?
- What are the core user flows from start to finish?
- What are the technically complex parts?
- What could go wrong?
- What technology decisions are already made and why?
- What is explicitly out of scope?
- What data exists and where should it live?
- How does authentication, ownership, and access control work?
- What visual language should the UI follow?

Prompt pattern:

```text
I have an idea for an application. Help me think it through before I start building.

Idea: [describe the idea in 2-3 sentences]

Ask me questions one at a time to clarify:
- core user flows
- technical complexity
- data/storage needs
- authentication and access control
- in-scope and out-of-scope boundaries
- technology decisions and tradeoffs

Push back when something is vague or risky. Help me make the system clear before any code is written.
```

### 2. Generate the six files

Use the templates in `templates/` as the starting point. Fill them from the planning conversation. Accuracy matters more than polish; these files evolve as decisions change.

Quality bar:

- Product goals are specific and measurable.
- User flows are step-by-step, not vague.
- Out-of-scope items are explicit.
- Architecture lists exact folders/boundaries and storage responsibilities.
- Invariants are written as hard rules.
- UI context uses semantic tokens, not random raw hex values.
- AI workflow rules are direct commands, not suggestions.
- Progress tracker starts with the current goal and first unit.

### 3. Create the entry-point file

Use `AGENTS.md` by default because many agents support it. Also create/duplicate as needed:

- `CLAUDE.md` for Claude Code.
- `.cursorrules` for Cursor.
- Windsurf-specific file if needed.

The entry point must instruct the agent to read the context files in order and keep them updated.

### 4. Decompose the project into build units

Before implementation, create `context/specs/00-build-plan.md`.

A good unit:

- Produces one visible or verifiable result.
- Stays within one system boundary.
- Has explicit dependencies.
- Has a checklist of done conditions.
- Can be completed in one focused session.
- Does not require decisions that belong in another unit.

Ordering rules:

1. Dependencies first.
2. Security/auth/access control before protected functionality.
3. Backend/API before frontend wiring when both are large enough to split.
4. UI shell with placeholder data before real data if that reduces ambiguity.
5. Install dependencies just in time, not all upfront.
6. Merge adjacent units that always need to be done together and have no standalone verification point.
7. Split units that cross unrelated boundaries or cannot be verified quickly.

Decomposition prompt:

```text
I'm building [application]. The context files define the architecture and feature set.

Break the build into units using these rules:
- each unit produces one visible/verifiable result
- each unit stays within one system boundary
- dependencies are introduced just in time
- units that always happen together should be merged
- units with no standalone result should be merged with adjacent units

Inputs:
- features: [paste features]
- stack: [paste architecture]

Output a numbered build plan. For each unit include: unit number, name, what it builds, dependencies, and verification result.
```

### 5. Create one spec per unit

Each implementation unit gets a spec file: `context/specs/NN-feature-name.md`.

Spec pattern:

```markdown
# Unit NN: [Feature Name]

## Goal

One or two concrete sentences describing what exists when this unit is complete.

## Design

Visual and structural decisions specific to this unit. Reference `ui-context.md` tokens and layout rules.

## Implementation

### [Component / Boundary]

Detailed instructions for what to build and where.

### [Next Component / Boundary]

Detailed instructions.

## Dependencies

- package-name — why it is needed now

## Verify when done

- [ ] Specific condition one
- [ ] Specific condition two
- [ ] No TypeScript/build errors
- [ ] No console errors where applicable
- [ ] Responsive at required breakpoints where applicable
- [ ] Build/test command passes
```

Spec-generation prompt:

```text
Here is my project overview: [paste project-overview.md]
Here is my architecture: [paste architecture.md]
Here is my UI context if relevant: [paste ui-context.md]

I want to implement: [describe the unit]

Write a detailed spec file with:
- Goal
- Design
- Implementation broken into sub-sections
- Dependencies
- Verification checklist

Be specific. If anything is unclear, ask questions before writing the spec.
```

## Agent Operating Rules

When implementing in an AI coding agent:

1. Read `context/progress-tracker.md` first to understand current state.
2. Read the current phase/unit spec.
3. Read `project-overview.md`, `architecture.md`, `ui-context.md`, `code-standards.md`, and `ai-workflow-rules.md` as needed before editing.
4. Implement exactly the current unit. Do not go beyond scope.
5. If requirements are missing, add an open question to `progress-tracker.md`; do not invent behavior.
6. If implementation changes architecture, scope, UI rules, or standards, update the relevant context file before continuing.
7. Update `progress-tracker.md` after each meaningful implementation change.
8. Before closing a unit, verify the spec checklist and run the project's build/test command.

Three-prompt implementation cycle:

**Implement:**

```text
Read context/specs/NN-feature-name.md.
Update context/progress-tracker.md to mark this unit in progress.
Implement it exactly as specified.
Do not go beyond the scope of this unit.
```

**Correct:**

```text
The [specific element] does not match the spec.
Expected: [what the spec says].
Current: [what was built].
Fix only this. Do not change anything else.
```

**Close:**

```text
Implementation is complete and verified.
Mark unit NN complete in context/progress-tracker.md.
Update any architecture/progress notes needed for the next session.
```

## Using This Skill With Other Agent Skills

- With `agent-ide-orchestration`: Hermes creates/maintains context and specs, then delegates implementation to the chosen IDE agent.
- With `claude-code`: create/update `CLAUDE.md` and the six context files before resuming Claude Code; if a token reset or rate-limit window interrupts work, schedule a self-contained continuation that resumes the tmux Claude session, sends the exact next instruction, answers routine questions from context, and reports back with commits/tests/git status.
- With `writing-plans`: use six-file context to produce a durable implementation plan before code execution.
- With `subagent-driven-development`: split independent units only after context/spec boundaries are clear.
- With `verification-before-completion`: never claim a unit is complete until the spec checklist and build/test command pass.

## Scheduled Continuation Pattern

When a user asks Hermes to manage a coding agent after a future reset/window, do not rely on chat history alone. Before scheduling:

1. Put the current state into `context/progress-tracker.md`.
2. Ensure root `AGENTS.md`/`CLAUDE.md` points to the six context files and current source specs/plans.
3. Make the scheduled job prompt self-contained: repo path, skills to load, files to read, tmux/session handling, exact message to send the agent, approval/refusal boundaries, stop conditions, and final report shape.
4. Keep roles explicit: Hermes orchestrates and answers/records decisions; the chosen coding agent owns implementation for that module unless the user explicitly changes agent families.

See `references/scheduled-agent-continuation.md` for the full handoff pattern.

## Supporting Files

This skill includes reusable support files:

- `references/ai-builders-playbook-summary.md` — condensed notes from the uploaded playbook and DOCX.
- `references/ai-generation-prompts.md` — detailed AI generation prompts for each of the six context files, with template structures (absorbed from `context-files-bootstrap`).
- `references/scheduled-agent-continuation.md` — handoff pattern for resuming/supervising coding agents after token resets or future windows while preserving six-file context.
- `templates/AGENTS.md` — generic root entry point.
- `templates/CLAUDE.md` — Claude Code root entry point.
- `templates/context/*.md` — blank templates for the six context files.
- `templates/specs/unit-spec-template.md` — reusable feature/unit spec template.

Use `skill_view('six-file-context-system', file_path='templates/context/project-overview.md')` or similar to retrieve individual templates.

## Common Pitfalls

0. **Assuming the current working directory is the target project.** When the user says "read through the folders" or references a known project, first locate the actual repo (search under likely app roots such as `/root/apps/`, inspect git roots/status, and use absolute paths). Do not create context files in the Hermes Agent repo or another unrelated cwd by accident.
1. **Starting with implementation.** If the architecture conversation and six files do not exist, the agent is guessing.
2. **Writing vague context.** "Build a dashboard" is not context. Define users, flows, boundaries, storage, rules, and done conditions.
3. **Skipping out-of-scope.** Agents fill gaps with extra features unless explicitly told what not to build.
4. **Weak architecture invariants.** Invariants must be hard rules, such as auth before mutation or no long-lived work in request handlers.
5. **Mixing boundaries in one unit.** UI, API, database, and background work often need separate units unless they are tiny and inseparable.
6. **Letting specs become vague prompts.** A spec should say exactly what gets built, where, with what dependencies, and how to verify it.
7. **Not updating progress-tracker.md.** Without it, the next session starts from zero and feature drift returns.
8. **Installing dependencies too early.** Add packages just in time in the unit that uses them.
9. **Treating context files as static.** Update them when product, architecture, scope, or standards change.
10. **Claiming complete without verification.** Completion means the spec checklist is satisfied and the relevant build/test command passes.

## Verification Checklist

- [ ] Entry-point file exists at project root (`AGENTS.md`, `CLAUDE.md`, or agent-specific equivalent).
- [ ] All six context files exist under `context/` or `docs/context/`.
- [ ] `project-overview.md` has concrete goals, flows, scope, and success criteria.
- [ ] `architecture.md` has stack, boundaries, storage, auth/access, and invariants.
- [ ] `ui-context.md` defines tokens and layout/component rules.
- [ ] `code-standards.md` defines implementation conventions and file organization.
- [ ] `ai-workflow-rules.md` gives direct agent rules for scope, ambiguity, docs sync, and verification.
- [ ] `progress-tracker.md` names current phase, current goal, next work, open questions, and decisions.
- [ ] `context/specs/00-build-plan.md` exists before feature implementation begins.
- [ ] Current unit has its own spec with goal, design, implementation, dependencies, and verification checklist.
- [ ] Agent updated `progress-tracker.md` after meaningful work.
- [ ] Build/test command passed before claiming the unit complete.
