<div align="center">

<img src="assets/banner.png" alt="EI Conference Paper Submission Guide" width="100%">

# EI 会议论文投稿指南

**面向 EI 检索、IEEE 双栏会议论文的可复用检查清单技能。**

从论文结构、统计报告，到 LaTeX 排版、PDF 合规、页数预算与 camera-ready 提交，逐项检查。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.2.0-4C8DFF.svg)](CHANGELOG.md)
[![Format](https://img.shields.io/badge/format-IEEEtran-0B1F3A.svg)](docs/zh-CN/LATEX_RECIPES.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [快速开始](#快速开始) · [内容一览](#内容一览) · [示例](examples/before-after.md)

</div>

---

## 为什么需要它

IEEE 双栏会议论文被拒或返修，很多时候与研究工作本身无关，而是这些细节：

- 一节正文被浮动图切断，或段落最后一行只剩一个词；
- 参考文献出现在 `REFERENCES` 标题上方；
- 表格两侧留白很大，表注却逐行居中；
- 4 页的论文悄悄变成 5 页，触发超页费；
- 绘图 PDF 内嵌 Type 3 字体，被出版社系统拒收；
- 摘要里出现过于绝对的因果结论；
- 为了压页数把图缩到看不清。

本技能把这些反复出现的问题整理成**可重复执行的清单**，并给出可直接复制的 LaTeX 片段和 PDF 校验命令。

## 快速开始

### 安装

把整个文件夹放到所用智能体运行时的 skills 目录：

```text
# Windows
C:\Users\<you>\.dsh\skills\ei-conference-paper-guide\

# macOS / Linux
~/.dsh/skills/ei-conference-paper-guide/
```

`SKILL.md` 必须位于文件夹根目录。重启运行时或新开会话后生效。

### 使用

```text
/ei-conference-paper-guide
```

或用自然语言触发：

```text
按 EI 会议投稿规范检查这篇论文，重点看页数、图表顺序和参考文献。
帮我做一份 IEEE 双栏论文的 camera-ready 检查清单。
页数超了，怎么在保证图可读的前提下压回 4 页？
```

## 内容一览

| 模块 | 覆盖内容 |
|---|---|
| 结构 | 标题、摘要、关键词、引言、方法、实验、局限、结论 |
| 实验与统计 | 折数、随机种子、均值 ± 标准差、配对检验、Holm 校正、效应方向 |
| 图 | 图注长度、图内字号、浮动位置、Type 3 风险、子图布局 |
| 表 | 三线表、满栏 `tabular*`、表注左对齐、符号定义 |
| 公式 | 符号定义、编号对齐、用字号而非压缩间距 |
| 参考文献 | 引用顺序、标题位置、8 pt、DOI/URL 规范 |
| LaTeX | 可直接复制的 IEEEtran 导言区与排版片段 |
| PDF 合规 | `pdfinfo`、`pdffonts`、元信息、overfull、未定义引用 |
| 页数预算 | 4 页与 5 页的取舍、先删什么 |
| 投稿与注册 | 作者变更、报告类型、出版费与参会费 |
| 终检 | 提交前 30 分钟检查清单 |

## 文档

- [`docs/zh-CN/CHECKLIST.md`](docs/zh-CN/CHECKLIST.md) — 可打印的一页检查清单
- [`docs/zh-CN/LATEX_RECIPES.md`](docs/zh-CN/LATEX_RECIPES.md) — LaTeX 片段与解释
- [`docs/zh-CN/FAILURE_MODES.md`](docs/zh-CN/FAILURE_MODES.md) — 症状 → 原因 → 修法
- [`examples/before-after.md`](examples/before-after.md) — 五个典型排版缺陷的前后对比

## 一个例子：用一句提示修排版

问题：结果一节被浮动图切断，两栏底部不齐。

应用本指南后：

```latex
\usepackage{needspace}
...
\needspace{7\baselineskip}
\subsection{Main Results}
```

标题与首段保持在同一栏，图移到栏顶，最后用终检清单确认页数与参考文献顺序。

## 兼容性

`SKILL.md` 只使用最小化的 YAML 头（`name`、`description`、`metadata`）。支持 Markdown 技能定义的运行时可直接读取正文；若加载器的 schema 不同，通常只需适配头部字段，正文内容与工具无关。

## 参与贡献

欢迎提交 Issue 和 Pull Request。请保持内容**与具体会议无关、无人称、不含个人信息**：不要写入作者姓名、单位或论文数据。详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 路线图

- [ ] 检查清单的一页 PDF 版本
- [ ] 可编译的 `latexmk` 示例工程
- [ ] 按会议类型拆分的配置
- [ ] 自动执行 PDF 合规检查的脚本

## 许可

MIT，见 [`LICENSE`](LICENSE)。

## 免责声明

会议规则每年都会变化。投稿前请以官方征稿通知和注册页面的页数、模板、费用与报告形式为准。

<div align="center">

**如果它帮你避免了一次被拒的 PDF 或一笔超页费，欢迎点一个 star。**

</div>
