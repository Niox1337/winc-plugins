# .NET

Run, build, test and watch C#, F# and Visual Basic projects with the `dotnet` command, and run
single C# files and F# scripts. Winc already chooses a language server and a formatter for C# and
F#, so this plugin declares neither.

## Requirements

The plugin starts only `dotnet`. Install the .NET SDK (not only the runtime):

- **macOS:** the installer from dot.net, or `brew install --cask dotnet-sdk`.
- **Linux:** the distribution package, for example `sudo apt install dotnet-sdk-10.0` on Ubuntu or
  `sudo dnf install dotnet-sdk-10.0` on Fedora, or the `dotnet-install.sh` script from dot.net.
- **Windows:** the installer from dot.net, or `winget install Microsoft.DotNet.SDK.10`.

Run C# File needs .NET 10 or later. The other commands work with any supported SDK.

## Commands

| Command | What it does |
| ------- | ------------ |
| .NET: Run C# File | Saves the current file and runs `dotnet run <file>` in the terminal, from the file's folder. |
| .NET: Run F# Script | Saves the current file and runs `dotnet fsi <file>` in the terminal, from the file's folder. |
| .NET: Run | Saves all files and runs `dotnet run --project <project file>` in the terminal, in the project folder. |
| .NET: Watch Run | Saves all files and runs `dotnet watch run --project <project file>` in the terminal, in the project folder. It restarts the app or applies hot reload when files change. |
| .NET: Build | Saves all files and runs `dotnet build` in the background, in the project folder. |
| .NET: Test | Saves all files and runs `dotnet test` in the terminal, in the project folder. |
| .NET: Clean | Runs `dotnet clean` in the background, in the project folder. |
| .NET: Restore | Saves all files and runs `dotnet restore` in the terminal, in the project folder. |

**Where they appear.** Run C# File is available for `.cs` files. It has a button on the plugin
toolbar, the key binding `ctrl+alt+n` in C# documents, and an entry in the file, tab and editor
menus. Run F# Script is available for `.fsx` files, with a plugin toolbar button, `ctrl+alt+n` in
F# documents and the same menus. The project commands need a `.csproj`, `.fsproj`, `.vbproj`,
`.sln` or `.slnx` file in the project folder, and they are in the folder menu of the file tree.
In such a project, source files (`.cs`, `.fs`, `.fsi`, `.vb`, `.razor`) and project and solution
files also show Build and Test buttons on the plugin toolbar.

**Project file.** Run and Watch Run ask for the project file the first time. The default is the
first `.csproj`, `.fsproj` or `.vbproj` file in the project folder, then in `src/*/`, then in the
other subfolders. The choice is remembered for the project. Hold ⌥ (Alt on Windows and Linux) while
choosing the command to change it. This also works when the project folder holds only a solution
file.

**Problems.** Build shows compiler errors and warnings such as
`Program.cs(7,9): error CS0103: The name 'missing' does not exist in the current context` as
diagnostics in the files, for C#, F# and Visual Basic. A new run replaces the previous results. In
the terminal output of the other commands, these messages and stack trace lines such as
`at App.Program.Main() in /src/App/Program.cs:line 12` become links. Hold ⌘ (Ctrl on Windows and
Linux) and click to open the file at that line.

## Known limits

- Run C# File is meant for a standalone `.cs` file outside a project folder. For the files of a
  project, use Run.
- Build, Test, Clean and Restore run in the project folder. When it contains more than one project
  or solution file, `dotnet` stops with error MSB1011. Keep one solution file at the top, or run the
  command in the terminal with the file name.
- Stack trace links need English output. Localized .NET messages use other words.
- Restore and the first build may download NuGet packages.
- In a remote project the commands run on the remote host, which needs the .NET SDK installed.

## 中文

使用 `dotnet` 命令运行、构建、测试与监视 C#、F# 和 Visual Basic 项目，并运行单个 C# 文件与 F# 脚本。Winc
已经为 C# 与 F# 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件只启动 `dotnet`。请安装 .NET SDK，仅安装运行时并不足够：

- **macOS：** 使用 dot.net 提供的安装程序，或执行 `brew install --cask dotnet-sdk`。
- **Linux：** 使用发行版的软件包，例如在 Ubuntu 上执行 `sudo apt install dotnet-sdk-10.0`，在 Fedora 上执行
  `sudo dnf install dotnet-sdk-10.0`，或使用 dot.net 提供的 `dotnet-install.sh` 脚本。
- **Windows：** 使用 dot.net 提供的安装程序，或执行 `winget install Microsoft.DotNet.SDK.10`。

「运行 C# 文件」需要 .NET 10 或更高版本，其他命令适用于任何受支持的 SDK。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| .NET：运行 C# 文件 | 保存当前文件，在终端中从文件所在目录执行 `dotnet run <文件>`。 |
| .NET：运行 F# 脚本 | 保存当前文件，在终端中从文件所在目录执行 `dotnet fsi <文件>`。 |
| .NET：运行 | 保存全部文件，在终端中于项目目录执行 `dotnet run --project <项目文件>`。 |
| .NET：监视运行 | 保存全部文件，在终端中于项目目录执行 `dotnet watch run --project <项目文件>`。文件改变时重新启动程序或进行热重载。 |
| .NET：构建 | 保存全部文件，在后台于项目目录执行 `dotnet build`。 |
| .NET：测试 | 保存全部文件，在终端中于项目目录执行 `dotnet test`。 |
| .NET：清理 | 在后台于项目目录执行 `dotnet clean`。 |
| .NET：还原依赖 | 保存全部文件，在终端中于项目目录执行 `dotnet restore`。 |

**可用范围。** 「运行 C# 文件」适用于 `.cs` 文件，提供插件栏按钮、C# 文档中的快捷键 `ctrl+alt+n`，以及文件、
标签与编辑区右键菜单中的菜单项。「运行 F# 脚本」适用于 `.fsx` 文件，提供插件栏按钮、F# 文档中的快捷键
`ctrl+alt+n` 与相同的菜单项。项目命令要求项目目录中存在 `.csproj`、`.fsproj`、`.vbproj`、`.sln` 或 `.slnx`
文件，并位于文件树的目录右键菜单中。在这样的项目中，源文件（`.cs`、`.fs`、`.fsi`、`.vb`、`.razor`）以及项目与
解决方案文件的插件栏上还有「构建」与「测试」按钮。

**项目文件。** 首次运行「运行」与「监视运行」时询问项目文件。默认值依次在项目目录、`src/*/` 以及其他子目录中
查找，取第一个 `.csproj`、`.fsproj` 或 `.vbproj` 文件。所选的值按项目记住。选择命令时按住 ⌥（Windows 与
Linux 上为 Alt）即可修改。项目目录中只有解决方案文件时同样适用。

**问题。** 「构建」将形如 `Program.cs(7,9): error CS0103: The name 'missing' does not exist in the current context`
的编译器错误与警告作为诊断显示在相应文件中，适用于 C#、F# 与 Visual Basic，再次运行时替换上一次的结果。在
其他命令的终端输出中，这类信息以及形如 `at App.Program.Main() in /src/App/Program.cs:line 12` 的调用栈行会
成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 「运行 C# 文件」适用于项目目录之外的独立 `.cs` 文件。项目中的文件请使用「运行」。
- 「构建」「测试」「清理」与「还原依赖」在项目目录中运行。该目录含有多个项目文件或解决方案文件时，`dotnet`
  以错误 MSB1011 停止。请在顶层只保留一个解决方案文件，或在终端中带上文件名执行命令。
- 调用栈链接要求输出为英文。本地化的 .NET 信息使用其他措辞。
- 「还原依赖」与首次构建可能会下载 NuGet 包。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 .NET SDK。
