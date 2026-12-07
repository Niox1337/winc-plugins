# Perl

Run Perl scripts, check their syntax and run the project's tests with `prove`. Winc already
chooses a language server and a formatter for Perl, so this plugin declares neither.

## Requirements

The plugin starts these programs:

| Program     | Platform        | Used for                       |
| ----------- | --------------- | ------------------------------ |
| `perl`      | All             | Run File, Syntax Check         |
| `prove`     | macOS and Linux | Run Tests                      |
| `prove.bat` | Windows         | Run Tests                      |

`prove` comes with Perl. Install Perl:

- **macOS:** the system Perl works. For a current version, `brew install perl`.
- **Linux:** most distributions include Perl. Otherwise install the distribution package, for
  example `sudo apt install perl` on Debian and Ubuntu, or `sudo dnf install perl` on Fedora, which
  also installs `prove`.
- **Windows:** Strawberry Perl from strawberryperl.com, or
  `winget install StrawberryPerl.StrawberryPerl`. It installs `prove` as `prove.bat`, which is why
  the plugin starts that file.

## Commands

| Command | What it does |
| ------- | ------------ |
| Perl: Run File | Saves the current file and runs `perl <file>` in the terminal, from the file's folder. |
| Perl: Syntax Check | Saves the current file and runs `perl -c <file>` in the background. Errors appear in the editor. |
| Perl: Run Tests | Saves all files and runs `prove -lr t` in the terminal, in the project folder. |

**Where they appear.** Run File is available for `.pl` and `.t` files. It has a plugin toolbar
button, the key binding `ctrl+alt+n` in Perl documents, and an entry in the file, tab and editor
menus. Syntax Check is available for `.pl`, `.pm` and `.t` files and has a plugin toolbar button in
Perl documents. Run Tests needs a `t` folder in the project folder. It has a plugin toolbar button in
Perl documents and is in the folder menu of the file tree.

**Tests.** `prove -lr t` adds the project's `lib` folder to `@INC` and runs every `.t` file in `t`
and its subfolders.

**Problems.** Syntax Check shows messages such as
`syntax error at script.pl line 4, near "print"` as diagnostics in the file. A new run replaces the
previous results. In the terminal output of Run File and Run Tests, these messages, `die` and `warn`
locations, and Test::More failures such as `#   at t/basic.t line 5.` become links. Hold ⌘ (Ctrl
on Windows and Linux) and click to open the file at that line.

## Known limits

- `perl -c` runs `BEGIN` blocks and the code of the modules loaded with `use`, so checking a file
  can have side effects.
- Syntax Check runs from the file's folder without extra library paths. Modules of the project that
  are not installed, for example those in `lib`, are not found unless `PERL5LIB` includes their
  folder.
- Perl does not mark warnings differently from errors, so Syntax Check shows compile time warnings
  as errors too.
- Run File always uses `perl` from `PATH`. Environments set up by perlbrew or plenv apply only when
  Winc's environment includes them.
- In a remote project the commands run on the remote host, which needs Perl installed.

## 中文

运行 Perl 脚本，检查其语法，并使用 `prove` 运行项目的测试。Winc 已经为 Perl 自动选择语言服务器与格式化
工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序        | 系统            | 用途                 |
| ----------- | --------------- | -------------------- |
| `perl`      | 全部            | 运行文件、语法检查   |
| `prove`     | macOS 与 Linux  | 运行测试             |
| `prove.bat` | Windows         | 运行测试             |

`prove` 随 Perl 提供。Perl 的安装方式如下：

- **macOS：** 可以使用系统自带的 Perl。如需较新的版本，请执行 `brew install perl`。
- **Linux：** 大多数发行版自带 Perl。否则请安装发行版的软件包，例如在 Debian 与 Ubuntu 上执行
  `sudo apt install perl`，在 Fedora 上执行 `sudo dnf install perl`，该软件包同时安装 `prove`。
- **Windows：** 使用 strawberryperl.com 提供的 Strawberry Perl，或执行
  `winget install StrawberryPerl.StrawberryPerl`。它将 `prove` 安装为 `prove.bat`，因此本插件启动该文件。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Perl：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `perl <文件>`。 |
| Perl：语法检查 | 保存当前文件，在后台执行 `perl -c <文件>`，错误显示在编辑器中。 |
| Perl：运行测试 | 保存全部文件，在终端中于项目目录执行 `prove -lr t`。 |

**可用范围。** 「运行文件」适用于 `.pl` 与 `.t` 文件，提供插件栏按钮、Perl 文档中的快捷键 `ctrl+alt+n`，
以及文件、标签与编辑区右键菜单中的菜单项。「语法检查」适用于 `.pl`、`.pm` 与 `.t` 文件，在 Perl 文档中提供
插件栏按钮。「运行测试」要求项目目录中存在 `t` 目录，在 Perl 文档中提供插件栏按钮，并位于文件树的目录右键
菜单中。

**测试。** `prove -lr t` 将项目的 `lib` 目录加入 `@INC`，并运行 `t` 目录及其子目录中的全部 `.t` 文件。

**问题。** 「语法检查」将形如 `syntax error at script.pl line 4, near "print"` 的信息作为诊断显示在文件中，
再次运行时替换上一次的结果。在「运行文件」与「运行测试」的终端输出中，这类信息、`die` 与 `warn` 的位置，
以及形如 `#   at t/basic.t line 5.` 的 Test::More 失败行会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）
点击即可打开文件并跳转到该行。

### 已知限制

- `perl -c` 会执行 `BEGIN` 块以及以 `use` 加载的模块的代码，因此检查文件可能产生副作用。
- 「语法检查」从文件所在目录运行，不添加额外的库路径。项目中尚未安装的模块，例如 `lib` 中的模块，
  只有在 `PERL5LIB` 包含其所在目录时才能找到。
- Perl 输出的警告与错误没有区别，因此「语法检查」将编译期警告同样显示为错误。
- 「运行文件」始终使用 `PATH` 中的 `perl`。perlbrew 或 plenv 设置的环境只有在 Winc 的环境包含它们时才生效。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Perl。
