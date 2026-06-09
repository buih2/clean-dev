# One-unit agent phase verification

Use this reference when Hermes is orchestrating an external agent IDE through numbered plan tasks or phases, especially when the repo has a progress tracker and each task should end in a commit.

## Durable pattern

1. Re-open the authoritative plan/progress tracker before launching the next unit. Do not rely on an agent's self-reported “next task.”
2. If agent ownership or active task text changed, update the progress tracker first and commit that docs-only activation before launching the agent.
3. Prompt the agent for exactly one numbered task/phase. Include:
   - task title and plan path
   - files/areas in scope
   - explicit stop condition: update tracker, run verification, commit only this unit, do not start the next unit
   - allowed command/tool boundary
4. Prefer continuation flags/same session for adjacent units owned by the same agent family, but still send a fresh one-unit prompt.
5. After the agent reports success, Hermes independently verifies before moving on:
   - `git status --short`
   - recent commits and changed file list
   - read the progress tracker and any new core files/tests
   - targeted tests for the feature
   - lint/format checks
   - full test suite when cheap
   - `git diff --check` for the new commit range
6. Only after verification passes, activate the next unit and repeat.

## Handoff and compaction rule

When a context summary or previous plan conflicts with the latest live user message about which agent to use, treat the latest live user message as the active direction. Reconcile the progress tracker and prompt with that agent choice before launching work. If switching would violate full-module ownership, stop at the module boundary and report the conflict instead of silently continuing the previous agent family.

## Why this matters

External agents often produce plausible summaries, but they can drift on task numbers, skip tracker updates, or claim verification from their own run. Hermes' value is the independent conductor loop: source-of-truth check, one-unit launch, independent verification, then advance.