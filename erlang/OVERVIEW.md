# Erlang

Run Erlang scripts with `escript`, and compile, test and open a shell in rebar3 projects, with
compiler errors and warnings in the editor. Winc already chooses a language server and a formatter
for Erlang, so this plugin declares neither.

## Requirements

The plugin starts `escript`, which comes with Erlang/OTP, and `rebar3` (`rebar3.cmd` on Windows) for
the rebar3 commands.

| Platform | Install Erlang/OTP and rebar3 |
| -------- | ----------------------------- |
| macOS    | `brew install erlang rebar3` |
| Linux    | Debian and Ubuntu: `sudo apt install erlang rebar3`. Fedora: `sudo dnf install erlang rebar3`. Distribution packages are often older than the current release |
| Windows  | The Erlang/OTP installer from erlang.org, then add its `bin` folder to `PATH`. For rebar3, download the `rebar3` script from rebar3.org into a folder on `PATH` and create `rebar3.cmd` next to it that runs `escript.exe` on that script, as the rebar3 documentation describes |

`escript` and `rebar3` must be on the `PATH` that Winc sees. On macOS, programs installed after Winc
started are found after Winc restarts.

## Commands

| Command                    | Where                    | Shown when                    | What it does |
| -------------------------- | ------------------------ | ----------------------------- | ------------ |
| Erlang: Run File           | Plugin toolbar button, `ctrl+alt+n` key binding, file, tab and editor menus | `.escript` and `.erl` files | Saves the file and runs `escript <file>` in the terminal, from the file's folder, where you can type input |
| Erlang: rebar3 Compile     | Plugin toolbar button in Erlang files, folder menu | Project has `rebar.config`    | `rebar3 compile` in the background. Errors and warnings appear in the editor |
| Erlang: rebar3 Shell       | Folder menu              | Project has `rebar.config`    | `rebar3 shell` in the terminal, an Erlang shell with the project loaded |
| Erlang: rebar3 EUnit       | Plugin toolbar button in Erlang files, folder menu | Project has `rebar.config`    | `rebar3 eunit` in the terminal |
| Erlang: rebar3 Common Test | Folder menu              | Project has `rebar.config`    | `rebar3 ct` in the terminal |

The rebar3 commands run in the project folder and save all files first.

**Run File.** escript compiles the file and calls its `main/1` function with the command line
arguments. The file must define `main/1`. A file with a `-module` attribute must also export it. A
first line such as `#!/usr/bin/env escript` is allowed and ignored.

**Problems.** rebar3 Compile shows compiler messages such as `src/app_srv.erl:12:5: syntax error
before: '}'` and `src/app_srv.erl:30:1: Warning: function helper/1 is unused` as diagnostics. A new
run replaces the previous results. In the terminal output of the other commands, these messages,
stack frames such as `(src/foo.erl, line 5)`, EUnit failure locations and Common Test locations such
as `{file,"test/app_SUITE.erl"},{line,21}` become links. Hold ⌘ (Ctrl on Windows and Linux) and
click to open the file at that line.

## Known limits

- An `.erl` module without `main/1` cannot be run with Run File. Use rebar3 Shell and call it there.
- On Windows the rebar3 commands start `rebar3.cmd`. Installations that provide rebar3 under another
  name, such as `rebar3.exe` or `rebar3.ps1`, are not found.
- Stack frames from OTP modules, such as `(escript.erl, line 750)`, name files that are not in the
  project, so their links do not open.
- The project folder must contain `rebar.config`. Umbrella applications work from their root.
- In a remote project the commands run on the remote host, which needs Erlang/OTP and rebar3
  installed.

## 中文

使用 `escript` 运行 Erlang 脚本，并在 rebar3 项目中编译、测试与打开交互式环境，在编辑器中显示编译错误与警告。
Winc 已经为 Erlang 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件启动 Erlang/OTP 自带的 `escript`，rebar3 命令还会启动 `rebar3`（Windows 上为 `rebar3.cmd`）。

| 系统    | 安装 Erlang/OTP 与 rebar3 |
| ------- | ------------------------- |
| macOS   | 执行 `brew install erlang rebar3` |
| Linux   | Debian 与 Ubuntu：执行 `sudo apt install erlang rebar3`。Fedora：执行 `sudo dnf install erlang rebar3`。发行版的软件包往往低于当前版本 |
| Windows | 使用 erlang.org 提供的 Erlang/OTP 安装程序，并把其 `bin` 目录加入 `PATH`。rebar3 须从 rebar3.org 下载 `rebar3` 脚本，放入 `PATH` 中的目录，并按 rebar3 文档的说明在其旁创建以 `escript.exe` 运行该脚本的 `rebar3.cmd` |

`escript` 与 `rebar3` 须位于 Winc 所见的 `PATH` 中。在 macOS 上，Winc 启动之后安装的程序须重新启动 Winc 才能
找到。

### 命令

| 命令 | 位置 | 显示条件 | 作用 |
| ---- | ---- | -------- | ---- |
| Erlang：运行文件 | 插件栏按钮、快捷键 `ctrl+alt+n`、文件、标签与编辑区菜单 | `.escript` 与 `.erl` 文件 | 保存文件，在终端中从文件所在目录执行 `escript <文件>`，可以在终端中输入 |
| Erlang：rebar3 编译 | Erlang 文件的插件栏按钮、目录菜单 | 项目含有 `rebar.config` | 在后台执行 `rebar3 compile`，错误与警告显示在编辑器中 |
| Erlang：rebar3 交互式环境 | 目录菜单 | 项目含有 `rebar.config` | 在终端中执行 `rebar3 shell`，打开已加载项目的 Erlang 交互式环境 |
| Erlang：rebar3 EUnit 测试 | Erlang 文件的插件栏按钮、目录菜单 | 项目含有 `rebar.config` | 在终端中执行 `rebar3 eunit` |
| Erlang：rebar3 Common Test 测试 | 目录菜单 | 项目含有 `rebar.config` | 在终端中执行 `rebar3 ct` |

rebar3 命令均在项目目录中运行，并先保存全部文件。

**「运行文件」。** escript 编译该文件，并以命令行参数调用其中的 `main/1` 函数。文件须定义 `main/1`，含有
`-module` 属性的文件还须导出该函数。文件第一行可以是 `#!/usr/bin/env escript` 这样的行，escript 会忽略它。

**问题。** 「rebar3 编译」将形如 `src/app_srv.erl:12:5: syntax error before: '}'` 与
`src/app_srv.erl:30:1: Warning: function helper/1 is unused` 的编译器信息作为诊断显示，再次运行时替换上一次的
结果。在其他命令的终端输出中，这类信息、形如 `(src/foo.erl, line 5)` 的调用栈、EUnit 失败位置以及形如
`{file,"test/app_SUITE.erl"},{line,21}` 的 Common Test 位置会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）
点击即可打开文件并跳转到该行。

### 已知限制

- 没有 `main/1` 的 `.erl` 模块无法通过「运行文件」运行，请在「rebar3 交互式环境」中调用。
- 在 Windows 上，rebar3 命令启动的是 `rebar3.cmd`。以其他名称（例如 `rebar3.exe` 或 `rebar3.ps1`）提供
  rebar3 的安装方式无法找到。
- OTP 模块的调用栈（例如 `(escript.erl, line 750)`）中的文件不在项目中，其链接无法打开。
- 项目目录中须含有 `rebar.config`。伞形应用请从其根目录使用。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Erlang/OTP 与 rebar3。
