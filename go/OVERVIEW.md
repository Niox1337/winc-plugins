# Go

Run, test, build and vet Go code with the `go` command. Winc already chooses a language server and
a formatter for Go, so this plugin declares neither.

## Requirements

The plugin starts only `go`. Install the Go toolchain:

- **macOS:** `brew install go`, or the installer from go.dev/dl.
- **Linux:** the archive from go.dev/dl, or the distribution package, for example
  `sudo apt install golang-go`. Distribution packages are often older than the current release.
- **Windows:** the installer from go.dev/dl, or `winget install GoLang.Go`.

## Commands

| Command | What it does |
| ------- | ------------ |
| Go: Run File | Saves the current file and runs `go run <file>` in the terminal, from the file's folder. |
| Go: Run Package | Saves all files and runs `go run .` in the terminal, in the current file's folder. |
| Go: Run Tests | Saves all files and runs `go test ./...` in the terminal, in the project folder. |
| Go: Test Current Package | Saves all files and runs `go test .` in the terminal, in the current file's folder. |
| Go: Build | Saves all files and runs `go build ./...` in the background, in the project folder. |
| Go: Vet | Saves all files and runs `go vet ./...` in the background, in the project folder. |
| Go: Mod Tidy | Saves all files and runs `go mod tidy` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.go` files. It has the tab bar button, the
shortcut `ctrl+alt+n` in Go documents, and an entry in the file, tab and editor menus. The other
commands need `go.mod` in the project folder. Run Package and Test Current Package also need a
`.go` file to be the current file. Run Tests, Build, Vet and Mod Tidy are in the folder menu of the
file tree.

**Problems.** Build and Vet show compiler and vet messages such as
`sub/util.go:4:6: declared and not used: x` as diagnostics in the files. A new run replaces the
previous results. In the terminal output of the other commands, these messages, panic stack frames
and test failures in Test Current Package become links. Hold ⌘ (Ctrl on Windows and Linux) and
click to open the file at that line.

## Known limits

- Run File compiles only the current file. A file that uses functions from other files of its
  package fails with `undefined`. Use Run Package for such files.
- Test failures printed by Run Tests name files relative to their package, so the plugin does not
  turn them into links. Test Current Package runs in the package folder and links them.
- Mod Tidy may download modules.
- The project folder must contain `go.mod`. Modules in subfolders and `go.work` workspaces are not
  detected.
- In a remote project the commands run on the remote host, which needs Go installed.

## 中文

使用 `go` 命令运行、测试、构建与检查 Go 代码。Winc 已经为 Go 自动选择语言服务器与格式化工具，因此本插件
不声明这两项。

### 所需程序

本插件只启动 `go`。Go 工具链的安装方式如下：

- **macOS：** 执行 `brew install go`，或使用 go.dev/dl 提供的安装程序。
- **Linux：** 使用 go.dev/dl 提供的压缩包，或使用发行版的软件包，例如执行 `sudo apt install golang-go`。
  发行版的软件包往往低于当前版本。
- **Windows：** 使用 go.dev/dl 提供的安装程序，或执行 `winget install GoLang.Go`。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Go：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `go run <文件>`。 |
| Go：运行包 | 保存全部文件，在终端中于当前文件所在目录执行 `go run .`。 |
| Go：运行测试 | 保存全部文件，在终端中于项目目录执行 `go test ./...`。 |
| Go：测试当前包 | 保存全部文件，在终端中于当前文件所在目录执行 `go test .`。 |
| Go：构建 | 保存全部文件，在后台于项目目录执行 `go build ./...`。 |
| Go：静态检查 | 保存全部文件，在后台于项目目录执行 `go vet ./...`。 |
| Go：整理模块依赖 | 保存全部文件，在终端中于项目目录执行 `go mod tidy`。 |

**可用范围。** 「运行文件」适用于 `.go` 文件，提供标签栏按钮、Go 文档中的快捷键 `ctrl+alt+n`，以及文件、
标签与编辑区右键菜单中的菜单项。其他命令要求项目目录中存在 `go.mod`。「运行包」与「测试当前包」还要求当前
文件为 `.go` 文件。「运行测试」「构建」「静态检查」与「整理模块依赖」位于文件树的目录右键菜单中。

**问题。** 「构建」与「静态检查」将形如 `sub/util.go:4:6: declared and not used: x` 的编译器与 vet 信息作为
诊断显示在相应文件中，再次运行时替换上一次的结果。在其他命令的终端输出中，这类信息、panic 调用栈以及「测试
当前包」中的测试失败行会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 「运行文件」只编译当前文件。使用了同一包中其他文件的函数的文件会以 `undefined` 报错，此时请使用「运行包」。
- 「运行测试」输出的测试失败行中的文件名相对于各自的包，因此本插件不将其转为链接。「测试当前包」在包所在
  目录运行，会将其转为链接。
- 「整理模块依赖」可能会下载模块。
- 项目目录中须含有 `go.mod`。不识别子目录中的模块与 `go.work` 工作区。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Go。
