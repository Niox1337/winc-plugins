# Elixir

Run Elixir scripts, and compile, test and run Mix projects, including the Phoenix server. Winc
already chooses a language server and a formatter for Elixir, so this plugin declares neither.

## Requirements

The plugin starts `elixir` and `mix`, which come with Elixir. Elixir needs Erlang/OTP, which the
installers below bring along.

- **macOS:** `brew install elixir`.
- **Linux:** the distribution package, for example `sudo apt install elixir`, which is often older
  than the current release, or a version manager such as asdf. See elixir-lang.org/install.html.
- **Windows:** the installer linked from elixir-lang.org/install.html. It adds Elixir's `bin`
  folder to `PATH`, and the plugin starts `elixir.bat` and `mix.bat` from there.

Mix Compile runs through `sh` and `awk` on macOS and Linux and through `powershell` on Windows,
which are part of the system.

## Commands

| Command | What it does |
| ------- | ------------ |
| Elixir: Run File | Saves the current file and runs `elixir <file>` in the terminal, from the file's folder. |
| Elixir: Mix Compile | Saves all files and runs `mix compile` in the background, in the project folder. |
| Elixir: Mix Test | Saves all files and runs `mix test` in the terminal, in the project folder. |
| Elixir: Mix Run | Saves all files and runs `mix run --no-halt` in the terminal, in the project folder, so the application keeps running until you press Ctrl+C twice. With the setting below turned off, it runs `mix run`, which stops once the application has started. |
| Elixir: Get Dependencies | Saves all files and runs `mix deps.get` in the terminal, in the project folder. |
| Elixir: Start Phoenix Server | Saves all files and runs `mix phx.server` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.exs` and `.ex` files. It has a button on the
plugin toolbar, the key binding `ctrl+alt+n` in Elixir documents, and an entry in the file, tab and
editor menus. The Mix commands need `mix.exs` in the project folder. Start Phoenix Server needs a
Phoenix endpoint, `lib/<app>_web/endpoint.ex`, or `apps/<app>_web/lib/<app>_web/endpoint.ex` in an
umbrella project. These commands are in the folder menu of the file tree. In Elixir files of a Mix
project, the plugin toolbar also shows Mix Compile and Mix Test.

**Problems.** Mix Compile shows compiler errors and warnings as diagnostics in the files, with the
message and the position. Elixir prints the message and the position on different lines, so the
command joins them into lines such as `lib/foo.ex:4:5: error: undefined variable "x"`, which appear
after the original lines in its output. A new run replaces the previous results. In the terminal
output of the other commands, error positions, stack trace lines and the locations of failed tests
become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the file at that line.

## Settings

| Setting | Default | Effect |
| ------- | ------- | ------ |
| Keep the application running | On | Mix Run passes `--no-halt`. Turn it off for applications that finish on their own. |

## Known limits

- Run File runs the file on its own, outside the Mix project. For scripts that need the project's
  modules, run `mix run <file>` in a terminal.
- Diagnostics need the message formats of Elixir 1.14 or later.
- In an umbrella project, Mix may print file names relative to each application folder, so those
  diagnostics and links do not find their files.
- Stack trace lines of Elixir itself, such as `(elixir 1.17.0) lib/code.ex:1491`, also look like
  links, but the files are not in the project.
- Get Dependencies downloads packages from Hex, and the first time it may ask in the terminal to
  install Hex.
- The project folder must contain `mix.exs`. Projects in subfolders are not detected.
- In a remote project the commands run on the remote host, which needs Elixir installed.

## 中文

运行 Elixir 脚本，以及编译、测试和运行 Mix 项目，包括启动 Phoenix 服务器。Winc 已经为 Elixir 自动选择语言
服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件启动随 Elixir 提供的 `elixir` 与 `mix`。Elixir 需要 Erlang/OTP，下列安装方式会一并安装。

- **macOS：** 执行 `brew install elixir`。
- **Linux：** 使用发行版的软件包，例如执行 `sudo apt install elixir`，其版本往往低于当前版本，或使用 asdf 等
  版本管理工具。详见 elixir-lang.org/install.html。
- **Windows：** 使用 elixir-lang.org/install.html 提供的安装程序。安装程序将 Elixir 的 `bin` 目录加入 `PATH`，
  本插件从该目录启动 `elixir.bat` 与 `mix.bat`。

「Mix 编译」在 macOS 与 Linux 上通过 `sh` 与 `awk` 运行，在 Windows 上通过 `powershell` 运行，这些程序均为系统自带。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Elixir：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `elixir <文件>`。 |
| Elixir：Mix 编译 | 保存全部文件，在后台于项目目录执行 `mix compile`。 |
| Elixir：Mix 测试 | 保存全部文件，在终端中于项目目录执行 `mix test`。 |
| Elixir：Mix 运行 | 保存全部文件，在终端中于项目目录执行 `mix run --no-halt`，应用将持续运行，直至连按两次 Ctrl+C。关闭下文的设置后改为执行 `mix run`，应用启动完成后即停止。 |
| Elixir：获取依赖 | 保存全部文件，在终端中于项目目录执行 `mix deps.get`。 |
| Elixir：启动 Phoenix 服务器 | 保存全部文件，在终端中于项目目录执行 `mix phx.server`。 |

**可用范围。** 「运行文件」适用于 `.exs` 与 `.ex` 文件，提供插件栏按钮、Elixir 文档中的快捷键
`ctrl+alt+n`，以及文件、标签与编辑区右键菜单中的菜单项。Mix 相关命令要求项目目录中存在 `mix.exs`。「启动
Phoenix 服务器」要求存在 Phoenix 端点 `lib/<应用>_web/endpoint.ex`，伞形项目中为
`apps/<应用>_web/lib/<应用>_web/endpoint.ex`。这些命令位于文件树的目录右键菜单中。在 Mix 项目的 Elixir 文件中，
插件栏上还有「Mix 编译」与「Mix 测试」按钮。

**问题。** 「Mix 编译」将编译器的错误与警告连同说明和位置作为诊断显示在相应文件中。Elixir 将说明与位置输出在
不同的行中，因此该命令将两者合并为形如 `lib/foo.ex:4:5: error: undefined variable "x"` 的行，附在输出中原有的
行之后。再次运行时替换上一次的结果。在其他命令的终端输出中，错误位置、调用栈行以及失败测试的位置会成为链接。
按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 设置

| 设置 | 默认值 | 作用 |
| ---- | ------ | ---- |
| 保持应用运行 | 开启 | 「Mix 运行」传入 `--no-halt`。对于会自行结束的应用，请关闭此项。 |

### 已知限制

- 「运行文件」在 Mix 项目之外单独运行该文件。需要使用项目中模块的脚本，请在终端中执行 `mix run <文件>`。
- 诊断依赖 Elixir 1.14 及以上版本的信息格式。
- 在伞形项目中，Mix 输出的文件名可能相对于各应用的目录，此时诊断与链接无法找到对应文件。
- Elixir 自身的调用栈行，例如 `(elixir 1.17.0) lib/code.ex:1491`，也会显示为链接，但这些文件不在项目中。
- 「获取依赖」从 Hex 下载软件包，首次运行时可能会在终端中询问是否安装 Hex。
- 项目目录中须含有 `mix.exs`。不识别子目录中的项目。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Elixir。
