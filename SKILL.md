---
name: ei-conference-paper-guide
description: "Reusable production and submission guide for EI-indexed IEEE-style conference papers. Covers paper typing, structure, abstract and contribution phrasing, experiment and statistics reporting, figure/table/caption layout, equation symbols, reference ordering, LaTeX (IEEEtran) recipes, PDF compliance (Type3 fonts, metadata), page-budget strategy, camera-ready and registration workflow, and a final 30-minute pre-submission checklist. Triggers on: EI conference paper, IEEE conference paper, camera-ready preparation, conference submission checklist, LaTeX two-column formatting, page limit, figure and table layout, reference format, PDF compliance, 投稿前检查, EI会议论文, 会议论文排版, 页数控制."
metadata:
  version: "1.1.0"
  last_updated: "2026-11-27"
  status: active
  task_type: open-ended
  related_skills:
    - academic-paper
    - academic-paper-reviewer
---

# EI Conference Paper Submission Guide

A reusable, venue-neutral guide for preparing an EI-indexed, IEEE-style two-column conference paper: from planning and writing through LaTeX layout, PDF compliance, camera-ready submission, and registration. Every item is written as an actionable check.

## When to use

Use this skill when a task involves any of the following:

- planning or drafting an EI-indexed conference paper;
- converting a manuscript into IEEEtran two-column format;
- controlling page count (4 pages vs 5 pages, extra-page fees);
- fixing figure/table placement, captions, widows, or column balance;
- checking equations, symbols, references, or PDF compliance;
- preparing camera-ready files and registration materials;
- reviewing a near-final manuscript before upload.

## 0. Scope and assumptions

- Target format: IEEE conference style, Letter paper, two columns, 10 pt body, 8 pt references.
- Typical length: 4–6 pages; 4 pages is the common base allowance.
- Indexing: EI Compendex / Scopus; publisher usually IEEE.
- Deliverables: PDF (authoritative), Word or LaTeX source, sometimes a separate abstract form.
- Rules that vary by venue (page limit, fee, template, oral/poster) must be confirmed from the official call for papers and registration page before writing.

## 1. Pre-writing decisions

1. **Classify the paper type** before drafting: method proposal, controlled evaluation, dataset/benchmark, application system, or survey. The type determines abstract voice, contribution style, and section balance.
2. **Read the venue rules**: page limit, template, anonymity, reference style, extra-page fee, registration categories, camera-ready deadline.
3. **Set a page budget** early: text columns, number of figures, number of tables. A 4-page IEEE two-column paper holds roughly 5,500–6,500 words of body text after floats.
4. **Choose one primary claim** and make every section support it. Secondary claims belong in limitations or future work.
5. **Freeze terminology** (task name, module names, metric names) before writing; inconsistent naming is a common reviewer complaint.

## 2. Structure checklist

### 2.1 Title and authors

- Title states task + method/evaluation angle; avoid two colons and vague phrases.
- Author order, affiliations, corresponding author, and emails must match the submission system exactly.
- Post-acceptance author changes require a written request to the organizers; do not silently change the manuscript.

### 2.2 Abstract

- Four moves: context → gap in existing work → what this paper does → key results and conclusion.
- Length: 120–180 words for a conference paper.
- Every number in the abstract must match the tables and body.
- Avoid absolute causal claims. Prefer "has a greater influence than", "provides no consistent benefit", "is associated with" over "is decisive", "is unnecessary", "proves".
- Do not cite references or figures in the abstract.

### 2.3 Index Terms / Keywords

- 3–5 terms ordered as task → method → application.
- Use lowercase except proper nouns; avoid repeating title words.

### 2.4 Introduction

- Paragraph 1: task importance and application context.
- Paragraph 2: existing approaches and their specific limitation (one sentence per family).
- Paragraph 3: what this paper does and why the design is appropriate.
- Final paragraph: three numbered contributions, each beginning with a verb (quantify / build / show / release).
- Cite recent work (last 2–3 years) and avoid padding citations with unread papers.

### 2.5 Method

- Open with an overview figure or a one-paragraph pipeline description; then detail each component.
- Define every symbol at first use: input, dimensions, operators, subscripts, loss terms.
- State implementation details: optimizer, learning rate, weight decay, batch size, epochs, early-stopping rule, input resolution, augmentation, random seed, hardware.
- Put the evaluation protocol in its own subsection: number of folds, nested early stopping, group-aware splitting, statistical tests, multiple-comparison correction.

### 2.6 Experiments

- Order: data and metrics → main results → ablation/significance → cost/robustness → protocol comparison.
- Each subsection starts with the finding, then the evidence ("X provides no consistent benefit; Table II shows…").
- Report negative and null results explicitly; do not hide them.
- Keep all datasets, splits, and preprocessing reproducible; release or describe how to obtain code and split files.

### 2.7 Discussion / Limitations

- State the boundaries of the evidence: number of datasets, domain coverage, thresholds, seeds, hardware.
- 4–8 lines is usually enough; do not turn limitations into a second introduction.
- If page space is tight, a compact limitations paragraph is a better use of space than an extra result table.

### 2.8 Conclusion

- Restate what was measured, what was found, and what is recommended.
- No new data, no new citations, no new claims.
- Keep it shorter than the abstract's result portion.

## 3. Experimental reporting standards

1. Report mean ± standard deviation across folds or seeds.
2. Name the statistical test and report both raw and corrected p-values when multiple comparisons are made.
3. Apply Holm or Bonferroni correction; state whether tests are exploratory or confirmatory.
4. Report effect direction and magnitude in interpretable units (percentage points).
5. Separate protocol comparisons from architecture comparisons; do not mix them in one table.
6. State the random-split vs group-aware distinction and which one is conservative.
7. Latency and parameter counts: state hardware, batch size, warm-up, number of passes.
8. Avoid claiming generalization from a single dataset; phrase conclusions as "under the evaluated settings".

## 4. Figures

1. One message per figure; remove panels that do not support a claim.
2. In-figure text must be at least 6 pt after scaling; axis labels and legends must be legible at 100% print size.
3. Caption: one line stating what the figure shows. Interpretation belongs in the body text.
4. Do not place a figure in the middle of a paragraph or a section; use top/bottom column placement.
5. Keep subfigure arrangement uniform (2×3 or 3×2), with equal panel sizes.
6. Avoid large white margins; export with tight bounding boxes but verify borders are not clipped.
7. Prefer vector PDF for plots; set `pdf.fonttype = 42` (TrueType) to avoid Type3 fonts.
8. Raster figures: at least 300 dpi; dense matrices need fewer tick labels rather than 4 pt text.
9. Ensure figure numbering follows first citation order; after deleting a figure, update all references and renumber.

## 5. Tables

1. Use three-line (booktabs) style: top rule, mid rule, bottom rule.
2. Bold the header row only; do not bold a single data cell.
3. Use `tabular*` with `@{\extracolsep{\fill}}` when a table must span the full column width.
4. Put notes below the table, left-aligned, not centered line by line. Use `\parbox{\columnwidth}{\raggedright ...}`.
5. Notes define symbols and abbreviations only (Δ, p, pHolm, R18/R50); discussion goes in the text.
6. Separate caption from note: caption says what the table is; note says how to read it.
7. Align decimal points, ± signs, and minus signs consistently; use an en dash for missing values and explain it.
8. Avoid `\scriptsize` below 7 pt; if a table is too wide, reduce columns or split it.

## 6. Equations and symbols

1. Define every symbol at first appearance, including superscripts and subscripts.
2. Keep equation numbers on the same baseline as the equation. If a formula is too wide, split it with `split` or set the equation body in `\small`.
3. Do not compress operator spacing to force a number onto the line; it looks worse than a smaller equation.
4. Use `\mathrm{}` for multi-letter operators (AvgPool, MaxPool, MLP) to avoid italic spacing.
5. Number only equations that are cited; unnumbered display equations are acceptable for intermediate steps.

## 7. References

1. Every entry must be cited in the body, and every citation must have an entry.
2. Numbering must be continuous and appear in citation order.
3. The REFERENCES heading must precede all entries. In two-column layout, place the heading at the top of a column with entries flowing beneath it.
4. Use 8 pt (`\footnotesize`) for references; avoid 7 pt to save space.
5. Each entry: authors, title, venue, year, pages, DOI. For web resources add URL and access year.
6. Keep one style (IEEE) throughout; do not mix APA and IEEE.
7. Verify DOIs and URLs resolve; avoid citing unverifiable sources.

## 8. LaTeX (IEEEtran) recipes

### 8.1 Preamble settings that prevent common layout defects

```latex
\usepackage[labelsep=period,font=footnotesize,labelfont=sc]{caption}
\setlength{\textfloatsep}{10pt plus 2pt minus 2pt}
\setlength{\floatsep}{10pt plus 2pt minus 2pt}
\setlength{\intextsep}{9pt plus 2pt minus 2pt}
\setlength{\abovecaptionskip}{5pt}
\setlength{\belowcaptionskip}{0pt}
```

### 8.2 Full-column tables

```latex
\begin{tabular*}{\columnwidth}{@{\extracolsep{\fill}}lcccc@{}}
...
\end{tabular*}
```

### 8.3 Left-aligned table note

```latex
\par\vspace{2pt}\parbox{\columnwidth}{\footnotesize\raggedright
Symbols are defined as ...\par}
```

### 8.4 Footnote rule above the funding note

```latex
\renewcommand{\footnoterule}{\vspace*{-3pt}\noindent\rule{2.2cm}{0.4pt}\vspace*{2.6pt}}
```

### 8.5 Keep a heading with its paragraph

```latex
\usepackage{needspace}
...
\needspace{7\baselineskip}
\subsection{Main Results}
```

### 8.6 PDF metadata

```latex
\hypersetup{
  pdftitle={...},
  pdfauthor={...},
  pdfsubject={...},
  pdfkeywords={...}
}
```

### 8.7 Float placement rules

- Declare figures/tables before the conclusion so all floats appear before it.
- Avoid `\newpage` before a section in two-column mode; it can truncate a column and create large blank areas.
- Avoid `\FloatBarrier` immediately before the conclusion unless the page budget is known; it often pushes floats to the next page.
- If a paragraph ends with one or two words, adjust wording or add `\looseness=-1` to the paragraph.
- If a figure interrupts a section, move it to the top or bottom of a column rather than the middle of the text flow.

### 8.8 Figure sizing

- Single-column figure: `width=\columnwidth` is the readable maximum.
- Full-width figure: `figure*` with `width=\textwidth`; expect it to consume roughly a quarter to a third of a page.
- Dense multi-panel figures: a 3×2 grid at column width is usually more legible than a 2×3 grid at the same width.

## 9. PDF compliance

Run these checks on the final PDF:

| Check | Command / method | Pass criterion |
|---|---|---|
| Page count and size | `pdfinfo file.pdf` | Expected pages, 612×792 pt (Letter) |
| Embedded fonts | `pdffonts file.pdf` | No `Type 3`; Type 1 or TrueType only |
| Font sizes | PDF text extraction or viewer | Body 10 pt, captions 8–9 pt, references 8 pt |
| Undefined references | compile log / text search | No `??`, `[?]`, `TODO` |
| Overfull boxes | compile log | No `Overfull \hbox`; a sub-2 pt `\vbox` is usually invisible |
| Metadata | `pdfinfo` | Title, author, subject, keywords filled |
| Figure resolution | image properties | ≥300 dpi for raster figures |

To eliminate Type3 fonts from matplotlib:

```python
import matplotlib
matplotlib.rcParams["pdf.fonttype"] = 42
matplotlib.rcParams["ps.fonttype"] = 42
```

## 10. Page-budget playbook

1. Count before cutting: body text, figures, tables, references.
2. Remove a low-value figure before shrinking readable figures.
3. Merge short paragraphs; remove repeated statements between abstract, introduction, and conclusion.
4. For a 4-page target, a full-width table costs about 0.3 page, a column-width figure about 0.2 page.
5. If 4 pages cannot be reached without shrinking figures below 0.8 column width, present the choice: 5 pages with extra-page fee, or a content cut. Do not silently shrink figures.
6. After any layout change, re-verify: page count, float order, reference order, column balance.

## 11. Submission and registration workflow

1. Confirm the paper number and order number; use them consistently in all forms.
2. Upload PDF and Word/LaTeX source; the PDF is authoritative if the systems differ.
3. Camera-ready deadline and registration deadline are different dates; record both.
4. Author registration usually covers one author per accepted paper; additional authors pay attendee fees.
5. Presentation type (oral / poster / listener) is a registration choice, not a lottery; choose according to the accepted paper and the organizing committee's instruction.
6. Publication fee and attendance fee may be separate payments; confirm the payment entry with the secretariat before paying.
7. Keep registration receipts, paper number, and acceptance email in one folder.

## 12. Final 30-minute checklist

- [ ] `pdfinfo`: page count, page size, title/author.
- [ ] `pdffonts`: no Type 3.
- [ ] Search the PDF text for `??`, `[?]`, `TODO`, `XXX`.
- [ ] Figure numbers continuous and cited in order.
- [ ] Table numbers continuous and cited in order.
- [ ] REFERENCES heading precedes all entries.
- [ ] All figures and tables appear before the conclusion.
- [ ] Body font 10 pt, references 8 pt.
- [ ] Funding note and corresponding email correct.
- [ ] Author list and affiliations match the submission system.
- [ ] Word file opens and matches the PDF.
- [ ] File names contain no `_v2`, `_final`, `_check` suffixes.

## 13. Common failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Whole body bold or wrong size | Missing `\end{abstract}` or font switch not closed | Check environment closure; compile and inspect fonts |
| A word or two alone on a line | Paragraph break near column edge | Reword or apply `\looseness=-1` |
| Large blank at column bottom | `\newpage` or `\FloatBarrier` before a section | Remove forced break; re-place floats |
| Figure splits a section | Float declared mid-paragraph | Move float to top/bottom of column |
| Table leaves wide side margins | Fixed `tabular` narrower than column | Use `tabular*` with `\extracolsep{\fill}}` |
| Table note looks ragged/centered per line | Note inside `\centering` | Wrap in `\parbox{\columnwidth}{\raggedright ...}` |
| Equation number drops to next line | Formula wider than column minus number | Split formula or set body in `\small` |
| References appear above the heading | Bibliography flows into the other column | Force heading to column top; reorder floats |
| PDF rejected for fonts | Type3 font from matplotlib | Re-export with `pdf.fonttype=42` |
| Extra page charge | 5 pages instead of 4 | Apply page-budget playbook before submission |

## 14. Wording guidelines

- Use hedged, evidence-bounded claims: "under the evaluated settings", "in this benchmark", "no consistent benefit was observed".
- Avoid absolute words: decisive, unnecessary, proves, always, never.
- Avoid empty intensifiers: very, extremely, significantly (unless statistical significance is reported).
- Prefer concrete verbs: audit, quantify, cross, compare, report.
- Keep one term per concept; do not alternate synonyms for the same module or metric.
- Do not describe a standard architecture as if it were a new contribution; distinguish "used" from "proposed".

## Appendix: reusable preamble block

```latex
\documentclass[conference]{IEEEtran}
\usepackage{amsmath,amssymb}
\usepackage{booktabs}
\usepackage{graphicx}
\usepackage{placeins}
\usepackage{needspace}
\usepackage[hidelinks]{hyperref}
\usepackage[labelsep=period,font=footnotesize,labelfont=sc]{caption}

\setlength{\textfloatsep}{10pt plus 2pt minus 2pt}
\setlength{\floatsep}{10pt plus 2pt minus 2pt}
\setlength{\intextsep}{9pt plus 2pt minus 2pt}
\setlength{\abovecaptionskip}{5pt}
\setlength{\belowcaptionskip}{0pt}

\renewcommand{\footnoterule}{\vspace*{-3pt}\noindent\rule{2.2cm}{0.4pt}\vspace*{2.6pt}}

\hypersetup{
  pdftitle={Paper title},
  pdfauthor={Author names},
  pdfsubject={Conference name},
  pdfkeywords={keyword one, keyword two, keyword three}
}
```
