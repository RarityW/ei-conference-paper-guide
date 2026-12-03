<div align="center">

<img src="assets/banner.png" alt="EI Conference Paper Submission Guide" width="100%">

# EI Conference Paper Submission Guide

**A reusable checklist skill for EI-indexed, IEEE-style two-column conference papers.**

[English](README.md) · [简体中文](README.zh-CN.md)

From structure and statistics to LaTeX layout, PDF compliance, page budget, and camera-ready submission.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.4.0-4C8DFF.svg)](CHANGELOG.md)
[![Format](https://img.shields.io/badge/format-IEEEtran-0B1F3A.svg)](docs/LATEX_RECIPES.md)
[![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Quick start](#quick-start) · [What's inside](#whats-inside) · [Docs](#documentation) · [Examples](examples/prompts.md) · [Contributing](CONTRIBUTING.md)

</div>

---

## Why this exists

IEEE two-column conference papers fail for reasons that have little to do with the research:

- a section split by a floating figure, or a paragraph ending with one word;
- references appearing above the `REFERENCES` heading;
- tables with wide side margins and a note centered line by line;
- a 4-page paper that silently becomes 5 pages and triggers an extra-page fee;
- a PDF rejected by the publisher because a plot embedded Type 3 fonts;
- absolute claims in the abstract that reviewers challenge;
- figures shrunk below readability just to hit a page limit.

This skill turns those recurring defects into a **repeatable checklist** with concrete LaTeX recipes and verification commands.

## Quick start

### Install

Copy the folder into the skills directory of your agent runtime.

```text
# Windows
C:\Users\<you>\.dsh\skills\ei-conference-paper-guide\

# macOS / Linux
~/.dsh/skills/ei-conference-paper-guide/
```

`SKILL.md` must stay at the folder root. Restart the runtime or open a new session so the catalog reloads.

### Use

```text
/ei-conference-paper-guide
```

or trigger it in natural language:

```text
Audit this manuscript against EI conference submission rules before upload.
Prepare a camera-ready checklist for an IEEE two-column paper.
How do I control the page count and the extra-page fee?
投稿前帮我检查页数、图表编号、参考文献顺序和 PDF 字体。
```

## What's inside

| Area | Coverage |
|---|---|
| Structure | Title, abstract, keywords, introduction, method, experiments, limitations, conclusion |
| Experiments | Folds, seeds, mean ± std, paired tests, Holm correction, effect direction |
| Figures | Caption length, in-figure font size, float placement, Type 3 risk, panel layout |
| Tables | Three-line style, full-column `tabular*`, left-aligned notes, symbol definitions |
| Equations | Symbol definitions, number alignment, sizing instead of spacing hacks |
| References | Citation order, heading position, 8 pt, DOI/URL hygiene |
| LaTeX | Copy-paste IEEEtran preamble and layout snippets |
| PDF compliance | `pdfinfo`, `pdffonts`, metadata, overfull boxes, undefined references |
| Page budget | 4-page vs 5-page trade-offs, what to cut first |
| Submission | Author list changes, presentation type, publication vs attendance fees |
| Final check | A 30-minute pre-upload verification list |

## Documentation

- [`docs/CHECKLIST.md`](docs/CHECKLIST.md) — printable one-page checklist
- [`docs/LATEX_RECIPES.md`](docs/LATEX_RECIPES.md) — expanded snippets and explanations
- [`docs/FAILURE_MODES.md`](docs/FAILURE_MODES.md) — symptom → cause → fix table
- [`examples/prompts.md`](examples/prompts.md) — ready-to-paste prompts
- [`examples/before-after.md`](examples/before-after.md) — layout defects and their fixes

## Example: a layout fix in one prompt

Before: the results section is split by a floating figure, and the column bottoms are uneven.

After applying the guide:

```latex
\usepackage{needspace}
...
\needspace{7\baselineskip}
\subsection{Main Results}
```

The heading and its paragraph stay together, the figure moves to the column top, and the final checklist confirms page count and reference order.

## Compatibility

`SKILL.md` uses a minimal YAML front matter (`name`, `description`, `metadata`). Runtimes that accept Markdown skill definitions can read the body directly; loaders with a different schema may need only the front matter adapted. The content itself is tool-agnostic.

## Contributing

Issues and pull requests are welcome. Keep the guide **venue-neutral and impersonal**: no author names, affiliations, or paper-specific data. See [`CONTRIBUTING.md`](CONTRIBUTING.md) and the issue templates.

## Roadmap

- [ ] Add a one-page PDF version of the checklist
- [ ] Add a `latexmk` example project
- [ ] Add venue-specific profiles (IEEE conference, EI symposium)
- [ ] Add a script that runs the PDF compliance checks automatically

## License

MIT — see [`LICENSE`](LICENSE).

## Disclaimer

Conference rules change every year. Always verify page limits, templates, fees, and presentation formats against the official call for papers and registration page before submitting.

<div align="center">

**If this saves you a rejected PDF or an unnecessary extra-page fee, consider giving it a star.**

</div>
