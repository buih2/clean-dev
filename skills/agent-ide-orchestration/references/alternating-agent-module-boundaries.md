# Alternating AGY and Claude Code at Module Boundaries

Use this when a user wants multiple external agent IDEs to contribute to one long build, but does not want reviewer/builder roles mixed within a module.

## Durable pattern

1. Treat each stage/module/ticket group as owned by exactly one agent family until its review gate completes.
2. Do not swap builder/reviewer pairs mid-module:
   - AGY/Gemini module: Gemini Flash builds; Gemini Pro or the assigned reviewer reviews.
   - Claude Code module: Haiku builds; Opus reviews.
3. Switch agent families only at a clean boundary after:
   - builder committed the scoped work,
   - Hermes independently verified tests/build/status,
   - the assigned reviewer approved or required fixes were completed,
   - progress tracker says the next module is ready.
4. Encode the handoff explicitly in the next prompt: “This is a clean handoff from <agent family>; implement exactly <next ticket/module>; do not start the next boundary.”
5. If a cron/continuation job exists, add anti-overlap checks for active tmux sessions before starting another agent.

## Practical sequence from a long Marketing Hub build

- AGY finished Stage 6 and stopped at the Stage 7 boundary.
- Claude Code Haiku implemented Stage 7 Ticket 7.1, Opus approved it, then Haiku implemented Ticket 7.2 and Opus approved it.
- Only after Stage 7 was complete did orchestration switch back to AGY for Stage 8 Ticket 8.1.
- AGY was stopped after Ticket 8.1, leaving Ticket 8.2 for the same AGY-owned Stage 8 module rather than switching back prematurely.

## Pitfalls

- Do not let a reviewer from the next agent family approve the previous family’s partially complete module unless the user explicitly asks. That blurs ownership and makes later handoff unclear.
- Do not start the next ticket just because the current agent still has context/tokens; respect the module boundary.
- Do not leave local DB files or journal files dirty after migrations/tests. Restore or clean generated local artifacts after verifying commits.
