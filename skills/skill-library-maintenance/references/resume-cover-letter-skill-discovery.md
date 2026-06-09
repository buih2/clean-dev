# Resume / cover-letter skill discovery note

## Context

In a session about the user's resume and cover-letter writing workflows, the user suspected that two recently added skills existed: one for resume writing and one for cover-letter writing. The visible skill registry did not show separate top-level skills named `resume-writer`, `resume writer`, `cover-letter-writer`, `cover letter writer`, or `cv-writer`.

The actual capability lived in the `job-application-tailor` umbrella skill, with several support references for cover-letter quality and Career Ops workflows.

## Reusable lookup pattern

When the user asks whether a specific skill exists:

1. List installed skills and check exact top-level names.
2. Search likely slug/prose variants in skill directories.
3. Search content for the same variants, because the capability may live inside an umbrella skill.
4. Check past sessions if the user says the skill was recently added but the registry does not show it.
5. Report the distinction clearly: "I do not see separate installed skills by those names; similar functionality exists in X, with reference files Y and Z."

## Timestamp lesson

Do not report `SKILL.md` modified time as install time without caveat. In this session, `job-application-tailor/SKILL.md` had a fresh timestamp because it was patched during the session, while the skill directory birth time was a better estimate of original creation. For umbrella skills, inspect support-file birth/modified times to identify when a specific sub-workflow, such as cover-letter regeneration, was added.

## Phrases worth using in future replies

- "I don't see separate installed skills by those names."
- "The capability appears to live inside the umbrella skill `job-application-tailor`."
- "These are support reference files, not separately loadable skills."
- "This timestamp is last modified, not necessarily installed."
