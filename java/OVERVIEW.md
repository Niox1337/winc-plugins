# Java

Run Java source files with the `java` launcher, check them with `javac` and try code in JShell,
without a build tool, and insert common Java snippets. Winc already chooses a language server and a formatter for Java, so this plugin declares neither.
For Maven and Gradle projects, install the Maven or Gradle plugin as well.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for     |
| ------------ | --------------- | ------------ |
| `java`       | All             | Run File     |
| `jshell`     | All             | Start JShell, Open File in JShell |
| `sh`         | macOS and Linux | Compile File, Run File with Arguments |
| `powershell` | Windows         | Compile File, Run File with Arguments |

Compile File runs `javac` from that script, and Run File with Arguments runs `java`. These programs
come with a JDK (a JRE alone has no
`javac`). Run File needs JDK 11 or later, and JDK 22 or later to use other source files of the
program. Install a JDK:

- **macOS:** `brew install --cask temurin`, or the installer from adoptium.net.
- **Linux:** the distribution package, for example `sudo apt install default-jdk` or
  `sudo dnf install java-latest-openjdk-devel`, or the archive from adoptium.net.
- **Windows:** `winget install EclipseAdoptium.Temurin.25.JDK`, or the installer from adoptium.net.
  Let the installer add the JDK to `PATH`.

## Commands

| Command | What it does |
| ------- | ------------ |
| Java: Run File | Saves all files and runs `java <file>` in the terminal, from the file's folder. |
| Java: Run File with Arguments | Like Run File, and passes the program arguments you enter to `main`. |
| Java: Compile File | Saves all files and runs `javac -d <temp folder> <file>` in the background, then shows errors and warnings in the editor. |
| Java: Open File in JShell | Saves the file and starts `jshell <file>` in the terminal, so the classes and methods of the file can be tried interactively. Type `/exit` to leave. |
| Java: Start JShell | Starts `jshell` in the terminal in the project folder. |

**Where they appear.** All commands are available for Java files. Run File has a toolbar button,
the key binding `ctrl+alt+n` in Java documents, and an entry in the file, tab and editor menus. Compile
File has a toolbar button and entries in the file, tab and editor menus. Run File with Arguments
and Open File in JShell are in the file, tab and editor menus. Start JShell is in the command
palette.

**Arguments.** Program arguments are split at spaces, and quotes are not interpreted. They can be
remembered per project: tick "Remember these values for this project", and hold ⌥ (Alt on Windows
and Linux) when choosing the command to change them.

**Run File.** The `java` launcher compiles the file in memory and runs its first top-level class,
so no class files are written. The program can read input typed in the terminal. From JDK 22, a
program can use classes from other `.java` files: the launcher finds them in the file's folder, or
under the source root given by the file's `package` declaration. Compile errors in the terminal
output, such as `/home/me/App.java:3: error: cannot find symbol`, and stack frames such as
`at App.main(App.java:5)` become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the file
at that line.

**Compile File.** The class files go to `winc-java/<file name>` in the system temporary folder, so
the project stays clean. Other classes of the program are found under the source root given by the
file's `package` declaration, for example `src/main/java` for `src/main/java/com/acme/App.java` in
package `com.acme`. `javac` runs with English messages, so the editor can tell errors from
warnings. Errors such as `App.java:12: error: cannot find symbol` and warnings such as
`App.java:7: warning: [removal] Integer(int) in Integer has been deprecated and marked for removal`
appear as diagnostics in the files. A new run replaces the previous results.

## Settings

| Setting | Default | Effect |
| ------- | ------- | ------ |
| All javac warnings | Off | Compile File passes `-Xlint:all`, which reports every lint warning, for example raw types and unchecked calls. When off, `javac` reports only its default warnings and prints a note for the others. |

## Snippets

37 snippets. Type the prefix and pick the snippet from the completion list, or use Insert Snippet
in the command palette. Types are named after the file. Snippets do not add imports.

| Group | Prefixes |
| ----- | -------- |
| Types | `class`, `record`, `interface`, `enum`, `sealed`, `exception` |
| Members | `main`, `psvm`, `ctor`, `method`, `pf`, `getset`, `equals`, `tostring`, `nn` |
| Control flow | `iter`, `fori`, `form`, `try`, `twr`, `switch` |
| Streams and collections | `stream`, `opt`, `lambda`, `list`, `map`, `sb`, `readlines` |
| Output and logging | `sout`, `serr`, `souf`, `soutv`, `logger`, `jul` |
| Concurrency | `vthreads` |
| Tests (JUnit 5) | `test`, `testclass`, `athrows` |

## Known limits

- Libraries (JAR files) are not on the class path, so Run File and Compile File report their
  imports as errors. Use the Maven or Gradle plugin for projects with dependencies.
- Compile File finds other classes only when the folders match the `package` declarations.
- Run File runs the first top-level class of the file.
- JShell does not accept a `package` declaration, so Open File in JShell reports an error for files
  that have one and loads the rest.
- Stack frame links in Run File output point into the file's folder, so frames of classes from
  other folders do not open.
- In a remote project the commands run on the remote host, which needs a JDK installed.

## 中文

以 `java` 启动器运行 Java 源文件，以 `javac` 检查源文件，在 JShell 中试运行代码，不需要构建工具，并提供常用的
Java 代码片段。Winc 已经为 Java 自动选择语言
服务器与格式化工具，因此本插件不声明这两项。Maven 与 Gradle 项目请同时安装 Maven 或 Gradle 插件。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统           | 用途     |
| ------------ | -------------- | -------- |
| `java`       | 全部           | 运行文件 |
| `jshell`     | 全部           | 启动 JShell、在 JShell 中打开文件 |
| `sh`         | macOS 与 Linux | 编译文件、带参数运行文件 |
| `powershell` | Windows        | 编译文件、带参数运行文件 |

「编译文件」由上述脚本运行 `javac`，「带参数运行文件」由上述脚本运行 `java`。这些程序均随 JDK 提供，仅安装 JRE 时没有 `javac`。「运行文件」要求
JDK 11 或更高版本，使用程序中的其他源文件时要求 JDK 22 或更高版本。JDK 的安装方式如下：

- **macOS：** 执行 `brew install --cask temurin`，或使用 adoptium.net 提供的安装程序。
- **Linux：** 使用发行版的软件包，例如执行 `sudo apt install default-jdk` 或
  `sudo dnf install java-latest-openjdk-devel`，或使用 adoptium.net 提供的压缩包。
- **Windows：** 执行 `winget install EclipseAdoptium.Temurin.25.JDK`，或使用 adoptium.net 提供的安装程序。
  安装时请让安装程序将 JDK 加入 `PATH`。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Java：运行文件 | 保存全部文件，在终端中从文件所在目录执行 `java <文件>`。 |
| Java：带参数运行文件 | 与「运行文件」相同，并把填写的参数传给 `main`。 |
| Java：编译文件 | 保存全部文件，在后台执行 `javac -d <临时目录> <文件>`，并在编辑器中显示错误与警告。 |
| Java：在 JShell 中打开文件 | 保存文件，在终端中启动 `jshell <文件>`，可以交互地试用文件中的类与方法。输入 `/exit` 退出。 |
| Java：启动 JShell | 在终端中于项目目录启动 `jshell`。 |

**可用范围。** 所有命令均适用于 Java 文件。「运行文件」提供插件栏按钮、Java 文档中的快捷键 `ctrl+alt+n`，
以及文件、标签与编辑区右键菜单中的菜单项。「编译文件」提供插件栏按钮以及文件、标签与编辑区菜单中的菜单项。
「带参数运行文件」与「在 JShell 中打开文件」位于文件、标签与编辑区菜单中。「启动 JShell」位于命令面板中。

**参数。** 程序参数按空格拆分，不解析引号。参数可以按项目记住：勾选「为此项目记住这些值」，之后按住 ⌥
（Windows 与 Linux 上为 Alt）选择命令即可修改。

**运行文件。** `java` 启动器在内存中编译文件并运行其中的第一个顶层类，不写出类文件。程序可以读取在终端中
输入的内容。自 JDK 22 起，程序可以使用其他 `.java` 文件中的类，启动器在文件所在目录中查找，或在按文件的
`package` 声明确定的源代码根目录下查找。终端输出中形如 `/home/me/App.java:3: error: cannot find symbol` 的编译
错误以及形如 `at App.main(App.java:5)` 的调用栈行会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可
打开文件并跳转到该行。

**编译文件。** 类文件写入系统临时目录中的 `winc-java/<文件名>`，不会留在项目中。程序中的其他类在按文件的
`package` 声明确定的源代码根目录下查找，例如包 `com.acme` 中的 `src/main/java/com/acme/App.java` 对应
`src/main/java`。`javac` 以英文信息运行，以便编辑器区分错误与警告。形如 `App.java:12: error: cannot find symbol` 的错误与形如
`App.java:7: warning: [removal] Integer(int) in Integer has been deprecated and marked for removal` 的警告作为诊断显示在相应文件中，再次运行时替换上一次的结果。

### 设置

| 设置 | 默认值 | 作用 |
| ---- | ------ | ---- |
| 全部 javac 警告 | 关闭 | 「编译文件」传递 `-Xlint:all`，报告全部 lint 警告，例如原始类型与未经检查的调用。关闭时 `javac` 只报告默认的警告，其他警告只输出一条提示。 |

### 代码片段

提供 37 个代码片段。输入前缀后从补全列表中选择，或在命令面板中使用「插入代码片段」。类型以文件名命名，片段不会
自动添加导入语句。前缀见上文英文部分的表格。

### 已知限制

- 类路径中不含第三方库（JAR 文件），因此「运行文件」与「编译文件」会将对第三方库的导入报告为错误。
  有依赖的项目请使用 Maven 或 Gradle 插件。
- 只有目录结构与 `package` 声明一致时，「编译文件」才能找到其他类。
- 「运行文件」运行文件中的第一个顶层类。
- JShell 不接受 `package` 声明，因此对含有该声明的文件，「在 JShell 中打开文件」会报告错误并载入其余内容。
- 「运行文件」输出中的调用栈链接指向文件所在目录，因此其他目录中的类的调用栈行无法打开。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 JDK。
