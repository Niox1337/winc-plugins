# Haskell

Run Haskell files with `runghc`, and build, run and test Cabal and Stack projects. Winc already
chooses a language server and a formatter for Haskell, so this plugin declares neither.

## Requirements

| Program  | Used for                     |
| -------- | ---------------------------- |
| runghc   | Run File, comes with GHC     |
| cabal    | the Cabal commands           |
| stack    | the Stack commands           |

Install only what you use. GHCup installs GHC, cabal and Stack on all three systems:

- **macOS and Linux:** follow the instructions at www.haskell.org/ghcup, then run `ghcup tui` to
  pick the tools. On macOS, `brew install ghc cabal-install haskell-stack` works too.
- **Windows:** run the PowerShell command shown at www.haskell.org/ghcup. Stack also has its own
  installer at haskellstack.org.

## Commands

| Command | What it does |
| ------- | ------------ |
| Haskell: Run File | Saves the current file and runs `runghc <file>` in the terminal, from the file's folder. |
| Haskell: Cabal Build | Saves all files and runs `cabal build` in the background, in the project folder. |
| Haskell: Cabal Run | Saves all files and runs `cabal run` in the terminal, in the project folder. |
| Haskell: Cabal Test | Saves all files and runs `cabal test --test-show-details=direct` in the terminal, in the project folder, so test output appears as it runs. |
| Haskell: Stack Build | Saves all files and runs `stack build` in the background, in the project folder. |
| Haskell: Stack Run | Saves all files and runs `stack run` in the terminal, in the project folder. |
| Haskell: Stack Test | Saves all files and runs `stack test` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.hs` and `.lhs` files. It has a button on the
plugin toolbar, the key binding `ctrl+alt+n` in Haskell documents, and an entry in the file, tab and
editor menus. The Cabal commands need a `.cabal` file or `cabal.project` in the project folder, and
the Stack commands need `stack.yaml`. A Stack project that also has a `.cabal` file shows both.
These commands are in the folder menu of the file tree. In Haskell files of a Cabal project, the
plugin toolbar also shows Cabal Build and Cabal Test. The Stack commands have no toolbar buttons.

**Problems.** Cabal Build and Stack Build show GHC messages such as
`src/Lib.hs:12:5: error: [GHC-88464]` as diagnostics in the files, with errors and warnings told
apart and the GHC error code attached. A new run replaces the previous results. In the terminal
output of the other commands, these messages, runtime errors that name a source position and
`called at` lines of call stacks become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open
the file at that line.

## Known limits

- GHC prints the text of a message on the lines after its position, so a diagnostic shows only the
  first line, for example `error: [GHC-88464]`. The full text is in the notification when the build
  fails, and the GHC code can be looked up at errors.haskell.org.
- Run File uses only the packages known to GHC itself. A file that imports packages from a Cabal or
  Stack project fails with `Could not find module`. Use Cabal Run or Stack Run for such files.
- Cabal Run needs a project with a single executable. With several executables cabal asks for a
  target and the command fails. Stack Run starts the first executable of the project.
- In a Cabal project with several packages, GHC names files relative to each package folder, so
  diagnostics and links only find files of a package in the project folder itself.
- The first build may download packages, and Stack may also download GHC.
- The project folder must contain the `.cabal` file, `cabal.project` or `stack.yaml`. Projects in
  subfolders are not detected.
- In a remote project the commands run on the remote host, which needs the tools installed.

## 中文

使用 `runghc` 运行 Haskell 文件，以及构建、运行和测试 Cabal 与 Stack 项目。Winc 已经为 Haskell 自动选择
语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

| 程序   | 用途                    |
| ------ | ----------------------- |
| runghc | 「运行文件」，随 GHC 提供 |
| cabal  | Cabal 相关命令          |
| stack  | Stack 相关命令          |

只需安装实际使用的程序。GHCup 可以在三种系统上安装 GHC、cabal 与 Stack：

- **macOS 与 Linux：** 按照 www.haskell.org/ghcup 上的说明操作，然后执行 `ghcup tui` 选择所需工具。在 macOS
  上也可以执行 `brew install ghc cabal-install haskell-stack`。
- **Windows：** 执行 www.haskell.org/ghcup 上给出的 PowerShell 命令。Stack 也可以使用 haskellstack.org 提供的
  安装程序。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Haskell：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `runghc <文件>`。 |
| Haskell：Cabal 构建 | 保存全部文件，在后台于项目目录执行 `cabal build`。 |
| Haskell：Cabal 运行 | 保存全部文件，在终端中于项目目录执行 `cabal run`。 |
| Haskell：Cabal 测试 | 保存全部文件，在终端中于项目目录执行 `cabal test --test-show-details=direct`，测试输出随运行实时显示。 |
| Haskell：Stack 构建 | 保存全部文件，在后台于项目目录执行 `stack build`。 |
| Haskell：Stack 运行 | 保存全部文件，在终端中于项目目录执行 `stack run`。 |
| Haskell：Stack 测试 | 保存全部文件，在终端中于项目目录执行 `stack test`。 |

**可用范围。** 「运行文件」适用于 `.hs` 与 `.lhs` 文件，提供插件栏按钮、Haskell 文档中的快捷键
`ctrl+alt+n`，以及文件、标签与编辑区右键菜单中的菜单项。Cabal 相关命令要求项目目录中存在 `.cabal` 文件或
`cabal.project`，Stack 相关命令要求项目目录中存在 `stack.yaml`。同时含有 `.cabal` 文件的 Stack 项目会同时
显示两组命令。这些命令位于文件树的目录右键菜单中。在 Cabal 项目的 Haskell 文件中，插件栏上还有「Cabal 构建」与
「Cabal 测试」按钮。Stack 相关命令没有插件栏按钮。

**问题。** 「Cabal 构建」与「Stack 构建」将形如 `src/Lib.hs:12:5: error: [GHC-88464]` 的 GHC 信息作为诊断
显示在相应文件中，区分错误与警告，并附带 GHC 错误代码，再次运行时替换上一次的结果。在其他命令的终端输出中，
这类信息、注明源代码位置的运行时错误，以及调用栈中的 `called at` 行会成为链接。按住 ⌘（Windows 与 Linux 上
为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- GHC 将信息正文输出在位置之后的各行中，因此诊断只显示第一行，例如 `error: [GHC-88464]`。构建失败时，完整
  内容显示在通知中，GHC 代码可以在 errors.haskell.org 查询。
- 「运行文件」只能使用 GHC 自身已知的软件包。导入了 Cabal 或 Stack 项目中软件包的文件会以
  `Could not find module` 报错，此时请使用「Cabal 运行」或「Stack 运行」。
- 「Cabal 运行」要求项目只含有一个可执行文件。含有多个可执行文件时，cabal 要求指定目标，命令失败。
  「Stack 运行」启动项目中的第一个可执行文件。
- 在含有多个软件包的 Cabal 项目中，GHC 输出的文件名相对于各软件包的目录，因此诊断与链接只能找到位于项目
  目录本身的软件包中的文件。
- 首次构建可能会下载软件包，Stack 还可能会下载 GHC。
- 项目目录中须含有 `.cabal` 文件、`cabal.project` 或 `stack.yaml`。不识别子目录中的项目。
- 在远程项目中，命令在远程主机上运行，远程主机须安装相应工具。
