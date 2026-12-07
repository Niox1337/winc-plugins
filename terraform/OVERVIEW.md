# Terraform

Initialize, validate, plan, apply and format Terraform configurations, switch workspaces, and write
configurations faster with snippets, with Terraform or OpenTofu. This is a tool plugin: it adds
commands to the command palette, the folder menu of the file tree and the editor menu. Terraform
files show Validate and Plan on the plugin toolbar. The plugin has no key binding.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                                      |
| ------------ | --------------- | --------------------------------------------- |
| `terraform`  | all             | Every command except Validate, with Terraform |
| `tofu`       | all             | Every command except Validate, with OpenTofu  |
| `sh`         | macOS and Linux | Validate                                      |
| `powershell` | Windows         | Validate                                      |

`sh` and Windows PowerShell come with the system. Install Terraform or OpenTofu and choose it in the
Program setting:

- **Terraform:** on macOS, `brew tap hashicorp/tap` and then `brew install hashicorp/tap/terraform`.
  On Linux and Windows, the packages and installers from developer.hashicorp.com/terraform/install,
  or `winget install Hashicorp.Terraform` on Windows.
- **OpenTofu:** on macOS, `brew install opentofu`. On Linux and Windows, the packages and installers
  from opentofu.org/docs/intro/install.

## Commands

| Command | What it does |
| ------- | ------------ |
| Terraform: Init | Saves all files and runs `terraform init` in the terminal, in the project folder. |
| Terraform: Validate | Saves all files and runs `terraform validate` in the background, in the project folder. |
| Terraform: Plan | Saves all files and runs `terraform plan` in the terminal. |
| Terraform: Apply | Asks for confirmation, saves all files and runs `terraform apply` in the terminal. Terraform shows the plan and asks you to type `yes` before it changes anything. |
| Terraform: Format | Saves all files and runs `terraform fmt` in the terminal, which rewrites the configuration files in the project folder in the canonical style. |
| Terraform: Format Current File | Formats the current `.tf`, `.tfvars` or `.tofu` document in the editor with `terraform fmt -`, without saving it. Also in the editor menu as Format with Terraform. Undo restores the previous text. |
| Terraform: List Workspaces | Runs `terraform workspace list` in the terminal. The current workspace is marked with `*`. |
| Terraform: Select Workspace | Asks for a workspace name and runs `terraform workspace select <name>` in the terminal. |

With the Program setting on OpenTofu, the commands run `tofu` instead of `terraform`.

**Where they appear.** The commands are available when the project folder contains a `.tf`,
`.tf.json`, `.tofu` or `.tofu.json` file. Init, Validate, Plan, Apply and Format are also in the
folder menu of the file tree. Format Current File is available for `.tf`, `.tfvars` and `.tofu`
documents. These documents also show plugin toolbar buttons for Validate and Plan.

**Problems.** Validate shows errors and warnings as diagnostics at their file and line. A new run
replaces the previous results. Run Init first, since Validate needs the providers and modules that
Init installs. In the terminal output of Init, Plan and Apply, lines such as `on main.tf line 12`
become links. Hold ⌘ (Ctrl on Windows and Linux) and click to open the file at that line.

**Workspaces.** Select Workspace asks for the name every time. Plan and Apply use the selected
workspace.

## Snippets

Type a prefix and pick the snippet from the completion list, or use Insert Snippet in the command
palette: `terraform` (required providers), `provider`, `provider-alias`, `resource`, `data`,
`variable`, `variable-validation`, `variable-sensitive`, `output`, `locals`, `module`,
`module-registry`, `backend-s3`, `backend-remote` (HCP Terraform), `for_each`, `count`, `dynamic`,
`lifecycle`, `moved`, `import`, `removed`, `check` and `precondition`.

## Settings

| Setting | Values | Default |
| ------- | ------ | ------- |
| Program | Terraform (terraform), OpenTofu (tofu) | Terraform (terraform) |

## Known limits

- The commands run in the project folder. A configuration in a subfolder needs that folder opened
  as the project.
- Format formats only the files in the project folder, not those in subfolders. Run
  `terraform fmt -recursive` in the terminal for modules in subfolders.
- Plan and Apply use your credentials and contact the real providers. Variables come from
  `terraform.tfvars` and `*.auto.tfvars`, or Terraform asks for them in the terminal. Other variable
  files are not chosen by the plugin.
- Select Workspace selects an existing workspace. Create one with `terraform workspace new <name>`
  in the terminal.
- The snippets also appear in other HCL files, such as Packer and Nomad files, since they share the
  HCL language.
- Validate on macOS and Linux reports problems by line only, without a column.
- In a remote project the commands run on the remote host, which needs Terraform or OpenTofu
  installed.

## 中文

使用 Terraform 或 OpenTofu 初始化、校验、规划、应用与格式化 Terraform 配置，切换工作区，并通过代码片段更快地编写
配置。本插件在命令面板、文件树的目录右键菜单和编辑区右键菜单中提供命令，Terraform 文件的插件栏上显示「校验」与「规划」
按钮。本插件不提供快捷键。

### 所需程序

本插件启动以下程序：

| 程序         | 平台            | 用途                                           |
| ------------ | --------------- | ---------------------------------------------- |
| `terraform`  | 全部            | 使用 Terraform 时除校验以外的所有命令          |
| `tofu`       | 全部            | 使用 OpenTofu 时除校验以外的所有命令           |
| `sh`         | macOS 与 Linux  | 校验                                           |
| `powershell` | Windows         | 校验                                           |

`sh` 与 Windows PowerShell 为系统自带。请安装 Terraform 或 OpenTofu，并在「程序」设置中选择所用的程序：

- **Terraform：** 在 macOS 上先执行 `brew tap hashicorp/tap`，再执行 `brew install hashicorp/tap/terraform`。
  在 Linux 与 Windows 上，使用 developer.hashicorp.com/terraform/install 提供的软件包与安装程序，在 Windows 上
  也可以执行 `winget install Hashicorp.Terraform`。
- **OpenTofu：** 在 macOS 上执行 `brew install opentofu`。在 Linux 与 Windows 上，使用
  opentofu.org/docs/intro/install 提供的软件包与安装程序。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Terraform：初始化 | 保存全部文件，在终端中于项目目录执行 `terraform init`。 |
| Terraform：校验 | 保存全部文件，在后台于项目目录执行 `terraform validate`。 |
| Terraform：规划 | 保存全部文件，在终端中执行 `terraform plan`。 |
| Terraform：应用 | 先请求确认，然后保存全部文件，在终端中执行 `terraform apply`。Terraform 会显示执行计划，并请您输入 `yes`，确认后才会做出更改。 |
| Terraform：格式化 | 保存全部文件，在终端中执行 `terraform fmt`，将项目目录中的配置文件改写为标准格式。 |
| Terraform：格式化当前文件 | 通过 `terraform fmt -` 在编辑器中格式化当前的 `.tf`、`.tfvars` 或 `.tofu` 文档，不保存文件。编辑区右键菜单中也以「使用 Terraform 格式化」提供此命令。撤销即可恢复原来的文本。 |
| Terraform：列出工作区 | 在终端中执行 `terraform workspace list`，当前工作区以 `*` 标出。 |
| Terraform：选择工作区 | 询问工作区名称，然后在终端中执行 `terraform workspace select <名称>`。 |

「程序」设置为 OpenTofu 时，这些命令运行 `tofu`，而不是 `terraform`。

**可用范围。** 项目目录中含有 `.tf`、`.tf.json`、`.tofu` 或 `.tofu.json` 文件时，这些命令可用。「初始化」「校验」
「规划」「应用」与「格式化」也位于文件树的目录右键菜单中。「格式化当前文件」适用于 `.tf`、`.tfvars` 与 `.tofu` 文档。这些文档的插件栏上还显示「校验」与「规划」按钮。

**问题。** 「校验」将错误与警告作为诊断显示在相应文件的相应行，再次运行时替换上一次的结果。「校验」需要
「初始化」所安装的提供程序与模块，因此请先运行「初始化」。在「初始化」「规划」与「应用」的终端输出中，
`on main.tf line 12` 这类行会成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开该文件并跳转到该行。

**工作区。** 「选择工作区」每次都会询问名称。「规划」与「应用」使用所选的工作区。

### 代码片段

输入前缀后在补全列表中选择片段，或在命令面板中使用「插入代码片段」：`terraform`（所需的提供程序）、`provider`、
`provider-alias`、`resource`、`data`、`variable`、`variable-validation`、`variable-sensitive`、`output`、`locals`、
`module`、`module-registry`、`backend-s3`、`backend-remote`（HCP Terraform）、`for_each`、`count`、`dynamic`、
`lifecycle`、`moved`、`import`、`removed`、`check` 与 `precondition`。

### 设置

| 设置 | 可选值 | 默认值 |
| ---- | ------ | ------ |
| 程序 | Terraform（terraform）、OpenTofu（tofu） | Terraform（terraform） |

### 已知限制

- 这些命令在项目目录中运行。位于子目录中的配置，须将该子目录作为项目打开。
- 「格式化」只格式化项目目录中的文件，不处理子目录中的文件。子目录中的模块请在终端中执行
  `terraform fmt -recursive`。
- 「规划」与「应用」使用您的凭据，并访问真实的提供方。变量取自 `terraform.tfvars` 与 `*.auto.tfvars`，否则
  由 Terraform 在终端中询问。本插件不选择其他变量文件。
- 「选择工作区」只能选择已有的工作区。新建工作区请在终端中执行 `terraform workspace new <名称>`。
- 代码片段也会出现在 Packer、Nomad 等其他 HCL 文件中，因为它们使用同一种 HCL 语言。
- 在 macOS 与 Linux 上，「校验」报告的问题只有行号，没有列号。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Terraform 或 OpenTofu。
