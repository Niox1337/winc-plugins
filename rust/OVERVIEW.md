# Rust

Run, build, test and lint Cargo projects, run single Rust files with `rustc`, and show compiler
errors and warnings in the editor.

## Requirements

The plugin starts `cargo` and `rustc`, and `sh` (macOS and Linux) or `powershell` (Windows) for
the commands that take several steps. Install Rust with [rustup](https://rustup.rs):

| Platform      | Install Rust                                                                        |
| ------------- | ----------------------------------------------------------------------------------- |
| macOS, Linux  | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh`, or `brew install rustup` and then `rustup-init` on macOS |
| Windows       | `winget install Rustlang.Rustup`. The MSVC toolchain also needs the Visual Studio Build Tools, which rustup offers to install |

Cargo Clippy needs the Clippy component: `rustup component add clippy`. It is included in the
default rustup profile.

`cargo` and `rustc` must be on the `PATH` that Winc sees, usually `~/.cargo/bin`. On macOS,
programs installed after Winc started are found after Winc restarts.

## Commands

| Command                    | Where                    | Shown when                      | What it does |
| -------------------------- | ------------------------ | ------------------------------- | ------------ |
| Run File                   | Tab bar button, `ctrl+alt+n`, file, tab and editor menus | `.rs` files | Saves the file, compiles it with `rustc --edition <edition>` into the system temporary folder (`$TMPDIR/winc-rust/<name>` or `%TEMP%\winc-rust\<name>.exe`) and runs it in the terminal. The program runs in the folder of the file |
| Run Current Example or Bin | File, tab and editor menus | `.rs` files in a project with `Cargo.toml` | Finds the nearest `Cargo.toml` above the file. For `examples/<name>.rs` or `examples/<name>/main.rs` it runs `cargo run --example <name>`, for `src/bin/<name>.rs` or `src/bin/<name>/main.rs` it runs `cargo run --bin <name>`, in the terminal from the package folder. Other files report that they are not an example or a binary |
| Cargo Run                  | Folder menu              | Project has `Cargo.toml`        | `cargo run` in the terminal |
| Cargo Build                | Folder menu              | Project has `Cargo.toml`        | `cargo build` in the background. Errors and warnings appear in the editor |
| Cargo Test                 | Folder menu              | Project has `Cargo.toml`        | `cargo test` in the terminal |
| Cargo Check                | Folder menu              | Project has `Cargo.toml`        | `cargo check` in the background, with errors and warnings in the editor |
| Cargo Clippy               | Folder menu              | Project has `Cargo.toml`        | `cargo clippy` in the background, with lints in the editor |
| Cargo Doc                  | Folder menu              | Project has `Cargo.toml`        | `cargo doc --open` in the background, then opens the documentation in the browser |

All Cargo commands run in the project folder and save all files first. Build, Check and Clippy pass
`--message-format=short` so that each problem is one `file:line:column` line.

## Settings

| Setting                  | Values                         | Default   |
| ------------------------ | ------------------------------ | --------- |
| Edition for single files | Rust 2015, 2018, 2021, 2024    | Rust 2024 |

The edition applies only to Run File. Cargo projects use the edition in `Cargo.toml`. Rust 2024
needs Rust 1.85 or later.

## Known limits

- Run File compiles one file with `rustc` and links no crates. Inside a Cargo project it does not
  use Cargo, so code that uses dependencies from `Cargo.toml` needs Cargo Run or Run Current Example
  or Bin.
- Cargo Run fails when a package has several binaries and no `default-run` key. Set `default-run`
  in `Cargo.toml` or use Run Current Example or Bin.
- Run Current Example or Bin derives the target name from the file path. Targets renamed or moved
  with `[[example]]` or `[[bin]]` in `Cargo.toml` are not recognized.
- Run Current Example or Bin appears for every `.rs` file in a Cargo project, because the menu
  conditions cannot test the folder of a file.
- Cargo Run and Cargo Test run in the project folder. In a workspace whose root is not the project
  folder, Cargo uses the package or workspace found from there.
- Problems from Cargo Build, Check and Clippy use paths relative to the workspace root. They appear
  in the right files when the Winc project is the workspace root, or a package that is not a member
  of a larger workspace.

## 中文

运行、构建、测试和检查 Cargo 项目，以 `rustc` 运行单个 Rust 文件，并在编辑器中显示编译错误与警告。

### 所需软件

插件启动 `cargo` 与 `rustc`，需要多个步骤的命令在 macOS 与 Linux 上启动 `sh`，在 Windows 上启动
`powershell`。请使用 [rustup](https://rustup.rs) 安装 Rust：

| 系统          | 安装 Rust |
| ------------- | --------- |
| macOS、Linux  | 运行 `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh`。macOS 上也可以运行 `brew install rustup`，再运行 `rustup-init` |
| Windows       | 运行 `winget install Rustlang.Rustup`。MSVC 工具链还需要 Visual Studio 生成工具，rustup 会提示安装 |

「Cargo Clippy 检查」需要 Clippy 组件，可运行 `rustup component add clippy` 安装。rustup 的默认配置已包含该组件。

`cargo` 与 `rustc` 须位于 Winc 所见的 `PATH` 中，通常为 `~/.cargo/bin`。在 macOS 上，Winc 启动之后安装的程序须重新启动 Winc 才能找到。

### 命令

| 命令                   | 位置                     | 显示条件                          | 作用 |
| ---------------------- | ------------------------ | --------------------------------- | ---- |
| 运行文件               | 标签栏按钮、`ctrl+alt+n`、文件、标签与编辑区菜单 | `.rs` 文件 | 保存文件，以 `rustc --edition <版次>` 编译到系统临时目录（`$TMPDIR/winc-rust/<名称>` 或 `%TEMP%\winc-rust\<名称>.exe`），然后在终端中运行。程序的工作目录为文件所在目录 |
| 运行当前示例或二进制目标 | 文件、标签与编辑区菜单 | 含有 `Cargo.toml` 的项目中的 `.rs` 文件 | 查找文件上方最近的 `Cargo.toml`。`examples/<名称>.rs` 或 `examples/<名称>/main.rs` 运行 `cargo run --example <名称>`，`src/bin/<名称>.rs` 或 `src/bin/<名称>/main.rs` 运行 `cargo run --bin <名称>`，在终端中从包目录运行。其他文件提示不是示例或二进制目标 |
| Cargo 运行             | 目录菜单                 | 项目含有 `Cargo.toml`             | 在终端中运行 `cargo run` |
| Cargo 构建             | 目录菜单                 | 项目含有 `Cargo.toml`             | 在后台运行 `cargo build`，错误与警告显示在编辑器中 |
| Cargo 测试             | 目录菜单                 | 项目含有 `Cargo.toml`             | 在终端中运行 `cargo test` |
| Cargo 检查             | 目录菜单                 | 项目含有 `Cargo.toml`             | 在后台运行 `cargo check`，错误与警告显示在编辑器中 |
| Cargo Clippy 检查      | 目录菜单                 | 项目含有 `Cargo.toml`             | 在后台运行 `cargo clippy`，检查结果显示在编辑器中 |
| Cargo 生成文档         | 目录菜单                 | 项目含有 `Cargo.toml`             | 在后台运行 `cargo doc --open`，完成后在浏览器中打开文档 |

所有 Cargo 命令均在项目目录中运行，运行前保存全部文件。构建、检查与 Clippy 检查传入 `--message-format=short`，使每个问题占一行 `文件:行:列`。

### 设置

| 设置             | 可选值                       | 默认值    |
| ---------------- | ---------------------------- | --------- |
| 单个文件的版次   | Rust 2015、2018、2021、2024  | Rust 2024 |

版次只用于「运行文件」。Cargo 项目使用 `Cargo.toml` 中的版次。Rust 2024 需要 Rust 1.85 及以上版本。

### 已知限制

- 「运行文件」以 `rustc` 编译一个文件，不链接任何 crate。在 Cargo 项目中它不使用 Cargo，因此使用 `Cargo.toml` 中依赖的代码须使用「Cargo 运行」或「运行当前示例或二进制目标」。
- 包中有多个二进制目标且没有 `default-run` 时，「Cargo 运行」会失败。请在 `Cargo.toml` 中设置 `default-run`，或使用「运行当前示例或二进制目标」。
- 「运行当前示例或二进制目标」按文件路径得出目标名称。在 `Cargo.toml` 中以 `[[example]]` 或 `[[bin]]` 改名或移动的目标无法识别。
- 菜单条件无法判断文件所在的目录，因此「运行当前示例或二进制目标」对 Cargo 项目中的每个 `.rs` 文件都会显示。
- 「Cargo 运行」与「Cargo 测试」在项目目录中运行。项目目录不是工作区根目录时，Cargo 使用从该目录找到的包或工作区。
- 「Cargo 构建」「Cargo 检查」与「Cargo Clippy 检查」报告的路径相对于工作区根目录。Winc 项目为工作区根目录，或不属于更大工作区的单个包时，问题显示在正确的文件中。
