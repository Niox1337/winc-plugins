# Docker

Build, check and run Docker images, manage Docker Compose services and containers, and write
Dockerfiles and Compose files faster with snippets. The plugin uses the `docker` command. Dockerfiles
get Build and Build and Run buttons on the plugin toolbar, and Compose files get Compose Up and
Compose Down buttons.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                                               |
| ------------ | --------------- | ------------------------------------------------------ |
| `docker`     | all             | Every command                                          |
| `sh`         | macOS and Linux | Build and Run Dockerfile, Check Dockerfile, Run Image  |
| `powershell` | Windows         | Build and Run Dockerfile, Check Dockerfile, Run Image  |

`sh` and Windows PowerShell come with the system. Install Docker with Compose v2, the
`docker compose` subcommand. The old standalone `docker-compose` program is not used.

- **macOS:** Docker Desktop (`brew install --cask docker`), or another engine that provides the
  `docker` command, such as OrbStack or Colima.
- **Linux:** Docker Engine and the Compose plugin from docs.docker.com/engine/install, for example
  the `docker-ce`, `docker-buildx-plugin` and `docker-compose-plugin` packages. Add your user to the
  `docker` group so that `docker` works without `sudo`.
- **Windows:** Docker Desktop, for example `winget install Docker.DockerDesktop`.

The Docker daemon must be running before you use the commands. Check Dockerfile needs the BuildKit
builder with build checks, which Docker Desktop and Docker Engine 27 or later with Buildx provide.

## Commands

| Command | What it does |
| ------- | ------------ |
| Docker: Build Image | Saves all files and runs `docker build -t <tag> .` in the terminal, in the project folder. |
| Docker: Build Current Dockerfile | Saves the current file and runs `docker build -f <file> -t <tag> <context>` in the terminal. The build context is the Dockerfile's folder unless you choose another one. |
| Docker: Build and Run Dockerfile | Saves the current file, builds an image from it with the file's folder as the build context, then runs the image with `docker run --rm -it`. |
| Docker: Check Dockerfile | Saves the current file and runs `docker build --check` in the background. Build check warnings and syntax errors are shown in the editor. |
| Docker: Run Image | Runs `docker run --rm -it` in the terminal with the image and the ports you enter, each port as `-p`. The container is removed when it stops. |
| Docker: Compose Up | Saves all files and runs `docker compose up -d` in the terminal, in the project folder. |
| Docker: Compose Up (Attached) | Saves all files and runs `docker compose up` in the terminal, showing the services' output. Press Ctrl+C to stop them. |
| Docker: Compose Down | Runs `docker compose down`, which stops and removes the services' containers and networks. Volumes are kept. |
| Docker: Compose Logs | Runs `docker compose logs -f`. Press Ctrl+C to stop following. |
| Docker: Compose Restart Service | Asks for a service and runs `docker compose restart <service>`. |
| Docker: Compose Status | Runs `docker compose ps`. |
| Docker: List Containers | Runs `docker ps`, which lists the running containers. |
| Docker: Open Shell in Container | Asks for a container and runs `docker exec -it <container>` with `bash`, or `sh` when the image has no bash. |
| Docker: Prune Unused Data | Asks for confirmation, then runs `docker system prune` in the terminal, which lists what it removes and asks again. Volumes and tagged images that are not in use are kept. |

All commands except Check Dockerfile run in the terminal, so you can see the progress and type into
a running container.

**Where they appear.** Build Image needs `Dockerfile` in the project folder. The Compose commands
need `compose.yaml`, `compose.yml`, `docker-compose.yml` or `docker-compose.yaml` in the project
folder. Run Image needs any of these files. Build Current Dockerfile, Build and Run Dockerfile and
Check Dockerfile are available for Dockerfile documents (`Dockerfile`, `Containerfile`,
`Dockerfile.*`, `Containerfile.*` and `*.dockerfile`) and are in the file, tab and editor menus.
Compose Up, Compose Down and Compose Logs are in the same menus for Compose files. Build Image,
Compose Up and Compose Down are also in the folder menu of the file tree. List Containers, Open
Shell in Container and Prune Unused Data are always in the command palette.

**Toolbar.** A Dockerfile shows Build Image from Dockerfile and Build and Run Dockerfile on the plugin
toolbar. A Compose file in the project folder shows Compose Up and Compose Down.

**Inputs.** The image tag, build context, image, ports, service and container are asked when a
command needs them and remembered for the project. Hold ⌥ (Alt on Windows and Linux) while choosing
a command to change them.

**Problems.** When a build fails, Docker prints the Dockerfile and line of the failing instruction,
for example `Dockerfile:3`. In the terminal these lines become links. Hold ⌘ (Ctrl on Windows and
Linux) and click to open the Dockerfile at that line. Check Dockerfile turns each build check
warning, such as `JSONArgsRecommended`, and each Dockerfile syntax error into a diagnostic at its
line. A new run replaces the previous results.

## Snippets

Type a prefix and pick the snippet from the completion list, or use Insert Snippet in the command
palette.

**Dockerfile:** `syntax`, `multistage`, `node`, `python`, `go`, `rust`, `java`, `nginx` (static site),
`healthcheck`, `user` (Debian non-root user), `user-alpine`, `apt`, `apk`, `cache` (cache mount),
`secret` (secret mount), `copy-chown`, `entrypoint`, `arg`, `env` and `labels` (OCI labels).

**Compose files:** `compose` (a whole file), `compose-build`, `compose-image`, `compose-postgres`,
`compose-redis`, `compose-volume`, `compose-network`, `compose-healthcheck`, `compose-depends`
(`depends_on` with a condition), `compose-env`, `compose-bind`, `compose-watch`, `compose-resources`,
`compose-secret` and `compose-profiles`. The service snippets are meant to be inserted under
`services:`.

## Known limits

- Build Image always builds `Dockerfile` in the project folder, with the project folder as the
  build context. Use Build Current Dockerfile for other Dockerfiles.
- Build and Run Dockerfile and Check Dockerfile use the Dockerfile's own folder as the build
  context.
- Run Image and Build and Run Dockerfile do not mount volumes or set environment variables, and
  Build and Run Dockerfile publishes no ports. Describe those in a Compose file, or run `docker run`
  in the terminal.
- The image built by Build and Run Dockerfile has no tag. It is listed as `<none>` by
  `docker images`, and `docker image prune` removes it.
- Compose files must be in the project folder and use one of the four standard names. Other file
  names and profiles are not supported by the commands.
- The Compose snippets appear in every YAML file, since snippets cannot be limited to Compose
  files. Their prefixes all start with `compose`.
- In a remote project the commands run on the remote host, which needs Docker installed.

## 中文

构建、检查与运行 Docker 镜像，管理 Docker Compose 服务与容器，并通过代码片段更快地编写 Dockerfile 与
Compose 文件。本插件使用 `docker` 命令。Dockerfile 在插件栏上显示「构建」与「构建并运行」按钮，Compose 文件
显示「启动 Compose 服务」与「停止并移除 Compose 服务」按钮。

### 所需程序

本插件启动以下程序：

| 程序         | 平台            | 用途                                                  |
| ------------ | --------------- | ----------------------------------------------------- |
| `docker`     | 全部            | 所有命令                                              |
| `sh`         | macOS 与 Linux  | 构建并运行 Dockerfile、检查 Dockerfile、运行镜像      |
| `powershell` | Windows         | 构建并运行 Dockerfile、检查 Dockerfile、运行镜像      |

`sh` 与 Windows PowerShell 为系统自带。请安装附带 Compose v2（即 `docker compose` 子命令）的 Docker。本插件
不使用旧版的独立程序 `docker-compose`。

- **macOS：** 安装 Docker Desktop（`brew install --cask docker`），或提供 `docker` 命令的其他引擎，例如
  OrbStack 或 Colima。
- **Linux：** 按 docs.docker.com/engine/install 安装 Docker Engine 与 Compose 插件，例如 `docker-ce`、
  `docker-buildx-plugin` 与 `docker-compose-plugin` 软件包。请将您的用户加入 `docker` 组，以便无需 `sudo`
  即可使用 `docker`。
- **Windows：** 安装 Docker Desktop，例如执行 `winget install Docker.DockerDesktop`。

使用这些命令前，Docker 守护进程须已在运行。「检查 Dockerfile」需要支持构建检查的 BuildKit 构建器，Docker
Desktop 以及附带 Buildx 的 Docker Engine 27 或更高版本均已提供。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Docker：构建镜像 | 保存全部文件，在终端中于项目目录执行 `docker build -t <标签> .`。 |
| Docker：构建当前 Dockerfile | 保存当前文件，在终端中执行 `docker build -f <文件> -t <标签> <上下文>`。构建上下文默认为 Dockerfile 所在的目录，也可以另行选择。 |
| Docker：构建并运行 Dockerfile | 保存当前文件，以该文件所在目录为构建上下文构建镜像，然后以 `docker run --rm -it` 运行该镜像。 |
| Docker：检查 Dockerfile | 保存当前文件，在后台执行 `docker build --check`。构建检查的警告与语法错误显示在编辑器中。 |
| Docker：运行镜像 | 在终端中以所填写的镜像和端口执行 `docker run --rm -it`，每个端口对应一个 `-p`。容器停止后即被删除。 |
| Docker：启动 Compose 服务 | 保存全部文件，在终端中于项目目录执行 `docker compose up -d`。 |
| Docker：在前台启动 Compose 服务 | 保存全部文件，在终端中执行 `docker compose up` 并显示各服务的输出。按 Ctrl+C 停止服务。 |
| Docker：停止并移除 Compose 服务 | 执行 `docker compose down`，停止并删除各服务的容器与网络，保留数据卷。 |
| Docker：查看 Compose 日志 | 执行 `docker compose logs -f`。按 Ctrl+C 停止跟踪。 |
| Docker：重启 Compose 服务 | 询问服务名称，然后执行 `docker compose restart <服务>`。 |
| Docker：查看 Compose 服务状态 | 执行 `docker compose ps`。 |
| Docker：列出容器 | 执行 `docker ps`，列出运行中的容器。 |
| Docker：在容器中打开 Shell | 询问容器，然后执行 `docker exec -it <容器>`，启动 `bash`，镜像中没有 bash 时启动 `sh`。 |
| Docker：清理未使用的数据 | 先请求确认，然后在终端中执行 `docker system prune`，Docker 会列出要删除的内容并再次确认。未使用的数据卷与带标签的镜像会保留。 |

除「检查 Dockerfile」外，所有命令均在终端中运行，因此可以查看进度，也可以在运行中的容器里输入内容。

**可用范围。** 「构建镜像」要求项目目录中存在 `Dockerfile`。Compose 相关命令要求项目目录中存在
`compose.yaml`、`compose.yml`、`docker-compose.yml` 或 `docker-compose.yaml`。「运行镜像」要求项目目录中存在
上述任一文件。「构建当前 Dockerfile」「构建并运行 Dockerfile」与「检查 Dockerfile」适用于 Dockerfile 文档
（`Dockerfile`、`Containerfile`、`Dockerfile.*`、`Containerfile.*` 与 `*.dockerfile`），并位于文件、标签与编辑区的
右键菜单中。对于 Compose 文件，同样的菜单中提供「启动 Compose 服务」「停止并移除 Compose 服务」与「查看 Compose
日志」。「构建镜像」「启动 Compose 服务」与「停止并移除 Compose 服务」也位于文件树的目录右键菜单中。「列出容器」
「在容器中打开 Shell」与「清理未使用的数据」始终位于命令面板中。

**插件栏。** Dockerfile 在插件栏上显示「以 Dockerfile 构建镜像」与「构建并运行 Dockerfile」。项目目录中的
Compose 文件显示「启动 Compose 服务」与「停止并移除 Compose 服务」。

**运行时输入。** 镜像标签、构建上下文、镜像、端口、服务与容器在命令需要时询问，并按项目记住。如需修改，请在
选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）。

**问题。** 构建失败时，Docker 会输出出错指令所在的 Dockerfile 与行号，例如 `Dockerfile:3`。这类行在终端中会
成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开该 Dockerfile 并跳转到该行。「检查 Dockerfile」将
每条构建检查警告（例如 `JSONArgsRecommended`）以及每个 Dockerfile 语法错误作为诊断显示在相应的行，再次运行时
替换上一次的结果。

### 代码片段

输入前缀后在补全列表中选择片段，或在命令面板中使用「插入代码片段」。

**Dockerfile：** `syntax`、`multistage`、`node`、`python`、`go`、`rust`、`java`、`nginx`（静态网站）、
`healthcheck`、`user`（Debian 非 root 用户）、`user-alpine`、`apt`、`apk`、`cache`（缓存挂载）、`secret`
（机密挂载）、`copy-chown`、`entrypoint`、`arg`、`env` 与 `labels`（OCI 标签）。

**Compose 文件：** `compose`（完整文件）、`compose-build`、`compose-image`、`compose-postgres`、`compose-redis`、
`compose-volume`、`compose-network`、`compose-healthcheck`、`compose-depends`（带条件的 `depends_on`）、
`compose-env`、`compose-bind`、`compose-watch`、`compose-resources`、`compose-secret` 与 `compose-profiles`。
服务类片段应插入在 `services:` 之下。

### 已知限制

- 「构建镜像」始终构建项目目录中的 `Dockerfile`，并以项目目录为构建上下文。构建其他 Dockerfile 时，请使用
  「构建当前 Dockerfile」。
- 「构建并运行 Dockerfile」与「检查 Dockerfile」以 Dockerfile 自身所在的目录为构建上下文。
- 「运行镜像」与「构建并运行 Dockerfile」不挂载数据卷，也不设置环境变量，「构建并运行 Dockerfile」也不发布
  端口。如需这些设置，请写在 Compose 文件中，或在终端中执行 `docker run`。
- 「构建并运行 Dockerfile」构建的镜像没有标签，在 `docker images` 中显示为 `<none>`，可用 `docker image prune`
  删除。
- Compose 文件须位于项目目录中，并使用上述四个标准名称之一。命令不支持其他文件名与 profile。
- 代码片段无法限定于 Compose 文件，因此 Compose 片段会出现在所有 YAML 文件中，其前缀均以 `compose` 开头。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Docker。
