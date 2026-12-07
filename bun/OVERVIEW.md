# Bun

Run JavaScript and TypeScript files with Bun, and run `bun test`, `bun install` and package
scripts in Bun projects. Winc already chooses a language server and a formatter for JavaScript and
TypeScript, so this plugin declares neither.

## Requirements

The plugin starts one program, `bun`. On Windows it starts `bun.exe`, which the official installer
provides. A Bun installed with `npm install --global bun` is started through a `bun.cmd` shim,
which this plugin does not use.

Install Bun:

- **macOS:** `brew install oven-sh/bun/bun`, or the install script from bun.sh.
- **Linux:** the install script from bun.sh.
- **Windows:** `winget install Oven-sh.Bun`, or the PowerShell install script from bun.sh.

## Commands

| Command | What it does |
| ------- | ------------ |
| Bun: Run File | Saves the current file and runs `bun run <file>` in the terminal, from the file's folder. |
| Bun: Test | Runs `bun test`, Bun's own test runner. |
| Bun: Install | Runs `bun install`. |
| Bun: Run Script | Asks for a script name and runs `bun run <script>`. |

The project commands save all files first and run in the terminal from the project folder.

**Where they appear.** Run File is available for `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`,
`.cts` and `.tsx` files, in the command palette and in the file, tab and editor menus. The project
commands are available when the project folder contains `bun.lock` or `bun.lockb`, and are in the
folder menu of the file tree. In such a project, JavaScript and TypeScript files also show Run File
and Test buttons on the plugin toolbar. Outside Bun projects the plugin adds no buttons, so the
buttons of the JavaScript & TypeScript plugin stay the only ones there. In a new project, run
`bun install` or `bun add <package>` once in the terminal. Bun writes `bun.lock` as soon as the
project has a dependency.

**Run Script.** The script name is remembered for the project. Hold ⌥ (Alt on Windows and Linux)
while choosing the command to run another script.

**Bun: Test and the JavaScript plugin.** Bun: Test runs `bun test`, which finds and runs the test
files itself. The JavaScript & TypeScript plugin also picks Bun in projects with `bun.lock`, but its
Test command runs `bun run test`, the `test` script in `package.json`.

## Problem locations

In the terminal output of all commands, stack frames such as
`at main (/home/me/app/index.ts:3:9)` become links. Hold ⌘ (Ctrl on Windows and Linux) and click
to open the file at that line.

## Known limits

- Package scripts cannot be listed in a menu. Use Run Script and type the name.
- In a remote project the commands run on the remote host, which needs Bun installed.

## 中文

以 Bun 运行 JavaScript 与 TypeScript 文件，并在 Bun 项目中执行 `bun test`、`bun install` 与项目脚本。Winc 已经为
JavaScript 与 TypeScript 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件只启动 `bun` 一个程序。在 Windows 上启动的是官方安装程序提供的 `bun.exe`。以
`npm install --global bun` 安装的 Bun 通过 `bun.cmd` 启动脚本运行，本插件不使用该脚本。

Bun 的安装方式如下：

- **macOS：** 执行 `brew install oven-sh/bun/bun`，或使用 bun.sh 提供的安装脚本。
- **Linux：** 使用 bun.sh 提供的安装脚本。
- **Windows：** 执行 `winget install Oven-sh.Bun`，或使用 bun.sh 提供的 PowerShell 安装脚本。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Bun：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `bun run <文件>`。 |
| Bun：测试 | 执行 `bun test`，即 Bun 自带的测试运行器。 |
| Bun：安装依赖 | 执行 `bun install`。 |
| Bun：运行脚本 | 询问脚本名称，然后执行 `bun run <脚本>`。 |

项目命令先保存全部文件，再在终端中从项目目录运行。

**可用范围。** 「运行文件」适用于 `.js`、`.mjs`、`.cjs`、`.jsx`、`.ts`、`.mts`、`.cts` 与 `.tsx` 文件，位于命令面板
以及文件、标签与编辑区右键菜单中。项目目录中含有 `bun.lock` 或 `bun.lockb` 时项目命令可用，这些命令位于
文件树的目录右键菜单中。在这样的项目中，JavaScript 与 TypeScript 文件的插件栏上还有「运行文件」与「测试」按钮。
在 Bun 项目之外，本插件不添加按钮，这些文件的插件栏只显示 JavaScript 与 TypeScript 插件的按钮。新建的项目请先在终端中执行一次 `bun install` 或 `bun add <包>`。项目有了依赖之后，Bun 即写入 `bun.lock`。

**运行脚本。** 脚本名称按项目记住。选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）即可运行其他脚本。

**「Bun：测试」与 JavaScript 插件。** 「Bun：测试」执行 `bun test`，由 Bun 自行查找并运行测试文件。JavaScript 与
TypeScript 插件在含有 `bun.lock` 的项目中同样选用 Bun，但其测试命令执行的是 `bun run test`，即 `package.json`
中的 `test` 脚本。

### 问题位置

在全部命令的终端输出中，形如 `at main (/home/me/app/index.ts:3:9)` 的调用栈行会成为链接。按住 ⌘（Windows 与
Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 无法在菜单中列出项目脚本，请使用「运行脚本」并输入名称。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Bun。
