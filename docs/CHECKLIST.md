# Pre-submission checklist

Print this page or copy it into an issue. Every line is a yes/no check.

## 1. Scope and rules

- [ ] Paper type is explicit: method / evaluation / dataset / application / survey.
- [ ] Official page limit, template, and extra-page fee confirmed.
- [ ] Camera-ready deadline and registration deadline recorded.
- [ ] Reference style (IEEE) and anonymity requirements confirmed.

## 2. Structure

- [ ] Title states task + angle, without vague phrasing.
- [ ] Abstract: context → gap → what this paper does → results (120–180 words).
- [ ] Abstract numbers match the tables.
- [ ] 3–5 index terms, ordered task → method → application.
- [ ] Introduction ends with three numbered contributions.
- [ ] Method defines every symbol at first use.
- [ ] Implementation details complete: optimizer, LR, batch, epochs, resolution, seed, hardware.
- [ ] Evaluation protocol in its own subsection.
- [ ] Limitations paragraph states dataset, domain, threshold, seed, and hardware boundaries.
- [ ] Conclusion contains no new data or citations.

## 3. Experiments and statistics

- [ ] Mean ± standard deviation reported.
- [ ] Test named; raw and corrected p-values reported.
- [ ] Holm or Bonferroni correction applied for multiple comparisons.
- [ ] Effect magnitude in percentage points.
- [ ] Negative and null results reported.
- [ ] Random-split vs group-aware distinction stated.
- [ ] Latency hardware and batch size stated.

## 4. Figures

- [ ] One message per figure.
- [ ] In-figure text ≥ 6 pt at print size.
- [ ] Caption is one line and states what the figure is.
- [ ] No figure interrupts a paragraph or a section.
- [ ] Figure numbering follows first citation.
- [ ] Vector figures use TrueType fonts (`pdf.fonttype = 42`).
- [ ] Raster figures ≥ 300 dpi.

## 5. Tables

- [ ] Three-line style; header bold only.
- [ ] Full-column tables use `tabular*` with `\extracolsep{\fill}`.
- [ ] Notes left-aligned, below the table.
- [ ] Notes define symbols only.
- [ ] Caption and note separated.
- [ ] Missing values explained.

## 6. Equations

- [ ] Every symbol defined at first use.
- [ ] Equation numbers on the same baseline.
- [ ] No operator-spacing hacks.

## 7. References

- [ ] Every entry cited; every citation has an entry.
- [ ] Continuous numbering in citation order.
- [ ] `REFERENCES` heading precedes all entries.
- [ ] 8 pt references.
- [ ] DOIs and URLs verified.

## 8. PDF compliance

- [ ] `pdfinfo`: page count and size correct.
- [ ] `pdffonts`: no Type 3.
- [ ] Body 10 pt, references 8 pt.
- [ ] No `??`, `[?]`, `TODO`.
- [ ] No `Overfull \hbox`.
- [ ] Metadata filled.

## 9. Submission package

- [ ] PDF and Word/LaTeX source both current.
- [ ] Author list matches the submission system.
- [ ] Funding note and corresponding email correct.
- [ ] File names clean (no `_v2`, `_final`, `_check`).
- [ ] Registration type and fees confirmed.
