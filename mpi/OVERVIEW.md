# MPI

Compile C and C++ files with the MPI compiler wrappers and run them on several processes.

## Requirements

The plugin starts `sh` (macOS and Linux) or `powershell` (Windows), and the MPI programs `mpicc`,
`mpicxx`, `mpirun` (macOS and Linux) and `mpiexec` (Windows).

| Platform | Install MPI                                                                            |
| -------- | -------------------------------------------------------------------------------------- |
| macOS    | `brew install open-mpi`, or `brew install mpich`                                       |
| Linux    | Debian and Ubuntu: `sudo apt install openmpi-bin libopenmpi-dev`, or `sudo apt install mpich libmpich-dev`. Fedora: `sudo dnf install openmpi openmpi-devel`, then `module load mpi/openmpi-x86_64` so the programs are on `PATH` |
| Windows  | Microsoft MPI (MS-MPI) provides `mpiexec`. MS-MPI has no `mpicc` or `mpicxx`, so MPI Compile and Run also needs compiler wrappers with those names on `PATH`, for example from Intel MPI. MPI Run Executable works with MS-MPI alone |

The programs must be on the `PATH` that Winc sees. On macOS, programs installed after Winc started
are found after Winc restarts.

## Commands

| Command             | Where                        | What it does |
| ------------------- | ---------------------------- | ------------ |
| MPI Compile and Run | Plugin toolbar button, file, tab and editor menus for `.c`, `.cpp`, `.cc`, `.cxx` and `.c++` files | Asks for the number of processes, saves the file, compiles it with `mpicc` (`.c`) or `mpicxx` (other extensions) into the system temporary folder (`$TMPDIR/winc-mpi/<name>` or `%TEMP%\winc-mpi\<name>.exe`), then runs `mpirun -np <N>` (`mpiexec -n <N>` on Windows) in the terminal. The program runs in the folder of the source file |
| MPI Run Executable | Folder menu                  | Asks for the number of processes and an existing executable, then runs it with `mpirun -np <N>` (`mpiexec -n <N>` on Windows) in the terminal, in the project folder |

The number of processes starts at the Number of processes setting. Check "Remember these values
for this project" in the dialog to stop asking. Hold Alt (⌥ on macOS) while choosing the command to
change remembered values.

C and C++ files show a Compile and Run with MPI button on the plugin toolbar, after the buttons of
the C & C++ plugin. The plugin has no key binding.

## Settings

| Setting                         | Values         | Default |
| ------------------------------- | -------------- | ------- |
| Number of processes             | 1 or more      | 4       |
| Allow more processes than cores | on or off      | off     |

Open MPI refuses to start more processes than the machine has cores and reports "not enough
slots". Turning on Allow more processes than cores passes `--oversubscribe` to `mpirun`. MPICH
allows this without an option and rejects `--oversubscribe`, so leave the setting off with MPICH.
The setting is not used on Windows.

## Known limits

- Only one source file is compiled, with the default flags of the compiler wrapper. Programs split
  over several files need a build system.
- MPI Compile and Run uses one temporary executable per file name. Running two files with the same
  name at the same time from different folders replaces the first executable.
- Programs run on the local machine only. Host files and other `mpirun` options are not offered.

## 中文

以 MPI 编译器包装程序编译 C 与 C++ 文件，并在多个进程上运行。

### 所需软件

插件在 macOS 与 Linux 上启动 `sh`，在 Windows 上启动 `powershell`，并启动 MPI 程序 `mpicc`、`mpicxx`、
`mpirun`（macOS 与 Linux）和 `mpiexec`（Windows）。

| 系统    | 安装 MPI |
| ------- | -------- |
| macOS   | `brew install open-mpi`，或 `brew install mpich` |
| Linux   | Debian 与 Ubuntu：`sudo apt install openmpi-bin libopenmpi-dev`，或 `sudo apt install mpich libmpich-dev`。Fedora：`sudo dnf install openmpi openmpi-devel`，然后运行 `module load mpi/openmpi-x86_64`，使这些程序位于 `PATH` 中 |
| Windows | Microsoft MPI（MS-MPI）提供 `mpiexec`。MS-MPI 不提供 `mpicc` 与 `mpicxx`，因此「MPI 编译并运行」还需要 `PATH` 中有同名的编译器包装程序，例如 Intel MPI 提供的程序。「MPI 运行可执行文件」只需 MS-MPI |

这些程序须位于 Winc 所见的 `PATH` 中。在 macOS 上，Winc 启动之后安装的程序须重新启动 Winc 才能找到。

### 命令

| 命令               | 位置                         | 作用 |
| ------------------ | ---------------------------- | ---- |
| MPI 编译并运行     | 插件栏按钮，以及 `.c`、`.cpp`、`.cc`、`.cxx` 与 `.c++` 文件的文件、标签与编辑区菜单 | 询问进程数，保存文件，以 `mpicc`（`.c`）或 `mpicxx`（其他扩展名）编译到系统临时目录（`$TMPDIR/winc-mpi/<名称>` 或 `%TEMP%\winc-mpi\<名称>.exe`），然后在终端中运行 `mpirun -np <N>`（Windows 上为 `mpiexec -n <N>`）。程序的工作目录为源文件所在目录 |
| MPI 运行可执行文件 | 目录菜单                    | 询问进程数和一个已有的可执行文件，然后在终端中以 `mpirun -np <N>`（Windows 上为 `mpiexec -n <N>`）运行，工作目录为项目目录 |

进程数默认取设置「进程数」的值。在对话框中勾选「为此项目记住这些值」后不再询问。选择命令时按住 Alt（macOS 上为 ⌥）可以修改记住的值。

C 与 C++ 文件的插件栏上显示「使用 MPI 编译并运行」按钮，位于 C 与 C++ 插件的按钮之后。本插件不提供快捷键。

### 设置

| 设置                   | 可选值     | 默认值 |
| ---------------------- | ---------- | ------ |
| 进程数                 | 1 及以上   | 4      |
| 允许进程数超过核心数   | 开或关     | 关     |

Open MPI 拒绝启动多于本机核心数的进程，并报告「not enough slots」。开启「允许进程数超过核心数」后向 `mpirun` 传入 `--oversubscribe`。MPICH 无需该选项即可超额运行，且不接受 `--oversubscribe`，使用 MPICH 时请保持关闭。Windows 上不使用此设置。

### 已知限制

- 只编译一个源文件，使用编译器包装程序的默认选项。由多个文件组成的程序需要构建系统。
- 「MPI 编译并运行」按文件名使用同一个临时可执行文件。同时运行不同目录中同名的两个文件时，后者会替换前者的可执行文件。
- 程序只在本机运行。插件不提供主机文件等其他 `mpirun` 选项。
