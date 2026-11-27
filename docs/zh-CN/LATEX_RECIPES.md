# IEEEtran 双栏论文 LaTeX 片段

以下片段针对会议投稿中最常见的排版缺陷，可直接复制。

## 1. 基础导言区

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

说明：IEEE 会议图注通常为 8 pt；设置浮动间距可避免表格相互贴住；`abovecaptionskip` 让标题与对象保持合适距离。

## 2. 让标题与首段同栏

```latex
\needspace{7\baselineskip}
\subsection{Main Results}
```

若当前栏剩余不足 7 行，LaTeX 会在标题前换栏，避免标题单独留在栏底。

## 3. 满栏表格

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

`@{\extracolsep{\fill}}` 会把多余宽度分配到列间，消除固定 `tabular` 两侧的大片空白。

## 4. 表注左对齐

```latex
\par\vspace{2pt}\parbox{\columnwidth}{\footnotesize\raggedright
$\Delta$：前 1 准确率差的均值（百分点）；$p$：配对 $t$ 检验的 $p$ 值；
$p_{\mathrm{Holm}}$：九次比较的 Holm 校正 $p$ 值。\par}
```

放在 `\centering` 表格环境里的表注会逐行居中；用 `\parbox` 恢复为正常左对齐段落。

## 5. 公式编号回到同一行

公式略宽于栏宽时：

```latex
\begin{equation}
\text{\small $M_c(F) = \sigma\big(\mathrm{MLP}(\mathrm{AvgPool}(F)) + \mathrm{MLP}(\mathrm{MaxPool}(F))\big),$}
\end{equation}
```

公式明显过宽时拆行：

```latex
\begin{equation}
\begin{split}
M_c(F) = \sigma\big(&\mathrm{MLP}(\mathrm{AvgPool}(F))\\
                   &+\mathrm{MLP}(\mathrm{MaxPool}(F))\big)
\end{split}
\end{equation}
```

不要为了把编号塞回同一行而压缩 `=`、`+` 的间距；略小一号的公式更易读。

## 6. 基金脚注上方的短横线

```latex
\renewcommand{\footnoterule}{\vspace*{-3pt}\noindent\rule{2.2cm}{0.4pt}\vspace*{2.6pt}}
```

## 7. PDF 元信息

```latex
\hypersetup{
  pdftitle={论文题目},
  pdfauthor={作者姓名},
  pdfsubject={会议名称},
  pdfkeywords={关键词一, 关键词二, 关键词三}
}
```

## 8. 图片尺寸

```latex
% 单栏：\columnwidth 是可读上限
\includegraphics[width=\columnwidth]{figs/result.pdf}

% 通栏：慎用，约占四分之一到三分之一页
\begin{figure*}[t]
\centering
\includegraphics[width=\textwidth]{figs/wide-result.pdf}
\caption{...}
\end{figure*}
```

## 9. 孤行与寡行控制

```latex
\looseness=-1
这一段目前最后一行只剩一个词。
```

优先改写句子，其次再用 `\looseness` 微调。

## 10. 浮动体顺序

- 所有图表在结论之前声明；
- 双栏模式下避免在小节前使用 `\newpage`；
- 页数预算未确认前，避免在结论前使用 `\FloatBarrier`。

## 11. 让矢量图不含 Type 3 字体

```python
import matplotlib
matplotlib.rcParams["pdf.fonttype"] = 42
matplotlib.rcParams["ps.fonttype"] = 42
```

导出：

```python
fig.savefig("figure.pdf", bbox_inches="tight", pad_inches=0.02)
```

校验：

```bash
pdffonts paper.pdf | grep -i "type 3"
```

没有输出即为干净。
