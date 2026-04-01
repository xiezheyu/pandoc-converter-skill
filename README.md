# pandoc-converter

Claude Code skill —— 使用 Pandoc 进行高质量文档格式转换。

## 功能

- **LaTeX → Word (docx)**：通过 `pandoc-tex-numbering` 保留交叉引用和数学公式编号
- **Markdown → Word (docx) 或 PDF**：支持中英文混排、参考文献处理、自定义样式模板

## 安装

```bash
npx skills add xiezheyu/pandoc-converter-skill -g -y
```

## 使用方法

在 Claude Code 中，当你要求将 LaTeX 或 Markdown 文档转换为 Word 或 PDF 时，本 skill 会自动激活。它会：

1. 自动检测环境（pandoc、python、pandoc-tex-numbering）
2. 提示是否提供 Word 样式模板（`--reference-doc`）
3. 执行转换并保留交叉引用、公式编号、参考文献

## 环境要求

- Pandoc >= 3.0
- Python 3 + `pandoc-tex-numbering`（`pip install pandoc-tex-numbering`）
- LaTeX 发行版（推荐 TeX Live 或 MiKTeX，用于 PDF 输出）

## Features

- **LaTeX -> Word (docx)**: Preserving cross-references and math numbering via `pandoc-tex-numbering`
- **Markdown -> Word (docx) or PDF**: With Chinese/CJK support, citation processing, and custom styles

## Install

```bash
npx skills add xiezheyu/pandoc-converter-skill -g -y
```

## Usage

In Claude Code, this skill activates when you ask to convert LaTeX or Markdown documents using Pandoc.

## Requirements

- Pandoc >= 3.0
- Python 3 + `pandoc-tex-numbering` (`pip install pandoc-tex-numbering`)
- LaTeX distribution (TeX Live or MiKTeX) for PDF output
