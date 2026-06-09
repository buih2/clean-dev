# Scheduled Agent Continuation with Six-File Context

Use this pattern when the user asks Hermes to resume or supervise an external coding agent later (for example after a Claude Code token reset) while keeping project state durable.

## When to use

- A coding agent is mid-plan or mid-implementation and cannot continue until a reset/window later.
- The user wants Hermes to "manage it", answer routine agent questions, and report back.
- The project needs durable state so the future run can resume without relying on chat history.

## Setup before scheduling

1. Identify the repo path and active external agent/session state.
2. Initialize or update six-file context in the repo:
   - root `AGENTS.md` and/or agent-specific `CLAUDE.md`
   - `context/project-overview.md`
   - `context/architecture.md`
   - `context/ui-context.md`
   - `context/code-standards.md`
   - `context/ai-workflow-rules.md`
   - `context/progress-tracker.md`
   - `context/specs/00-build-plan.md`
3. Link the current source-of-truth plan/specs from the context files instead of duplicating long plans into every file.
4. Record the handoff in `progress-tracker.md`:
   - current phase and goal
   - what is complete/in-progress
   - exact next action for the future agent run
   - known open questions
   - dirty/untracked files that matter

## Scheduling prompt contents

The cron/continuation prompt should be self-contained and include:

- repo path and user intent
- mandatory skills to load, usually the coding-agent skill plus this skill
- required files to inspect first
- how to find/resume the external agent session, preferably via tmux
- exact instruction to send to the coding agent
- rules for answering questions and approving routine actions
- refusal boundaries: destructive commands, secret exposure, git push/force push, deleting specs/context/source, committing generated artifacts
- when to stop and report: blocker, agent limit, completed phase, or safe running state
- final report schema: resumed?, task, commits, tests, questions answered, git status, next step/blocker

## Management rules

- Keep ownership clear: Hermes orchestrates and answers/records decisions; the chosen coding agent implements the module unless the user explicitly changes agent families.
- If the agent asks for approval of an already-written plan, approve and instruct task-by-task execution with tests and progress updates.
- If the agent asks to run normal dev commands (tests, build, dependency install inside repo), approve.
- If a real product/security decision is missing, update `context/progress-tracker.md` under Open Questions and report the blocker rather than inventing behavior.
- If the agent hits another rate/token/session limit, report the exact message and do not silently switch tools.
- Always verify with `git status --short` before the final report and mention dirty files.

## Example continuation instruction to the coding agent

```text
Continue this project. First read CLAUDE.md, context/progress-tracker.md, context/specs/00-build-plan.md, and the referenced source specs/plans. Use the workflow already referenced by the plan. If the plan is incomplete, finish it first. If it is complete, implement it task-by-task starting at the first unchecked task. Work one task at a time, run the specified tests, commit only verified checkpoints, and update context/progress-tracker.md after meaningful changes. Do not skip tests. Do not implement out-of-scope work. If you need a decision, ask; Hermes will answer from the context files where possible.
```
