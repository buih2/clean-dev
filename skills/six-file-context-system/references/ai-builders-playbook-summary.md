# AI Builders Playbook / Six-File Context Methodology Summary

Source materials provided by the user:

- `Six-File Context Methodology.zip`
- `Build a Full Stack Systems Architecture App.docx`

## Core Idea

Do not start with code. Start with durable project context.

The human/Hermes is the architect. The AI coding agent is the implementation engine. The agent should execute a clarified system, not invent the system while coding.

## Why AI Builds Fail

### Failure Mode 1: Vibe-Coding Collapse

A vague prompt produces fast early output, but every architectural choice is a guess. Guesses compound. Later features break earlier assumptions and the codebase becomes hard to change.

### Failure Mode 2: Feature Drift

A project may start well, but a later session loses context. The agent forgets earlier decisions, naming conventions, component boundaries, and architecture rules. Without project-local memory, every session starts from zero.

## Architecture Conversation Before Code

Clarify these before opening a coding agent:

- What does the application do?
- Who uses it?
- What are the core flows?
- What are the complex technical patterns?
- What could go wrong?
- What data exists and where should it live?
- How do authentication, ownership, and access control work?
- What technology decisions are fixed and why?
- What is deliberately out of scope?
- What visual language should the UI follow?

Planning prompt:

```text
I have an idea for an application. I want you to help me think it through before I start building.

Idea: [describe idea]

Ask questions one at a time to clarify:
- core user flows
- most technically complex parts
- data and storage requirements
- authentication and access model
- in-scope and out-of-scope boundaries
- technology decisions and why

Push back when something is vague or risky. Help me think clearly about the system before code.
```

## The Six Files

The context folder contains:

```text
context/
  project-overview.md
  architecture.md
  code-standards.md
  ai-workflow-rules.md
  ui-context.md
  progress-tracker.md
```

### project-overview.md

Defines product intent: what the app is, who it is for, goals, flows, features, scope, and success criteria.

The out-of-scope section is especially important because it prevents the agent from inventing unnecessary features or dependencies.

### architecture.md

Defines stack, system boundaries, storage model, auth/access model, background/AI task model, and invariants.

Invariants are hard rules the codebase must never violate.

### code-standards.md

Defines shared implementation conventions so unit 20 looks like unit 1: TypeScript rules, framework patterns, API response shapes, file organization, data/storage rules, styling rules.

### ai-workflow-rules.md

Defines how the agent behaves: one unit at a time, no speculative changes, split broad work, handle missing requirements by recording questions, keep docs in sync, verify before moving on.

### ui-context.md

Defines visual language: tokens, typography, radii, component library, layout patterns, icon rules, interaction states. The agent should read the UI spec instead of inventing visual decisions.

### progress-tracker.md

The most frequently updated file. It records current phase, current goal, completed work, in-progress work, next steps, open questions, architecture decisions, and session notes. This is the session handoff mechanism.

## Entry Point

Create `AGENTS.md` by default, and `CLAUDE.md` for Claude Code when relevant. The content tells agents to read the six context files before implementing or making architecture decisions.

## Spec-Driven Development

After context exists, break the project into scoped units and save them in `context/specs/`.

A build plan lives at:

```text
context/specs/00-build-plan.md
```

Each unit gets a spec file:

```text
context/specs/01-feature-name.md
context/specs/02-next-feature.md
```

## Good Unit Rules

A good unit:

- Produces one visible or verifiable result.
- Stays within one system boundary.
- Has explicit dependencies.
- Has a checklist of done conditions.
- Can be built in one focused session.
- Avoids decisions that belong to another unit.

## Build Order Rules

- Dependencies first.
- Security/auth/access control before protected functionality.
- Backend/API before frontend wiring when both are non-trivial.
- UI shells before real data when that reduces ambiguity.
- Install packages just in time.
- Merge units that always happen together and have no separate verification point.
- Split units that cross unrelated boundaries or cannot be verified quickly.

## Unit Spec Pattern

Every unit spec should include:

1. Goal — what exists when done.
2. Design — visual/structural decisions for the unit.
3. Implementation — detailed steps by component or boundary.
4. Dependencies — packages and why they are needed now.
5. Verification checklist — exact done conditions.

## Three-Prompt Implementation Cycle

### Implement

```text
Read context/specs/NN-feature-name.md.
Update context/progress-tracker.md to mark this unit in progress.
Implement it exactly as specified.
Do not go beyond the scope of this unit.
```

### Correct

```text
The [specific element] does not match the spec.
Expected: [what the spec says].
Current: [what was built].
Fix only this. Do not change anything else.
```

### Close

```text
Implementation is complete and verified.
Mark unit NN complete in context/progress-tracker.md.
Update any architecture/progress notes needed for the next session.
```

## Practical Rule

If the coding agent is guessing, the context is incomplete. Stop implementation, update the relevant context or spec file, then continue.
