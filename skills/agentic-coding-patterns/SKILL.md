---
name: agentic-coding-patterns
description: Practical prompt patterns and techniques for coding with AI agents. Covers prompt patterns, the five in-session agent skills, and bridges to Superpowers execution discipline (TDD, subagents, systematic debugging). Use when actively building features or debugging.
version: 2.0.0
tags: [ai-coding, prompt-engineering, agent-skills, patterns, deployment, superpowers]
related_skills: [spec-driven-workflow, context-files-bootstrap, test-driven-development, subagent-driven-development, systematic-debugging, writing-plans]
---

# Agentic Coding Patterns (with Superpowers)

Practical techniques and prompt patterns for building production software with AI coding agents. Merges patterns from JS Mastery builds (Job Pilot, Ghost AI) with Superpowers execution discipline.

---

## Skill Loading Guide

During implementation, load these in combination:

| What You're Doing | Skills to Load |
|------------------|---------------|
| Implementing features | `agentic-coding-patterns` + `test-driven-development` + `subagent-driven-development` |
| Debugging | `agentic-coding-patterns` + `systematic-debugging` |
| Planning micro-tasks | `agentic-coding-patterns` + `writing-plans` |
| After UI work | `agentic-coding-patterns` (imprint pattern) |

---

## Prompt Patterns (memorize these)

### Pattern 1: The Unit Implementation Prompt

```
Read context/specs/NN-feature-name.md.
Update context/progress-tracker.md to mark this unit as in progress.
Implement it exactly as specified.
Do not go beyond the scope of this unit.
```

**With TDD (load `test-driven-development` first):**
```
Read context/specs/NN-feature-name.md.
Update context/progress-tracker.md to mark this unit as in progress.
Follow TDD: write failing test first, watch it fail, write minimal code,
watch it pass, commit. Delete any code written before tests exist.
Do not go beyond the scope of this unit.
```

### Pattern 2: The Focused Correction Prompt

```
The [specific element] does not match the spec.
Expected: [what the spec says].
Current: [what was built].
Fix only this. Do not change anything else.
```

### Pattern 3: The Close-Out Prompt

```
Implementation is complete and verified.
Mark unit NN complete in context/progress-tracker.md.
Push branch feat/NN-feature-name to GitHub.
```

### Pattern 4: Analysis Before Fixing

When something breaks, do NOT ask the agent to fix it immediately. Load `systematic-debugging` and analyze first.

```
When I [action], I get this error: [paste full error].
Analyze it by following best practices from [relevant docs URL or skill name].
Provide your reasoning and what you think is wrong.
Do NOT fix yet — let me review your analysis first.
```

### Pattern 5: The Drift Correction Prompt

```
I notice you are going beyond unit scope. The unit spec only requires [X].
Revert any changes that are not directly related to [X].
Focus exclusively on [X] as defined in context/specs/NN-feature-name.md.
```

### Pattern 6: The Spec-Driven Prompt (for complex features)

```
I am adding [feature] to the [route/component]. [Auth layer] is already
handled by [middleware/provider]. [Component/library] is used for [purpose].
[Constraint — what must be true]. Wire [new thing] into the existing
[layout/component] without touching [protected area].
```

Key elements: name the system boundaries, name what is already handled, name what must NOT be touched.

### Pattern 7: The Subagent Dispatch Prompt

When using `subagent-driven-development` with `delegate_task`:

```
goal: "Implement [micro-task from writing-plans] in [file path].
  Context: [relevant spec section]. Use TDD: test first, then code.
  Verify: [specific verification steps]."
context: "Project uses [stack]. Context files at context/.
  Architecture: [key invariants]. Code standards: [key rules]."
toolsets: ["terminal", "file", "web"]
```

---

## The Five In-Session Agent Skills

Commands you run inside a coding agent session at specific moments. From the Job Pilot workflow. Each maps to a Superpowers equivalent for deeper discipline.

| Skill | When | What It Does | Superpowers Equivalent |
|-------|------|-------------|----------------------|
| **architect** | Before complex features | Reads context files, asks focused questions, surfaces unmade decisions, produces a plan | `writing-plans` — breaks the plan into micro-tasks |
| **remember** | End of every session | Compresses session: decisions, patterns, progress → progress-tracker.md | None (unique to JS Mastery workflow) |
| **review** | After feature built | Checks plan compliance, architecture boundaries, production readiness. Returns issues by severity. Never auto-fixes. | `requesting-code-review` — formal pre-review checklist |
| **recover** | When things break | Diagnoses failure mode (bug vs polluted context vs wrong assumption) → recovery path | `systematic-debugging` — 4-phase root cause process |
| **imprint** | After UI work | Captures component patterns, scans for inconsistencies, produces fix list | None (unique to JS Mastery workflow) |

### How to Simulate These

**architect:**
```
Before implementing [feature], read context/progress-tracker.md.
Ask me focused questions about anything unclear or undecided.
List decisions we need to make before coding.
Do NOT implement until I confirm the plan.
```

**remember:**
```
Summarize this session: decisions made, patterns established, progress
completed, current build state. Write to context/progress-tracker.md
under Session Notes so the next session resumes cleanly.
```

**review:**
```
Review the implementation against context/specs/NN-name.md.
Check: matches spec? Respects architecture boundaries? Production-ready?
Return issues by severity (critical/important/minor).
Do NOT auto-fix — just report.
```

**recover (lightweight — for deeper debugging load `systematic-debugging`):**
```
Something is broken: [describe symptoms]. Diagnose failure mode:
targeted bug, polluted context, wrong assumption from earlier, or other.
Give me the recovery path. Do NOT implement fixes yet.
```

**imprint:**
```
Scan the codebase for UI inconsistencies: buttons, spacing, typography,
color usage. Compare against ui-context.md. Report components that
do not match the design system. Do NOT fix — produce the list.
```

---

## Superpowers Integration Patterns

### TDD Loop (from `test-driven-development`)

When `test-driven-development` is loaded, enforce this cycle on every task:

```
RED   → Write a failing test for the behavior
GREEN → Write the MINIMAL code to make it pass
REFACTOR → Clean up while tests stay green
COMMIT → Commit the passing code + test together
```

**Hard rule:** Delete any implementation code written before its test exists. The agent must never write code without a failing test first.

**When to skip TDD:** Exploratory spikes, throwaway prototypes, README/docs changes. Everything else gets tests.

### Subagent Two-Stage Review (from `subagent-driven-development`)

When dispatching via `delegate_task`, each subagent's output goes through:

```
Stage 1 — Spec Compliance Review:
  - Does the output match exactly what the task asked for?
  - Are all verification checklist items satisfied?
  - If NO → reject, return to subagent with specific feedback

Stage 2 — Code Quality Review:
  - Does the code follow code-standards.md?
  - Does it respect architecture.md invariants?
  - Is it clean, consistent, and maintainable?
  - If NO → reject, return with specific feedback
```

Only after both stages pass does the task count as complete.

### Systematic Debugging Phases (from `systematic-debugging`)

When something breaks, follow these 4 phases instead of guessing:

```
Phase 1 — REPRODUCE: Confirm you can trigger the bug reliably
Phase 2 — ISOLATE: Narrow down to the minimal reproduction case
Phase 3 — ROOT CAUSE: Identify exactly WHY it happens (not what fixes it)
Phase 4 — FIX + VERIFY: Apply the minimal fix, verify with a test
```

Never jump to Phase 4 without completing 1-3. This prevents the "fix the symptom, not the cause" spiral.

### Writing Micro-Tasks (from `writing-plans`)

When a spec file is ready, load `writing-plans` to break it into 2-5 minute implementation tasks. Each task must include:

- Exact file paths to create/modify
- Complete code stubs or precise descriptions
- Specific verification steps
- Dependencies on other tasks

This is the bridge between medium-grained spec files and subagent-ready micro-tasks.

---

## Background Task Pattern

For any AI generation or processing that takes more than a few seconds:

```
1. User submits prompt → frontend calls API route
2. API route triggers background task (Trigger.dev, Inngest, BullMQ, etc.)
3. Frontend polls/subscribes to task status via useRealtimeRun() or polling
4. AI agent runs in background, writes results to storage (Blob, S3, etc.)
5. Frontend renders results when task completes
```

**Status indicators to implement:**
- Show "Working..." or progress bar while task runs
- Disable input while generation is active
- Display thinking spinner/cursor
- Push completion message to chat/feed when done

**Real-time presence:** If using Liveblocks or similar, broadcast AI activity state so all connected users see when AI is working.

---

## Tool Calling Over Structured Output

**Problem:** `generateText` with `output` object relies on the model emitting a single JSON blob. Non-matching response → runtime error.

**Solution:** Use **tool calling** — each action is its own named tool.

```
Instead of:
  generateText({ output: MySchema })

Use:
  generateText({
    tools: {
      addNode: tool({ description: "Add a node to the canvas", parameters: nodeSchema }),
      moveNode: tool({ description: "Move a node", parameters: moveSchema }),
      addEdge: tool({ description: "Add an edge between nodes", parameters: edgeSchema }),
    }
  })
```

---

## Deployment Checklist

1. Switch all services from dev to production (new API keys for every service)
2. Comment out dev keys, add prod keys to .env and deployment platform env vars
3. Add postinstall script: `"postinstall": "prisma generate"` in package.json (essential for Vercel + Prisma)
4. Push to main branch, import into deployment platform
5. Paste all env vars at once (most platforms accept key=value pairs)
6. Expect first deploy to fail (it almost always does). Common culprits:
   - `package-lock.json` drift → delete and push fresh
   - Missing `prisma generate` → add postinstall script
   - Env var mismatch → verify all keys
   - Build-time secrets not accessible → check platform config
7. Iterate: inspect deployment logs → fix ONE thing → push → repeat

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails | What to Do Instead |
|-------------|-------------|-------------------|
| "Build me a SaaS app" (vague goal) | Agent guesses, guesses compound, codebase collapses | Use spec files with concrete details |
| Asking agent to fix without analyzing first | Context pollution, spiral of fixes | Analysis before fixing (Pattern 4) + `systematic-debugging` |
| Combining UI + backend + background tasks in one unit | Too much surface area, cross-boundary assumptions | One system boundary per unit |
| Installing all dependencies upfront | Noise, agent reaches for wrong tools | Just-in-time installs |
| Building features out of dependency order | Building on nonexistent foundations | Dependencies first, security before functionality |
| Skipping the progress tracker | Every session starts from zero | Update progress-tracker.md after every unit |
| Using structured output for complex generation | Model returns non-matching response | Tool-calling approach |
| Letting agent auto-fix review issues | Loses developer control | Review reports issues, developer decides fixes |
| Deploying without postinstall (Prisma projects) | Build fails on missing client | Add `"postinstall": "prisma generate"` |
| Writing code before tests | Untested code breaks silently, no regression safety | RED-GREEN-REFACTOR always — delete code without tests |
| Skipping subagent spec review | Subtle spec deviations compound across tasks | Two-stage review (spec compliance → code quality) |
| Jumping to fix without root cause | Fixes the symptom, bug resurfaces | 4-phase systematic debugging (reproduce → isolate → root cause → fix) |
| Letting agent decide scope mid-task | Scope creep during implementation | `writing-plans` micro-tasks with exact boundaries |