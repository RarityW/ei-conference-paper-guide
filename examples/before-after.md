# Before / after: five layout defects and their fixes

Each example shows what the defect looks like, why it happens, and the minimal change that removes it.

## 1. A paragraph split by a floating figure

### Before

```text
... the best accuracy, 88.02 ± 1.02% top-1 with        [Figure 1]
                                                       [Figure 2]
0.864 ± 0.009 macro-F1, is obtained by ResNet-50 ...
```

The heading and two lines sit at the bottom of a column; the rest continues after two floats at the top of the next column.

### Fix

```latex
\needspace{7\baselineskip}
\subsection{Main Results}
```

The heading moves to the next column together with its paragraph.

## 2. One word alone on the last line

### Before

```text
... and beyond 25% the curves stay within noise
(Fig. 2).
```

### Fix

Reword to shorten by a few words:

```latex
At 5\% the plain backbone reaches 35.4\% and CBAM 12.1\%;
beyond 25\% the curves stay within noise (Fig. 2).
```

If rewording is not enough, add `\looseness=-1` before the paragraph.

## 3. Table with wide side margins

### Before

```latex
\begin{tabular}{llccc}
```

The table occupies about 60% of the column and leaves equal white margins on both sides.

### Fix

```latex
\begin{tabular*}{\columnwidth}{@{\extracolsep{\fill}}llccc@{}}
```

## 4. Table note centered line by line

### Before

```text
        Random five-fold is the conventional protocol;
      group-aware five-fold controls leakage; ten-fold
            replication tests stability.
```

The note inherits `\centering` from the table environment.

### Fix

```latex
\parbox{\columnwidth}{\footnotesize\raggedright
Random five-fold is the conventional protocol; ...\par}
```

## 5. References above the heading

### Before

```text
[10] ...                    REFERENCES
[11] ...                    [1] ...
[12] ...                    [2] ...
```

The bibliography flows from the left column into the right column while the heading sits in the middle of the left column.

### Fix

- Declare all floats before the conclusion.
- Keep the heading at the top of a column.
- Re-check the reading order: heading → [1] → [2] → … → [n].
