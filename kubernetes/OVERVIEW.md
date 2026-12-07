# Kubernetes

Apply and diff Kubernetes manifests, list pods, show the current context and follow logs with
`kubectl`. This is a tool plugin: it adds commands to the command palette and the file, tab and
editor menus, with no tab bar button and no shortcut.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                |
| ------------ | --------------- | ----------------------- |
| `kubectl`    | all             | Every command           |
| `sh`         | macOS and Linux | Apply Current File      |
| `powershell` | Windows         | Apply Current File      |

`sh` and Windows PowerShell come with the system. Install kubectl:

- **macOS:** `brew install kubectl`.
- **Linux:** the package repository or binary described at kubernetes.io/docs/tasks/tools.
- **Windows:** `winget install Kubernetes.kubectl`.

kubectl needs a kubeconfig with a current context, usually `~/.kube/config`, as created by your
cluster provider or by local tools such as kind, minikube or Docker Desktop.

Diff Current File runs a `diff` program. macOS and Linux include one. On Windows, put a `diff.exe`
on `PATH`, for example the one in Git for Windows (`C:\Program Files\Git\usr\bin`), or set
`KUBECTL_EXTERNAL_DIFF`.

## Commands

| Command | What it does |
| ------- | ------------ |
| Kubernetes: Apply Current File | Asks for confirmation, then in the terminal shows the current context and default namespace, runs `kubectl apply --dry-run=server -f <file>`, and asks you to type `yes` before running `kubectl apply -f <file>`. |
| Kubernetes: Diff Current File | Saves the current file and runs `kubectl diff -f <file>` in the terminal, which shows how the cluster would change. Exit code 1 means there are differences. |
| Kubernetes: Get Pods | Runs `kubectl get pods` in the terminal. |
| Kubernetes: Current Context | Runs `kubectl config current-context` in the terminal. |
| Kubernetes: Logs… | Asks for a pod and runs `kubectl logs -f <pod>` in the terminal. Press Ctrl+C to stop following. |

**Where they appear.** Apply Current File and Diff Current File are available for `.yaml` and
`.yml` files and are in the file, tab and editor menus. Get Pods, Current Context and Logs are
always in the command palette.

**Applying.** Applying changes a real cluster, so it is checked twice. Winc asks for confirmation
first. The terminal then shows which context and namespace are used and the result of a
server-side dry run, which changes nothing. Only typing `yes` applies the file. Anything else stops
with "Not applied.".

**Logs.** The pod can be a pod name, or a resource such as `deployment/my-app`, for which kubectl
picks one of its pods. The value is remembered for the project. Hold ⌥ (Alt on Windows and Linux)
while choosing the command to change it.

## Known limits

- The commands use the current context and its namespace. Change them with
  `kubectl config use-context <name>` and `kubectl config set-context --current --namespace=<ns>`.
- Apply and Diff are offered for every YAML file, including files that are not Kubernetes
  manifests. kubectl rejects such files.
- Kustomize directories (`kubectl apply -k`) and Helm charts are not supported.
- For a pod with several containers, Logs shows kubectl's default container.
- In a remote project the commands run on the remote host, which needs kubectl and a kubeconfig.

## 中文

使用 `kubectl` 应用与比较 Kubernetes 清单，列出 Pod，显示当前上下文，以及持续查看日志。本插件为工具插件，只在
命令面板以及文件、标签与编辑区的右键菜单中提供命令，不提供标签栏按钮与快捷键。

### 所需程序

本插件启动以下程序：

| 程序         | 平台            | 用途                |
| ------------ | --------------- | ------------------- |
| `kubectl`    | 全部            | 所有命令            |
| `sh`         | macOS 与 Linux  | 应用当前文件        |
| `powershell` | Windows         | 应用当前文件        |

`sh` 与 Windows PowerShell 为系统自带。kubectl 的安装方式如下：

- **macOS：** 执行 `brew install kubectl`。
- **Linux：** 按 kubernetes.io/docs/tasks/tools 的说明，使用软件包仓库或二进制文件安装。
- **Windows：** 执行 `winget install Kubernetes.kubectl`。

kubectl 需要一个设有当前上下文的 kubeconfig，通常为 `~/.kube/config`，由集群提供方或 kind、minikube、
Docker Desktop 等本机工具创建。

「比较当前文件」会运行 `diff` 程序。macOS 与 Linux 已自带该程序。在 Windows 上，请将 `diff.exe` 加入
`PATH`，例如 Git for Windows 中的 `C:\Program Files\Git\usr\bin`，或者设置 `KUBECTL_EXTERNAL_DIFF`。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Kubernetes：应用当前文件 | 先请求确认，然后在终端中显示当前上下文与默认命名空间，执行 `kubectl apply --dry-run=server -f <文件>`，并请您输入 `yes`，确认后执行 `kubectl apply -f <文件>`。 |
| Kubernetes：比较当前文件 | 保存当前文件，在终端中执行 `kubectl diff -f <文件>`，显示集群将发生的变化。退出码为 1 表示存在差异。 |
| Kubernetes：列出 Pod | 在终端中执行 `kubectl get pods`。 |
| Kubernetes：当前上下文 | 在终端中执行 `kubectl config current-context`。 |
| Kubernetes：查看日志… | 询问 Pod，然后在终端中执行 `kubectl logs -f <Pod>`。按 Ctrl+C 停止跟踪。 |

**可用范围。** 「应用当前文件」与「比较当前文件」适用于 `.yaml` 与 `.yml` 文件，并位于文件、标签与编辑区的
右键菜单中。「列出 Pod」「当前上下文」与「查看日志」始终位于命令面板中。

**应用。** 应用会更改真实的集群，因此需要两次确认。Winc 先请求确认。随后终端显示所用的上下文与命名空间，以及
不做任何更改的服务器端试运行结果。只有输入 `yes` 才会应用该文件，输入其他内容时显示「Not applied.」并停止。

**日志。** Pod 可以是 Pod 名称，也可以是 `deployment/my-app` 这样的资源，此时由 kubectl 选择其中一个 Pod。
该值按项目记住。如需修改，请在选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）。

### 已知限制

- 这些命令使用当前上下文及其命名空间。可以通过 `kubectl config use-context <名称>` 与
  `kubectl config set-context --current --namespace=<命名空间>` 更改。
- 「应用」与「比较」对所有 YAML 文件都可用，包括并非 Kubernetes 清单的文件。kubectl 会拒绝这类文件。
- 不支持 Kustomize 目录（`kubectl apply -k`）与 Helm chart。
- 对于含有多个容器的 Pod，「查看日志」显示 kubectl 的默认容器。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 kubectl 并配置 kubeconfig。
