# Contributing

Thanks for considering a contribution. This repository is a checklist-style guide, so clarity and correctness matter more than volume.

## What is welcome

- New failure modes with a reproducible symptom and a minimal fix.
- LaTeX or Word snippets that solve a layout problem.
- Corrections to venue-agnostic rules (page limits, font sizes, caption conventions).
- Translations of the checklist into other languages.
- Improvements to the verification commands.

## What is not accepted

- Author names, affiliations, paper-specific data, or screenshots containing personal information.
- Venue-specific fee numbers presented as universal rules.
- Advice that encourages misreporting results or hiding negative findings.
- Marketing copy without actionable content.

## Style

- Write in impersonal, venue-neutral language.
- Prefer short imperative sentences.
- Put one idea per bullet.
- Use IEEE terminology consistently: figure, table, caption, note, reference.
- Keep line lengths readable; wrap prose at roughly 100 characters.

## Pull request process

1. Open an issue describing the problem and the proposed fix.
2. Keep the change focused; one topic per pull request.
3. Update `CHANGELOG.md` under `[Unreleased]`.
4. If the change affects the checklist, update both `SKILL.md` and `docs/CHECKLIST.md`.
5. Verify that no personal or paper-specific data is included.

## Reporting a problem

Use the issue templates:

- **Bug report** — a rule or snippet produces a wrong or broken result.
- **Feature request** — a missing topic or a new checklist item.

Include the LaTeX/Word context, the observed output, and the expected output.
