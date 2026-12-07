# C & C++

Compile and run single C and C++ files, and show compiler errors and warnings in the editor.

CMake and Makefile projects are covered by the separate CMake and Make plugins.

## Requirements

The plugin starts `sh` (macOS and Linux) or `powershell` (Windows) for Run File, and the compiler
chosen in the settings: `cc`, `gcc` or `clang` for C, `c++`, `g++` or `clang++` for C++. Only the
compiler you choose has to be installed.

| Platform | Install a compiler                                                                    |
| -------- | ------------------------------------------------------------------------------------- |
| macOS    | `xcode-select --install`. This provides `cc`, `c++`, `clang` and `clang++`. On macOS `gcc` and `g++` are also Apple Clang. For GNU GCC install `brew install gcc`, which provides `gcc-16` and similar names, not `gcc` |
| Linux    | Debian and Ubuntu: `sudo apt install build-essential`, and `sudo apt install clang` for Clang. Fedora: `sudo dnf install gcc gcc-c++ clang` |
| Windows  | MinGW-w64 GCC (for example through MSYS2: `pacman -S mingw-w64-ucrt-x86_64-gcc`) or LLVM Clang (`winget install LLVM.LLVM`). Add the `bin` folder to `PATH`. MSVC `cl` is not used and not required. MinGW and Clang usually do not provide `cc` and `c++`, so choose `gcc` and `g++` or `clang` and `clang++` in the settings |

The compiler must be on the `PATH` that Winc sees. On macOS, programs installed after Winc started
are found after Winc restarts.

## Commands

| Command      | Where                              | What it does |
| ------------ | ---------------------------------- | ------------ |
| Run File     | Tab bar button, `ctrl+alt+n`, file, tab and editor menus | Saves the file, compiles it into the system temporary folder (`$TMPDIR/winc-c-cpp/<name>` or `%TEMP%\winc-c-cpp\<name>.exe`) and runs it in the terminal, where you can type input. The program runs in the folder of the source file |
| Compile File | File, tab and editor menus         | Saves the file and compiles it in the background into an executable next to the source (`<name>`, or `<name>.exe` on Windows). Errors and warnings appear in the editor |

`.c` files use the C compiler and the C standard. `.cpp`, `.cc`, `.cxx` and `.c++` files use the C++
compiler and the C++ standard. Both commands add `-Wall`.

## Settings

| Setting      | Values                              | Default |
| ------------ | ----------------------------------- | ------- |
| C compiler   | `cc`, `gcc`, `clang`                | `cc`    |
| C++ compiler | `c++`, `g++`, `clang++`             | `c++`   |
| C standard   | C99, C11, C17, C23                  | C17     |
| C++ standard | C++11, C++14, C++17, C++20, C++23   | C++17   |
| Optimization | `-O0`, `-O2`, `-g`                  | `-O0`   |

C23 needs GCC 14 or Clang 18. C++20 needs GCC 10 or Clang 10. C++23 needs GCC 11 or Clang 17.

## Known limits

- Only one source file is compiled. Programs split over several files need a build system, such as
  the CMake or Make plugin.
- No extra libraries are linked. On Linux, programs that use `<math.h>` functions may need `-lm`,
  which these commands do not pass.
- Compile File links the program, so a file without `main` reports a link error.
- Run File uses one temporary executable per file name. Running two files with the same name at
  the same time from different folders replaces the first executable.
- The problem patterns read the GCC and Clang format `file:line:column: error: message`. Linker
  errors have no line and appear only in the failure notification.

## 中文

编译并运行单个 C 与 C++ 文件，并在编辑器中显示编译错误与警告。

CMake 与 Makefile 项目由单独的 CMake 插件和 Make 插件提供支持。

### 所需软件

「运行文件」在 macOS 与 Linux 上启动 `sh`，在 Windows 上启动 `powershell`，并启动设置中选择的编译器：
C 为 `cc`、`gcc` 或 `clang`，C++ 为 `c++`、`g++` 或 `clang++`。只需安装所选的编译器。

| 系统    | 安装编译器 |
| ------- | ---------- |
| macOS   | 运行 `xcode-select --install`，提供 `cc`、`c++`、`clang` 与 `clang++`。macOS 上的 `gcc` 与 `g++` 同样是 Apple Clang。需要 GNU GCC 时运行 `brew install gcc`，它提供的是 `gcc-16` 等名称，而非 `gcc` |
| Linux   | Debian 与 Ubuntu：`sudo apt install build-essential`，Clang 另需 `sudo apt install clang`。Fedora：`sudo dnf install gcc gcc-c++ clang` |
| Windows | MinGW-w64 GCC（例如通过 MSYS2 运行 `pacman -S mingw-w64-ucrt-x86_64-gcc`）或 LLVM Clang（`winget install LLVM.LLVM`），并把其 `bin` 目录加入 `PATH`。插件不使用也不需要 MSVC 的 `cl`。MinGW 与 Clang 通常不提供 `cc` 与 `c++`，请在设置中选择 `gcc` 与 `g++`，或 `clang` 与 `clang++` |

编译器须位于 Winc 所见的 `PATH` 中。在 macOS 上，Winc 启动之后安装的程序须重新启动 Winc 才能找到。

### 命令

| 命令     | 位置                                         | 作用 |
| -------- | -------------------------------------------- | ---- |
| 运行文件 | 标签栏按钮、`ctrl+alt+n`、文件、标签与编辑区菜单 | 保存文件，编译到系统临时目录（`$TMPDIR/winc-c-cpp/<名称>` 或 `%TEMP%\winc-c-cpp\<名称>.exe`），然后在终端中运行，可以在终端中输入。程序的工作目录为源文件所在目录 |
| 编译文件 | 文件、标签与编辑区菜单                       | 保存文件，在后台编译为源文件旁的可执行文件（`<名称>`，Windows 上为 `<名称>.exe`）。错误与警告显示在编辑器中 |

`.c` 文件使用 C 编译器与 C 标准，`.cpp`、`.cc`、`.cxx` 与 `.c++` 文件使用 C++ 编译器与 C++ 标准。两条命令均附加 `-Wall`。

### 设置

| 设置       | 可选值                              | 默认值 |
| ---------- | ----------------------------------- | ------ |
| C 编译器   | `cc`、`gcc`、`clang`                | `cc`   |
| C++ 编译器 | `c++`、`g++`、`clang++`             | `c++`  |
| C 标准     | C99、C11、C17、C23                  | C17    |
| C++ 标准   | C++11、C++14、C++17、C++20、C++23   | C++17  |
| 优化       | `-O0`、`-O2`、`-g`                  | `-O0`  |

C23 需要 GCC 14 或 Clang 18。C++20 需要 GCC 10 或 Clang 10。C++23 需要 GCC 11 或 Clang 17。

### 已知限制

- 只编译一个源文件。由多个文件组成的程序需要构建系统，例如 CMake 插件或 Make 插件。
- 不链接额外的库。在 Linux 上，使用 `<math.h>` 中函数的程序可能需要 `-lm`，这两条命令不传入该选项。
- 「编译文件」会链接程序，因此没有 `main` 的文件会报告链接错误。
- 「运行文件」按文件名使用同一个临时可执行文件。同时运行不同目录中同名的两个文件时，后者会替换前者的可执行文件。
- 问题位置按 GCC 与 Clang 的 `文件:行:列: error: 说明` 格式识别。链接错误没有行号，只显示在失败通知中。
