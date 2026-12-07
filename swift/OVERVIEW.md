# Swift

Run single Swift files, and build, run and test Swift packages with the `swift` command. Winc
already chooses a language server and a formatter for Swift, so this plugin declares neither.

## Requirements

The plugin starts only `swift`. Install a Swift toolchain:

- **macOS:** Xcode, or the Command Line Tools (`xcode-select --install`). XCTest needs the full
  Xcode. Swift Testing works with both.
- **Linux:** the toolchain from swift.org/install, for example with `swiftly`. Follow the
  instructions there for your distribution.
- **Windows:** the toolchain from swift.org/install, or `winget install Swift.Toolchain`. It needs
  the Visual Studio C++ build tools listed on that page.

## Commands

| Command | What it does |
| ------- | ------------ |
| Swift: Run File | Saves the current file and runs `swift <file>` in the terminal, from the file's folder. |
| Swift: Build | Saves all files and runs `swift build` in the background, in the project folder. |
| Swift: Run Package | Saves all files and runs `swift run` in the terminal, in the project folder. |
| Swift: Run Tests | Saves all files and runs `swift test` in the terminal, in the project folder. |
| Swift: Resolve Dependencies | Saves all files and runs `swift package resolve` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.swift` files. It has a plugin toolbar button,
the key binding `ctrl+alt+n` in Swift documents, and an entry in the file, tab and editor menus. The
other commands need `Package.swift` in the project folder, and they are in the folder menu of the
file tree. Build and Run Tests also have plugin toolbar buttons in Swift documents.

**Problems.** Build shows compiler errors and warnings such as
`Sources/App/Math.swift:4:12: error: cannot find 'missing' in scope` as diagnostics in the files. A
new run replaces the previous results. In the terminal output of the other commands, these
messages and XCTest failures such as `Tests/AppTests/AppTests.swift:6: error: ...` become links.
Hold ⌘ (Ctrl on Windows and Linux) and click to open the file at that line.

## Known limits

- Run File runs the file as a script. It cannot import other files or targets of a package. Use Run
  Package for package code.
- Run Package needs a single executable product. With several, run `swift run <name>` in the
  terminal.
- Swift Testing reports failures with the file name only, for example `AppTests.swift:9:5`, so the
  plugin does not turn them into links.
- Build and Run Package may download dependencies the first time.
- The project folder must contain `Package.swift`. Packages in subfolders and Xcode projects are not
  detected.
- In a remote project the commands run on the remote host, which needs Swift installed.

## 中文

使用 `swift` 命令运行单个 Swift 文件，并构建、运行与测试 Swift 包。Winc 已经为 Swift 自动选择语言服务器
与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件只启动 `swift`。Swift 工具链的安装方式如下：

- **macOS：** 安装 Xcode，或执行 `xcode-select --install` 安装命令行工具。XCTest 需要完整的 Xcode，
  Swift Testing 在两者中均可使用。
- **Linux：** 使用 swift.org/install 提供的工具链，例如通过 `swiftly` 安装，具体步骤请按该页面中对应发行版的
  说明操作。
- **Windows：** 使用 swift.org/install 提供的工具链，或执行 `winget install Swift.Toolchain`。工具链需要该页面
  列出的 Visual Studio C++ 生成工具。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Swift：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `swift <文件>`。 |
| Swift：构建 | 保存全部文件，在后台于项目目录执行 `swift build`。 |
| Swift：运行包 | 保存全部文件，在终端中于项目目录执行 `swift run`。 |
| Swift：运行测试 | 保存全部文件，在终端中于项目目录执行 `swift test`。 |
| Swift：解析依赖 | 保存全部文件，在终端中于项目目录执行 `swift package resolve`。 |

**可用范围。** 「运行文件」适用于 `.swift` 文件，提供插件栏按钮、Swift 文档中的快捷键 `ctrl+alt+n`，以及
文件、标签与编辑区右键菜单中的菜单项。其他命令要求项目目录中存在 `Package.swift`，并位于文件树的目录右键
菜单中。「构建」与「运行测试」在 Swift 文档中还提供插件栏按钮。

**问题。** 「构建」将形如 `Sources/App/Math.swift:4:12: error: cannot find 'missing' in scope` 的编译器错误与
警告作为诊断显示在相应文件中，再次运行时替换上一次的结果。在其他命令的终端输出中，这类信息以及形如
`Tests/AppTests/AppTests.swift:6: error: ...` 的 XCTest 失败行会成为链接。按住 ⌘（Windows 与 Linux 上为
Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 「运行文件」以脚本方式运行文件，无法导入包中的其他文件或目标。包中的代码请使用「运行包」。
- 「运行包」要求包中只有一个可执行产品。有多个可执行产品时，请在终端中执行 `swift run <名称>`。
- Swift Testing 报告失败时只给出文件名，例如 `AppTests.swift:9:5`，因此本插件不将其转为链接。
- 首次执行「构建」与「运行包」时可能会下载依赖。
- 项目目录中须含有 `Package.swift`。不识别子目录中的包与 Xcode 项目。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Swift。
