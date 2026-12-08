# GitLab

Work with GitLab.com or a self-managed GitLab from Winc: publish a project as a new GitLab project,
clone one of your projects, open the project, the current file, its blame, the current commit,
merge requests, issues, pipelines or releases in the browser, copy a permalink to the current line,
check out a merge request, and share code as a snippet.

## Requirements

| Program    | Used for                                   | macOS and Linux                         | Windows                          |
| ---------- | ------------------------------------------ | --------------------------------------- | -------------------------------- |
| git        | every command                              | `xcode-select --install` or `brew install git`, `sudo apt install git` | `winget install --id Git.Git` |
| curl       | publishing and snippets                    | included in macOS, `sudo apt install curl` | not needed                     |
| glab       | cloning, and optional for the merge request of the current branch and checking out merge requests | `brew install glab`, the packages listed at gitlab.com/gitlab-org/cli | `winget install --id GLab.GLab` |
| sh         | runs the commands                          | included                                | not needed                       |
| PowerShell | runs the commands                          | not needed                              | included in Windows              |

Winc starts `sh` on macOS and Linux and `powershell` on Windows, and these run git, curl and glab.
On Linux, opening the browser uses `xdg-open`. Clone Project from GitLab needs the GitLab CLI,
signed in with `glab auth login` to the instance URL. For the other commands it is optional: when it
is installed and signed in, two of them use it as described below. It keeps its own sign-in and
never sees the token from the plugin settings.

### Instance URL

The GitLab instance URL setting is `https://gitlab.com` by default. For a self-managed GitLab, set
it to the address you open in the browser, for example `https://gitlab.example.com`, including the
path when GitLab runs under one, such as `https://example.com/gitlab`.

- Publishing, snippets and cloning always use this address.
- The browser commands read the host of the `origin` remote. A remote on the same host as the
  instance URL uses the instance URL, with its port and path. A remote on another host whose name
  contains `gitlab`, such as `gitlab.example.org`, opens `https://<host>`. Other hosts give a clear
  error.

### Access token

Publishing and snippets call the GitLab API with a token saved in the plugin settings. The token is
kept in the system credential store and is passed to curl through standard input, so it never
appears on a command line. It is only sent to the instance URL, never to a host taken from a
remote, and only over HTTPS. Redirects are not followed.

Create a personal access token under **Edit profile > Access tokens** with the `api` scope, for
example at <https://gitlab.com/-/user_settings/personal_access_tokens>. Creating a project in a
group needs at least the Developer role in that group, or whatever the group allows for project
creation.

Pushing never uses this token. It uses your own Git credentials, the credential helper for HTTPS
remotes or your SSH key for SSH remotes, so set those up as for any other GitLab project.

## Commands

The project commands are available when the project folder contains `.git` and the `origin`
remote, or any remote when there is no `origin`, is on the host of the instance URL or on a host
whose name contains `gitlab`. Publish to GitLab needs an open project. Clone Project from GitLab
works with or without an open project. The snippet commands work on any saved file.

| Command                              | What it does                                                       |
| ------------------------------------ | ------------------------------------------------------------------ |
| Publish to GitLab                    | Asks for a name, group, visibility and description, then creates the project and pushes. See below |
| Clone Project from GitLab            | Asks for one of your projects and a parent folder, clones the project there and opens it. See below |
| Open Project on GitLab               | Opens the project page                                             |
| Open File on GitLab                  | Opens the current file at the cursor line, linked to the current commit so the link stays valid. Also in the tab and editor menus |
| Copy GitLab Permalink                | Copies the same link to the clipboard instead of opening it. Also in the tab and editor menus |
| Open Blame on GitLab                 | Opens the blame view of the current file at the cursor line, for the current commit. Also in the tab and editor menus |
| Open Commit on GitLab                | Opens the current commit                                           |
| Create Merge Request                 | Pushes the current branch when it has no upstream, then opens the new merge request page with the branch as the source. Runs in the terminal so Git can ask for credentials |
| Open Merge Request for Current Branch | Opens the merge request of the current branch with `glab mr view --web`. Without glab, or when glab finds none, opens the merge request list filtered by the branch |
| Open Merge Requests on GitLab        | Opens the merge request list                                       |
| Check Out Merge Request              | Asks for a merge request number and checks it out in the terminal with `glab mr checkout`. Without a signed in glab, fetches `merge-requests/<number>/head` from `origin` into a local branch `mr-<number>` and checks it out |
| Open Issues on GitLab                | Opens the issues page                                              |
| New Issue on GitLab                  | Opens the page for a new issue                                     |
| Open Pipelines on GitLab             | Opens the CI/CD pipelines page                                     |
| Open Releases on GitLab              | Opens the releases page                                            |
| Create Snippet from Selection        | Uploads the selected text as a personal snippet named after the current file. Also in the editor menu when text is selected |
| Create Snippet from File             | Uploads the whole file as a personal snippet. Also in the tab and file tree menus |

The project menu, opened from the project name, has Publish to GitLab, Open Project, Create Merge
Request, Open Merge Request for Current Branch, Open Issues and Open Pipelines, grouped under
GitLab. The other commands are in the command palette.

The project path is read from the `origin` remote, with any number of groups, for example
`group/subgroup/project`. HTTPS, `git@host:group/project` and `ssh://` forms are understood, with or
without `.git`, including `altssh.gitlab.com` on port 443.

### Publish to GitLab

Runs in the terminal after a confirmation:

1. Stops if the project already has an `origin` remote.
2. Runs `git init` when the project has no `.git`.
3. Commits all files as "Initial commit" when there is no commit yet. Check `.gitignore` before
   publishing so that secrets and build output stay out.
4. Creates the project in the group you enter, or in your personal namespace when the group is
   empty. An empty name uses the project folder name, with characters GitLab does not allow
   replaced by `-`. The name is also the project path.
5. Adds `origin` with the HTTPS or SSH URL that GitLab reports, following the Remote protocol
   setting, and runs `git push -u origin HEAD`.

Name, group, visibility and description are asked every time. If GitLab refuses the request, the
message from GitLab is shown, for example "401 Unauthorized" or "has already been taken".

### Clone Project from GitLab

Runs in the background:

1. The Project menu lists the projects you own on the instance with
   `glab repo list --mine --output json`, the 100 most recently active, each with its description
   when that is short. Projects of groups you are only a member of are not listed.
2. The parent folder starts at your home folder and is remembered for the project.
3. Stops if the parent folder already has a file or folder with the path name of the project.
4. Clones with `glab repo clone` into a new folder named after the project path, over the Git
   protocol chosen for glab (`glab config get git_protocol`). Over HTTPS, Git signs in through
   glab for this clone, so private projects need no other Git credentials. A fork of yours also
   gets an `upstream` remote for its parent.
5. Opens the clone in this window when no folder is open, otherwise in a new window.

Over SSH, your SSH key must already work with the instance, because a background run cannot
answer a passphrase or host key prompt.

### Snippets

Both snippet commands ask for the visibility, private, internal or public, and confirm before
uploading. When the snippet is created, its link is copied to the clipboard and opened in the
browser.

## Settings

| Setting                    | Default              | Description                                          |
| -------------------------- | -------------------- | ---------------------------------------------------- |
| Access token               | not set              | The token described above                            |
| GitLab instance URL        | `https://gitlab.com` | The GitLab used for publishing, snippets, cloning and remotes on its host |
| Default project visibility | Private              | Preselected when publishing                          |
| Remote protocol            | HTTPS                | HTTPS or SSH URL for the `origin` of a published project |

## Known limits

- Open File, Copy Permalink and Open Blame need the file to be committed and the current commit to
  be on a remote branch, otherwise GitLab would show a missing page. The commands say so instead.
  The same holds for Open Commit.
- The links point to the cursor line. A range of lines from a selection is not linked.
- A self-managed GitLab whose SSH host differs from its web host, and whose name does not contain
  `gitlab`, is not recognized from an SSH remote. Use an HTTPS remote for such a project.
- Create Merge Request targets the default branch of the project. Pushing new commits to a branch
  that already has an upstream is left to you.
- Check Out Merge Request without glab cannot update an existing `mr-<number>` branch that has
  diverged. Delete or rename that branch first.
- Snippet content drops control characters other than tab, form feed and line breaks. Binary files
  cannot be uploaded. Creating snippets needs GitLab 13.5 or later.
- Clone Project from GitLab needs a GitLab CLI whose `repo list` has `--output json`. It lists only
  the 100 most recently active projects you own.
- In remote and WSL projects, git and curl must be installed on the remote host, and the browser
  opens on that host, so the browser commands are meant for local projects. Cloning runs glab there
  too, and the clone opens on that host. The parent folder does not start at the home folder there,
  so choose one.
- PowerShell 5.1 or later is required on Windows.

---

# 中文

在 Winc 中使用 GitLab.com 或自托管的 GitLab：将项目发布为新的 GitLab 项目，克隆您的项目，在浏览器中打开项目、当前文件、文件的 Blame、当前提交、合并请求、议题、流水线或发布，复制指向当前行的永久链接，检出合并请求，以及将代码分享为代码片段。

## 所需软件

| 程序       | 用途               | macOS 与 Linux                          | Windows                          |
| ---------- | ------------------ | --------------------------------------- | -------------------------------- |
| git        | 所有命令           | `xcode-select --install` 或 `brew install git`，`sudo apt install git` | `winget install --id Git.Git` |
| curl       | 发布与代码片段     | macOS 已自带，`sudo apt install curl`    | 不需要                           |
| glab       | 克隆项目，另可选用于当前分支的合并请求和检出合并请求 | `brew install glab`，或 gitlab.com/gitlab-org/cli 列出的软件包 | `winget install --id GLab.GLab` |
| sh         | 运行命令           | 系统自带                                | 不需要                           |
| PowerShell | 运行命令           | 不需要                                  | Windows 自带                     |

Winc 在 macOS 和 Linux 上启动 `sh`，在 Windows 上启动 `powershell`，再由它们运行 git、curl 和 glab。在 Linux 上通过 `xdg-open` 打开浏览器。「从 GitLab 克隆项目」需要 GitLab CLI，并已通过 `glab auth login` 登录到实例地址。对于其他命令，GitLab CLI 为可选程序：已安装并登录时，下文所述的两个命令会使用它。glab 使用自己的登录信息，不会获得插件设置中的令牌。

### 实例地址

「GitLab 实例地址」设置默认为 `https://gitlab.com`。使用自托管的 GitLab 时，请将其设为在浏览器中打开的地址，例如 `https://gitlab.example.com`。GitLab 部署在子路径下时请包含该路径，例如 `https://example.com/gitlab`。

- 发布、代码片段和克隆始终使用此地址。
- 浏览器相关命令读取 `origin` 远程地址的主机。与实例地址位于同一主机的远程地址使用实例地址及其端口和路径。主机名称中含有 `gitlab` 的其他主机（例如 `gitlab.example.org`）打开 `https://<主机>`。其他主机会给出明确的错误提示。

### 访问令牌

发布和代码片段使用插件设置中保存的令牌调用 GitLab API。令牌保存在系统凭据存储中，并通过标准输入传给 curl，因此不会出现在命令行中。令牌只通过 HTTPS 发送到实例地址，不会发送到取自远程地址的主机，也不会跟随重定向。

在「编辑个人资料 → 访问令牌」中创建具有 `api` 范围的个人访问令牌，例如在 <https://gitlab.com/-/user_settings/personal_access_tokens>。在群组中创建项目需要该群组中至少 Developer 角色，或者满足该群组对创建项目的要求。

推送从不使用此令牌，而是使用您自己的 Git 凭据：HTTPS 远程地址使用凭据助手，SSH 远程地址使用 SSH 密钥。请按使用其他 GitLab 项目的方式预先配置。

## 命令

项目目录中含有 `.git`，且 `origin` 远程地址（没有 `origin` 时为任一远程地址）位于实例地址的主机或名称中含有 `gitlab` 的主机时，项目相关命令可用。「发布到 GitLab」需要已打开项目。「从 GitLab 克隆项目」无论是否打开项目均可使用。代码片段命令适用于任何已保存的文件。

| 命令                      | 作用                                                                          |
| ------------------------- | ----------------------------------------------------------------------------- |
| 发布到 GitLab             | 询问名称、群组、可见性和说明，然后创建项目并推送，详见下文                      |
| 从 GitLab 克隆项目        | 询问要克隆的项目和上级文件夹，将项目克隆到该文件夹中并打开，详见下文              |
| 在 GitLab 上打开项目      | 打开项目主页                                                                  |
| 在 GitLab 上打开文件      | 打开当前文件并定位到光标所在行，链接指向当前提交，因此链接长期有效。标签和编辑区的右键菜单中也提供此命令 |
| 复制 GitLab 永久链接      | 将同一链接复制到剪贴板，而不是打开它。标签和编辑区的右键菜单中也提供此命令      |
| 在 GitLab 上查看 Blame    | 打开当前文件在当前提交下的 Blame 视图，并定位到光标所在行。标签和编辑区的右键菜单中也提供此命令 |
| 在 GitLab 上打开当前提交  | 打开当前提交的页面                                                            |
| 创建合并请求              | 当前分支没有上游分支时先推送，然后打开以该分支为源分支的新建合并请求页面。在终端中运行，以便 Git 询问凭据 |
| 打开当前分支的合并请求    | 通过 `glab mr view --web` 打开当前分支的合并请求。未安装 glab 或 glab 未找到合并请求时，打开按该分支筛选的合并请求列表 |
| 在 GitLab 上打开合并请求列表 | 打开合并请求列表                                                           |
| 检出合并请求              | 询问合并请求编号，然后在终端中通过 `glab mr checkout` 检出。glab 未登录或未安装时，从 `origin` 获取 `merge-requests/<编号>/head` 到本地分支 `mr-<编号>` 并检出该分支 |
| 在 GitLab 上打开议题      | 打开议题页面                                                                  |
| 在 GitLab 上新建议题      | 打开新建议题的页面                                                            |
| 在 GitLab 上打开流水线    | 打开 CI/CD 流水线页面                                                         |
| 在 GitLab 上打开发布      | 打开发布页面                                                                  |
| 以所选内容创建代码片段    | 将所选文本上传为以当前文件命名的个人代码片段。有选中文本时，编辑区的右键菜单中也提供此命令 |
| 以文件创建代码片段        | 将整个文件上传为个人代码片段。标签和文件树的右键菜单中也提供此命令              |

从项目名称打开的项目菜单中提供「发布到 GitLab」「在 GitLab 上打开项目」「创建合并请求」「打开当前分支的合并请求」「在 GitLab 上打开议题」和「在 GitLab 上打开流水线」，归入 GitLab 子菜单。其他命令位于命令面板中。

项目路径取自 `origin` 远程地址，可以包含任意层级的群组，例如 `group/subgroup/project`。支持 HTTPS、`git@host:group/project` 和 `ssh://` 形式，带或不带 `.git` 均可，也支持使用 443 端口的 `altssh.gitlab.com`。

### 发布到 GitLab

确认后在终端中运行：

1. 项目已有 `origin` 远程地址时停止。
2. 项目没有 `.git` 时运行 `git init`。
3. 尚无提交时，将全部文件提交为「Initial commit」。发布前请检查 `.gitignore`，避免提交机密信息和构建产物。
4. 在所填写的群组中创建项目，群组留空时在您的个人命名空间中创建。名称留空时使用项目文件夹的名称，GitLab 不允许的字符替换为 `-`。名称同时用作项目路径。
5. 按「远程地址协议」设置，以 GitLab 返回的 HTTPS 或 SSH 地址添加 `origin`，然后运行 `git push -u origin HEAD`。

每次运行都会询问名称、群组、可见性和说明。GitLab 拒绝请求时显示 GitLab 返回的信息，例如「401 Unauthorized」或「has already been taken」。

### 从 GitLab 克隆项目

在后台运行：

1. 「项目」菜单通过 `glab repo list --mine --output json` 列出您在该实例上拥有的项目，即最近有活动的 100 个，说明较短时一并显示。不列出您仅是成员的群组中的项目。
2. 上级文件夹默认为主目录，并按项目记住。
3. 上级文件夹中已有与项目路径名称相同的文件或文件夹时停止。
4. 通过 `glab repo clone` 克隆到以项目路径名称命名的新文件夹，使用为 glab 选择的 Git 协议（`glab config get git_protocol`）。使用 HTTPS 时，Git 在这次克隆中通过 glab 登录，因此克隆私有项目无需另行配置 Git 凭据。您的派生项目还会添加指向上游项目的 `upstream` 远程地址。
5. 当前窗口没有打开文件夹时在当前窗口打开克隆的项目，否则在新窗口中打开。

使用 SSH 时，您的 SSH 密钥须已能访问该实例，因为后台运行无法回答密码短语或主机密钥的询问。

### 代码片段

两个代码片段命令都会询问可见性（私有、内部或公开），并在上传前请求确认。创建完成后，代码片段链接会复制到剪贴板并在浏览器中打开。

## 设置

| 设置           | 默认值               | 说明                                     |
| -------------- | -------------------- | ---------------------------------------- |
| 访问令牌       | 未设置               | 见上文                                   |
| GitLab 实例地址 | `https://gitlab.com` | 用于发布、代码片段、克隆以及该主机上的远程地址 |
| 默认项目可见性 | 私有                 | 发布时预先选定的可见性                   |
| 远程地址协议   | HTTPS                | 已发布项目的 `origin` 使用 HTTPS 或 SSH 地址 |

## 已知限制

- 「在 GitLab 上打开文件」「复制 GitLab 永久链接」和「在 GitLab 上查看 Blame」要求文件已提交，且当前提交已位于某个远程分支上，否则 GitLab 会显示页面不存在。此时命令会给出提示。「在 GitLab 上打开当前提交」同样如此。
- 链接指向光标所在行，不支持以选区指定的行范围。
- 自托管 GitLab 的 SSH 主机与网页主机不同，且名称中不含 `gitlab` 时，无法从 SSH 远程地址识别。此类项目请使用 HTTPS 远程地址。
- 「创建合并请求」以项目的默认分支为目标分支。已有上游分支时，新提交须由您自行推送。
- 未使用 glab 检出时，已存在且已分叉的 `mr-<编号>` 分支无法更新，请先删除或重命名该分支。
- 代码片段内容会去掉制表符、换页符和换行符以外的控制字符。无法上传二进制文件。创建代码片段需要 GitLab 13.5 或更高版本。
- 「从 GitLab 克隆项目」需要 `repo list` 支持 `--output json` 的 GitLab CLI，并且只列出您拥有的、最近有活动的 100 个项目。
- 在远程项目和 WSL 项目中，git 和 curl 须安装在远程主机上，浏览器也在该主机上打开，因此浏览器相关命令适用于本机项目。克隆同样在该主机上运行 glab，克隆的项目也在该主机上打开。上级文件夹在那里不会默认为主目录，请自行选择。
- Windows 上需要 PowerShell 5.1 或更高版本。
