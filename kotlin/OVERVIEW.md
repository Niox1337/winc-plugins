# Kotlin

Compile and run single Kotlin files and run Kotlin scripts with `kotlinc`. Winc already chooses a
language server and a formatter for Kotlin, so this plugin declares neither. Kotlin projects that
build with Gradle are covered by the Gradle plugin.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                                   |
| ------------ | --------------- | ------------------------------------------ |
| `kotlinc`    | macOS and Linux | Run Script                                 |
| `sh`         | macOS and Linux | Run File, which then starts `kotlinc` and `java` |
| `powershell` | Windows         | Run File and Run Script, which start `kotlinc` and `java` |

`sh` and Windows PowerShell come with the system. Install a JDK so that `java` is on
`PATH`, then the Kotlin command line compiler:

- **macOS:** `brew install kotlin`, or `sdk install kotlin` with SDKMAN.
- **Linux:** `sdk install kotlin` with SDKMAN, or the `kotlin-compiler-<version>.zip` archive from
  the Kotlin releases on GitHub, with its `bin` folder added to `PATH`.
- **Windows:** the `kotlin-compiler-<version>.zip` archive from the Kotlin releases on GitHub, with
  its `bin` folder added to `PATH`, or `scoop install kotlin`. PowerShell finds `kotlinc.bat` and
  `kotlinc.cmd` there.

## Commands

| Command | What it does |
| ------- | ------------ |
| Kotlin: Run File | Saves the current file, compiles it with `kotlinc <file> -include-runtime -d <jar>` into a jar in the system temporary folder, and runs `java -jar <jar>` in the terminal, from the file's folder. |
| Kotlin: Run Script | Saves the current file and runs `kotlinc -script <file>` in the terminal, from the file's folder. |

**Where they appear.** Run File is available for `.kt` files. It has a button on the plugin
toolbar, the key binding `ctrl+alt+n` in `.kt` documents, and an entry in the file, tab and editor
menus. Run Script is available for `.kts` files, with its own plugin toolbar button, `ctrl+alt+n`
in `.kts` documents and the same menus. The Run Script button also appears in Gradle build scripts
such as `build.gradle.kts`, which are not meant to run as scripts.

**Temporary jar.** The jar is named after the file, for example `Main.jar` for `Main.kt`, in the
`winc-kotlin` folder of the system temporary folder (`$TMPDIR` or `/tmp`, `%TEMP%` on Windows). It
is replaced on every run.

**Problems.** In the terminal output, compiler messages such as
`Main.kt:3:13: error: unresolved reference 'missing'.` and stack trace lines such as
`at MainKt.main(Main.kt:4)` become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the
file at that line.

## Known limits

- Run File compiles only the current file. A file that uses declarations from other files fails to
  compile. Use the Gradle plugin for projects.
- The file needs a `main` function. `kotlinc` then writes it as the jar's main class.
- Compiling with `kotlinc` takes several seconds, because it starts a new JVM every time.
- Run Script is also offered for Gradle build scripts such as `build.gradle.kts`, which cannot run
  as plain scripts.
- Stack trace links work for files in the folder of the current file.
- In a remote project the commands run on the remote host, which needs the JDK and `kotlinc`
  installed.

## 中文

使用 `kotlinc` 编译并运行单个 Kotlin 文件，以及运行 Kotlin 脚本。Winc 已经为 Kotlin 自动选择语言服务器与
格式化工具，因此本插件不声明这两项。使用 Gradle 构建的 Kotlin 项目由 Gradle 插件支持。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统            | 用途                                         |
| ------------ | --------------- | -------------------------------------------- |
| `kotlinc`    | macOS 与 Linux  | 运行脚本                                     |
| `sh`         | macOS 与 Linux  | 运行文件，由其启动 `kotlinc` 与 `java`       |
| `powershell` | Windows         | 运行文件与运行脚本，由其启动 `kotlinc` 与 `java` |

`sh` 与 Windows PowerShell 随系统提供。请先安装 JDK，使 `java` 位于 `PATH` 中，再安装 Kotlin
命令行编译器：

- **macOS：** 执行 `brew install kotlin`，或通过 SDKMAN 执行 `sdk install kotlin`。
- **Linux：** 通过 SDKMAN 执行 `sdk install kotlin`，或使用 GitHub 上 Kotlin 发布页面提供的
  `kotlin-compiler-<版本>.zip` 压缩包，并将其中的 `bin` 目录加入 `PATH`。
- **Windows：** 使用 GitHub 上 Kotlin 发布页面提供的 `kotlin-compiler-<版本>.zip` 压缩包，并将其中的 `bin`
  目录加入 `PATH`，或执行 `scoop install kotlin`。PowerShell 可以在其中找到 `kotlinc.bat` 与 `kotlinc.cmd`。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Kotlin：运行文件 | 保存当前文件，以 `kotlinc <文件> -include-runtime -d <jar>` 将其编译为系统临时目录中的 jar，再在终端中从文件所在目录执行 `java -jar <jar>`。 |
| Kotlin：运行脚本 | 保存当前文件，在终端中从文件所在目录执行 `kotlinc -script <文件>`。 |

**可用范围。** 「运行文件」适用于 `.kt` 文件，提供插件栏按钮、`.kt` 文档中的快捷键 `ctrl+alt+n`，以及文件、
标签与编辑区右键菜单中的菜单项。「运行脚本」适用于 `.kts` 文件，提供单独的插件栏按钮、`.kts` 文档中的快捷键
`ctrl+alt+n` 与相同的菜单项。「运行脚本」按钮也会出现在 `build.gradle.kts` 等 Gradle 构建脚本中，这类文件并不
用于作为脚本运行。

**临时 jar。** jar 以文件名命名，例如 `Main.kt` 对应 `Main.jar`，位于系统临时目录（`$TMPDIR` 或 `/tmp`，
Windows 上为 `%TEMP%`）下的 `winc-kotlin` 目录中，每次运行时替换。

**问题。** 在终端输出中，形如 `Main.kt:3:13: error: unresolved reference 'missing'.` 的编译器信息与形如
`at MainKt.main(Main.kt:4)` 的调用栈行会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并
跳转到该行。

### 已知限制

- 「运行文件」只编译当前文件。使用了其他文件中声明的文件无法编译，项目请使用 Gradle 插件。
- 文件中须含有 `main` 函数，`kotlinc` 会将其写为 jar 的主类。
- `kotlinc` 每次都会启动新的 JVM，因此编译需要数秒。
- 「运行脚本」同样会出现在 `build.gradle.kts` 等 Gradle 构建脚本中，这类脚本无法作为普通脚本运行。
- 调用栈链接只适用于当前文件所在目录中的文件。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 JDK 与 `kotlinc`。
