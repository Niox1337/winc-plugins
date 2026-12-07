# Python

Run Python files, projects, tests and notebooks from Winc, and manage the project's environment
with venv, uv, Poetry or conda. Winc already chooses a language server and a formatter for Python, so this plugin declares
neither.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                         |
| ------------ | --------------- | -------------------------------- |
| `python3`    | macOS and Linux | Run File, Create Virtual Environment |
| `py`         | Windows         | Run File, Create Virtual Environment |
| `sh`         | macOS and Linux | The other commands               |
| `powershell` | Windows         | The other commands               |
| `uv`         | All             | uv projects and the uv commands  |
| `poetry`     | All             | Poetry projects and Install with Poetry |
| `conda`      | All             | The Conda environment setting    |
| `jupyter`    | All             | Run Notebook                     |

The scripts started through `sh` and `powershell` run `python3`, `py`, `uv`, `poetry` or `conda`,
as described under "Interpreter" below. Only the tools a project uses need to be installed.

`sh` and Windows PowerShell come with the system. Install Python 3:

- **macOS:** `brew install python`, or the installer from python.org.
- **Linux:** the distribution package, for example `sudo apt install python3 python3-venv` on
  Debian and Ubuntu (Create Virtual Environment needs `python3-venv` there) or
  `sudo dnf install python3` on Fedora.
- **Windows:** the Python install manager or the installer from python.org. Both provide the `py`
  launcher, which the plugin uses.

pytest is optional. Install it into the project's virtual environment, for example by listing it in
`requirements.txt`.

uv, Poetry, conda and Jupyter are optional. Install them only if you use them:

- **uv:** `brew install uv` on macOS, or the standalone installer from docs.astral.sh/uv on every
  platform (`winget install astral-sh.uv` on Windows).
- **Poetry:** `pipx install poetry`, or the official installer from python-poetry.org.
- **conda:** Miniforge or Miniconda. Run `conda init` once so that `conda` is on `PATH`.
- **Jupyter:** `pipx install jupyter` or `uv tool install jupyterlab`, or `pip install jupyter` into
  an environment that is on `PATH`.

## Commands

| Command | What it does |
| ------- | ------------ |
| Python: Run File | Saves the current file and runs it in the terminal with `python3` (`py` on Windows), from the file's folder. |
| Python: Run Project | Saves all files and runs the entry file from the project folder. |
| Python: Run Tests | Saves all files and runs the project's tests with pytest or unittest. |
| Python: Run Current Test File | Saves all files and runs the tests in the current file. |
| Python: Run Notebook | Saves the current notebook, asks for confirmation, then runs `jupyter nbconvert --to notebook --execute --inplace` on it. |
| Python: Create Virtual Environment | Runs `python3 -m venv .venv` (`py -m venv .venv` on Windows) in the project folder. |
| Python: Install Requirements | Runs `pip install -r requirements.txt`. |
| Python: Install Project in Editable Mode | Runs `pip install -e .`. |
| Python: Sync Environment with uv | Saves all files and runs `uv sync` in the project folder. |
| Python: Add Packages with uv… | Saves all files, asks for packages and runs `uv add <packages>` in the project folder. |
| Python: Install with Poetry | Saves all files and runs `poetry install` in the project folder. |

All commands run in the terminal, so scripts can read input.

**Where they appear.** Run File is available for `.py` and `.pyw` files. It has the tab bar button,
the shortcut `ctrl+alt+n` in Python documents, and an entry in the file, tab and editor menus. The
project commands are available when the project folder contains `pyproject.toml`, `setup.py`,
`setup.cfg`, `requirements.txt` or a `.py` file at the top level. Install Requirements also needs
`requirements.txt`, and Install Project in Editable Mode needs `pyproject.toml`. The two uv commands
need `uv.lock` and Install with Poetry needs `poetry.lock` in the project folder. Run Notebook is
available for `.ipynb` files and has an entry in the file, tab and editor menus. Run Project, Run
Tests and the environment commands are in the folder menu of the file tree.

**Interpreter.** Run Project, the test commands and the install commands choose how to start Python
from the project folder, using the first rule that applies:

1. `uv.lock` exists: `uv run python`.
2. `poetry.lock` exists: `poetry run python`.
3. `.venv/bin/python` (`.venv\Scripts\python.exe` on Windows) exists: that interpreter.
4. The Conda environment setting is not empty: `conda run -n <environment> --no-capture-output python`.
5. Otherwise `python3` (`py` on Windows).

In a uv project the install commands run `uv pip install` instead, because environments created by
uv contain no pip. The install commands print which tool they use.

**uv and Poetry.** Sync Environment with uv creates or updates `.venv` from `uv.lock`. Add Packages
with uv asks for one or more requirements separated by spaces, for example
`requests httpx>=0.27`, and passes each one to `uv add` as a separate argument. Options such as
`--dev` can be included. The field is empty each time. Install with Poetry installs the dependencies
from `poetry.lock` and the project itself.

**Notebooks.** Run Notebook executes every cell with the kernel named in the notebook and writes
the outputs back into the same file, replacing the previous outputs. It asks for confirmation first.
The cells run with the notebook's folder as the working folder. When a cell fails, the error is
shown in the terminal and the file is left unchanged.

**Entry file.** Run Project asks for the entry file the first time. The default is the first of
`main.py`, `app.py`, `manage.py` and `src/*/__main__.py` that exists. The choice is remembered for
the project. Hold ⌥ (Alt on Windows and Linux) while choosing the command to change it. A
`__main__.py` inside a package (a folder with `__init__.py`) runs as `python -m <package>` with the
package's parent folder added to `PYTHONPATH`, so relative imports work.

**Tests.** Run Tests runs `python -m pytest` or `python -m unittest discover` in the project
folder. Run Current Test File passes the current file to the same runner.

## Settings

| Setting | Values | Default |
| ------- | ------ | ------- |
| Test runner | Automatic, pytest, unittest | Automatic |
| Conda environment | The name of a conda environment, or empty | Empty |

Automatic uses pytest when the interpreter can import it, and unittest otherwise. pytest also runs
unittest style tests.

The Conda environment setting applies to every project, but only where no `uv.lock`, `poetry.lock`
or `.venv` decides the interpreter first. Leave it empty to use `python3` (`py` on Windows).

## Snippets

| Prefix | Inserts |
| ------ | ------- |
| `main`, `ifmain` | A `main` function and the `if __name__ == "__main__":` guard |
| `dataclass`, `dc` | A dataclass. It needs `from dataclasses import dataclass`. |
| `argparse`, `cli` | A command line script that parses arguments with argparse |

## Problem locations

In the terminal output, traceback lines such as `File "app.py", line 3` and pytest locations such as
`tests/test_app.py:7: AssertionError` become links. Hold ⌘ (Ctrl on Windows and Linux) and click
to open the file at that line.

## Known limits

- Run File always uses `python3` or `py` from `PATH`, not the project's environment. To run a file
  with the project's environment, choose it as the entry file of Run Project.
- Only `uv.lock`, `poetry.lock` and a `.venv` folder at the top of the project are detected.
  Environments in other folders and environments managed by other tools are not used. Poetry
  projects without `poetry.lock` are treated like plain projects until `poetry lock` has run.
- conda environments cannot be activated. `conda run` starts Python inside the environment, which
  covers most uses.
- `uv run` and `poetry run` may create the environment or install missing packages before running.
- Run Notebook uses the `jupyter` found on `PATH`, not one installed in the project's environment.
  The kernel named in the notebook must be installed.
- `unittest discover` only finds `test*.py` files in the project folder and in packages below it.
- With unittest, Run Current Test File needs the file to be inside the project folder.
- Homebrew and several Linux distributions refuse `pip install` into the system Python. Create a
  virtual environment first.
- In a remote project the commands run on the remote host, which needs Python installed.

## 中文

在 Winc 中运行 Python 文件、项目、测试与笔记本，并使用 venv、uv、Poetry 或 conda 管理项目的环境。Winc 已经
为 Python 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统            | 用途                         |
| ------------ | --------------- | ---------------------------- |
| `python3`    | macOS 与 Linux  | 运行文件、创建虚拟环境       |
| `py`         | Windows         | 运行文件、创建虚拟环境       |
| `sh`         | macOS 与 Linux  | 其他命令                     |
| `powershell` | Windows         | 其他命令                     |
| `uv`         | 全部            | uv 项目与 uv 命令            |
| `poetry`     | 全部            | Poetry 项目与「使用 Poetry 安装」 |
| `conda`      | 全部            | 「Conda 环境」设置           |
| `jupyter`    | 全部            | 运行笔记本                   |

经 `sh` 与 `powershell` 启动的脚本会运行 `python3`、`py`、`uv`、`poetry` 或 `conda`，详见下文「解释器」。只需安装
项目实际使用的工具。

`sh` 与 Windows PowerShell 随系统提供。Python 3 的安装方式如下：

- **macOS：** 执行 `brew install python`，或使用 python.org 提供的安装程序。
- **Linux：** 使用发行版的软件包，例如在 Debian 与 Ubuntu 上执行 `sudo apt install python3 python3-venv`
  （在这些发行版上，创建虚拟环境需要 `python3-venv`），在 Fedora 上执行 `sudo dnf install python3`。
- **Windows：** 使用 Python 安装管理器或 python.org 提供的安装程序。两者均提供本插件使用的 `py` 启动器。

pytest 为可选项。请将其安装到项目的虚拟环境中，例如在 `requirements.txt` 中列出。

uv、Poetry、conda 与 Jupyter 均为可选项，仅在使用时安装：

- **uv：** 在 macOS 上执行 `brew install uv`，或在任一系统上使用 docs.astral.sh/uv 提供的独立安装程序（Windows 上
  也可执行 `winget install astral-sh.uv`）。
- **Poetry：** 执行 `pipx install poetry`，或使用 python-poetry.org 提供的官方安装程序。
- **conda：** 安装 Miniforge 或 Miniconda，并执行一次 `conda init`，使 `conda` 位于 `PATH` 中。
- **Jupyter：** 执行 `pipx install jupyter` 或 `uv tool install jupyterlab`，或将 `jupyter` 用 `pip` 安装到位于
  `PATH` 中的环境。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Python：运行文件 | 保存当前文件，在终端中以 `python3`（Windows 上为 `py`）从文件所在目录运行该文件。 |
| Python：运行项目 | 保存全部文件，从项目目录运行入口文件。 |
| Python：运行测试 | 保存全部文件，使用 pytest 或 unittest 运行项目的测试。 |
| Python：运行当前测试文件 | 保存全部文件，运行当前文件中的测试。 |
| Python：运行笔记本 | 保存当前笔记本，经确认后对其执行 `jupyter nbconvert --to notebook --execute --inplace`。 |
| Python：创建虚拟环境 | 在项目目录中执行 `python3 -m venv .venv`（Windows 上为 `py -m venv .venv`）。 |
| Python：安装依赖 | 执行 `pip install -r requirements.txt`。 |
| Python：以可编辑模式安装项目 | 执行 `pip install -e .`。 |
| Python：使用 uv 同步环境 | 保存全部文件，在项目目录中执行 `uv sync`。 |
| Python：使用 uv 添加软件包… | 保存全部文件，询问要添加的软件包，在项目目录中执行 `uv add <软件包>`。 |
| Python：使用 Poetry 安装 | 保存全部文件，在项目目录中执行 `poetry install`。 |

全部命令均在终端中运行，脚本可以读取输入。

**可用范围。** 「运行文件」适用于 `.py` 与 `.pyw` 文件，提供标签栏按钮、Python 文档中的快捷键
`ctrl+alt+n`，以及文件、标签与编辑区右键菜单中的菜单项。项目目录中含有 `pyproject.toml`、`setup.py`、
`setup.cfg`、`requirements.txt` 或顶层的 `.py` 文件时，项目命令可用。「安装依赖」还要求存在
`requirements.txt`，「以可编辑模式安装项目」还要求存在 `pyproject.toml`。两个 uv 命令要求项目目录中存在
`uv.lock`，「使用 Poetry 安装」要求存在 `poetry.lock`。「运行笔记本」适用于 `.ipynb` 文件，并提供文件、标签与
编辑区右键菜单中的菜单项。「运行项目」「运行测试」以及各个环境命令位于文件树的目录右键菜单中。

**解释器。** 「运行项目」、测试命令与安装命令在项目目录中按以下规则依次判断启动 Python 的方式，采用第一条
适用的规则：

1. 存在 `uv.lock`：使用 `uv run python`。
2. 存在 `poetry.lock`：使用 `poetry run python`。
3. 存在 `.venv/bin/python`（Windows 上为 `.venv\Scripts\python.exe`）：使用该解释器。
4. 「Conda 环境」设置不为空：使用 `conda run -n <环境> --no-capture-output python`。
5. 其他情况：使用 `python3`（Windows 上为 `py`）。

在 uv 项目中，安装命令改为执行 `uv pip install`，因为 uv 创建的环境中不含 pip。安装命令会输出所用的工具。

**uv 与 Poetry。** 「使用 uv 同步环境」依据 `uv.lock` 创建或更新 `.venv`。「使用 uv 添加软件包」询问一个或多个
以空格分隔的软件包要求，例如 `requests httpx>=0.27`，并将每一项作为单独的参数交给 `uv add`。可以包含
`--dev` 等选项。该字段每次均为空。「使用 Poetry 安装」安装 `poetry.lock` 中的依赖以及项目本身。

**笔记本。** 「运行笔记本」使用笔记本中指定的内核运行全部单元格，并将输出写回同一文件，替换原有的输出。
运行前会请用户确认。单元格以笔记本所在目录为工作目录运行。某个单元格出错时，错误显示在终端中，文件保持不变。

**入口文件。** 首次运行「运行项目」时询问入口文件。默认值为 `main.py`、`app.py`、`manage.py` 与
`src/*/__main__.py` 中第一个存在的文件。所选的值按项目记住。选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）
即可修改。位于包（含有 `__init__.py` 的目录）中的 `__main__.py` 以 `python -m <包名>` 运行，并将包的上级目录
加入 `PYTHONPATH`，因此相对导入可以正常使用。

**测试。** 「运行测试」在项目目录中执行 `python -m pytest` 或 `python -m unittest discover`。「运行当前测试文件」
将当前文件交给同一测试框架。

### 设置

| 设置 | 取值 | 默认值 |
| ---- | ---- | ------ |
| 测试框架 | 自动、pytest、unittest | 自动 |
| Conda 环境 | conda 环境的名称，或留空 | 空 |

选择「自动」时，解释器能导入 pytest 则使用 pytest，否则使用 unittest。pytest 同样可以运行 unittest 风格的测试。

「Conda 环境」设置对所有项目生效，但只在 `uv.lock`、`poetry.lock` 与 `.venv` 均未决定解释器时使用。留空时使用
`python3`（Windows 上为 `py`）。

### 代码片段

| 前缀 | 插入内容 |
| ---- | -------- |
| `main`、`ifmain` | `main` 函数与 `if __name__ == "__main__":` 判断 |
| `dataclass`、`dc` | 数据类，需要 `from dataclasses import dataclass` |
| `argparse`、`cli` | 使用 argparse 解析参数的命令行脚本 |

### 问题位置

在终端输出中，形如 `File "app.py", line 3` 的回溯行与形如 `tests/test_app.py:7: AssertionError` 的 pytest
位置会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 「运行文件」始终使用 `PATH` 中的 `python3` 或 `py`，不使用项目的环境。如需以项目环境运行某个文件，请在
  「运行项目」中将其选为入口文件。
- 只识别项目顶层的 `uv.lock`、`poetry.lock` 与 `.venv` 目录。其他目录中的环境以及由其他工具管理的环境不会被
  使用。没有 `poetry.lock` 的 Poetry 项目在执行 `poetry lock` 之前按普通项目处理。
- 无法激活 conda 环境。`conda run` 在环境中启动 Python，可以满足大多数用途。
- `uv run` 与 `poetry run` 可能在运行前创建环境或安装缺少的软件包。
- 「运行笔记本」使用 `PATH` 中的 `jupyter`，不使用安装在项目环境中的 Jupyter。笔记本中指定的内核须已安装。
- `unittest discover` 只查找项目目录及其下各个包中的 `test*.py` 文件。
- 使用 unittest 时，「运行当前测试文件」要求该文件位于项目目录之内。
- Homebrew 与部分 Linux 发行版不允许使用 `pip install` 向系统 Python 安装软件包，请先创建虚拟环境。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Python。
