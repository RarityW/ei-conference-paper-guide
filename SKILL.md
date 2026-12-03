---
name: ei-conference-paper-guide
description: "Reusable production and submission guide for EI-indexed IEEE-style conference papers: structure, abstract and contribution phrasing, prose style, experiment and statistics reporting, figure/table/caption layout, float rules that keep paragraphs intact, equation symbols, reference ordering and last-page balancing, IEEEtran recipes and pitfalls, figure/table/text consistency, PDF compliance, page budget, dataset shortcut audits, Word companion and anonymised copy, submission workflow, and a final checklist. Triggers on: EI conference paper, IEEE conference paper, camera-ready, LaTeX two-column, page limit, figure/table layout, references, PDF compliance, float placement, prose style, dataset leakage, Word version, blind submission, 投稿前检查, EI会议论文, 会议论文排版, 页数控制, 图表位置, 去AI味, 盲审稿."
metadata:
  version: "1.4.0"
  last_updated: "2026-12-03"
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

### 2.9 Prose style (remove the template voice)

Machine-written prose has a recognisable fingerprint. Run these checks on the final draft.

1. **Count the semicolons and colons.** Body text with more than about three semicolons reads as generated. Split the sentence instead of appending a clause: `...probabilities; a frame below the threshold is not labelled` becomes `...probabilities. Frames below the threshold are not labelled.`
2. **Do not dump numbers into a sentence.** `precision 0.672, recall 0.539, IoU 0.764, against 0.91--0.98 elsewhere` becomes `precision and recall fall sharply, while the other groups stay above 0.96`. Exact values belong in the table; the sentence carries direction and magnitude.
3. **Prefer passive constructions where the agent is obvious.** `was measured`, `is performed with`, `are excluded` read more like a paper and less like a report.
4. **Keep only decision-relevant numbers in the abstract, introduction, and conclusion**; move the rest into tables.
5. **Do not stack three parallel clauses with commas.** Three findings in one sentence is the most common template tell; give each a sentence.
6. **Audit before submission**: search the PDF text for `;` and for sentences containing four or more numerals.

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
\needspace{9\baselineskip}   % must cover heading + the lines of its first paragraph
\subsection{Main Results}
```

The number is not a constant: it must be at least the height of what you are protecting. A value that is too small has no effect at all; see §8.7 for how to choose it.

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

**The one inviolable rule**: a float may break a column or a page, but it must never sit *between the start of a paragraph and its continuation*. A reader who has to jump over a table to finish a sentence will report a layout defect. Splitting a paragraph at a column boundary with no float in between is normal typography and is fine.

- Declare figures/tables before the conclusion so all floats appear before it.
- **Declare each float immediately before a `\section` / `\subsection` heading.** The float then lands at a column top and the text after it starts a new heading, not a dangling half-sentence.
- **`\newpage` in IEEEtran two-column mode is a COLUMN break, not a page break.** The class documents it as the way to balance the last page's columns. Use `\newpage` immediately before `\begin{thebibliography}` to force the REFERENCES heading onto the top of the second column instead of stranding it at the bottom of the first.
- **`\needspace{N}` must be at least the height of the material being protected.** Guarding a 9-line paragraph with `\needspace{5}` does nothing: the check passes, then the paragraph still overflows. Measure the paragraph in `\baselineskip` units and use that number; too large a value pushes the whole block to the next column and can add a page.
- **A pending `figure*` forces an early column break.** If a page ends with an unexplained half-column of white, look for a `figure*` that is waiting for a page top. Converting it to a single-column `figure` removes the constraint.
- Avoid `\FloatBarrier` immediately before the conclusion unless the page budget is known; it often pushes floats to the next page.
- If a paragraph ends with one or two words, adjust wording or add `\looseness=-1` to the paragraph.
- If a figure interrupts a section, move it to the top or bottom of a column rather than the middle of the text flow.
- **`\columnbreak` is undefined in IEEEtran.** In two-column mode `\newpage` performs the column break; writing `\columnbreak` raises `Undefined control sequence` and is silently ignored otherwise.
- **`\enlargethispage{N\baselineskip}` is load-bearing.** It is what lets the last few lines of a page fit. Removing it re-flows the page and can add a whole extra page, so treat a page height change and a float re-placement as one coupled decision, never as two independent tweaks.
- **Measure before you move anything.** `pdftotext -bbox` reports every word's box; take `max(yMax)` over words with `xMin < 306` for the left column and `xMin >= 306` for the right. A 30 pt difference is three lines. Decide whether that is a gap to accept or to fill *before* editing LaTeX, and quote the measured numbers when reporting back — "the left column is three lines lower" beats "it looks unbalanced".
- **Float declaration order is figure numbering.** Swapping two `figure*` blocks renumbers them, so a figure first cited in the Introduction can end up as Fig. 2 while Fig. 1 is introduced a page later. IEEE requires numbering by first citation; after any swap, diff the order of `\ref{fig:...}` against the declaration order.

### 8.8 Getting the last page right

1. The bibliography must be long enough to fill a column but short enough to fit one: entries cost roughly four lines each, so a column holds about 12–13. Count before cutting text, and prefer dropping the weakest reference over shrinking the font.
2. The left column must be *full* before the REFERENCES heading can start at the right column top. If it ends short, either lengthen the preceding section or use the `\newpage` trick above.
3. `\balance` equalises the two columns of the final page but will pull body text around to do it, which can create odd mid-column breaks. Remove it if the columns already fit; keep it if they do not. In IEEEtran, `\balance` frequently has no effect at all inside `thebibliography`; the class-native lever is `\IEEEtriggeratref{N}` placed right after `\begin{thebibliography}`, which forces the column break at reference N. Move N by one and the two columns converge.
4. After moving the bibliography, re-check that no conclusion paragraph was pulled across the break.

### 8.9 Figure sizing

- Single-column figure: `width=\columnwidth` is the readable maximum.
- Full-width figure: `figure*` with `width=\textwidth`; expect it to consume roughly a quarter to a third of a page.
- Dense multi-panel figures: a 3×2 grid at column width is usually more legible than a 2×3 grid at the same width.
- **Swapping a figure changes the page break.** When replacing figure X with a taller/shorter one, size the new one so its printed height matches the old one (`new_width = old_width × new_aspect⁻¹ × old_aspect`). Matching the height keeps every downstream break where it was; otherwise expect to re-balance two or three pages.

### 8.10 Word companion from the same source

Conferences that accept "PDF + Word" want two renderings of one manuscript, not two manuscripts. Generate the DOCX with a maintained conversion script (for example, pandoc for the body and python-docx for post-processing) and keep that script in the repository, so a later text fix propagates to both files.

Known conversion defects, all observed in practice:

| LaTeX | Appears in Word as | Fix |
|---|---|---|
| `9{,}257` | `9{,}257` | replace `{,}` with `,` |
| `$2\times10^{-4}$` | `2×10^{-4}` | map superscript digits to `⁻⁴` etc. |
| `\textsuperscript{1,\dag}` | literal text | emit a run with `font.superscript = True`; map `\dag` to `†` |
| `\label{sec:...}` | literal text | strip `\label{...}` in the text pass |
| `\url{...}` | `\url{...}` | unwrap to its argument |
| `\looseness=-1` | `=1` in the body | strip the whole `\looseness=-?\d+`, braces included |
| `I.~A.` | `I.~A.` | map `~` to a space |
| table header | missing | the header lives between `\toprule` and the first `\midrule` |
| `total` row | missing | a row that starts with `\midrule` is dropped by a naive parser |
| two-line header | two rows | merge the continuation row when its first cell is empty |

- Word only hyphenates justified text if `w:autoHyphenation` is set **and** the viewer has an English dictionary. A LibreOffice or WPS preview without one shows wide gaps that Word itself does not produce; say so rather than switching the body to ragged-right.
- Match the research group's existing Word conventions (centred section headings, first-line indent, `Equal contribution: X and Y.` rather than a dagger) instead of inventing a third style. Obtain an accepted DOCX from the same venue or group and copy its layout.

### 8.11 Anonymised copy

If the call for papers says double-blind, keep two sources: `main.tex` and `main_blind.tex`, identical except the author block. Anonymising the page is not enough:

1. replace `\author{...}` with a placeholder block;
2. set `pdfauthor={}` in `\hypersetup` — the PDF metadata still carries the real names otherwise;
3. grep the extracted text for the affiliation and the email before uploading;
4. confirm with `pdfinfo file.pdf` that `Author:` is empty;
5. inspect the XMP metadata and embedded images: `exiftool file.pdf | grep -i author`, and strip EXIF from figures before they are included;
6. remove or anonymise funding acknowledgements that name an institution.

Anonymity rules vary between the English policy page and the Chinese call for papers; when they conflict, follow the submission system and ask the secretariat. Note both readings in the package README.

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

### Consistency audit (run after every experiment update)

Numbers live in four places: the abstract, the body, the tables, and the figures. Updating one and not the others is the single most common near-final defect, and it is the first thing a careful reviewer checks.

1. **Generate every figure that plots a quantity from the same file that the table uses.** A figure script that hard-codes values will silently go stale; read the JSON/CSV and print the computed mean so the terminal shows what the figure will draw.
2. **After any change to a table, regenerate the figures and re-grep the PDF text for the retired values.** Example: `pdftotext paper.pdf - | grep -c '0.792'` must return zero once that number has been superseded.
3. **Unify the naming in three places**: table row labels, figure axis tick labels, and body text. `auto + QC, retrained` in the table and `self-train` on the figure axis is a defect even though both are individually correct.
4. **Re-derive every ratio you state in words.** "Recovers about a third of it" must satisfy `(baseline − row) / (baseline − worst)`; it is easy to invert the numerator and the direction of a ratio without noticing.
5. **Check quantity claims against the arithmetic**, not just against memory: "two orders of magnitude" for 7,725 vs 169 is wrong (×46 ≈ 1.7 orders).
6. **Check casing of model names once with a grep** (`ViT-B` vs `VIT-B`), including inside generated table files, not only the main source.
7. **Verify every float is cited and every citation resolves**; a float added late often has no `\ref`.
8. **Check citation order programmatically.** Extract `[n]` from the body text before REFERENCES, dedupe preserving first appearance, and assert the result equals `sorted(...)`. A rewrite such as "screening [7], detection [5], [6]" is well-formed English but puts [7] before [5] and breaks IEEE numbering; reorder the sentence rather than renumbering twelve entries.
9. **Check rounding chains.** If the table computes a gap from unrounded means (Gap = −0.104) while the displayed means round to values that subtract to −0.105, every sentence must quote the table's number. Decide once, then grep the PDF for both spellings; a reviewer will find the mismatch even when the difference is 0.1 of a point.
10. **Re-read the reviewer's claims against a 300 dpi crop before editing.** In practice, roughly a third of "missing period / missing symbol / wrong casing" reports turn out to be text-extraction artefacts of the small-caps or `\footnotesize` rendering. Crop the region with `pdftoppm -r 300 -x -y -W -H`, look at it, and answer with the evidence.

## 10. Page-budget playbook

1. Count before cutting: body text, figures, tables, references.
2. Remove a low-value figure before shrinking readable figures.
3. Merge short paragraphs; remove repeated statements between abstract, introduction, and conclusion.
4. For a 4-page target, a full-width table costs about 0.3 page, a column-width figure about 0.2 page.
5. If 4 pages cannot be reached without shrinking figures below 0.8 column width, present the choice: 5 pages with extra-page fee, or a content cut. Do not silently shrink figures.
6. After any layout change, re-verify: page count, float order, reference order, column balance.

**Fix structure, not word count.** Trimming two lines to make a paragraph fit is a one-shot repair: the next added reference or corrected number breaks it again, and you will be trimming a third time. Work through the levers in this order:

1. move the float declaration to a section boundary (changes where the break falls, not how much text there is);
2. resize the float to change the space it consumes;
3. split or merge paragraphs so the break lands on a paragraph boundary;
4. only then touch the text, and re-verify the page count immediately.

**A gap and a cut are usually the same coin.** If a column ends short, the alternative is normally to let the next paragraph straddle a float — decide with the author which is worse, and say so explicitly instead of silently choosing. Filling a gap with new sentences is legitimate only when the gap has been measured (a 10 pt column line holds about 48 characters); an over-long filler spills one line onto the next page and creates an orphan that is worse than the gap.

**Filler must be substantive.** Text added to fill space should carry information a reader would miss — a definition, a protocol detail, a scope statement — never a restatement of the caption.

## 11. Submission and registration workflow

1. Confirm the paper number and order number; use them consistently in all forms.
2. Upload PDF and Word/LaTeX source; the PDF is authoritative if the systems differ.
3. Camera-ready deadline and registration deadline are different dates; record both.
4. Author registration usually covers one author per accepted paper; additional authors pay attendee fees.
5. Presentation type (oral / poster / listener) is a registration choice, not a lottery; choose according to the accepted paper and the organizing committee's instruction.
6. Publication fee and attendance fee may be separate payments; confirm the payment entry with the secretariat before paying.
7. Keep registration receipts, paper number, and acceptance email in one folder.
8. **Co-first authorship is a footnote, not a field.** Mark both authors with a dagger in the byline and add `†These authors contributed equally to this work.` IEEE proceedings do not record co-first status in the metadata, so the footnote is the only evidence on the paper; institutional recognition usually also needs a signed statement from the corresponding author. Say this plainly instead of letting the author assume the metadata will show it.
9. **Prepare the submission-form block once.** Forms ask for fields that do not exist in the paper: a plain-text title, keywords, the abstract without the `Abstract—` prefix, research area, job title, phone, WeChat, and "how did you learn about the conference". Keep them in one copyable block, and mark the fields only the author can fill rather than inventing plausible values.
10. **The Word upload is usually a separate required slot.** Upload the DOCX (or a zipped `source/`) even when the PDF is authoritative, and check the two files carry the same numbers.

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
- [ ] No paragraph is interrupted by a float (§8.7); check the last line of each column against the first line of the next.
- [ ] No retired number survives in the PDF text; each superseded value returns zero hits (§9 consistency audit).
- [ ] Table row labels, figure axis labels, and body wording use the same term (§9 consistency audit).
- [ ] Every ratio stated in words re-derives from the table (§9 consistency audit).
- [ ] Semicolon count in the body is low and no sentence carries four or more numerals (§2.9).
- [ ] Open the PDF in a viewer and look at each figure at 100 %: no missing render, no bitmap-fallback labels (§13).
- [ ] Word version matches the PDF (§8.10).
- [ ] Blind version has empty `Author` metadata and no affiliation or email in the text (§8.11).
- [ ] Dataset shortcut audit completed; suspicious metrics have an ablation or confound note (§15).
- [ ] First-citation order of references is strictly increasing 1..N (§9, item 8).
- [ ] Every quantity that appears in both a table and a sentence uses the table's value, including rounding (§9, item 9).
- [ ] If the venue is double-blind: `pdfinfo` shows an empty `Author:`, and no affiliation or email survives in the extracted text (§8.11).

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
| A paragraph continues *below* a table at the top of the next column | Float landed at a column top while a paragraph was straddling the break | Declare the float before the nearest heading, or split the paragraph; see §8.7 |
| `\needspace` had no effect | N smaller than the height of the protected block | Measure the block in `\baselineskip` and raise N |
| Adding `\needspace` cost a whole extra page | N so large that the block always moves | Lower N, or accept a bottom gap instead |
| Funding footnote missing from the PDF, no compile error | `\thanks{}` is silently dropped in IEEEtran `conference` mode | Use an unnumbered footnote after `\maketitle`; see §8.4 |
| Stray `texs896` / `\times` printed literally in the PDF | A scripted edit wrote `\\times` instead of `\times` | Grep the PDF text for a literal backslash after any scripted source edit |
| In-figure labels rendered as tiny dots | Figure script hard-codes a Windows font path that does not exist on Linux; PIL falls back to a bitmap font | Resolve the font from a candidate list, print the path used, and inspect the render |
| Figure and table disagree on the same quantity | Figure built from hard-coded numbers instead of the results file | Regenerate the figure from the same source as the table; see §9 consistency audit |
| A scripted edit deleted a whole section | Multi-line regex spanned from one `\begin{...}` to a distant `\label` | Anchor edits on short unique phrases; keep a known-good copy; re-count sections, figures and tables after every scripted edit |
| Removing `\enlargethispage` added a whole page | The page height and the float positions were coupled | Change them together; measure the column bottoms before and after (§8.7) |
| Two "different" seeds produced identical metrics | A shared config dict was mutated by concurrent training threads, so both runs used the same seed | Give every job its own config object; read the recorded seed back from `args.yaml` and assert the three values differ |
| An idempotent script reused a stale label directory | The script skipped rebuilding because the directory existed, so old labels fed a new evaluation | Move stale artefacts aside before a rerun; print the provenance (directory mtime or a hash) with every metric |
| A suspiciously high metric survived three reviews | The annotation was burned into the image pixels and the model was reading it | Run the dataset integrity audit (§15) before defending the number |

## 14. Wording guidelines

- Use hedged, evidence-bounded claims: "under the evaluated settings", "in this benchmark", "no consistent benefit was observed".
- Avoid absolute words: decisive, unnecessary, proves, always, never.
- Avoid empty intensifiers: very, extremely, significantly (unless statistical significance is reported).
- Prefer concrete verbs: audit, quantify, cross, compare, report.
- Keep one term per concept; do not alternate synonyms for the same module or metric.
- Do not describe a standard architecture as if it were a new contribution; distinguish "used" from "proposed".
- When a review asks for softer wording, replace the judgement with the observation behind it: "cannot be attributed to seed variation" → report the mean and the standard deviation; "class-dependent rather than scene-dependent" → "class and scene effects cannot be separated in this dataset"; "their gain is a lower bound" → delete the inference. Never keep the strong claim and merely hedge its verb.
- Name every comparison's baseline explicitly. "ten points worse" is ambiguous; "10.4 points below the reference, that is 7.8 below the detector-label baseline" is not.

## 15. Dataset shortcut audit (annotation leakage)

This audit applies when labels or annotations may be burned into the image pixels: detection, segmentation, OCR, and some classification exports. It is not a general data-quality checklist.

A metric that looks too good — matched IoU 0.98, image-level AUC 0.997 — is either a real property of the data or a shortcut. Run this audit **before** defending the number to a reviewer.

1. **Look at the images, not just the labels.** Open a handful of frames at full size. Datasets exported from an annotation or QC tool sometimes have the boxes and confidences *drawn into the JPEG*. The giveaway is a near-pure overlay colour: mask pixels with, say, `r<70 & g>190 & b<70` and report the fraction. Use a strict threshold — saturated vegetation fails it, a drawn (0,255,0) line passes.
2. **Quantify the contamination per batch.** Group by filename prefix and compute the fraction of frames with overlay pixels. Corruption is usually per export batch (`*_YOLO_QC_*_passed`), not uniform, which also tells you which class is clean.
3. **Run the same-image ablation.** Take 25–40 contaminated frames, mask the overlay, dilate by 5 px, `cv2.inpaint(..., INPAINT_TELEA)`, and rerun the model. On the original frames the model scores IoU ≈ 0.97; on the repaired frames it should hold that score if it is detecting objects. A collapse to ≈ 0.02 means it was reading the drawing.
4. **Check for a confound before believing the gap.** If only one class came from a clean export, the "clean vs contaminated" comparison is also a "hard class vs easy class" comparison. Report the confound instead of the gap.
5. **Repair, then re-verify the repair.** Rebuild the dataset from the same manifest and split, retrain and rerun everything. Then test the repaired data for a *new* shortcut: apply the same inpainting smear to clean frames and confirm the IoU does not rise. If it does not, the repaired numbers are earned.
6. **Report the repair in the paper.** The absolute numbers move (in one observed case, reference mAP50-95 went 0.843 → 0.690); the qualitative conclusions usually survive and often strengthen. State which version the reported numbers come from, and keep the evidence in the submission package.
7. **Never round a suspicious number downward.** If a value survives this audit, defend it with the ablation and the confidence interval. Adjusting it to look plausible is fabrication, and it is the one error a reviewer can verify from the released data.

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
