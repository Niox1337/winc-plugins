# Make

Build, clean and test Makefile projects with `make`. Compiler errors and warnings from GCC and
Clang appear as diagnostics in the editor.

## Requirements

The plugin starts only `make`. GNU Make is expected, and the compilers the Makefile calls must be
installed too.

| Platform | Install make |
| -------- | ------------ |
| macOS    | `xcode-select --install`. This provides GNU Make 3.81 together with Clang. For a newer version, `brew install make` provides `gmake`, which the plugin does not use |
| Linux    | Debian and Ubuntu: `sudo apt install build-essential`. Fedora: `sudo dnf install make gcc` |
| Windows  | `winget install ezwinports.make`, or `pacman -S make` in MSYS2 with its `usr\bin` folder on `PATH`. The program must be named `make.exe`. MinGW's `mingw32-make.exe` is not used |

The programs must be on the `PATH` that Winc sees. On macOS, programs installed after Winc started
are found after Winc restarts.

## Commands

| Command | What it does |
| ------- | ------------ |
| Make: Build | Saves all files and runs `make` in the background, in the project folder. |
| Make: Build Target | Asks for a target, saves all files and runs `make <target>` in the terminal. |
| Make: Clean | Runs `make clean` in the background. |
| Make: Test | Saves all files and runs `make test` in the terminal. |

Build Target and Test run in the terminal because targets such as `run` and test programs may print
output or read input.

**Where they appear.** The commands are available when the project folder contains `GNUmakefile`,
`makefile` or `Makefile`. All four are in the folder menu of the file tree. In such a project,
makefiles show two plugin toolbar buttons: Build Default Target for Build and Build Target. The
plugin has no key binding.

**Target.** Build Target asks for the target the first time and remembers it for the project. Hold
⌥ (Alt on Windows and Linux) while choosing the command to change it. A variable assignment such
as `DEBUG=1` works in place of a target.

**Problems.** Build shows compiler messages such as `src/util.c:3:10: error: message` and make's
own messages such as `Makefile:2: *** missing separator.  Stop.` as diagnostics in the files. A new
run replaces the previous results. Clean shows make's own messages. In the terminal output of Build
Target and Test, the same locations, test failures such as `test.c:12: Failure` and assertion
messages become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the file at that line.

## Parallel builds

make runs one job at a time by default. To build in parallel, set the environment variable
`MAKEFLAGS`, for example `export MAKEFLAGS=-j8` in your shell configuration. Winc loads the shell
configuration before it runs commands on macOS and Linux. On Windows, set it as a user environment
variable.

## Known limits

- Only the Makefile at the top of the project folder is used. A project whose Makefile is in a
  subfolder needs that subfolder opened as the project.
- File paths in the output are read relative to the project folder. Messages printed by a recursive
  make in a subfolder, after `make[1]: Entering directory`, may point at the wrong file when they
  use paths relative to that subfolder.
- Make: Test needs a `test` target in the Makefile. Projects that call it `check` can run it with
  Build Target.
- GNU Make 3.81 on macOS compares file times to the second, so a file saved within a second of the
  last build may be treated as up to date.
- In a remote project the commands run on the remote host, which needs make installed.

## 中文

使用 `make` 构建、清理并测试 Makefile 项目。GCC 与 Clang 输出的编译错误与警告会作为诊断显示在编辑器中。

### 所需程序

本插件只启动 `make`。插件按 GNU Make 设计，Makefile 所调用的编译器同样须安装。

| 系统    | 安装 make |
| ------- | --------- |
| macOS   | 执行 `xcode-select --install`，同时提供 GNU Make 3.81 与 Clang。`brew install make` 提供较新版本，程序名为 `gmake`，本插件不使用该程序 |
| Linux   | Debian 与 Ubuntu：执行 `sudo apt install build-essential`。Fedora：执行 `sudo dnf install make gcc` |
| Windows | 执行 `winget install ezwinports.make`，或在 MSYS2 中执行 `pacman -S make` 并将其 `usr\bin` 目录加入 `PATH`。程序名须为 `make.exe`，不使用 MinGW 的 `mingw32-make.exe` |

这些程序须位于 Winc 所见的 `PATH` 中。在 macOS 上，Winc 启动之后安装的程序须重新启动 Winc 才能找到。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Make：构建 | 保存全部文件，在后台于项目目录执行 `make`。 |
| Make：构建目标 | 询问目标，保存全部文件，在终端中执行 `make <目标>`。 |
| Make：清理 | 在后台执行 `make clean`。 |
| Make：运行测试 | 保存全部文件，在终端中执行 `make test`。 |

`run` 这类目标与测试程序可能会输出内容或读取输入，因此「构建目标」与「运行测试」在终端中运行。

**可用范围。** 项目目录中含有 `GNUmakefile`、`makefile` 或 `Makefile` 时，这些命令可用。四个命令均位于文件树
的目录右键菜单中。在这样的项目中，makefile 的插件栏上显示两个按钮：「构建默认目标」对应「构建」，以及「构建
目标」。本插件不提供快捷键。

**目标。** 「构建目标」在首次运行时询问目标，并按项目记住。选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）
即可修改。也可以填写 `DEBUG=1` 这样的变量赋值代替目标。

**问题。** 「构建」将形如 `src/util.c:3:10: error: message` 的编译器信息与形如
`Makefile:2: *** missing separator.  Stop.` 的 make 自身信息作为诊断显示在相应文件中，再次运行时替换上一次
的结果。「清理」显示 make 自身的信息。在「构建目标」与「运行测试」的终端输出中，上述位置、形如
`test.c:12: Failure` 的测试失败行以及断言信息会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开
文件并跳转到该行。

### 并行构建

make 默认每次只运行一个任务。如需并行构建，请设置环境变量 `MAKEFLAGS`，例如在 shell 配置中加入
`export MAKEFLAGS=-j8`。在 macOS 与 Linux 上，Winc 运行命令前会加载 shell 配置。在 Windows 上，请将其设为
用户环境变量。

### 已知限制

- 只使用项目目录顶层的 Makefile。Makefile 位于子目录中的项目，须将该子目录作为项目打开。
- 输出中的文件路径按相对于项目目录解析。递归调用的 make 在 `make[1]: Entering directory` 之后输出的信息如果
  使用相对于子目录的路径，可能指向错误的文件。
- 「Make：运行测试」要求 Makefile 中有 `test` 目标。目标名为 `check` 的项目可以通过「构建目标」运行。
- macOS 上的 GNU Make 3.81 按秒比较文件时间，因此在上次构建后一秒之内保存的文件可能被视为无须重新构建。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 make。
