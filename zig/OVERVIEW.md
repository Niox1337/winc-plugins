# Zig

Run Zig files, and build, run, test and format Zig projects with the `zig` command. Winc already
chooses a language server and a formatter for Zig, so this plugin declares neither.

## Requirements

The plugin starts only `zig`. Install Zig:

- **macOS:** `brew install zig`, or the archive from ziglang.org/download.
- **Linux:** the archive from ziglang.org/download, unpacked into a folder on `PATH`. Distribution
  packages are often older than the current release.
- **Windows:** `winget install zig.zig`, or the archive from ziglang.org/download with its folder
  added to `PATH`.

Zig changes between releases, so a project may need the exact Zig version it was written for.

## Commands

| Command | What it does |
| ------- | ------------ |
| Zig: Run File | Saves the current file and runs `zig run <file>` in the terminal, from the file's folder. |
| Zig: Build | Saves all files and runs `zig build` in the background, in the project folder. |
| Zig: Build and Run | Saves all files and runs `zig build run` in the terminal, in the project folder. |
| Zig: Run Tests | Saves all files and runs `zig build test` in the terminal, in the project folder. |
| Zig: Format Project | Saves all files and runs `zig fmt .` in the terminal, in the project folder. It rewrites the Zig files in place and lists the files it changed. |

**Where they appear.** Run File is available for `.zig` files. It has a plugin toolbar button, the
key binding `ctrl+alt+n` in Zig documents, and an entry in the file, tab and editor menus. The other
commands need `build.zig` in the project folder and are in the folder menu of the file tree. Build
and Run Tests also have plugin toolbar buttons in Zig documents.

**Problems.** Build shows compiler messages such as
`src/main.zig:3:5: error: use of undeclared identifier 'foo'` as diagnostics in the files, with
errors, warnings and notes told apart. A new run replaces the previous results. In the terminal
output of the other commands, these messages and the file lines of stack traces become links. Hold
⌘ (Ctrl on Windows and Linux) and click to open the file at that line.

## Known limits

- Build and Run and Run Tests use the `run` and `test` steps that `zig init` creates. A `build.zig`
  without these steps makes the commands fail with a message from `zig build`.
- Build, Build and Run and Run Tests may download the dependencies listed in `build.zig.zon`.
- The project folder must contain `build.zig`. Projects in subfolders are not detected.
- In a remote project the commands run on the remote host, which needs Zig installed.

## 中文

使用 `zig` 命令运行 Zig 文件，以及构建、运行、测试和格式化 Zig 项目。Winc 已经为 Zig 自动选择语言服务器与
格式化工具，因此本插件不声明这两项。

### 所需程序

本插件只启动 `zig`。Zig 的安装方式如下：

- **macOS：** 执行 `brew install zig`，或使用 ziglang.org/download 提供的压缩包。
- **Linux：** 将 ziglang.org/download 提供的压缩包解压到 `PATH` 中的目录。发行版的软件包往往低于当前版本。
- **Windows：** 执行 `winget install zig.zig`，或使用 ziglang.org/download 提供的压缩包，并将其目录加入 `PATH`。

Zig 在各版本之间变化较大，项目可能需要编写时所用的特定 Zig 版本。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Zig：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `zig run <文件>`。 |
| Zig：构建 | 保存全部文件，在后台于项目目录执行 `zig build`。 |
| Zig：构建并运行 | 保存全部文件，在终端中于项目目录执行 `zig build run`。 |
| Zig：运行测试 | 保存全部文件，在终端中于项目目录执行 `zig build test`。 |
| Zig：格式化项目 | 保存全部文件，在终端中于项目目录执行 `zig fmt .`。该命令直接改写 Zig 文件，并列出被修改的文件。 |

**可用范围。** 「运行文件」适用于 `.zig` 文件，提供插件栏按钮、Zig 文档中的快捷键 `ctrl+alt+n`，以及文件、
标签与编辑区右键菜单中的菜单项。其他命令要求项目目录中存在 `build.zig`，位于文件树的目录右键菜单中。「构建」
与「运行测试」在 Zig 文档中还提供插件栏按钮。

**问题。** 「构建」将形如 `src/main.zig:3:5: error: use of undeclared identifier 'foo'` 的编译器信息作为诊断
显示在相应文件中，并区分错误、警告与注释，再次运行时替换上一次的结果。在其他命令的终端输出中，这类信息以及
调用栈中的文件行会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 「构建并运行」与「运行测试」使用 `zig init` 生成的 `run` 与 `test` 步骤。`build.zig` 中没有这些步骤时，
  命令失败并显示 `zig build` 的提示。
- 「构建」「构建并运行」与「运行测试」可能会下载 `build.zig.zon` 中列出的依赖。
- 项目目录中须含有 `build.zig`。不识别子目录中的项目。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Zig。
