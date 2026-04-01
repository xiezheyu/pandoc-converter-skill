# pandoc-converter

Claude Code skill for high-quality Pandoc document conversion.

## Features

- **LaTeX -> Word (docx)**: Preserving cross-references and math numbering via `pandoc-tex-numbering`
- **Markdown -> Word (docx) or PDF**: With Chinese/CJK support, citation processing, and custom styles

## Install

```bash
npx skills add <your-github-username>/pandoc-converter-skill -g -y
```

## Usage

In Claude Code, this skill activates when you ask to convert LaTeX or Markdown documents using Pandoc.

## Requirements

- Pandoc >= 3.0
- Python 3 + `pandoc-tex-numbering` (`pip install pandoc-tex-numbering`)
- LaTeX distribution (TeX Live or MiKTeX) for PDF output
