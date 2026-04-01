---
name: pandoc-converter
description: Pandoc document conversion skill for LaTeX→Word (preserving cross-references and math numbering) and Markdown→Word/PDF. Covers CLI flags, Lua filters, reference docs, and Chinese/CJK support.
---

# Pandoc 文档转换 Skill

本 skill 指导如何使用 Pandoc 进行高质量文档格式转换，核心场景：
1. **LaTeX → Word (docx)**：保留交叉引用和数学编号
2. **Markdown → Word (docx) 或 PDF**

## 前置要求

- Pandoc >= 3.0
- Python 3
- `pandoc-tex-numbering`（用于 LaTeX 交叉引用）
- LaTeX 发行版（推荐 TeX Live 或 MiKTeX，用于 PDF 输出）

## 环境检查（每次调用本 skill 时必须先执行）

执行以下命令检查环境是否就绪，缺失项需提示用户安装：

```bash
pandoc --version
python --version
pip show pandoc-tex-numbering
```

判断逻辑：
1. **pandoc**：命令失败 → 提示安装：`winget install pandoc` 或访问 https://pandoc.org/installing.html
2. **python**：命令失败 → 提示安装python
3. **pandoc-tex-numbering**：命令失败 → 提示安装：`pip install pandoc-tex-numbering`

只有环境全部就绪后，才继续执行后续转换操作。

---

## 场景一：LaTeX → Word (docx)

### 基础命令

```bash
pandoc input.tex -f latex -t docx -o output.docx \
  --number-sections \
  --toc --toc-depth=3 \
  --reference-doc=template.docx
```

### 保留交叉引用（核心难点）

Pandoc **原生不支持**将 LaTeX 的 `\label`/`\ref`/`\eqref` 转为 Word 交叉引用字段。需要借助过滤器。

#### 方案 A：pandoc-tex-numbering 过滤器（推荐，专用于 LaTeX）

`pandoc-crossref` 是专为 Markdown 设计的，**不适用于 LaTeX 源文件**。对于 LaTeX → Word 的交叉引用，应使用 `pandoc-tex-numbering`。

安装（需先安装 Python）：
```bash
pip install pandoc-tex-numbering
```

一个涵盖多数应用场景的命令：
```bash
pandoc input.tex \
  --filter pandoc-tex-numbering \
  --citeproc \
  -M reference-section-title=Reference \
  -M autoEqnLabels \
  -M tableEqns \
  -t docx+native_numbering \
  --number-sections \
  -o output.docx
```

各参数详解：

| 参数 | 含义 |
|---|---|
| `--filter pandoc-tex-numbering` | 专用于 LaTeX 的交叉引用过滤器，处理 `\label{}`/`\ref{}`/`\eqref{}`，确保图、表、公式编号和引用在 Word 中正确 |
| `--citeproc` | 激活引文处理，根据 CSL 样式格式化文中引用并在文末生成参考文献列表 |
| `-M reference-section-title=Reference` | 设置参考文献列表标题为 "Reference"（配合 `--citeproc` 使用） |
| `-M autoEqnLabels` | 自动为没有标签的公式创建标签，确保所有公式可被引用 |
| `-M tableEqns` | 正确处理表格中的公式 |
| `-t docx+native_numbering` | 输出 Word 格式，`+native_numbering` 使用 Word 原生编号功能（列表等保持"活"状态可继续编辑） |
| `--number-sections` | 为各级标题（section/subsection）自动添加编号 |
| `-o output.docx` | 指定输出文件名 |

> **注意**：一般教程会推荐 `pandoc-crossref`，但它是专用于 Markdown 的。LaTeX 源文件应使用 `pandoc-tex-numbering`（https://github.com/fncokg/pandoc-tex-numbering）。

#### 方案 B：pandoc-crossref 过滤器（适用于 Markdown 中间格式）

先将 LaTeX 转为 Markdown，再用 pandoc-crossref 处理交叉引用：
```bash
pandoc input.tex -t markdown --lua-filter=crossref-latex.lua | \
  pandoc -f markdown -t docx --filter pandoc-crossref -o output.docx
```

#### 方案 C：Lua 过滤器（手动编写）

创建 `crossref-latex.lua`：

```lua
-- crossref-latex.lua
-- 将 LaTeX \label/\ref/\eqref 转换为 Pandoc 内部链接

local label_map = {}
local eq_counter = 0
local fig_counter = 0
local tab_counter = 0

-- 第一遍：收集所有 label
function Para(el)
  for i, inl in ipairs(el.content) do
    if inl.t == "RawInline" and inl.format == "latex" then
      local label_id = inl.text:match("\\label{([^}]+)}")
      if label_id then
        label_map[label_id] = true
      end
    end
  end
  return el
end

-- 处理 \ref 和 \eqref，转为文本标记
function Inlines(inlines)
  local result = pandoc.Inlines({})
  for _, inl in ipairs(inlines) do
    if inl.t == "RawInline" and inl.format == "latex" then
      local ref_id = inl.text:match("\\eqref{([^}]+)}")
      if ref_id then
        result:insert(pandoc.Str("公式(" .. ref_id .. ")"))
      else
        local ref_id2 = inl.text:match("\\ref{([^}]+)}")
        if ref_id2 then
          result:insert(pandoc.Str("[" .. ref_id .. "]"))
        else
          result:insert(inl)
        end
      end
    else
      result:insert(inl)
    end
  end
  return result
end
```

使用方式：
```bash
pandoc input.tex -f latex -t docx \
  --lua-filter=crossref-latex.lua \
  --number-sections \
  -o output.docx
```

### 数学公式处理

Word 输出中 TeX 数学公式自动转为 **OMML**（Office Math Markup Language），无需额外配置。

对于公式编号，在 LaTeX 中使用 `equation` 或 `align` 环境：
```latex
\begin{equation}
  E = mc^2
  \label{eq:energy}
\end{equation}
```

Pandoc 会将公式内容正确转为 Word 公式，但编号需要过滤器补充。

### 提取图片

```bash
pandoc input.tex -t docx --extract-media=./images -o output.docx
```

### 完整 LaTeX → Word 命令模板

> **Word 模板处理**：转换前应询问用户是否提供 `--reference-doc` 模板文件。若用户提供则使用该模板，否则不添加 `--reference-doc` 参数（Pandoc 将使用默认样式）。

使用自定义模板：
```bash
pandoc input.tex \
  --filter pandoc-tex-numbering \
  --citeproc \
  -M reference-section-title=Reference \
  -M autoEqnLabels \
  -M tableEqns \
  -t docx+native_numbering \
  --reference-doc=template.docx \
  --number-sections \
  --toc --toc-depth=3 \
  --extract-media=./media \
  -o output.docx
```

使用默认模板：
```bash
pandoc input.tex \
  --filter pandoc-tex-numbering \
  --citeproc \
  -M reference-section-title=Reference \
  -M autoEqnLabels \
  -M tableEqns \
  -t docx+native_numbering \
  --number-sections \
  --toc --toc-depth=3 \
  --extract-media=./media \
  -o output.docx
```

---

## 场景二：Markdown → Word (docx)

### 基础命令

```bash
pandoc input.md -f markdown -t docx -o output.docx
```

### 使用参考文档（--reference-doc）控制样式

> **注意**：docx、odt 和 pptx 输出都可以使用 `--reference-doc` 进行自定义。**参考文档 (reference doc)** 用于调整文档中的样式；**模板 (template)** 用于处理变量插值、自定义元数据的呈现方式、目录的位置、标准文本等。

生成默认参考文档：
```bash
pandoc -o custom-reference.docx --print-default-data-file reference.docx
```

然后在 Word 中编辑 `custom-reference.docx` 的样式，使用：
```bash
pandoc input.md -o output.docx --reference-doc=custom-reference.docx
```

**参考文档中可自定义的样式：**

| Pandoc 使用的样式名 | 用途 |
|---|---|
| `Normal` | 正文 |
| `Title` | 标题 |
| `Subtitle` | 副标题 |
| `Author` | 作者 |
| `Date` | 日期 |
| `Abstract` | 摘要 |
| `Heading 1` ~ `Heading 9` | 各级标题 |
| `Body Text` | 正文段落 |
| `Caption` | 图表标题 |
| `Table Caption` | 表格标题 |
| `Image Caption` | 图片标题 |
| `Source Code` | 代码块 |
| `Block Text` | 引用块 |
| `Footnote Text` | 脚注 |
| `TOC Heading` | 目录标题 |
| `Bibliography` | 参考文献 |

### Markdown 中交叉引用（配合 pandoc-crossref）

安装 pandoc-crossref 后，Markdown 中可使用：
```markdown
# 第一节 {#sec:intro}

如第 @sec:intro 所述...

$$
E = mc^2
$$ {#eq:energy}

参见公式 @eq:energy。

![图片标题](image.png){#fig:example}

如图 @fig:example 所示。

| 列1 | 列2 |
|-----|-----|
| a   | b   |

: 表格标题 {#tbl:data}

如表 @tbl:data 所示。
```

命令：
```bash
pandoc input.md -o output.docx \
  --filter pandoc-crossref \
  --number-sections \
  --reference-doc=template.docx
```

### 自定义 Word 样式

在 Markdown 中使用 `custom-style` 属性：
```markdown
[这段文字使用自定义字符样式]{custom-style="MyCharStyle"}

::: {custom-style="MyParaStyle"}
这段使用自定义段落样式。
:::
```

### 插入分页符

```markdown
```{=openxml}
<w:p>
  <w:r>
    <w:br w:type="page"/>
  </w:r>
</w:p>
```
```

### 完整 Markdown → Word 命令模板

```bash
pandoc input.md \
  -f markdown \
  -t docx \
  --reference-doc=template.docx \
  --filter pandoc-crossref \
  --number-sections \
  --toc --toc-depth=4 \
  --citeproc --bibliography=refs.bib --csl=china-national-standard-gb-t-7714-2015-numeric.csl \
  --lua-filter=crossref-latex.lua \
  -M link-citations=true \
  -o output.docx
```

---

## 场景三：Markdown → PDF

### 基础命令

```bash
pandoc input.md -o output.pdf
```

### 中英文混排（必须用 XeLaTeX）

```bash
pandoc input.md -o output.pdf \
  --pdf-engine=xelatex \
  -V CJKmainfont="SimSun" \
  -V mainfont="Times New Roman" \
  -V monofont="Consolas" \
  -V geometry:margin=2.5cm \
  -V fontsize=12pt \
  -V documentclass=ctexart
```

**中文字体可选：**
- SimSun（宋体）
- SimHei（黑体）
- KaiTi（楷体）
- FangSong（仿宋）
- Source Han Serif CN（思源宋体）

### PDF 常用变量

| 变量 | 说明 | 示例 |
|---|---|---|
| `geometry:margin` | 页边距 | `-V geometry:margin=2.5cm` |
| `fontsize` | 正文字号 | `-V fontsize=12pt` |
| `documentclass` | 文档类 | `-V documentclass=article` |
| `papersize` | 纸张大小 | `-V papersize=a4` |
| `mainfont` | 主字体 | `-V mainfont="Times New Roman"` |
| `CJKmainfont` | CJK 主字体 | `-V CJKmainfont="SimSun"` |
| `monofont` | 等宽字体 | `-V monofont="Consolas"` |
| `mathfont` | 数学字体 | `-V mathfont="Latin Modern Math"` |
| `linestretch` | 行距 | `-V linestretch=1.5` |
| `colorlinks` | 彩色链接 | `-V colorlinks=true` |
| `linkcolor` | 链接颜色 | `-V linkcolor=blue` |
| `secnumdepth` | 标题编号深度 | `-V secnumdepth=3` |
| `toc` | 目录 | `--toc` |
| `header-includes` | 自定义 LaTeX 头部 | `-H header.tex` |

### PDF 引擎选择

| 引擎 | 适用场景 | 命令 |
|---|---|---|
| `pdflatex` | 纯英文文档（默认） | `--pdf-engine=pdflatex` |
| `xelatex` | 中文/Unicode/自定义字体 | `--pdf-engine=xelatex` |
| `lualatex` | Unicode + Lua 脚本 | `--pdf-engine=lualatex` |
| `tectonic` | 自包含，无需安装 TeX | `--pdf-engine=tectonic` |
| `weasyprint` | HTML→PDF，CSS 排版 | `--pdf-engine=weasyprint` |
| `typst` | 现代排版系统 | `--pdf-engine=typst` |

### 自定义 LaTeX 头部

创建 `header.tex`：
```latex
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{booktabs}
\usepackage{longtable}
\usepackage{graphicx}
\usepackage{unicode-math}
\setmathfont{Latin Modern Math}
```

使用：
```bash
pandoc input.md -o output.pdf \
  --pdf-engine=xelatex \
  -H header.tex
```

### 调试 PDF 生成

```bash
# 输出中间 LaTeX 文件供调试
pandoc input.md -s -o debug.tex
# 手动编译测试
xelatex debug.tex
```

### 完整 Markdown → PDF 命令模板（中文学术论文）

```bash
pandoc input.md \
  -o output.pdf \
  --pdf-engine=xelatex \
  -V documentclass=ctexart \
  -V CJKmainfont="SimSun" \
  -V mainfont="Times New Roman" \
  -V monofont="Consolas" \
  -V geometry:margin=2.5cm \
  -V fontsize=12pt \
  -V linestretch=1.5 \
  -V colorlinks=true \
  -V linkcolor=blue \
  -V citecolor=blue \
  -V secnumdepth=3 \
  --number-sections \
  --toc --toc-depth=3 \
  --filter pandoc-crossref \
  --citeproc --bibliography=refs.bib \
  --csl=china-national-standard-gb-t-7714-2015-numeric.csl \
  -M link-citations=true \
  -H header.tex
```

---

## 引用与参考文献

### Markdown 引用语法

```markdown
[@doe2020]           → (Doe, 2020)
[-@doe2020]          → (2020)（抑制作者）
@doe2020 说...       → Doe (2020) 说...
[@doe2020, p. 33]    → (Doe, 2020, p. 33)
[@doe2020; @smith21] → (Doe, 2020; Smith, 2021)
```

### YAML 元数据设置

```yaml
---
bibliography: refs.bib
csl: china-national-standard-gb-t-7714-2015-numeric.csl
link-citations: true
nocite: |
  @*
---
```

### 参考文献位置

在文档末尾放置：
```markdown
# 参考文献 {#refs .unnumbered}
```

或使用空 div：
```markdown
::: {#refs}
:::
```

---

## Defaults 配置文件

可使用 YAML 配置文件避免每次输入长命令：

```yaml
# pandoc-defaults.yaml
from: markdown
to: docx
reference-doc: template.docx
number-sections: true
toc: true
toc-depth: 4
filters:
  - pandoc-crossref
  - citeproc
bibliography: refs.bib
csl: china-national-standard-gb-t-7714-2015-numeric.csl
metadata:
  link-citations: true
variables:
  geometry: margin=2.5cm
  fontsize: 12pt
```

使用：
```bash
pandoc -d pandoc-defaults.yaml input.md -o output.docx
```

---

## 常用格式扩展控制

### 输入格式扩展（`-f` 后加 `+`/`-`）

| 扩展 | 说明 |
|---|---|
| `+raw_tex` | 保留原始 LaTeX 命令 |
| `+tex_math_dollars` | 支持 `$...$` 和 `$$...$$` 数学公式 |
| `+tex_math_single_backslash` | 支持 `\(...\)` 和 `\[...\]` |
| `+citations` | 支持引用语法 `@key` |
| `+pipe_tables` | 管道表格 |
| `+grid_tables` | 网格表格 |
| `+fenced_divs` | 围栏 div |
| `+raw_attribute` | 原始属性 `{=format}` |

### 输出格式扩展（`-t` 后加 `+`/`-`）

| 扩展 | 说明 |
|---|---|
| `+native_numbering` | docx 中原生编号（图表） |
| `+styles` | 读取 docx 时保留自定义样式 |

---

## 常见问题排查

### LaTeX → Word 交叉引用丢失
- **LaTeX 源文件**：使用 `--filter pandoc-tex-numbering`（`pip install pandoc-tex-numbering`），不要用 `pandoc-crossref`（后者专用于 Markdown）
- 确认过滤器已安装：`pip show pandoc-tex-numbering`

### 数学公式乱码
- Word 输出自动使用 OMML，不需要额外配置
- PDF 输出确保安装了 `amsmath` 包
- 使用 `-V mathfont="Latin Modern Math"` 指定数学字体

### 中文 PDF 编译失败
- 必须使用 `--pdf-engine=xelatex`
- 设置 `-V CJKmainfont` 和 `-V mainfont`
- 使用 `-V documentclass=ctexart` 加载中文支持
- 确保系统安装了指定字体

### Word 样式不符合预期
- 使用 `--reference-doc` 指定样式模板
- 在模板中修改对应的样式名称（见上方样式表）
- 确保模板中包含所有 Pandoc 使用的样式

### 图片路径找不到
- 使用 `--resource-path=.` 指定资源搜索路径
- LaTeX 源文件中的图片路径需使用相对路径
- 使用 `--extract-media=DIR` 提取嵌入图片
