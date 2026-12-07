# GitHub

Work with github.com from Winc: publish a project as a new repository, open the repository, the
current file, a pull request, issues or actions in the browser, and share code as a gist.

Only github.com is supported. GitHub Enterprise Server and other hosts are not.

## Requirements

| Program    | Used for                                   | macOS and Linux                         | Windows                          |
| ---------- | ------------------------------------------ | --------------------------------------- | -------------------------------- |
| git        | every command                              | `xcode-select --install` or `brew install git`, `sudo apt install git` | `winget install --id Git.Git` |
| curl       | publishing and gists                       | included in macOS, `sudo apt install curl` | not needed                     |
| sh         | runs the commands                          | included                                | not needed                       |
| PowerShell | runs the commands                          | not needed                              | included in Windows              |

Winc starts `sh` on macOS and Linux and `powershell` on Windows, and these run git and curl. On
Linux, opening the browser uses `xdg-open`.

### Access token

Publishing and gists call the GitHub API with a token saved in the plugin settings. The token is
kept in the system credential store and is passed to curl through standard input, so it never
appears on a command line.

Create a token at <https://github.com/settings/tokens>:

- **Fine-grained token:** repository access "All repositories" with the Administration permission
  set to "Read and write" for publishing, and the Gists account permission set to "Read and write"
  for gists.
- **Classic token:** the `repo` scope for publishing (or `public_repo` for public repositories
  only) and the `gist` scope for gists.

Pushing never uses this token. It uses your own Git credentials, the credential helper for HTTPS
remotes or your SSH key for SSH remotes, so set those up as for any other GitHub repository.

## Commands

The repository commands are available when the project folder contains `.git`. Publish to GitHub
needs an open project. The gist commands work on any saved file.

| Command                    | What it does                                                                 |
| -------------------------- | ---------------------------------------------------------------------------- |
| Publish to GitHub          | Asks for a name, visibility and description, then creates the repository and pushes. See below |
| Open Repository on GitHub  | Opens the repository page                                                   |
| Open File on GitHub        | Opens the current file at the cursor line, linked to the current commit so the link stays valid. Also in the tab and editor menus |
| Create Pull Request        | Pushes the current branch when it has no upstream, then opens the compare page for a new pull request. Runs in the terminal so Git can ask for credentials |
| Open Issues on GitHub      | Opens the issues page                                                       |
| Open Actions on GitHub     | Opens the Actions page                                                      |
| Create Gist from Selection | Uploads the selected text as a gist named after the current file. Also in the editor menu when text is selected |
| Create Gist from File      | Uploads the whole file as a gist. Also in the tab and file tree menus       |

Owner and repository are read from the `origin` remote. HTTPS, `git@github.com:owner/repo` and
`ssh://` forms are understood, with or without `.git`. Any other remote gives a clear error.

### Publish to GitHub

Runs in the terminal after a confirmation:

1. Stops if the project already has an `origin` remote.
2. Runs `git init` when the project has no `.git`.
3. Commits all files as "Initial commit" when there is no commit yet. Check `.gitignore` before
   publishing so that secrets and build output stay out.
4. Creates the repository. An empty name uses the project folder name, with characters GitHub
   does not allow replaced by `-`.
5. Adds `origin` with an HTTPS or SSH URL, following the Remote protocol setting, and runs
   `git push -u origin HEAD`.

Name, visibility and description are asked every time. If GitHub refuses the request, the message
from GitHub is shown, for example "Bad credentials" or "name already exists on this account".

### Gists

Both gist commands ask whether the gist is public and confirm before uploading. Secret gists are
unlisted, but anyone with the link can open them. When the gist is created, its link is copied to
the clipboard and opened in the browser.

## Settings

| Setting                       | Default | Description                                         |
| ----------------------------- | ------- | --------------------------------------------------- |
| Access token                  | not set | The token described above                           |
| Default repository visibility | Private | Preselected when publishing                         |
| Remote protocol               | HTTPS   | HTTPS or SSH URL for the `origin` of a published project |

## Known limits

- github.com only.
- Open File on GitHub needs the file to be committed and the current commit to be on a remote
  branch, otherwise GitHub would show a missing page. The command says so instead.
- Create Pull Request compares the branch with the default branch of the repository. Pushing new
  commits to a branch that already has an upstream is left to you.
- Gist content drops control characters other than tab, form feed and line breaks. Binary files
  cannot be uploaded.
- In remote and WSL projects, git and curl must be installed on the remote host, and the browser
  opens on that host, so the browser commands are meant for local projects.
- PowerShell 5.1 or later is required on Windows.

---

# 中文

在 Winc 中使用 github.com：将项目发布为新仓库，在浏览器中打开仓库、当前文件、拉取请求、议题或 Actions，以及将代码分享为 Gist。

仅支持 github.com，不支持 GitHub Enterprise Server 及其他托管服务。

## 所需软件

| 程序       | 用途               | macOS 与 Linux                          | Windows                          |
| ---------- | ------------------ | --------------------------------------- | -------------------------------- |
| git        | 所有命令           | `xcode-select --install` 或 `brew install git`，`sudo apt install git` | `winget install --id Git.Git` |
| curl       | 发布与 Gist        | macOS 已自带，`sudo apt install curl`    | 不需要                           |
| sh         | 运行命令           | 系统自带                                | 不需要                           |
| PowerShell | 运行命令           | 不需要                                  | Windows 自带                     |

Winc 在 macOS 和 Linux 上启动 `sh`，在 Windows 上启动 `powershell`，再由它们运行 git 和 curl。在 Linux 上通过 `xdg-open` 打开浏览器。

### 访问令牌

发布和 Gist 使用插件设置中保存的令牌调用 GitHub API。令牌保存在系统凭据存储中，并通过标准输入传给 curl，因此不会出现在命令行中。

在 <https://github.com/settings/tokens> 创建令牌：

- **细粒度令牌：** 仓库访问范围选择「All repositories」，发布需要将 Administration 权限设为「Read and write」，Gist 需要将 Gists 账户权限设为「Read and write」。
- **经典令牌：** 发布需要 `repo` 范围（仅发布公开仓库时可使用 `public_repo`），Gist 需要 `gist` 范围。

推送从不使用此令牌，而是使用您自己的 Git 凭据：HTTPS 远程地址使用凭据助手，SSH 远程地址使用 SSH 密钥。请按使用其他 GitHub 仓库的方式预先配置。

## 命令

项目目录中含有 `.git` 时，仓库相关命令可用。「发布到 GitHub」需要已打开项目。Gist 命令适用于任何已保存的文件。

| 命令                  | 作用                                                                          |
| --------------------- | ----------------------------------------------------------------------------- |
| 发布到 GitHub         | 询问名称、可见性和说明，然后创建仓库并推送，详见下文                            |
| 在 GitHub 上打开仓库  | 打开仓库主页                                                                  |
| 在 GitHub 上打开文件  | 打开当前文件并定位到光标所在行，链接指向当前提交，因此链接长期有效。标签和编辑区的右键菜单中也提供此命令 |
| 创建拉取请求          | 当前分支没有上游分支时先推送，然后打开新建拉取请求的比较页面。在终端中运行，以便 Git 询问凭据 |
| 在 GitHub 上打开议题  | 打开议题页面                                                                  |
| 在 GitHub 上打开 Actions | 打开 Actions 页面                                                          |
| 以所选内容创建 Gist   | 将所选文本上传为以当前文件命名的 Gist。有选中文本时，编辑区的右键菜单中也提供此命令 |
| 以文件创建 Gist       | 将整个文件上传为 Gist。标签和文件树的右键菜单中也提供此命令                     |

所有者和仓库名称取自 `origin` 远程地址，支持 HTTPS、`git@github.com:owner/repo` 和 `ssh://` 形式，带或不带 `.git` 均可。其他远程地址会给出明确的错误提示。

### 发布到 GitHub

确认后在终端中运行：

1. 项目已有 `origin` 远程地址时停止。
2. 项目没有 `.git` 时运行 `git init`。
3. 尚无提交时，将全部文件提交为「Initial commit」。发布前请检查 `.gitignore`，避免提交机密信息和构建产物。
4. 创建仓库。名称留空时使用项目文件夹的名称，GitHub 不允许的字符替换为 `-`。
5. 按「远程地址协议」设置以 HTTPS 或 SSH 地址添加 `origin`，然后运行 `git push -u origin HEAD`。

每次运行都会询问名称、可见性和说明。GitHub 拒绝请求时显示 GitHub 返回的信息，例如「Bad credentials」或「name already exists on this account」。

### Gist

两个 Gist 命令都会询问是否公开，并在上传前请求确认。秘密 Gist 不公开列出，但任何获得链接的人均可查看。创建完成后，Gist 链接会复制到剪贴板并在浏览器中打开。

## 设置

| 设置           | 默认值 | 说明                                     |
| -------------- | ------ | ---------------------------------------- |
| 访问令牌       | 未设置 | 见上文                                   |
| 默认仓库可见性 | 私有   | 发布时预先选定的可见性                   |
| 远程地址协议   | HTTPS  | 已发布项目的 `origin` 使用 HTTPS 或 SSH 地址 |

## 已知限制

- 仅支持 github.com。
- 「在 GitHub 上打开文件」要求文件已提交，且当前提交已位于某个远程分支上，否则 GitHub 会显示页面不存在。此时命令会给出提示。
- 「创建拉取请求」将当前分支与仓库的默认分支比较。已有上游分支时，新提交须由您自行推送。
- Gist 内容会去掉制表符、换页符和换行符以外的控制字符。无法上传二进制文件。
- 在远程项目和 WSL 项目中，git 和 curl 须安装在远程主机上，浏览器也在该主机上打开，因此浏览器相关命令适用于本机项目。
- Windows 上需要 PowerShell 5.1 或更高版本。
