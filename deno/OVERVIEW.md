# Deno

Run JavaScript and TypeScript files with Deno, and run `deno test`, tasks, `deno check`,
`deno lint` and `deno fmt` in Deno projects. Winc already chooses a language server and a
formatter for JavaScript and TypeScript, so this plugin declares neither.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for |
| ------------ | --------------- | -------- |
| `deno`       | All             | All commands |
| `sh`         | macOS and Linux | Type Check and Lint, which turn Deno's output into editor diagnostics |
| `powershell` | Windows         | Type Check and Lint, as above |

On Windows the plugin starts `deno.exe`. Install Deno:

- **macOS:** `brew install deno`, or the install script from deno.com.
- **Linux:** the install script from deno.com, or the package of your distribution if it has a
  current version.
- **Windows:** `winget install DenoLand.Deno`, or the PowerShell install script from deno.com.

The commands are written for Deno 2.

## Commands

| Command | What it does |
| ------- | ------------ |
| Deno: Run File | Saves the current file and runs `deno run <file>` in the terminal, from the file's folder. With the setting Allow all it runs `deno run --allow-all <file>`. |
| Deno: Test | Runs `deno test` in the terminal. |
| Deno: Run Task | Asks for a task name and runs `deno task <task>` in the terminal. |
| Deno: Type Check | Runs `deno check .` in the background and shows the errors in the editor. |
| Deno: Lint | Runs `deno lint --compact` in the background and shows the problems in the editor. |
| Deno: Format | Runs `deno fmt` in the background, which formats the files of the project. |

The project commands save all files first and run from the project folder.

**Where they appear.** Run File is available for `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`,
`.cts` and `.tsx` files, in the command palette and in the file, tab and editor menus. The project
commands are available when the project folder contains `deno.json` or `deno.jsonc`, and are in the
folder menu of the file tree. In such a project, JavaScript and TypeScript files also show Run File
and Test buttons on the plugin toolbar. Outside Deno projects the plugin adds no buttons, so the
buttons of the JavaScript & TypeScript plugin stay the only ones there.

**Run Task.** The task name is remembered for the project. Hold ⌥ (Alt on Windows and Linux)
while choosing the command to run another task.

**Type Check and Lint.** Deno prints each problem over several lines, with the location on its own
line. These two commands run Deno through `sh` or `powershell`, which add one line per problem
such as `/home/me/app/main.ts:1:7: error TS2322: Type 'string' is not assignable to type 'number'.`
Winc reads these lines and shows the problems as diagnostics. Type errors are errors, and lint
problems are warnings. The rest of Deno's output is kept, so the failure notification still shows
it.

## Settings

| Setting | Values | Default |
| ------- | ------ | ------- |
| Run File permissions | Prompt, Allow all | Prompt |

- **Prompt** runs the file without permission flags. Deno asks in the terminal the first time the
  program reads files, opens network connections, reads environment variables or starts programs.
- **Allow all** passes `--allow-all`, so the program runs without asking. Use it only for code you
  trust.

The setting applies to Run File only. Deno: Test and Deno: Run Task use the permissions given in
`deno.json` and in the task definitions.

## Problem locations

In the terminal output of Run File, Deno: Test and Deno: Run Task, stack frames such as
`at main (file:///home/me/app/main.ts:3:9)` and test locations such as
`add => ./main_test.ts:3:6` become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the
file at that line.

## Known limits

- Deno tasks cannot be listed in a menu. Use Run Task and type the name.
- Deno: Format rewrites the files on disk. It saves all files first, so unsaved edits are not
  overwritten.
- Run File needs a terminal for the permission prompts. If the terminal module is off, the command
  runs in the background, where Deno cannot ask and denies the access.
- In a remote project the commands run on the remote host, which needs Deno installed.

## 中文

以 Deno 运行 JavaScript 与 TypeScript 文件，并在 Deno 项目中执行 `deno test`、任务、`deno check`、`deno lint`
与 `deno fmt`。Winc 已经为 JavaScript 与 TypeScript 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统           | 用途 |
| ------------ | -------------- | ---- |
| `deno`       | 全部           | 全部命令 |
| `sh`         | macOS 与 Linux | 类型检查与代码检查，将 Deno 的输出转换为编辑器中的诊断 |
| `powershell` | Windows        | 类型检查与代码检查，作用同上 |

在 Windows 上，本插件启动 `deno.exe`。Deno 的安装方式如下：

- **macOS：** 执行 `brew install deno`，或使用 deno.com 提供的安装脚本。
- **Linux：** 使用 deno.com 提供的安装脚本，发行版提供较新版本时也可以使用其软件包。
- **Windows：** 执行 `winget install DenoLand.Deno`，或使用 deno.com 提供的 PowerShell 安装脚本。

各命令按 Deno 2 编写。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Deno：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `deno run <文件>`。设置为「全部允许」时执行 `deno run --allow-all <文件>`。 |
| Deno：测试 | 在终端中执行 `deno test`。 |
| Deno：运行任务 | 询问任务名称，然后在终端中执行 `deno task <任务>`。 |
| Deno：类型检查 | 在后台执行 `deno check .`，并在编辑器中显示错误。 |
| Deno：代码检查 | 在后台执行 `deno lint --compact`，并在编辑器中显示问题。 |
| Deno：格式化 | 在后台执行 `deno fmt`，格式化项目中的文件。 |

项目命令先保存全部文件，再从项目目录运行。

**可用范围。** 「运行文件」适用于 `.js`、`.mjs`、`.cjs`、`.jsx`、`.ts`、`.mts`、`.cts` 与 `.tsx` 文件，位于命令面板
以及文件、标签与编辑区右键菜单中。项目目录中含有 `deno.json` 或 `deno.jsonc` 时项目命令可用，这些命令位于
文件树的目录右键菜单中。在这样的项目中，JavaScript 与 TypeScript 文件的插件栏上还有「运行文件」与「测试」按钮。
在 Deno 项目之外，本插件不添加按钮，这些文件的插件栏只显示 JavaScript 与 TypeScript 插件的按钮。

**运行任务。** 任务名称按项目记住。选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）即可运行其他任务。

**类型检查与代码检查。** Deno 将每个问题分为多行输出，位置单独占一行。这两个命令经 `sh` 或 `powershell` 运行
Deno，为每个问题补充一行，例如
`/home/me/app/main.ts:1:7: error TS2322: Type 'string' is not assignable to type 'number'.`
Winc 读取这些行，将问题显示为诊断。类型错误为错误，代码检查的问题为警告。Deno 的其余输出保持不变，失败通知中
仍可查看。

### 设置

| 设置 | 取值 | 默认值 |
| ---- | ---- | ------ |
| 运行文件的权限 | 询问、全部允许 | 询问 |

- **询问：** 运行文件时不附加权限参数。程序首次读取文件、建立网络连接、读取环境变量或启动其他程序时，Deno 在
  终端中询问。
- **全部允许：** 传入 `--allow-all`，程序运行时不再询问。请只对可信的代码使用此选项。

此设置只作用于「运行文件」。「Deno：测试」与「Deno：运行任务」使用 `deno.json` 与任务定义中给出的权限。

### 问题位置

在「运行文件」「Deno：测试」与「Deno：运行任务」的终端输出中，形如
`at main (file:///home/me/app/main.ts:3:9)` 的调用栈行和形如 `add => ./main_test.ts:3:6` 的测试位置会成为链接。
按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 无法在菜单中列出 Deno 任务，请使用「运行任务」并输入名称。
- 「Deno：格式化」直接改写磁盘上的文件。该命令先保存全部文件，因此未保存的修改不会被覆盖。
- 「运行文件」需要终端才能询问权限。终端模块关闭时命令改为在后台运行，Deno 无法询问，因而拒绝访问。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Deno。
