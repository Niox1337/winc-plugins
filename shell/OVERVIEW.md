# Shell Scripts

Run sh, bash, zsh and PowerShell scripts from Winc, and check shell scripts with ShellCheck. Winc
already chooses language servers and formatters for these languages, so this plugin declares
neither.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                                         |
| ------------ | --------------- | ------------------------------------------------ |
| `sh`         | macOS and Linux | Run File, which starts the script's interpreter  |
| `bash`, `zsh`, `ksh`, `env` | macOS and Linux | Interpreters that Run File starts for a script |
| `pwsh`       | macOS and Linux | Run File for `.ps1` scripts                      |
| `powershell` | Windows         | Run File for `.ps1` scripts                      |
| `shellcheck` | All             | Check with ShellCheck                            |

`sh` and Windows PowerShell come with the system. bash and zsh come with macOS and most Linux
distributions. Install the others only if you use them:

- **ShellCheck** is required for Check with ShellCheck. On macOS run `brew install shellcheck`. On
  Linux use the distribution package, for example `sudo apt install shellcheck` or
  `sudo dnf install ShellCheck`. On Windows run `winget install koalaman.shellcheck` or
  `scoop install shellcheck`.
- **PowerShell 7** (`pwsh`) is needed to run `.ps1` scripts on macOS and Linux. On macOS run
  `brew install powershell`. On Linux follow the instructions at learn.microsoft.com/powershell.

## Commands

| Command | What it does |
| ------- | ------------ |
| Shell: Run File | Saves the current file and runs it in the terminal, from the file's folder. |
| Shell: Check with ShellCheck | Saves the current file and runs `shellcheck -f gcc <file>` in the background. |

**Where they appear.** Run File is available for shell scripts and PowerShell scripts. It has a
plugin toolbar button, the key binding `ctrl+alt+n` in these documents, and an entry in the file,
tab and editor menus. Check with ShellCheck is available for shell scripts and has a plugin toolbar
button and an entry in the same menus. Winc recognizes shell scripts by the extensions `.sh`, `.bash`, `.zsh`, `.ksh` and `.ash`,
by names such as `.bashrc` and `.zshrc`, and by the interpreter in the first line of an open file.

**Choosing the interpreter.** On macOS and Linux, Run File reads the first line of the script. When
it is a shebang such as `#!/usr/bin/env bash` or `#!/bin/zsh`, the script runs with that
interpreter, whether or not the file is executable. As on Linux, everything after the interpreter
is passed as a single argument, so `#!/bin/bash -eu` and `#!/usr/bin/env -S bash -e` work. Without
a shebang the extension decides: `.bash` runs with bash, `.zsh` with zsh, `.ksh` with ksh and
everything else with sh. `.bashrc` and similar files run with bash, `.zshrc` and similar files with
zsh.

**PowerShell.** `.ps1` scripts run with `pwsh -NoProfile -File` on macOS and Linux and with
`powershell -NoProfile -ExecutionPolicy Bypass -File` on Windows. `-ExecutionPolicy Bypass` applies
only to that run, so that the script runs on Windows computers where the default policy blocks
scripts. A policy set by Group Policy still takes precedence. Module files (`.psm1`) and data files
(`.psd1`) cannot be run.

**Problems.** Check with ShellCheck shows its findings, such as
`deploy.sh:3:6: note: Double quote to prevent globbing and word splitting. [SC2086]`, as diagnostics
in the file, with the ShellCheck code. Errors, warnings and notes keep their level. A new run
replaces the previous results. In the terminal output of Run File, error lines such as
`deploy.sh: line 3: foo: command not found` (bash), `deploy.sh: 3: foo: not found` (dash),
`deploy.sh:3: command not found: foo` (zsh) and PowerShell locations such as
`At C:\scripts\deploy.ps1:3 char:1` become links. Hold ⌘ (Ctrl on Windows and Linux) and click to
open the file at that line.

## Known limits

- On Windows, Run File only runs `.ps1` scripts. To run shell scripts, open the project in WSL,
  where the commands run on Linux.
- Run File runs whatever interpreter the shebang names. The programs listed above cover the usual
  shebangs. Other interpreters, for example `dash` or `python3`, also start when a shebang names
  them.
- Run File passes no arguments to the script.
- ShellCheck supports sh, bash, dash and ksh. It reports an error for zsh scripts.
- When Check with ShellCheck finds problems it exits with a nonzero status, so Winc also shows a
  notification with the number of problems.
- In a remote project the commands run on the remote host, which needs the interpreters and
  ShellCheck installed.

## 中文

在 Winc 中运行 sh、bash、zsh 与 PowerShell 脚本，并使用 ShellCheck 检查 shell 脚本。Winc 已经为这些语言自动选择
语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统            | 用途                                     |
| ------------ | --------------- | ---------------------------------------- |
| `sh`         | macOS 与 Linux  | 运行文件，并由其启动脚本的解释器         |
| `bash`、`zsh`、`ksh`、`env` | macOS 与 Linux | 「运行文件」为脚本启动的解释器 |
| `pwsh`       | macOS 与 Linux  | 运行 `.ps1` 脚本                         |
| `powershell` | Windows         | 运行 `.ps1` 脚本                         |
| `shellcheck` | 全部            | 使用 ShellCheck 检查                     |

`sh` 与 Windows PowerShell 随系统提供。macOS 与大多数 Linux 发行版自带 bash 与 zsh。其他程序仅在使用时安装：

- 「使用 ShellCheck 检查」须安装 **ShellCheck**。在 macOS 上执行 `brew install shellcheck`。在 Linux 上使用
  发行版的软件包，例如执行 `sudo apt install shellcheck` 或 `sudo dnf install ShellCheck`。在 Windows 上执行
  `winget install koalaman.shellcheck` 或 `scoop install shellcheck`。
- 在 macOS 与 Linux 上运行 `.ps1` 脚本需要 **PowerShell 7**（`pwsh`）。在 macOS 上执行
  `brew install powershell`，在 Linux 上请按照 learn.microsoft.com/powershell 中的说明安装。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Shell：运行文件 | 保存当前文件，在终端中从文件所在目录运行该文件。 |
| Shell：使用 ShellCheck 检查 | 保存当前文件，在后台执行 `shellcheck -f gcc <文件>`。 |

**可用范围。** 「运行文件」适用于 shell 脚本与 PowerShell 脚本，提供插件栏按钮、这些文档中的快捷键
`ctrl+alt+n`，以及文件、标签与编辑区右键菜单中的菜单项。「使用 ShellCheck 检查」适用于 shell 脚本，提供插件栏
按钮，并在同样的菜单中提供菜单项。Winc 依据扩展名 `.sh`、`.bash`、`.zsh`、`.ksh` 与 `.ash`，`.bashrc`、`.zshrc` 等文件名，以及
已打开文件首行中的解释器识别 shell 脚本。

**选择解释器。** 在 macOS 与 Linux 上，「运行文件」读取脚本的第一行。第一行为 `#!/usr/bin/env bash` 或
`#!/bin/zsh` 等 shebang 时，无论文件是否可执行，都以其中的解释器运行脚本。与 Linux 相同，解释器之后的全部内容
作为一个参数传入，因此 `#!/bin/bash -eu` 与 `#!/usr/bin/env -S bash -e` 均可使用。没有 shebang 时按扩展名决定：
`.bash` 使用 bash，`.zsh` 使用 zsh，`.ksh` 使用 ksh，其余使用 sh。`.bashrc` 等文件使用 bash，`.zshrc` 等文件使用
zsh。

**PowerShell。** `.ps1` 脚本在 macOS 与 Linux 上以 `pwsh -NoProfile -File` 运行，在 Windows 上以
`powershell -NoProfile -ExecutionPolicy Bypass -File` 运行。`-ExecutionPolicy Bypass` 只对本次运行生效，使脚本在
默认策略禁止运行脚本的 Windows 计算机上也能运行。通过组策略设置的策略仍然优先。模块文件（`.psm1`）与数据文件
（`.psd1`）无法运行。

**问题位置。** 「使用 ShellCheck 检查」将形如
`deploy.sh:3:6: note: Double quote to prevent globbing and word splitting. [SC2086]` 的检查结果作为诊断显示在文件中，
并附带 ShellCheck 代码。错误、警告与提示保持原有级别。再次运行时替换上一次的结果。在「运行文件」的终端输出中，
形如 `deploy.sh: line 3: foo: command not found`（bash）、`deploy.sh: 3: foo: not found`（dash）与
`deploy.sh:3: command not found: foo`（zsh）的错误行，以及形如 `At C:\scripts\deploy.ps1:3 char:1` 的 PowerShell
位置会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 在 Windows 上，「运行文件」只运行 `.ps1` 脚本。如需运行 shell 脚本，请在 WSL 中打开项目，命令将在 Linux 上运行。
- 「运行文件」会运行 shebang 指定的任何解释器。上表所列的程序涵盖常见的 shebang。shebang 指定 `dash`、`python3`
  等其他解释器时，这些程序同样会被启动。
- 「运行文件」不向脚本传递参数。
- ShellCheck 支持 sh、bash、dash 与 ksh，对 zsh 脚本报告错误。
- 「使用 ShellCheck 检查」发现问题时以非零状态退出，因此 Winc 还会显示一条注明问题数的通知。
- 在远程项目中，命令在远程主机上运行，远程主机须安装相应的解释器与 ShellCheck。
