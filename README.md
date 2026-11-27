# EI Conference Paper Submission Guide

A reusable checklist-style skill for preparing EI-indexed, IEEE-style two-column conference papers: from planning and writing to LaTeX layout, PDF compliance, camera-ready submission, and registration.

本仓库提供一个可复用的「EI 会议论文投稿指南」技能：覆盖论文结构、摘要与贡献写法、实验与统计报告、图/表/图注排版、公式符号、参考文献、IEEEtran 排版片段、PDF 合规检查、页数预算、投稿与注册流程，以及提交前 30 分钟终检清单。

## Features

- **Structure checklists** — abstract, keywords, introduction, method, experiments, limitations, conclusion.
- **Experimental reporting standards** — folds, seeds, mean ± std, raw and corrected p-values, effect size, reproducibility.
- **Figure and table rules** — caption length, font size, float placement, full-column tables, left-aligned notes.
- **LaTeX (IEEEtran) recipes** — caption size, float spacing, `tabular*`, footnote rule, `needspace`, PDF metadata, equation sizing.
- **PDF compliance** — page size, Type3 fonts, metadata, overfull boxes, undefined references.
- **Page-budget playbook** — 4-page vs 5-page trade-offs and extra-page fees.
- **Submission and registration workflow** — author list, presentation type, publication vs attendance fees.
- **30-minute final checklist** — a compact pre-upload verification list.

## Install

Copy this folder into the skills directory of your agent runtime.

Windows:

```text
C:\Users\<you>\.dsh\skills\ei-conference-paper-guide\
```

macOS / Linux:

```text
~/.dsh/skills/ei-conference-paper-guide/
```

The folder must contain `SKILL.md` at its root. Restart the runtime or open a new session so the skill catalog reloads.

## Usage

Invoke the skill directly:

```text
/ei-conference-paper-guide
```

Or use a natural-language trigger:

```text
Help me check this paper against EI conference submission rules.
Prepare a camera-ready checklist for an IEEE two-column paper.
How do I control the page count and extra-page fee?
投稿前帮我检查页数、图表编号和参考文献顺序。
EI 会议论文的图注和表注应该怎么写？
```

## Repository layout

```text
ei-conference-paper-guide/
├── SKILL.md      # the skill itself
├── README.md     # this file
├── LICENSE       # MIT
└── examples/
    └── prompts.md
```

## What is inside `SKILL.md`

| Section | Purpose |
|---|---|
| When to use | Trigger conditions |
| Scope and assumptions | Format, length, deliverables |
| Pre-writing decisions | Paper type, page budget, terminology |
| Structure checklist | Title to conclusion, item by item |
| Experimental reporting | Statistics and reproducibility |
| Figures | Caption, size, placement, Type3 risk |
| Tables | Three-line style, full width, notes |
| Equations | Symbol definitions, number alignment |
| References | Ordering, heading position, 8 pt |
| LaTeX recipes | Copy-paste preamble and snippets |
| PDF compliance | `pdfinfo`, `pdffonts`, metadata |
| Page-budget playbook | 4 pages vs 5 pages |
| Submission and registration | Author, fees, presentation type |
| Final checklist | 30-minute pre-upload check |
| Common failure modes | Symptom → cause → fix |
| Wording guidelines | Hedged, evidence-bounded claims |

## Compatibility

`SKILL.md` uses a minimal YAML front matter (`name`, `description`, `metadata`). Agent runtimes that accept Markdown skill definitions can read the body directly; runtimes with a different loader may require adapting the front matter only.

## Contributing

Issues and pull requests are welcome. Please keep the guide venue-neutral and impersonal: no author names, affiliations, or paper-specific data.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

Conference rules (page limits, templates, fees, presentation formats) change every year. Always verify against the official call for papers and registration page before submitting.
