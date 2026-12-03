# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- One-page PDF version of the checklist.
- `latexmk` example project.
- Venue-specific profiles.
- Automated PDF compliance script.

## [1.4.0] - 2026-12-03

### Added

- Word companion generated from the same LaTeX source (section 8.10), with a table of common conversion defects.
- Anonymised copy workflow (section 8.11): separate author block, empty PDF author metadata, affiliation and email grep, XMP/EXIF checks, and funding-acknowledgement removal.
- Dataset shortcut audit (section 15): burned-in annotation detection, per-batch contamination counts, same-image ablation, confound reporting, repaired-data verification, and research-integrity rules.
- Expanded float rules (section 8.7), last-page balancing (8.8), consistency audit (section 9), page-budget levers (10), failure modes (13), and final checklist (12).

### Changed

- Trimmed the skill description to a core trigger set.
- Clarified that the DOCX is produced by a maintained conversion script (pandoc + post-processing), not `python-docx` alone.
- Scoped the dataset audit to annotation-leakage cases and softened example numbers to "one observed case".

## [1.3.0] - 2026-11-28

### Added

- Prose-style checks (section 2.9): semicolon and colon counting, no number dumps, passive voice where appropriate, no stacked parallel clauses, and a pre-submission audit for `;` and numeral-heavy sentences.
- Last-page balancing (section 8.8): bibliography length, column fill order, `\balance` trade-offs, and post-move checks.
- Consistency audit after every experiment update: figures generated from the same data file as tables, retired-value grep, label unification, ratio re-derivation, quantity-claim arithmetic, model-name casing, and float/citation resolution.
- Figure-swap rule: match the printed height of the replacement figure to keep downstream page breaks stable.
- IEEEtran class pitfalls: `\newpage` acts as a column break in two-column mode; `\thanks{}` can be silently dropped in `conference` mode.

## [1.2.0] - 2026-11-27

### Added

- 简体中文版本：`README.zh-CN.md`。
- 中文文档：`docs/zh-CN/CHECKLIST.md`、`docs/zh-CN/LATEX_RECIPES.md`、`docs/zh-CN/FAILURE_MODES.md`。
- 中英文 README 顶部语言切换。

## [1.1.0] - 2026-11-27

### Added

- Repository banner and social preview assets.
- `docs/CHECKLIST.md`: printable one-page checklist.
- `docs/LATEX_RECIPES.md`: expanded snippets with explanations.
- `docs/FAILURE_MODES.md`: symptom → cause → fix table.
- `examples/before-after.md`: five representative layout defects and fixes.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CITATION.cff`.
- Issue templates and a Markdown lint workflow.

### Changed

- Rewrote `README.md` with badges, quick start, documentation index, and roadmap.
- Reframed the guide as venue-neutral and impersonal.

## [1.0.0] - 2026-11-27

### Added

- Initial `SKILL.md` with structure, experiment, figure, table, equation, reference, LaTeX, PDF, page-budget, submission, and final-check sections.
- MIT license.
