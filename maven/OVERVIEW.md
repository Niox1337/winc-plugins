# Maven

Build, test and package Maven projects. The commands use the project's Maven Wrapper when it has
one, and `mvn` otherwise. For running and checking single Java files, install the Java plugin as
well.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for     |
| ------------ | --------------- | ------------ |
| `sh`         | macOS and Linux | All commands |
| `powershell` | Windows         | All commands |

The script runs `./mvnw` (`mvnw.cmd` on Windows) when the project folder contains it and the Use
Maven Wrapper setting is on, and `mvn` otherwise. Maven needs a JDK, see the Java plugin for how to
install one. A project with a Maven Wrapper needs no Maven installation, but the wrapper downloads
Maven on its first run. Install Maven for projects without a wrapper:

- **macOS:** `brew install maven`.
- **Linux:** the distribution package, for example `sudo apt install maven` or
  `sudo dnf install maven`, or the archive from maven.apache.org.
- **Windows:** `scoop install maven` or `choco install maven`, or the archive from maven.apache.org
  with its `bin` folder added to `PATH`.

## Commands

| Command | Runs | Where |
| ------- | ---- | ----- |
| Maven: Compile | `mvn compile` | Background |
| Maven: Test | `mvn test` | Terminal |
| Maven: Package | `mvn package` | Background |
| Maven: Install | `mvn install` | Terminal |
| Maven: Clean | `mvn clean` | Terminal |
| Maven: Verify | `mvn verify` | Background |
| Maven: Run Goal | `mvn <goals>`, with goals you type | Terminal |
| Maven: Test Current Class | `mvn test -Dtest=<class> -Dsurefire.failIfNoSpecifiedTests=false` | Terminal |
| Maven: Dependency Tree | `mvn dependency:tree` | Terminal |

All commands save all files first and run in the project folder. The options from the settings
come before the goals, for example `./mvnw -B -ntp compile`.

**Where they appear.** The commands are available when the project folder contains `pom.xml`. All
except Test Current Class are in the folder menu of the file tree. Test Current Class is in the
file, tab and editor menus of `.java` files. It accepts only files under a `src/test` folder and
names the class by the file name. In a Maven project, `pom.xml` and the other XML, Java, Kotlin,
Scala and Groovy files show three plugin toolbar buttons: Compile with Maven, Run Maven Tests and
Run Maven Goal.

**Run Goal.** Type goals, phases and options separated by spaces, for example
`clean install -DskipTests`. Quotes are not interpreted, so a single option cannot contain spaces.
The goals are remembered for the project. Hold ⌥ (Alt on Windows and Linux) while choosing the
command to type other goals.

**Problems.** Compile, Package and Verify show compiler messages such as
`[ERROR] /home/me/app/src/main/java/App.java:[12,5] cannot find symbol` and
`[WARNING] …/App.java:[7,13] [removal] …` as diagnostics in the files. A new run replaces the
previous results. A failed run shows a notification with the end of the output. In the terminal
output of the other commands these messages become links. Hold ⌘ (Ctrl on Windows and Linux) and
click to open the file at that line.

## Settings

| Setting | Default | Effect |
| ------- | ------- | ------ |
| Use Maven Wrapper | On | Run `mvnw` from the project folder when it exists. When off, always run `mvn`. |
| Offline | Off | Pass `-o`, so Maven uses only the local repository and downloads nothing. |
| Batch mode | On | Pass `-B` and `-ntp`, which turn off colors, prompts and download progress. |

## Known limits

- Only the project folder is checked for `pom.xml` and `mvnw`. A Maven project in a subfolder is not
  detected.
- Test Current Class runs from the project folder, so in a project with modules every module runs
  its test phase. Classes with the same name in different packages all run.
- Kotlin compiler messages are not turned into diagnostics.
- Maven prints compiler errors twice, so each error can appear twice in the editor.
- In a remote project the commands run on the remote host, which needs a JDK and Maven or a wrapper.

## 中文

构建、测试与打包 Maven 项目。项目含有 Maven Wrapper 时命令使用该 Wrapper，否则使用 `mvn`。运行与检查单个
Java 文件请同时安装 Java 插件。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统           | 用途     |
| ------------ | -------------- | -------- |
| `sh`         | macOS 与 Linux | 全部命令 |
| `powershell` | Windows        | 全部命令 |

项目目录中含有 `./mvnw`（Windows 上为 `mvnw.cmd`）且开启了「使用 Maven Wrapper」时，脚本运行该文件，否则运行
`mvn`。Maven 需要 JDK，安装方式见 Java 插件。含有 Maven Wrapper 的项目不需要安装 Maven，但 Wrapper 首次运行时
会下载 Maven。没有 Wrapper 的项目须安装 Maven：

- **macOS：** 执行 `brew install maven`。
- **Linux：** 使用发行版的软件包，例如执行 `sudo apt install maven` 或 `sudo dnf install maven`，或使用
  maven.apache.org 提供的压缩包。
- **Windows：** 执行 `scoop install maven` 或 `choco install maven`，或使用 maven.apache.org 提供的压缩包，
  并将其中的 `bin` 目录加入 `PATH`。

### 命令

| 命令 | 运行 | 方式 |
| ---- | ---- | ---- |
| Maven：编译 | `mvn compile` | 后台 |
| Maven：测试 | `mvn test` | 终端 |
| Maven：打包 | `mvn package` | 后台 |
| Maven：安装 | `mvn install` | 终端 |
| Maven：清理 | `mvn clean` | 终端 |
| Maven：验证 | `mvn verify` | 后台 |
| Maven：运行目标 | `mvn <目标>`，目标由用户输入 | 终端 |
| Maven：测试当前类 | `mvn test -Dtest=<类> -Dsurefire.failIfNoSpecifiedTests=false` | 终端 |
| Maven：依赖树 | `mvn dependency:tree` | 终端 |

全部命令先保存全部文件，再在项目目录中运行。设置对应的选项位于目标之前，例如 `./mvnw -B -ntp compile`。

**可用范围。** 项目目录中含有 `pom.xml` 时命令可用。除「测试当前类」外，命令均位于文件树的目录右键菜单中。
「测试当前类」位于 `.java` 文件的文件、标签与编辑区右键菜单中，只接受 `src/test` 目录下的文件，并以文件名作为
类名。在 Maven 项目中，`pom.xml` 以及其他 XML、Java、Kotlin、Scala 与 Groovy 文件的插件栏上显示三个按钮：
「使用 Maven 编译」「运行 Maven 测试」与「运行 Maven 目标」。

**运行目标。** 输入以空格分隔的目标、阶段与选项，例如 `clean install -DskipTests`。引号不会被解析，因此单个
选项中不能含有空格。目标按项目记住。选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）即可输入其他目标。

**问题。** 「编译」「打包」与「验证」将形如 `[ERROR] /home/me/app/src/main/java/App.java:[12,5] cannot find symbol`
与 `[WARNING] …/App.java:[7,13] [removal] …` 的编译器信息作为诊断显示在相应文件中，再次运行时替换上一次的结果。
运行失败时显示通知，内容为输出的末尾部分。在其他命令的终端输出中，这类信息会成为链接。按住 ⌘（Windows 与 Linux
上为 Ctrl）点击即可打开文件并跳转到该行。

### 设置

| 设置 | 默认值 | 作用 |
| ---- | ------ | ---- |
| 使用 Maven Wrapper | 开启 | 项目目录中存在 `mvnw` 时运行该文件。关闭时始终运行 `mvn`。 |
| 离线 | 关闭 | 传递 `-o`，Maven 只使用本地仓库，不下载任何内容。 |
| 批处理模式 | 开启 | 传递 `-B` 与 `-ntp`，关闭颜色、提示与下载进度。 |

### 已知限制

- 只在项目目录中查找 `pom.xml` 与 `mvnw`。不识别子目录中的 Maven 项目。
- 「测试当前类」在项目目录中运行，因此含有多个模块的项目中每个模块都会执行测试阶段。不同包中的同名类都会运行。
- 不将 Kotlin 编译器的信息转为诊断。
- Maven 会将编译错误输出两次，因此同一错误可能在编辑器中出现两次。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 JDK，以及 Maven 或 Wrapper。
