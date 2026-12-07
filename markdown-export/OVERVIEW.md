# Markdown Export

Export the current Markdown file to HTML, PDF or Word with [pandoc](https://pandoc.org). The
exported file is written next to the source file with the same name and opened when the export
finishes.

## Requirements

The plugin starts only one program, `pandoc`. Version 2.19 or later is required for HTML export.

| Platform | Install pandoc                                                     |
| -------- | ------------------------------------------------------------------ |
| macOS    | `brew install pandoc`, or the installer from pandoc.org            |
| Windows  | `winget install --id JohnMacFarlane.Pandoc`, or the installer      |
| Linux    | the `.deb` or `.tar.gz` from the pandoc releases page. Distribution packages such as `apt install pandoc` are often older than 2.19 |

PDF export also needs a PDF engine, chosen in the plugin settings.

| Engine      | What it needs                                                                                                                                                         |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| xelatex     | A TeX distribution. macOS: `brew install --cask mactex` (or the smaller `basictex`). Windows: MiKTeX or TeX Live. Linux: `sudo apt install texlive-xetex texlive-fonts-recommended`, or the TeX Live packages of your distribution |
| lualatex    | The same TeX distributions. On Debian and Ubuntu also install `texlive-luatex`                                                                                        |
| pdflatex    | The same TeX distributions. It cannot typeset Chinese, Japanese or Korean text                                                                                        |
| typst       | pandoc 3.1.2 or later and Typst. macOS: `brew install typst`. Windows: `winget install --id Typst.Typst`. Linux: your package manager or the Typst releases page          |
| weasyprint  | WeasyPrint. macOS: `brew install weasyprint`. Linux: `pip install weasyprint` or your package manager. Windows: the standalone executable from the WeasyPrint releases   |
| wkhtmltopdf | wkhtmltopdf from wkhtmltopdf.org. Linux: `sudo apt install wkhtmltopdf`. The project is no longer maintained                                                         |

The engine program must be on the `PATH` that Winc sees. On macOS, programs installed after Winc
started are found after Winc restarts.

### Chinese, Japanese and Korean text in PDF

xelatex is the default because it can typeset CJK text when a CJK font is named. Add the font to
the front matter of the document:

```yaml
---
CJKmainfont: PingFang SC
---
```

Use `Microsoft YaHei` on Windows and `Noto Sans CJK SC` on Linux, or any installed CJK font. typst
and the HTML based engines (weasyprint, wkhtmltopdf) pick installed system fonts automatically.

## Commands

All commands are available for Markdown files from the command palette and from the context menus
of the file tree, the tab and the editor. Export to PDF and Export to HTML also have buttons on the
plugin toolbar of Markdown files. Each command saves the file first.

| Command        | Output                | Notes                                                                 |
| -------------- | --------------------- | --------------------------------------------------------------------- |
| Export to HTML | `<name>.html`         | A standalone page with images and styles embedded. The browser tab shows the file name |
| Export to PDF  | `<name>.pdf`          | Uses the PDF engine from the settings                                 |
| Export to Word | `<name>.docx`         | Opened with the default program for Word documents                    |

Relative image paths are resolved from the folder of the Markdown file. Front matter such as
`title`, `author` and `date` is used by pandoc as usual.

## Settings

| Setting    | Default | Description                                            |
| ---------- | ------- | ------------------------------------------------------ |
| PDF engine | xelatex | xelatex, lualatex, pdflatex, typst, weasyprint or wkhtmltopdf |

## Known limits

- An existing file with the same name is overwritten without asking.
- Untitled documents cannot be exported. Save the document first.
- In remote and WSL projects, pandoc and the PDF engine must be installed on the remote host.
- HTML export downloads remote images to embed them, so it needs network access when the document
  uses them.
- When an export fails, the notification shows the end of the pandoc output. A missing PDF engine
  shows as an error from pandoc naming the engine.

---

# 中文

使用 [pandoc](https://pandoc.org) 将当前 Markdown 文件导出为 HTML、PDF 或 Word 文档。导出的文件与源文件
位于同一目录，文件名相同，导出完成后自动打开。

## 所需软件

本插件只启动 `pandoc` 一个程序。导出 HTML 需要 2.19 或更高版本。

| 系统    | 安装 pandoc                                                                  |
| ------- | ---------------------------------------------------------------------------- |
| macOS   | `brew install pandoc`，或使用 pandoc.org 提供的安装程序                       |
| Windows | `winget install --id JohnMacFarlane.Pandoc`，或使用安装程序                   |
| Linux   | 使用 pandoc 发布页面提供的 `.deb` 或 `.tar.gz`。`apt install pandoc` 等发行版软件包往往低于 2.19 |

导出 PDF 还需要一个 PDF 引擎，在插件设置中选择。

| 引擎        | 所需软件                                                                                                                                                  |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| xelatex     | TeX 发行版。macOS：`brew install --cask mactex`（或较小的 `basictex`）。Windows：MiKTeX 或 TeX Live。Linux：`sudo apt install texlive-xetex texlive-fonts-recommended`，或所用发行版的 TeX Live 软件包 |
| lualatex    | 同上。Debian 与 Ubuntu 还需安装 `texlive-luatex`                                                                                                          |
| pdflatex    | 同上。无法排版中文、日文和韩文                                                                                                                            |
| typst       | pandoc 3.1.2 或更高版本，以及 Typst。macOS：`brew install typst`。Windows：`winget install --id Typst.Typst`。Linux：使用软件包管理器或 Typst 发布页面          |
| weasyprint  | WeasyPrint。macOS：`brew install weasyprint`。Linux：`pip install weasyprint` 或软件包管理器。Windows：使用 WeasyPrint 发布页面提供的独立可执行文件            |
| wkhtmltopdf | 从 wkhtmltopdf.org 下载。Linux：`sudo apt install wkhtmltopdf`。该项目已停止维护                                                                          |

引擎程序须位于 Winc 可见的 `PATH` 中。在 macOS 上，Winc 启动后才安装的程序须在重启 Winc 后才能找到。

### PDF 中的中日韩文字

默认引擎为 xelatex，指定中日韩字体后即可排版这些文字。在文档开头的元数据中写明字体：

```yaml
---
CJKmainfont: PingFang SC
---
```

Windows 上可使用 `Microsoft YaHei`，Linux 上可使用 `Noto Sans CJK SC`，也可使用其他已安装的中日韩字体。
typst 以及基于 HTML 的引擎（weasyprint、wkhtmltopdf）会自动选用系统中已安装的字体。

## 命令

以下命令均可从命令面板，以及文件树、标签和编辑区的右键菜单中对 Markdown 文件运行。「导出为 PDF」与「导出为
HTML」还在 Markdown 文件的插件栏上提供按钮。每个命令运行前先保存文件。

| 命令            | 输出          | 说明                                                                    |
| --------------- | ------------- | ----------------------------------------------------------------------- |
| 导出为 HTML     | `<名称>.html` | 内嵌图片和样式的独立网页。浏览器标签中显示文件名                       |
| 导出为 PDF      | `<名称>.pdf`  | 使用设置中的 PDF 引擎                                                    |
| 导出为 Word 文档 | `<名称>.docx` | 以系统中 Word 文档的默认程序打开                                         |

图片的相对路径相对于 Markdown 文件所在的目录解析。`title`、`author`、`date` 等元数据照常由 pandoc 使用。

## 设置

| 设置     | 默认值  | 说明                                                          |
| -------- | ------- | ------------------------------------------------------------- |
| PDF 引擎 | xelatex | 可选 xelatex、lualatex、pdflatex、typst、weasyprint 或 wkhtmltopdf |

## 已知限制

- 同名文件已存在时直接覆盖，不再询问。
- 未命名文档无法导出，须先保存。
- 在远程项目和 WSL 项目中，pandoc 与 PDF 引擎须安装在远程主机上。
- 导出 HTML 时会下载文档中的远程图片并嵌入页面，因此需要网络连接。
- 导出失败时，通知中显示 pandoc 输出的末尾部分。缺少 PDF 引擎时，pandoc 会报告所缺的引擎名称。
