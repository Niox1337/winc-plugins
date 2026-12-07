# Go

Run, test, build, vet and format Go code with the `go` command, show problems in the editor, and
insert common Go snippets. Winc already chooses a language server and a formatter for Go, so this
plugin declares neither.

## Requirements

The plugin starts `go`, and `sh` (macOS and Linux) or `powershell` (Windows) for the commands that
find a test or split arguments. Install the Go toolchain:

- **macOS:** `brew install go`, or the installer from go.dev/dl.
- **Linux:** the archive from go.dev/dl, or the distribution package, for example
  `sudo apt install golang-go`. Distribution packages are often older than the current release.
- **Windows:** the installer from go.dev/dl, or `winget install GoLang.Go`.

## Commands

| Command | What it does |
| ------- | ------------ |
| Go: Run File | Saves the current file and runs `go run <file>` in the terminal, from the file's folder. |
| Go: Run Package | Saves all files and runs `go run .` in the terminal, in the current file's folder. |
| Go: Run Package with Arguments | Like Run Package, and passes the program arguments you enter. |
| Go: Run Tests | Saves all files and runs `go test ./...` in the terminal, in the project folder. |
| Go: Test Current Package | Saves all files and runs `go test .` in the terminal, in the current file's folder. |
| Go: Test Function at Cursor | Finds the nearest `Test`, `Benchmark`, `Example` or `Fuzz` function at or above the cursor and runs `go test -run '^Name$' .` in the file's folder. Benchmarks run with `-bench '^Name$' -run '^$'`. |
| Go: Run Tests Matching Pattern | Asks for a pattern and runs `go test -run <pattern> ./...` in the project folder. |
| Go: Build | Saves all files and runs `go build ./...` in the background, in the project folder. |
| Go: Vet | Saves all files and runs `go vet ./...` in the background, in the project folder. |
| Go: Format All Files | Saves all files and runs `go fmt ./...` in the background, in the project folder. |
| Go: Generate | Saves all files and runs `go generate ./...` in the terminal, in the project folder. |
| Go: Mod Tidy | Saves all files and runs `go mod tidy` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.go` files. It has a toolbar button, the key binding
`ctrl+alt+n` in Go documents, and an entry in the file, tab and editor menus. The other commands
need `go.mod` in the project folder. Test Current Package and Go Vet also have toolbar buttons in Go
documents. Run Package, Run Package with Arguments and Test Current Package are in the file, tab
and editor menus, and Test Function at Cursor is in the editor menu. Run Tests, Run Tests Matching
Pattern, Build, Vet, Format All Files, Generate and Mod Tidy are in the folder menu of the file tree.

**Problems.** Build and Vet show compiler and vet messages such as
`sub/util.go:4:6: declared and not used: x`, also when vet prefixes them with `vet:`, as diagnostics
in the files. A new run replaces the previous results. In the terminal output of the other commands,
these messages, panic stack frames, and test failures in Test Current Package and Test Function at
Cursor become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the file at that line.

**Arguments.** Program arguments are split at spaces, and quotes are not interpreted. Inputs can be
remembered per project: tick "Remember these values for this project", and hold ⌥ (Alt on Windows
and Linux) when choosing the command to change them.

## Snippets

40 snippets. Type the prefix and pick the snippet from the completion list, or use Insert Snippet
in the command palette.

| Group | Prefixes |
| ----- | -------- |
| Program | `pkgm`, `main`, `mainrun`, `fn`, `meth`, `new` |
| Types | `st`, `iface`, `stringer`, `iota`, `jf`, `json` |
| Errors | `iferr`, `iferrw`, `iferrf`, `ife`, `errvar`, `eis`, `eas` |
| Control flow | `forr`, `fori`, `forn`, `sw`, `tsw`, `deff`, `recover` |
| Concurrency | `sel`, `ch`, `gof`, `wg`, `ctxt` |
| Web and files | `hf`, `server`, `readfile` |
| Output | `pf`, `pd` |
| Tests | `test`, `tdt`, `bench`, `example` |

## Known limits

- Run File compiles only the current file. A file that uses functions from other files of its
  package fails with `undefined`. Use Run Package for such files.
- Test failures printed by Run Tests and Run Tests Matching Pattern name files relative to their
  package, so the plugin does not turn them into links. Test Current Package and Test Function at
  Cursor run in the package folder and link them.
- Test Function at Cursor looks for top level functions only. Subtests started with `t.Run` run as
  part of their parent test.
- Mod Tidy and Generate may download modules or run programs named in `//go:generate` comments.
- The project folder must contain `go.mod`. Modules in subfolders and `go.work` workspaces are not
  detected.
- In a remote project the commands run on the remote host, which needs Go installed.

## 中文

使用 `go` 命令运行、测试、构建、检查与格式化 Go 代码，在编辑器中显示问题，并提供常用的 Go 代码片段。Winc
已经为 Go 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件启动 `go`，查找测试或拆分参数的命令在 macOS 与 Linux 上启动 `sh`，在 Windows 上启动 `powershell`。
Go 工具链的安装方式如下：

- **macOS：** 执行 `brew install go`，或使用 go.dev/dl 提供的安装程序。
- **Linux：** 使用 go.dev/dl 提供的压缩包，或使用发行版的软件包，例如执行 `sudo apt install golang-go`。
  发行版的软件包往往低于当前版本。
- **Windows：** 使用 go.dev/dl 提供的安装程序，或执行 `winget install GoLang.Go`。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Go：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `go run <文件>`。 |
| Go：运行包 | 保存全部文件，在终端中于当前文件所在目录执行 `go run .`。 |
| Go：带参数运行包 | 与「运行包」相同，并把填写的参数传给程序。 |
| Go：运行测试 | 保存全部文件，在终端中于项目目录执行 `go test ./...`。 |
| Go：测试当前包 | 保存全部文件，在终端中于当前文件所在目录执行 `go test .`。 |
| Go：测试光标处的函数 | 查找光标所在行及其上方最近的 `Test`、`Benchmark`、`Example` 或 `Fuzz` 函数，在文件所在目录执行 `go test -run '^名称$' .`。基准测试以 `-bench '^名称$' -run '^$'` 运行。 |
| Go：运行匹配模式的测试 | 询问模式，在项目目录执行 `go test -run <模式> ./...`。 |
| Go：构建 | 保存全部文件，在后台于项目目录执行 `go build ./...`。 |
| Go：静态检查 | 保存全部文件，在后台于项目目录执行 `go vet ./...`。 |
| Go：格式化全部文件 | 保存全部文件，在后台于项目目录执行 `go fmt ./...`。 |
| Go：生成代码 | 保存全部文件，在终端中于项目目录执行 `go generate ./...`。 |
| Go：整理模块依赖 | 保存全部文件，在终端中于项目目录执行 `go mod tidy`。 |

**可用范围。** 「运行文件」适用于 `.go` 文件，提供插件栏按钮、Go 文档中的快捷键 `ctrl+alt+n`，以及文件、
标签与编辑区右键菜单中的菜单项。其他命令要求项目目录中存在 `go.mod`。「测试当前包」与「Go 静态检查」同样在
Go 文档的插件栏中提供按钮。「运行包」「带参数运行包」与「测试当前包」位于文件、标签与编辑区菜单中，「测试光标处的
函数」位于编辑区菜单中。「运行测试」「运行匹配模式的测试」「构建」「静态检查」「格式化全部文件」「生成代码」与
「整理模块依赖」位于文件树的目录右键菜单中。

**问题。** 「构建」与「静态检查」将形如 `sub/util.go:4:6: declared and not used: x` 的编译器与 vet 信息（包括
vet 以 `vet:` 开头输出的信息）作为诊断显示在对应文件中，再次运行时替换上一次的结果。在其他命令的终端输出中，
这类信息、panic 栈帧，以及「测试当前包」与「测试光标处的函数」中的测试失败会成为链接，按住 ⌘（Windows 与
Linux 上为 Ctrl）点击即可打开文件的对应行。

**参数。** 程序参数按空格拆分，不解析引号。输入的值可以按项目记住：勾选「为此项目记住这些值」，之后按住 ⌥
（Windows 与 Linux 上为 Alt）选择命令即可修改。

### 代码片段

提供 40 个代码片段。输入前缀后从补全列表中选择，或在命令面板中使用「插入代码片段」。前缀见上文英文部分的表格。

### 已知限制

- 「运行文件」只编译当前文件。使用同一包中其他文件里的函数时会报 `undefined`，此时请使用「运行包」。
- 「运行测试」与「运行匹配模式的测试」输出的测试失败使用相对于各自包的文件名，因此不会成为链接。「测试当前包」
  与「测试光标处的函数」在包目录中运行，能够生成链接。
- 「测试光标处的函数」只查找顶层函数。以 `t.Run` 启动的子测试随其所属的测试一同运行。
- 「整理模块依赖」与「生成代码」可能下载模块，或运行 `//go:generate` 注释中指定的程序。
- 项目目录中须含有 `go.mod`。不识别子目录中的模块和 `go.work` 工作区。
- 在远程项目中，命令在远程主机上运行，远程主机上须安装 Go。
