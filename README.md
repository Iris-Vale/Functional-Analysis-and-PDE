# Functional Analysis and PDE Notes

## 参考书

Haim Brezis, *Functional Analysis, Sobolev Spaces and Partial Differential Equations*, 1st ed., Springer, Universitext, 2011. DOI: [10.1007/978-0-387-70914-7](https://doi.org/10.1007/978-0-387-70914-7).

## 进度

笔记按照当前内容顺序自动编号，不沿用教材原章号：

- 第 1 章：弱拓扑、弱星拓扑、自反性、可分性与一致凸性；
- 第 2 章：Hilbert 空间、Gelfand 三元组、Lax--Milgram 定理与标准正交基；
- 第 3 章：紧算子、Riesz--Fredholm 理论、紧算子的谱与紧自伴算子的谱分解；
- 第 4 章：极大单调算子、预解式、Yosida 近似与 Hille--Yosida 定理；
- 第 5 章：一维 Sobolev 空间、弱导数、高阶 Sobolev 空间、$W_0^{1,p}$、边值问题的变分形式与最大值原理；
- 第 6 章：多维 Sobolev 空间、延拓算子、Sobolev 嵌入与紧嵌入、零边界空间、椭圆边值问题的弱形式、正则性、最大值原理及谱分解。

章节源码使用标准的 `\chapter`、`\section` 命令，VS Code 的 LaTeX Structure
面板可以直接显示并跳转到完整文档结构。使用 XeLaTeX 构建主文件：

```bash
latexmk -xelatex Brezis_notes.tex
```

最近更新：重写第 6 章的多维 Sobolev 空间部分，补充临界指数的缩放解释、
延拓定理的构造思路、Rellich--Kondrachov 紧嵌入的典型反例，以及
$W_0^{1,p}$ 的边界刻画与零延拓判别。

最新版 PDF 可在仓库的 [Releases](https://github.com/Iris-Vale/Functional-Analysis-and-PDE/releases/latest) 页面下载。

