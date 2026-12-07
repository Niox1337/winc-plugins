# R

Run R scripts, open the R console, restore renv dependencies and render R Markdown documents with
the R toolchain. Winc already chooses a language server and a formatter for R, so this plugin
declares neither.

## Requirements

The plugin starts these programs:

| Program   | Used for                                              |
| --------- | ----------------------------------------------------- |
| `Rscript` | Run File, Install Dependencies, Render R Markdown     |
| `R`       | Open Console                                          |

Both come with R. Install R:

- **macOS:** the installer from cran.r-project.org, or `brew install r`.
- **Linux:** the distribution package, for example `sudo apt install r-base` on Debian and Ubuntu or
  `sudo dnf install R` on Fedora. CRAN also provides current packages for these distributions.
- **Windows:** the installer from cran.r-project.org, or `winget install RProject.R`. The installer
  does not add R to `PATH`. Add the `bin` folder of the installation, for example
  `C:\Program Files\R\R-4.5.0\bin`, to `PATH` so that `Rscript.exe` and `R.exe` can be found.

Install Dependencies needs the renv package and Render R Markdown needs the rmarkdown package and
pandoc. RStudio includes pandoc. Otherwise install it from pandoc.org or with the system package
manager. Install the R packages from the R console:

```r
install.packages(c("renv", "rmarkdown"))
```

## Commands

| Command | What it does |
| ------- | ------------ |
| R: Run File | Saves the current file and runs `Rscript <file>` in the terminal, from the file's folder. |
| R: Open Console | Starts the interactive R console in the terminal, in the project folder. |
| R: Install Dependencies | Saves all files and runs `Rscript -e "renv::restore()"` in the terminal, in the project folder. |
| R: Render R Markdown | Saves the current file and renders it with `rmarkdown::render` in the terminal, from the file's folder. |

**Where they appear.** Run File is available for `.R` files. It has a plugin toolbar button, the
key binding `ctrl+alt+n` in R documents, and an entry in the file, tab and editor menus. Render R
Markdown is available for `.Rmd` files. It has a plugin toolbar button and an entry in the file, tab
and editor menus. Install Dependencies
needs `renv.lock` in the project folder and is in the folder menu of the file tree. Open Console is
always available in the command palette. Without an open project it starts in the current file's
folder, or in the home folder when there is no current file.

**Render R Markdown.** The output format comes from the document's YAML header, for example
`html_document` or `pdf_document`, and the output file is written next to the document. The
terminal shows its name after `Output created:`. Quarto documents (`.qmd`) are not handled.

**Problems.** In the terminal output, parse errors such as `analysis.R:3:5: unexpected symbol`,
testthat results such as `── Failure (test-math.R:5:3): addition works ──` and knitr messages such
as `Quitting from lines 10-12 (report.Rmd)` become links. Hold ⌘ (Ctrl on Windows and Linux) and
click to open the file at that line.

## Known limits

- Rscript runs scripts non-interactively. `readline()` returns an empty string at once. Read input
  with `readLines("stdin", n = 1)` instead, or use Open Console and `source()` the script.
- Errors raised while a script runs name no line, because Rscript does not keep source references.
- Install Dependencies only restores a project that uses renv. Other dependency lists, such as a
  package `DESCRIPTION` file, are not read.
- Open Console uses the console of the R installation found on `PATH`, not R.app or RStudio.
- In a remote project the commands run on the remote host, which needs R installed.

## 中文

使用 R 工具链运行 R 脚本、打开 R 控制台、恢复 renv 依赖并渲染 R Markdown 文档。Winc 已经为 R 自动选择
语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序      | 用途                                   |
| --------- | -------------------------------------- |
| `Rscript` | 运行文件、安装依赖、渲染 R Markdown    |
| `R`       | 打开控制台                             |

两者均随 R 提供。R 的安装方式如下：

- **macOS：** 使用 cran.r-project.org 提供的安装程序，或执行 `brew install r`。
- **Linux：** 使用发行版的软件包，例如在 Debian 与 Ubuntu 上执行 `sudo apt install r-base`，在 Fedora 上执行
  `sudo dnf install R`。CRAN 也为这些发行版提供较新的软件包。
- **Windows：** 使用 cran.r-project.org 提供的安装程序，或执行 `winget install RProject.R`。安装程序不会将 R
  加入 `PATH`。请将安装目录下的 `bin` 目录（例如 `C:\Program Files\R\R-4.5.0\bin`）加入 `PATH`，以便找到
  `Rscript.exe` 与 `R.exe`。

「安装依赖」需要 renv 包，「渲染 R Markdown」需要 rmarkdown 包与 pandoc。RStudio 自带 pandoc，否则请从
pandoc.org 或通过系统的软件包管理器安装。R 包可以在 R 控制台中安装：

```r
install.packages(c("renv", "rmarkdown"))
```

### 命令

| 命令 | 作用 |
| ---- | ---- |
| R：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `Rscript <文件>`。 |
| R：打开控制台 | 在终端中于项目目录启动交互式 R 控制台。 |
| R：安装依赖 | 保存全部文件，在终端中于项目目录执行 `Rscript -e "renv::restore()"`。 |
| R：渲染 R Markdown | 保存当前文件，在终端中从文件所在目录使用 `rmarkdown::render` 渲染该文件。 |

**可用范围。** 「运行文件」适用于 `.R` 文件，提供插件栏按钮、R 文档中的快捷键 `ctrl+alt+n`，以及文件、标签与
编辑区右键菜单中的菜单项。「渲染 R Markdown」适用于 `.Rmd` 文件，提供插件栏按钮以及文件、标签与编辑区右键菜单
中的菜单项。
「安装依赖」要求项目目录中存在 `renv.lock`，位于文件树的目录右键菜单中。「打开控制台」在命令面板中始终可用。
未打开项目时，控制台在当前文件所在目录启动，没有当前文件时在用户主目录启动。

**渲染 R Markdown。** 输出格式由文档的 YAML 头部决定，例如 `html_document` 或 `pdf_document`，输出文件写在文档
旁边。终端在 `Output created:` 之后显示输出文件名。本插件不处理 Quarto 文档（`.qmd`）。

**问题位置。** 在终端输出中，形如 `analysis.R:3:5: unexpected symbol` 的解析错误、形如
`── Failure (test-math.R:5:3): addition works ──` 的 testthat 结果，以及形如
`Quitting from lines 10-12 (report.Rmd)` 的 knitr 消息会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可
打开文件并跳转到该行。

### 已知限制

- Rscript 以非交互方式运行脚本，`readline()` 会立即返回空字符串。请改用 `readLines("stdin", n = 1)` 读取输入，
  或在「打开控制台」后以 `source()` 运行脚本。
- 脚本运行期间出现的错误不含行号，因为 Rscript 不保留源代码引用。
- 「安装依赖」只能恢复使用 renv 的项目，不读取包的 `DESCRIPTION` 文件等其他依赖列表。
- 「打开控制台」使用 `PATH` 中的 R 安装所带的控制台，而非 R.app 或 RStudio。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 R。
