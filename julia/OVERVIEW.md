# Julia

Run Julia files and projects, instantiate project environments and run package tests with the
`julia` command. Winc already chooses a language server and a formatter for Julia, so this plugin
declares neither.

## Requirements

The plugin starts only `julia`. Install Julia with juliaup, the official installer:

- **macOS and Linux:** `curl -fsSL https://install.julialang.org | sh`, or `brew install juliaup`
  on macOS.
- **Windows:** `winget install --name Julia --id 9NJNWW8PVKMN -e -s msstore`, or Julia from the
  Microsoft Store.

juliaup puts `julia` on `PATH` and keeps it up to date.

## Commands

| Command | What it does |
| ------- | ------------ |
| Julia: Run File | Saves the current file and runs `julia <file>` in the terminal, from the file's folder. |
| Julia: Run Project | Saves all files and runs `julia --project=@. <entry file>` in the terminal, in the project folder. |
| Julia: Instantiate Project | Saves all files and runs `julia --project -e "using Pkg; Pkg.instantiate()"` in the terminal, in the project folder. |
| Julia: Run Tests | Saves all files and runs `julia --project -e "using Pkg; Pkg.test()"` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.jl` files. It has a button on the plugin
toolbar, the key binding `ctrl+alt+n` in Julia documents, and an entry in the file, tab and editor
menus. The other commands need `Project.toml` in the project folder and are in the folder menu of
the file tree. In such a project, Julia files also show a Run Package Tests button for Run Tests on
the plugin toolbar.

**Environments.** Run File uses the default environment, so it suits scripts that need only the
standard library and packages installed globally. Run Project, Instantiate Project and Run Tests use
the environment described by the project's `Project.toml`. Instantiate Project downloads and
installs the packages listed in `Manifest.toml`, or resolves them from `Project.toml` when there is
no manifest.

**Entry file.** Run Project asks for the entry file the first time. The default is the first of
`main.jl`, `run.jl`, `app.jl`, `src/main.jl`, `scripts/main.jl` and `scripts/run.jl` that exists.
The choice is remembered for the project. Hold ⌥ (Alt on Windows and Linux) while choosing the
command to change it.

**Problems.** In the terminal output, stack frames such as `@ Main /home/me/proj/src/run.jl:3`,
`in expression starting at main.jl:7`, parse errors such as `# Error @ bad.jl:2:5` and test failures
such as `Test Failed at test/runtests.jl:5` become links. Hold ⌘ (Ctrl on Windows and Linux) and
click to open the file at that line.

## Known limits

- Run Tests runs the tests of a package, so `Project.toml` needs `name` and `uuid` entries and the
  tests live in `test/runtests.jl`.
- Julia prints files under the home folder as `~/...` in stack traces. These frames may not become
  links.
- Julia starts slowly the first time a package is loaded in a session, because it compiles code.
- In a remote project the commands run on the remote host, which needs Julia installed.

## 中文

使用 `julia` 命令运行 Julia 文件与项目、实例化项目环境并运行包的测试。Winc 已经为 Julia 自动选择语言服务器与
格式化工具，因此本插件不声明这两项。

### 所需程序

本插件只启动 `julia`。请使用官方安装工具 juliaup 安装 Julia：

- **macOS 与 Linux：** 执行 `curl -fsSL https://install.julialang.org | sh`，在 macOS 上也可执行
  `brew install juliaup`。
- **Windows：** 执行 `winget install --name Julia --id 9NJNWW8PVKMN -e -s msstore`，或从 Microsoft Store 安装 Julia。

juliaup 会将 `julia` 加入 `PATH` 并保持其为最新版本。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Julia：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `julia <文件>`。 |
| Julia：运行项目 | 保存全部文件，在终端中于项目目录执行 `julia --project=@. <入口文件>`。 |
| Julia：实例化项目 | 保存全部文件，在终端中于项目目录执行 `julia --project -e "using Pkg; Pkg.instantiate()"`。 |
| Julia：运行测试 | 保存全部文件，在终端中于项目目录执行 `julia --project -e "using Pkg; Pkg.test()"`。 |

**可用范围。** 「运行文件」适用于 `.jl` 文件，提供插件栏按钮、Julia 文档中的快捷键 `ctrl+alt+n`，以及文件、标签
与编辑区右键菜单中的菜单项。其他命令要求项目目录中存在 `Project.toml`，位于文件树的目录右键菜单中。在这样的项目
中，Julia 文件的插件栏上还显示「运行包测试」按钮，用于「运行测试」。

**环境。** 「运行文件」使用默认环境，适合只需要标准库和全局安装的包的脚本。「运行项目」「实例化项目」与「运行
测试」使用项目的 `Project.toml` 所描述的环境。「实例化项目」下载并安装 `Manifest.toml` 中列出的包，没有清单文件
时依据 `Project.toml` 解析依赖。

**入口文件。** 首次运行「运行项目」时询问入口文件。默认值为 `main.jl`、`run.jl`、`app.jl`、`src/main.jl`、
`scripts/main.jl` 与 `scripts/run.jl` 中第一个存在的文件。所选的值按项目记住。选择命令时按住 ⌥（Windows 与
Linux 上为 Alt）即可修改。

**问题位置。** 在终端输出中，形如 `@ Main /home/me/proj/src/run.jl:3` 的栈帧、形如
`in expression starting at main.jl:7` 的位置、形如 `# Error @ bad.jl:2:5` 的解析错误，以及形如
`Test Failed at test/runtests.jl:5` 的测试失败会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件
并跳转到该行。

### 已知限制

- 「运行测试」运行的是包的测试，因此 `Project.toml` 须含有 `name` 与 `uuid`，测试须位于 `test/runtests.jl`。
- Julia 在栈信息中将用户主目录下的文件显示为 `~/...`，这类栈帧可能无法成为链接。
- 在一次会话中首次加载某个包时，Julia 需要编译代码，因此启动较慢。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Julia。
