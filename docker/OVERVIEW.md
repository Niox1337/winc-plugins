# Docker

Build and run Docker images and manage Docker Compose services with the `docker` command. This is a
tool plugin: it adds commands to the command palette and the file tree menus, with no tab bar
button and no shortcut.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for                  |
| ------------ | --------------- | ------------------------- |
| `docker`     | all             | Every command             |
| `sh`         | macOS and Linux | Build and Run Dockerfile  |
| `powershell` | Windows         | Build and Run Dockerfile  |

`sh` and Windows PowerShell come with the system. Install Docker with Compose v2, the
`docker compose` subcommand. The old standalone `docker-compose` program is not used.

- **macOS:** Docker Desktop (`brew install --cask docker`), or another engine that provides the
  `docker` command, such as OrbStack or Colima.
- **Linux:** Docker Engine and the Compose plugin from docs.docker.com/engine/install, for example
  the `docker-ce` and `docker-compose-plugin` packages. Add your user to the `docker` group so that
  `docker` works without `sudo`.
- **Windows:** Docker Desktop, for example `winget install Docker.DockerDesktop`.

The Docker daemon must be running before you use the commands.

## Commands

| Command | What it does |
| ------- | ------------ |
| Docker: Build Image | Saves all files and runs `docker build -t <tag> .` in the terminal, in the project folder. |
| Docker: Run Image… | Runs `docker run --rm -it <image>` in the terminal. The container is removed when it stops. |
| Docker: Build and Run Dockerfile | Saves the current file, builds an image from it with the file's folder as the build context, then runs the image with `docker run --rm -it`. |
| Docker: Compose Up | Saves all files and runs `docker compose up -d` in the terminal, in the project folder. |
| Docker: Compose Down | Runs `docker compose down`, which stops and removes the services' containers and networks. Volumes are kept. |
| Docker: Compose Logs | Runs `docker compose logs -f`. Press Ctrl+C to stop following. |
| Docker: Compose Status | Runs `docker compose ps`. |

All commands run in the terminal, so you can see the progress and type into a running container.

**Where they appear.** Build Image needs `Dockerfile` in the project folder. The Compose commands
need `compose.yaml`, `compose.yml`, `docker-compose.yml` or `docker-compose.yaml` in the project
folder. Run Image needs any of these files. Build and Run Dockerfile is available for Dockerfile
documents (`Dockerfile`, `Containerfile`, `Dockerfile.*` and `*.dockerfile`) and is in the file, tab
and editor menus. Build Image, Compose Up and Compose Down are in the folder menu of the file tree.

**Inputs.** Build Image asks for the image tag, for example `myapp:latest`, and Run Image asks for
the image. The values are remembered for the project. Hold ⌥ (Alt on Windows and Linux) while
choosing the command to change them.

**Problems.** When a build fails, Docker prints the Dockerfile and line of the failing instruction,
for example `Dockerfile:3`. In the terminal these lines become links. Hold ⌘ (Ctrl on Windows and
Linux) and click to open the Dockerfile at that line.

## Known limits

- Build Image always builds `Dockerfile` in the project folder, with the project folder as the
  build context. For other Dockerfiles use Build and Run Dockerfile, or run `docker build` in the
  terminal.
- Build and Run Dockerfile uses the Dockerfile's own folder as the build context. A Dockerfile in a
  subfolder that copies files from the project root needs `docker build` in the terminal.
- Run Image and Build and Run Dockerfile do not publish ports, mount volumes or set environment
  variables. Describe those in a Compose file, or run `docker run` in the terminal.
- The image built by Build and Run Dockerfile has no tag. It is listed as `<none>` by
  `docker images`, and `docker image prune` removes it.
- Compose files must be in the project folder and use one of the four standard names. Other file
  names and profiles are not supported.
- In a remote project the commands run on the remote host, which needs Docker installed.

## 中文

使用 `docker` 命令构建与运行 Docker 镜像，以及管理 Docker Compose 服务。本插件为工具插件，只在命令面板和
文件树的右键菜单中提供命令，不提供标签栏按钮与快捷键。

### 所需程序

本插件启动以下程序：

| 程序         | 平台            | 用途                      |
| ------------ | --------------- | ------------------------- |
| `docker`     | 全部            | 所有命令                  |
| `sh`         | macOS 与 Linux  | 构建并运行 Dockerfile     |
| `powershell` | Windows         | 构建并运行 Dockerfile     |

`sh` 与 Windows PowerShell 为系统自带。请安装附带 Compose v2（即 `docker compose` 子命令）的 Docker。本插件
不使用旧版的独立程序 `docker-compose`。

- **macOS：** 安装 Docker Desktop（`brew install --cask docker`），或提供 `docker` 命令的其他引擎，例如
  OrbStack 或 Colima。
- **Linux：** 按 docs.docker.com/engine/install 安装 Docker Engine 与 Compose 插件，例如 `docker-ce` 与
  `docker-compose-plugin` 软件包。请将您的用户加入 `docker` 组，以便无需 `sudo` 即可使用 `docker`。
- **Windows：** 安装 Docker Desktop，例如执行 `winget install Docker.DockerDesktop`。

使用这些命令前，Docker 守护进程须已在运行。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| Docker：构建镜像 | 保存全部文件，在终端中于项目目录执行 `docker build -t <标签> .`。 |
| Docker：运行镜像… | 在终端中执行 `docker run --rm -it <镜像>`。容器停止后即被删除。 |
| Docker：构建并运行 Dockerfile | 保存当前文件，以该文件所在目录为构建上下文构建镜像，然后以 `docker run --rm -it` 运行该镜像。 |
| Docker：启动 Compose 服务 | 保存全部文件，在终端中于项目目录执行 `docker compose up -d`。 |
| Docker：停止并移除 Compose 服务 | 执行 `docker compose down`，停止并删除各服务的容器与网络，保留数据卷。 |
| Docker：查看 Compose 日志 | 执行 `docker compose logs -f`。按 Ctrl+C 停止跟踪。 |
| Docker：查看 Compose 服务状态 | 执行 `docker compose ps`。 |

所有命令均在终端中运行，因此可以查看进度，也可以在运行中的容器里输入内容。

**可用范围。** 「构建镜像」要求项目目录中存在 `Dockerfile`。Compose 相关命令要求项目目录中存在
`compose.yaml`、`compose.yml`、`docker-compose.yml` 或 `docker-compose.yaml`。「运行镜像」要求项目目录中存在
上述任一文件。「构建并运行 Dockerfile」适用于 Dockerfile 文档（`Dockerfile`、`Containerfile`、`Dockerfile.*`
与 `*.dockerfile`），并位于文件、标签与编辑区的右键菜单中。「构建镜像」「启动 Compose 服务」与「停止并移除
Compose 服务」位于文件树的目录右键菜单中。

**运行时输入。** 「构建镜像」询问镜像标签，例如 `myapp:latest`，「运行镜像」询问要运行的镜像。这些值按项目
记住。如需修改，请在选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）。

**问题。** 构建失败时，Docker 会输出出错指令所在的 Dockerfile 与行号，例如 `Dockerfile:3`。这类行在终端中会
成为链接。按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开该 Dockerfile 并跳转到该行。

### 已知限制

- 「构建镜像」始终构建项目目录中的 `Dockerfile`，并以项目目录为构建上下文。构建其他 Dockerfile 时，请使用
  「构建并运行 Dockerfile」，或在终端中执行 `docker build`。
- 「构建并运行 Dockerfile」以 Dockerfile 自身所在的目录为构建上下文。位于子目录中、需要复制项目根目录文件的
  Dockerfile，请在终端中执行 `docker build`。
- 「运行镜像」与「构建并运行 Dockerfile」不发布端口、不挂载数据卷，也不设置环境变量。如需这些设置，请写在
  Compose 文件中，或在终端中执行 `docker run`。
- 「构建并运行 Dockerfile」构建的镜像没有标签，在 `docker images` 中显示为 `<none>`，可用 `docker image prune`
  删除。
- Compose 文件须位于项目目录中，并使用上述四个标准名称之一。不支持其他文件名与 profile。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Docker。
