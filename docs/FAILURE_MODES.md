# Common failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Whole body bold or at the wrong size | `\end{abstract}` missing, or a font switch left open | Close every environment; compile and inspect font sizes in the PDF |
| A word or two alone on the last line | Paragraph break near a column edge | Reword the sentence, or add `\looseness=-1` |
| Large blank at the bottom of a column | `\newpage` or `\FloatBarrier` before a section | Remove the forced break; re-place floats at column top/bottom |
| A figure splits a section | Float declared in the middle of a paragraph | Move the float declaration; use `needspace` before the heading |
| Table has wide side margins | Fixed `tabular` narrower than the column | Use `tabular*` with `@{\extracolsep{\fill}}` |
| Table note centered line by line | Note inside a `\centering` environment | Wrap it in `\parbox{\columnwidth}{\raggedright ...}` |
| Equation number drops to the next line | Formula wider than column minus number width | Split the formula or set the body in `\small` |
| References appear above the heading | Bibliography flows into the opposite column | Put the heading at the top of a column; reorder floats |
| PDF rejected for fonts | Type 3 font from a matplotlib PDF | Re-export with `pdf.fonttype = 42` |
| Extra-page fee triggered | Five pages instead of four | Apply the page-budget playbook; cut text before shrinking figures |
| Figure illegible at print size | In-figure text below 6 pt | Reduce panel count or enlarge the figure; do not shrink further |
| Reviewer says the claim is too strong | Absolute language in abstract or conclusion | Hedge: "under the evaluated settings", "no consistent benefit" |
| Reviewer asks for missing statistics | Only means reported | Add standard deviations, test names, raw and corrected p-values |
| Author list mismatch | Post-acceptance author change not approved | Submit a written change request; update the system and manuscript together |
