# Midcenturymodern IIE Beamer 模板

这是一个面向中国科学院信息工程研究所（IIE）的 Beamer 演示模板，基于
[Midcenturymodern Beamer template](../midcenturymodern) 修改而来。模板保留了原项目的
mid-century modern 几何风格，并调整为深蓝主色、IIE/CAS 标识和更适合中文演示的示例配置。

<div align="center">
<img src="img/sample.png" alt="示例页面" width="70%">
</div>

## 特性

- 深蓝主题配色，适合正式学术汇报和机构演示。
- 内置标题页、目录页、章节页、普通页、block、alertblock 和 exampleblock 样式。
- 支持 `itemize` 和 `enumerate` 的几何项目符号。
- 标题页支持机构 Logo，可通过 `\titlegraphic{...}` 自定义。
- 支持中文演示；示例文件使用 `ctex` 和本机中文字体配置。

## 文件说明

- `beamerthememidcenturymodern.sty`：Beamer 主题样式文件。
- `template.tex`：示例演示文稿源码。
- `template.pdf`：示例演示文稿编译结果。
- `img/`：README 和示例展示图。
- `logos/`：示例中使用的机构标识资源。

## 快速开始

将 `beamerthememidcenturymodern.sty` 放在你的 `.tex` 文件同级目录，然后在导言区加载：

```latex
\documentclass[aspectratio=169]{beamer}
\usepackage{beamerthememidcenturymodern}

\title{Your Title}
\subtitle{Your Subtitle}
\author{Your Name}
\institute{Your Institution}
\date{\today}

\titlegraphic{
  \begin{minipage}{0.4\linewidth}
    \begin{center}
      \includegraphics[width=\linewidth]{logos/iie.png}
    \end{center}
  \end{minipage}
}

\begin{document}

\begin{frame}
  \titlepage
\end{frame}

\end{document}
```

推荐使用 LuaLaTeX 编译。中文示例可参考 `template.tex`：

```latex
\usepackage[fontset=none]{ctex}
\setCJKmainfont{SimSun}
\setCJKsansfont{Microsoft YaHei}
\setCJKmonofont{DengXian}
```

如果你的系统没有这些字体，请替换为本机可用的中文字体。

## 自定义

模板暴露了若干可调参数，常用项包括：

```latex
\setlength{\mcmFrameTitleLeft}{1.2cm}
\setlength{\mcmFooterHeight}{7em}
\setlength{\mcmLogoVOffset}{0.4cm}
\setlength{\mcmTitleWordSpacing}{1.2em}
\mcmTitleUppercasefalse
```

也可以在加载主题后覆盖正文和标题字体：

```latex
\setsansfont{Source Sans 3}
\renewfontfamily\mcmTitleFont{Futura}
```

## 授权与归属

本项目基于 Midcenturymodern Beamer template 修改，沿用原项目的
Creative Commons Attribution 4.0 International（CC BY 4.0）许可证发布。许可证全文见
`LICENSE`。

使用、修改或分发本项目时，请保留原项目和本项目的归属信息，并标明你所做的修改。
