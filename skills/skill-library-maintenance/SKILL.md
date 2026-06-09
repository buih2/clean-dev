---
name: skill-library-maintenance
description: "Use when auditing, updating, curating, or troubleshooting the user's Hermes skill library: finding whether a skill exists, distinguishing full skills from reference files, checking install/update timestamps, deciding whether to patch an existing umbrella skill or create a new class-level skill, and reporting skill-library findings without overclaiming."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [skills, curator, maintenance, auditing, hermes]
    related_skills: [hermes-agent-skill-authoring, hermes-agent]
---

# Skill library maintenance

## Overview

Use this skill for meta-work on the Hermes skill library itself: checking whether a skill exists, explaining which skill governs a task, inspecting timestamps, updating a skill after a session, or deciding whether a new class-level umbrella skill is warranted.

The goal is to keep the library useful without creating a long flat list of one-off skills. Prefer class-level umbrella skills with concise references over narrow session artifacts.

## When to use

- The user asks whether a skill exists, was installed, was recently added, or is missing.
- The user asks to "review the conversation and update the skill library."
- A session reveals a reusable workflow, pitfall, style preference, or correction that should persist in the relevant skill.
- You need to distinguish a top-level `SKILL.md` from supporting files under `references/`, `templates/`, or `scripts/`.
- You need to report skill creation, modification, or install-like timestamps.

Do not use this for normal task execution unless the task is about skills or the skill library.

## Discovery workflow

1. **Start with the visible skill registry.** Use `skills_list` to see installed skill names and categories. Do not assume a skill exists because it sounds familiar.
2. **Search exact names and likely variants.** For missing writer-style skills, search both slug and prose variants, e.g. `resume-writer`, `resume writer`, `cover-letter-writer`, `cover letter writer`, `cv-writer`.
3. **Check both names and contents.** A capability may live inside an umbrella skill or a `references/` file rather than a top-level skill.
4. **Separate installed skills from support files.** A reference like `references/star-cover-letter-regeneration.md` is not a separately loadable skill unless it has its own `SKILL.md` directory.
5. **If past conversation context matters, search sessions.** Use this especially when the user says a skill was "recently added" but it is not in the current skill registry.

## Timestamp reporting

Skill-library timestamps can be misleading because patches rewrite files.

When reporting dates:

- Prefer directory birth time as the best local proxy for original creation/install time when available.
- Treat `SKILL.md` modified time as "last changed," not necessarily "installed."
- If a file was patched in the current session, say so explicitly before using its timestamp.
- For umbrella skills, inspect both the skill directory and relevant support files. The support-file timestamps may reveal when a specific workflow was added even if the main `SKILL.md` was updated later.
- Label uncertainty: "best estimate," "created," "last modified," and "directory birth" are different claims.

## Update workflow after a session

1. **Review loaded skills first.** If a loaded skill covers the lesson, patch it before creating anything new.
2. **Prefer existing umbrellas.** If the lesson belongs to an existing class-level skill, add a subsection, pitfall, checklist item, or pointer to a support file.
3. **Add support files for detail.** Use:
   - `references/` for session-specific details, exact search terms, transcripts, or condensed docs.
   - `templates/` for starter content meant to be copied and edited.
   - `scripts/` for deterministic probes or reusable checks.
4. **Create a new skill only for a durable class of work.** The name should still make sense six months later.
5. **Avoid transient state.** Do not encode one-off task progress, temporary missing binaries, fresh install problems, or negative claims like "tool X does not work."

## Reporting style

When the user asks a skill-library question, answer with the evidence shape, not a vague conclusion:

- What exact skill names were found.
- What exact names were not found.
- Whether similar functionality exists inside an umbrella skill.
- Whether any support files look like the thing the user remembers.
- Timestamp caveats if dates were requested.

Keep it concise, but be precise about the difference between a skill, a reference file, and a recent patch.

## Common pitfalls

1. **Mistaking references for skills.** A file under `references/` can be important, but it is not separately loadable by `skill_view(name)`.

2. **Overstating install time from `SKILL.md` mtime.** A patch can make an old skill look newly installed. Use directory birth and related support-file dates when possible.

3. **Creating narrow skills after every session.** The library should not become `fix-this-one-error` or `today-resume-check`. Patch umbrellas or add references instead.

4. **Editing protected skills.** Do not edit bundled or hub-installed skills. If only a protected skill fits, report `Nothing to save.` rather than forcing an unsafe edit.

5. **Ignoring user corrections about workflow.** If the user says your lookup sequence was wrong, embed the corrected sequence in the governing skill so future sessions start with it.

## Verification checklist

- [ ] Exact installed skill names checked.
- [ ] Likely aliases searched.
- [ ] Umbrella-vs-reference distinction made.
- [ ] Timestamp claims label creation vs modification.
- [ ] Any library update patched an existing umbrella before creating a new skill.
- [ ] No transient errors or one-off narratives were saved as durable rules.

## References

- `references/resume-cover-letter-skill-discovery.md` — session note on distinguishing separate resume/cover-letter writer skills from the `job-application-tailor` umbrella and its support references.
