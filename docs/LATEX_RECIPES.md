# LaTeX recipes for IEEEtran two-column papers

Copy-paste snippets for the layout defects that appear most often in conference submissions.

## 1. Preamble baseline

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
```

Why: IEEE captions are commonly 8 pt; the float separations prevent tables from visually colliding; `abovecaptionskip` keeps the caption close to its object.

## 2. Keep a heading with its paragraph

```latex
\needspace{7\baselineskip}
\subsection{Main Results}
```

If fewer than seven lines remain in the column, LaTeX starts a new column before the heading, so the heading and the first paragraph stay together.

## 3. Full-column table

```latex
\begin{table}[t]
\centering
\scriptsize
\caption{Paired comparisons against the baseline, five folds.}
\label{tab:tests}
\begin{tabular*}{\columnwidth}{@{\extracolsep{\fill}}llccc@{}}
\toprule
\textbf{Backbone} & \textbf{Comparison} & $\boldsymbol{\Delta}$ & $\boldsymbol{p}$ & $\boldsymbol{p_{\mathrm{Holm}}}$ \\
\midrule
ResNet-18 & channel vs none & $-0.99$ & 0.365 & 1.000 \\
\bottomrule
\end{tabular*}
\end{table}
```

`@{\extracolsep{\fill}}` distributes the spare width between columns, removing the wide side margins of a fixed `tabular`.

## 4. Left-aligned table note

```latex
\par\vspace{2pt}\parbox{\columnwidth}{\footnotesize\raggedright
$\Delta$: mean top-1 difference in percentage points; $p$: paired $t$-test $p$-value;
$p_{\mathrm{Holm}}$: Holm-adjusted $p$ across the nine comparisons.\par}
```

A note placed inside a `\centering` table environment is centered line by line; the `\parbox` restores a normal left-aligned paragraph.

## 5. Equation number on the same line

If the formula is slightly wider than the column:

```latex
\begin{equation}
\text{\small $M_c(F) = \sigma\big(\mathrm{MLP}(\mathrm{AvgPool}(F)) + \mathrm{MLP}(\mathrm{MaxPool}(F))\big),$}
\end{equation}
```

If the formula is much wider, split it:

```latex
\begin{equation}
\begin{split}
M_c(F) = \sigma\big(&\mathrm{MLP}(\mathrm{AvgPool}(F))\\
                   &+\mathrm{MLP}(\mathrm{MaxPool}(F))\big)
\end{split}
\end{equation}
```

Do not compress `=` and `+` spacing to force the number onto the line; a slightly smaller equation reads better.

## 6. Footnote rule above the funding note

```latex
\renewcommand{\footnoterule}{\vspace*{-3pt}\noindent\rule{2.2cm}{0.4pt}\vspace*{2.6pt}}
```

## 7. PDF metadata

```latex
\hypersetup{
  pdftitle={Paper title},
  pdfauthor={Author names},
  pdfsubject={Conference name},
  pdfkeywords={keyword one, keyword two, keyword three}
}
```

## 8. Figure sizing

```latex
% single column, readable maximum
\includegraphics[width=\columnwidth]{figs/result.pdf}

% full width, use sparingly: it consumes a quarter to a third of a page
\begin{figure*}[t]
\centering
\includegraphics[width=\textwidth]{figs/wide-result.pdf}
\caption{...}
\end{figure*}
```

## 9. Widow and orphan control

```latex
\looseness=-1
This paragraph currently ends with a single word on the last line.
```

Use sparingly; reword first, then adjust with `\looseness`.

## 10. Float ordering

- Declare every figure and table before the conclusion section.
- Avoid `\newpage` before a section in two-column mode.
- Avoid `\FloatBarrier` immediately before the conclusion unless the page budget is already verified.

## 11. Vector figures without Type 3 fonts

```python
import matplotlib
matplotlib.rcParams["pdf.fonttype"] = 42
matplotlib.rcParams["ps.fonttype"] = 42
```

Then export:

```python
fig.savefig("figure.pdf", bbox_inches="tight", pad_inches=0.02)
```

Verify with:

```bash
pdffonts paper.pdf | grep -i "type 3"
```

No output means the file is clean.
