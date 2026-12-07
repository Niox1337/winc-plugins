# Ruby

Run Ruby files, install gems with Bundler, and run Rake tasks and tests from Winc. Winc already
chooses a language server and a formatter for Ruby, so this plugin declares neither.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                                       |
| ------------ | --------------- | ---------------------------------------------- |
| `ruby`       | All             | Run File                                       |
| `bundle`     | macOS and Linux | Bundler: Install, and through `sh` with a `Gemfile` |
| `bundle.bat` | Windows         | Bundler: Install, and through `powershell` with a `Gemfile` |
| `rake`       | macOS and Linux | Rake: Run Task and Run Tests, through `sh`    |
| `rake.bat`   | Windows         | Rake: Run Task and Run Tests, through `powershell` |
| `rspec`      | macOS and Linux | Run Tests, through `sh`                        |
| `rspec.bat`  | Windows         | Run Tests, through `powershell`                |
| `sh`         | macOS and Linux | Rake: Run Task, Run Tests                     |
| `powershell` | Windows         | Rake: Run Task, Run Tests                     |

`sh` and Windows PowerShell come with the system. They run the scripts of Rake: Run Task and Run
Tests, which choose between `bundle exec`, `rake` and `rspec`. Install Ruby:

- **macOS:** `brew install ruby`, or a version manager such as rbenv or chruby. macOS includes an
  old system Ruby that works for simple scripts, but installing gems into it needs `sudo`.
- **Linux:** the distribution package, for example `sudo apt install ruby-full` on Debian and
  Ubuntu or `sudo dnf install ruby` on Fedora, or a version manager.
- **Windows:** the Ruby+Devkit build of RubyInstaller from rubyinstaller.org. RubyInstaller
  installs gem commands as `.bat` files, which is why the plugin starts `bundle.bat`, `rake.bat`
  and `rspec.bat`.

Ruby includes Bundler and Rake. RSpec is a gem: add `gem "rspec"` to the project's `Gemfile` and run
Bundler: Install.

## Commands

| Command | What it does |
| ------- | ------------ |
| Ruby: Run File | Saves the current file and runs `ruby <file>` in the terminal, from the file's folder. |
| Bundler: Install | Saves all files and runs `bundle install` in the project folder. |
| Rake: Run Task | Asks for a task and runs `bundle exec rake <task>` when the project has a `Gemfile`, else `rake <task>`. |
| Ruby: Run Tests | Runs RSpec when the project has `.rspec` or a `spec` folder, else `rake test`. With a `Gemfile`, both run through `bundle exec`. |

All commands run in the terminal, so scripts can read input. The project commands save all files
first and run from the project folder.

**Where they appear.** Run File is available for `.rb` files. It has a plugin toolbar button, the
key binding `ctrl+alt+n` in Ruby documents, and an entry in the file, tab and editor menus. Run
Tests also has a plugin toolbar button in Ruby documents when it is available. Bundler:
Install needs a `Gemfile` in the project folder. Rake: Run Task needs a `Rakefile`. Run Tests needs
a `Gemfile`, a `Rakefile`, `.rspec` or a `spec` folder. The three project commands are in the folder
menu of the file tree.

**Rake tasks.** Rake: Run Task asks for the task the first time and remembers it for the project.
Hold ⌥ (Alt on Windows and Linux) while choosing the command to change it. Enter one task, with
arguments in brackets if it takes any, for example `release[1.2.0]`.

**Problem locations.** In the terminal output, Ruby error and backtrace lines such as
`app.rb:3:in 'run': boom (RuntimeError)`, syntax errors such as `app.rb:5: syntax error`, RSpec
lines such as `rspec ./spec/calc_spec.rb:4 # Calc adds` and Minitest failures such as
`CalcTest#test_add [test/calc_test.rb:5]:` become links. Hold ⌘ (Ctrl on Windows and Linux) and
click to open the file at that line.

## Known limits

- Run File always uses `ruby` from `PATH`. With a version manager, Winc must be started from an
  environment where the manager has set `PATH`, or the manager must set it in the shell profile.
- With a `Gemfile`, Rake: Run Task and Run Tests need `rake` and `rspec` listed in it, since
  `bundle exec` only runs gems of the bundle.
- Run Tests chooses RSpec or `rake test` only by the files at the top of the project folder. Other
  test setups, such as Minitest without a `test` task in the `Rakefile`, are not detected.
- Bundler: Install may download gems.
- Only `Gemfile` is detected, not `gems.rb`.
- In a remote project the commands run on the remote host, which needs Ruby installed.

## 中文

在 Winc 中运行 Ruby 文件，使用 Bundler 安装 gem，并运行 Rake 任务与测试。Winc 已经为 Ruby 自动选择
语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统            | 用途                                              |
| ------------ | --------------- | ------------------------------------------------- |
| `ruby`       | 全部            | 运行文件                                          |
| `bundle`     | macOS 与 Linux  | Bundler：安装依赖，以及含有 `Gemfile` 时经由 `sh` 启动 |
| `bundle.bat` | Windows         | Bundler：安装依赖，以及含有 `Gemfile` 时经由 `powershell` 启动 |
| `rake`       | macOS 与 Linux  | Rake：运行任务与运行测试，经由 `sh` 启动         |
| `rake.bat`   | Windows         | Rake：运行任务与运行测试，经由 `powershell` 启动 |
| `rspec`      | macOS 与 Linux  | 运行测试，经由 `sh` 启动                          |
| `rspec.bat`  | Windows         | 运行测试，经由 `powershell` 启动                  |
| `sh`         | macOS 与 Linux  | Rake：运行任务、运行测试                         |
| `powershell` | Windows         | Rake：运行任务、运行测试                         |

`sh` 与 Windows PowerShell 随系统提供。它们运行「Rake：运行任务」与「运行测试」的脚本，由脚本在
`bundle exec`、`rake` 与 `rspec` 之间选择。Ruby 的安装方式
如下：

- **macOS：** 执行 `brew install ruby`，或使用 rbenv、chruby 等版本管理工具。macOS 自带的旧版系统 Ruby
  可以运行简单的脚本，但向其安装 gem 需要 `sudo`。
- **Linux：** 使用发行版的软件包，例如在 Debian 与 Ubuntu 上执行 `sudo apt install ruby-full`，在 Fedora 上
  执行 `sudo dnf install ruby`，或使用版本管理工具。
- **Windows：** 使用 rubyinstaller.org 提供的 RubyInstaller 的 Ruby+Devkit 版本。RubyInstaller 将 gem 命令
  安装为 `.bat` 文件，因此本插件启动 `bundle.bat`、`rake.bat` 与 `rspec.bat`。

Ruby 自带 Bundler 与 Rake。RSpec 是一个 gem：请在项目的 `Gemfile` 中加入 `gem "rspec"`，再运行
「Bundler：安装依赖」。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Ruby：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `ruby <文件>`。 |
| Bundler：安装依赖 | 保存全部文件，在项目目录中执行 `bundle install`。 |
| Rake：运行任务 | 询问任务名称。项目含有 `Gemfile` 时执行 `bundle exec rake <任务>`，否则执行 `rake <任务>`。 |
| Ruby：运行测试 | 项目含有 `.rspec` 或 `spec` 目录时运行 RSpec，否则执行 `rake test`。含有 `Gemfile` 时，两者均经由 `bundle exec` 运行。 |

全部命令均在终端中运行，脚本可以读取输入。项目命令先保存全部文件，再从项目目录运行。

**可用范围。** 「运行文件」适用于 `.rb` 文件，提供插件栏按钮、Ruby 文档中的快捷键 `ctrl+alt+n`，以及文件、
标签与编辑区右键菜单中的菜单项。「运行测试」可用时，Ruby 文档的插件栏上也显示其按钮。「Bundler：安装依赖」要求项目目录中存在 `Gemfile`。「Rake：运行任务」要求
存在 `Rakefile`。「运行测试」要求存在 `Gemfile`、`Rakefile`、`.rspec` 或 `spec` 目录。这三个项目命令位于
文件树的目录右键菜单中。

**Rake 任务。** 首次运行「Rake：运行任务」时询问任务名称，并按项目记住。选择命令时按住 ⌥（Windows 与
Linux 上为 Alt）即可修改。请输入一个任务，任务需要参数时在方括号中写出，例如 `release[1.2.0]`。

**问题位置。** 在终端输出中，形如 `app.rb:3:in 'run': boom (RuntimeError)` 的 Ruby 错误与回溯行、形如
`app.rb:5: syntax error` 的语法错误、形如 `rspec ./spec/calc_spec.rb:4 # Calc adds` 的 RSpec 行，以及形如
`CalcTest#test_add [test/calc_test.rb:5]:` 的 Minitest 失败行会成为链接。按住 ⌘（Windows 与 Linux 上为
Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 「运行文件」始终使用 `PATH` 中的 `ruby`。使用版本管理工具时，须在版本管理工具已设置 `PATH` 的环境中
  启动 Winc，或由版本管理工具在 shell 配置文件中设置 `PATH`。
- 项目含有 `Gemfile` 时，「Rake：运行任务」与「运行测试」要求其中列出 `rake` 与 `rspec`，因为
  `bundle exec` 只运行该 bundle 中的 gem。
- 「运行测试」只根据项目目录顶层的文件选择 RSpec 或 `rake test`。其他测试方式不会被识别，例如
  `Rakefile` 中没有 `test` 任务的 Minitest 项目。
- 「Bundler：安装依赖」可能会下载 gem。
- 只识别 `Gemfile`，不识别 `gems.rb`。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Ruby。
