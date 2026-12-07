# JavaScript & TypeScript

Run JavaScript and TypeScript files with Node.js, run package scripts with the package manager the
project uses (npm, pnpm, Yarn or Bun, chosen from the lockfile) and type check TypeScript projects.
Winc already chooses a language server and a formatter for JavaScript and TypeScript, so
this plugin declares neither.

## Requirements

The plugin starts these programs:

| Program      | Platform        | Used for |
| ------------ | --------------- | -------- |
| `node`       | All             | Run File |
| `npm`        | macOS and Linux | Type Check, package commands in projects without another lockfile |
| `npm.cmd`    | Windows         | Type Check, package commands in projects without another lockfile |
| `pnpm`       | All             | Package commands in projects with `pnpm-lock.yaml` |
| `yarn`       | All             | Package commands in projects with `yarn.lock` |
| `bun`        | All             | Package commands in projects with `bun.lock` or `bun.lockb` |
| `sh`         | macOS and Linux | Chooses the package manager |
| `powershell` | Windows         | Chooses the package manager |

On Windows the package commands start `pnpm.exe` or `pnpm.cmd`, `yarn.exe` or `yarn.cmd`, and
`bun.exe` or `bun.cmd`, whichever is on `PATH`, so the `.cmd` permissions cover the shims that npm
and Corepack install. pnpm, Yarn and Bun are only needed in projects that use them.

Node.js includes npm. Install Node.js:

- **macOS:** `brew install node`, or the installer from nodejs.org.
- **Linux:** the distribution package, for example `sudo apt install nodejs npm`, or the binaries
  from nodejs.org. Distribution packages are often older than Node 22.18, which TypeScript files
  need.
- **Windows:** the installer from nodejs.org, or `winget install OpenJS.NodeJS.LTS`.

Type Check needs TypeScript in the project: `npm install --save-dev typescript`.

Install the other package managers only if your projects use them:

- **pnpm:** `npm install --global pnpm`, `corepack enable pnpm`, or `brew install pnpm` on macOS.
- **Yarn:** `corepack enable yarn` (Node.js includes Corepack up to version 24), or
  `npm install --global yarn`.
- **Bun:** `brew install oven-sh/bun/bun` on macOS, the install script from bun.sh on macOS and
  Linux, or `winget install Oven-sh.Bun` on Windows.

## Commands

| Command | What it does |
| ------- | ------------ |
| JavaScript: Run File | Saves the current file and runs `node <file>` in the terminal, from the file's folder. |
| JavaScript: Install Dependencies | Runs `npm install`, `pnpm install`, `yarn install` or `bun install`. |
| JavaScript: Test | Runs `npm test`, `pnpm test`, `yarn test` or `bun run test`. |
| JavaScript: Start | Runs `npm start`, `pnpm start`, `yarn start` or `bun run start`. |
| JavaScript: Build | Runs `npm run build`, `pnpm run build`, `yarn run build` or `bun run build`. |
| JavaScript: Run Script… | Asks for a script name and runs `<package manager> run <script>`. |
| TypeScript: Type Check | Runs `npm exec --no -- tsc --noEmit --pretty false` in the background and shows the errors in the editor. |

The package commands save all files first and run in the terminal from the project folder. They
print the command they run, for example `> pnpm run build`.

**Where they appear.** Run File is available for `.js`, `.mjs`, `.cjs`, `.ts`, `.mts` and `.cts`
files. It has the tab bar button, the shortcut `ctrl+alt+n` in JavaScript and TypeScript documents,
and an entry in the file, tab and editor menus. The package commands are available when the project
folder contains `package.json`, and Type Check when it contains `tsconfig.json`. All of them are in
the folder menu of the file tree.

**Run Script….** The script name is remembered for the project. Hold ⌥ (Alt on Windows and Linux)
while choosing the command to run another script.

**Type Check.** `--no` stops npm from downloading anything, so the command only uses the
TypeScript installed in the project. Errors such as `src/app.ts(3,7): error TS2322: …` appear as
diagnostics in the files. On Windows the same check runs as
`npm.cmd exec --no --call "tsc --noEmit --pretty false"`.

**Package managers.** The package commands look at the lockfile in the project folder, in this
order:

1. `pnpm-lock.yaml`: pnpm.
2. `yarn.lock`: Yarn.
3. `bun.lock` or `bun.lockb`: Bun.
4. Otherwise npm, the same as in projects with `package-lock.json` or no lockfile.

If the chosen program is not installed, the command stops with a message such as
`pnpm-lock.yaml found, but pnpm is not on PATH.` Bun runs `bun run test` and `bun run start`, so
the scripts in `package.json` run, not Bun's own test runner. The Bun plugin offers `bun test`.

Type Check always uses `npm exec`. It finds `tsc` in `node_modules/.bin`, which pnpm, Bun and the
default Yarn `node-modules` linker create. Yarn Plug'n'Play projects have no `node_modules`, so
run `yarn tsc --noEmit` in the terminal there.

## TypeScript files

Run File passes `.ts`, `.mts` and `.cts` files to Node.js, which removes the type annotations and
runs the code. This is on by default from Node.js 23.6, and from 22.18 in the 22 line. Older
versions stop with an error. Limits of this mode:

- Only syntax that can be erased runs. `enum`, `namespace` with code, parameter properties in
  constructors and `import x = require()` stop with `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`.
- Types are not checked. Use Type Check for that.
- `tsconfig.json` is ignored, so `paths` aliases and other compiler options have no effect.
- Imports must name the file with its extension, for example `import { f } from "./util.ts"`.
  Imports of types only need `import type`.
- `.tsx` files cannot run.
- Files inside `node_modules` are not processed.

## Problem locations

In the terminal output of Run File and the package commands, stack frames such as
`at main (/home/me/app/index.js:3:9)` become links. Hold ⌘ (Ctrl on Windows and Linux) and click to
open the file at that line.

## Known limits

- Package scripts cannot be listed in a menu. Use Run Script… for scripts other than test, start
  and build.
- Only the project folder is searched for a lockfile. If the open folder is one package of a
  workspace whose lockfile is in a parent folder, the commands use npm.
- The `packageManager` field in `package.json` is not read. The lockfile decides.
- In a remote project the commands run on the remote host, which needs Node.js installed.

## 中文

以 Node.js 运行 JavaScript 与 TypeScript 文件，以项目所用的包管理器（按锁文件在 npm、pnpm、Yarn 与 Bun 中选用）
运行项目脚本，并对 TypeScript 项目进行类型检查。Winc 已经为
JavaScript 与 TypeScript 自动选择语言服务器与格式化工具，因此本插件不声明这两项。

### 所需程序

本插件会启动以下程序：

| 程序         | 系统           | 用途 |
| ------------ | -------------- | ---- |
| `node`       | 全部           | 运行文件 |
| `npm`        | macOS 与 Linux | 类型检查，以及没有其他锁文件的项目中的包管理命令 |
| `npm.cmd`    | Windows        | 类型检查，以及没有其他锁文件的项目中的包管理命令 |
| `pnpm`       | 全部           | 含有 `pnpm-lock.yaml` 的项目中的包管理命令 |
| `yarn`       | 全部           | 含有 `yarn.lock` 的项目中的包管理命令 |
| `bun`        | 全部           | 含有 `bun.lock` 或 `bun.lockb` 的项目中的包管理命令 |
| `sh`         | macOS 与 Linux | 选择包管理器 |
| `powershell` | Windows        | 选择包管理器 |

在 Windows 上，包管理命令启动 `PATH` 中的 `pnpm.exe` 或 `pnpm.cmd`、`yarn.exe` 或 `yarn.cmd`、`bun.exe` 或
`bun.cmd`，因此 `.cmd` 权限覆盖 npm 与 Corepack 安装的启动脚本。只有使用 pnpm、Yarn 或 Bun 的项目才需要安装相应程序。

Node.js 自带 npm。Node.js 的安装方式如下：

- **macOS：** 执行 `brew install node`，或使用 nodejs.org 提供的安装程序。
- **Linux：** 使用发行版的软件包，例如执行 `sudo apt install nodejs npm`，或使用 nodejs.org 提供的二进制文件。
  发行版的软件包往往低于运行 TypeScript 文件所需的 Node 22.18。
- **Windows：** 使用 nodejs.org 提供的安装程序，或执行 `winget install OpenJS.NodeJS.LTS`。

类型检查要求项目中安装了 TypeScript：`npm install --save-dev typescript`。

其他包管理器只在项目使用时才需要安装：

- **pnpm：** 执行 `npm install --global pnpm` 或 `corepack enable pnpm`，在 macOS 上也可以执行 `brew install pnpm`。
- **Yarn：** 执行 `corepack enable yarn`（Node.js 24 及更早的版本自带 Corepack），或执行 `npm install --global yarn`。
- **Bun：** 在 macOS 上执行 `brew install oven-sh/bun/bun`，在 macOS 与 Linux 上也可以使用 bun.sh 提供的安装脚本，
  在 Windows 上执行 `winget install Oven-sh.Bun`。

### 命令

| 命令 | 作用 |
| ---- | ---- |
| JavaScript：运行文件 | 保存当前文件，在终端中从文件所在目录执行 `node <文件>`。 |
| JavaScript：安装依赖 | 执行 `npm install`、`pnpm install`、`yarn install` 或 `bun install`。 |
| JavaScript：测试 | 执行 `npm test`、`pnpm test`、`yarn test` 或 `bun run test`。 |
| JavaScript：启动 | 执行 `npm start`、`pnpm start`、`yarn start` 或 `bun run start`。 |
| JavaScript：构建 | 执行 `npm run build`、`pnpm run build`、`yarn run build` 或 `bun run build`。 |
| JavaScript：运行脚本… | 询问脚本名称，然后执行 `<包管理器> run <脚本>`。 |
| TypeScript：类型检查 | 在后台执行 `npm exec --no -- tsc --noEmit --pretty false`，并在编辑器中显示错误。 |

包管理命令先保存全部文件，再在终端中从项目目录运行，并先显示所执行的命令，例如 `> pnpm run build`。

**可用范围。** 「运行文件」适用于 `.js`、`.mjs`、`.cjs`、`.ts`、`.mts` 与 `.cts` 文件，提供标签栏按钮、
JavaScript 与 TypeScript 文档中的快捷键 `ctrl+alt+n`，以及文件、标签与编辑区右键菜单中的菜单项。项目目录中
含有 `package.json` 时包管理命令可用，含有 `tsconfig.json` 时类型检查可用。这些命令均位于文件树的目录右键菜单中。

**运行脚本…。** 脚本名称按项目记住。选择命令时按住 ⌥（Windows 与 Linux 上为 Alt）即可运行其他脚本。

**类型检查。** `--no` 禁止 npm 下载任何内容，因此该命令只使用项目中安装的 TypeScript。形如
`src/app.ts(3,7): error TS2322: …` 的错误作为诊断显示在相应文件中。在 Windows 上，同一检查以
`npm.cmd exec --no --call "tsc --noEmit --pretty false"` 运行。

**包管理器。** 包管理命令按以下顺序查看项目目录中的锁文件：

1. `pnpm-lock.yaml`：使用 pnpm。
2. `yarn.lock`：使用 Yarn。
3. `bun.lock` 或 `bun.lockb`：使用 Bun。
4. 以上均不存在时使用 npm，与含有 `package-lock.json` 或没有锁文件的项目相同。

所选程序未安装时，命令显示 `pnpm-lock.yaml found, but pnpm is not on PATH.` 这类提示后停止。使用 Bun 时执行
`bun run test` 与 `bun run start`，因此运行的是 `package.json` 中的脚本，而不是 Bun 自带的测试运行器。`bun test`
由 Bun 插件提供。

类型检查始终使用 `npm exec`。它在 `node_modules/.bin` 中查找 `tsc`，pnpm、Bun 以及 Yarn 默认的 `node-modules`
链接方式都会创建该目录。Yarn Plug'n'Play 项目没有 `node_modules`，请在终端中执行 `yarn tsc --noEmit`。

### TypeScript 文件

「运行文件」将 `.ts`、`.mts` 与 `.cts` 文件交给 Node.js，由其去除类型注解后运行。Node.js 23.6 起默认启用此功能，
22 系列自 22.18 起默认启用。更早的版本会报错退出。此模式有以下限制：

- 只能运行可以直接去除的语法。`enum`、含有代码的 `namespace`、构造函数中的参数属性以及
  `import x = require()` 会以 `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` 报错退出。
- 不检查类型，请使用类型检查。
- 不读取 `tsconfig.json`，因此 `paths` 别名等编译选项不起作用。
- 导入时须写出带扩展名的文件名，例如 `import { f } from "./util.ts"`。只导入类型时须使用 `import type`。
- 无法运行 `.tsx` 文件。
- 不处理 `node_modules` 中的文件。

### 问题位置

在「运行文件」与包管理命令的终端输出中，形如 `at main (/home/me/app/index.js:3:9)` 的调用栈行会成为链接。
按住 ⌘（Windows 与 Linux 上为 Ctrl）点击即可打开文件并跳转到该行。

### 已知限制

- 无法在菜单中列出项目脚本。test、start 与 build 以外的脚本请使用「运行脚本…」。
- 只在项目目录中查找锁文件。打开的目录是某个工作区中的一个包、锁文件位于上级目录时，命令使用 npm。
- 不读取 `package.json` 中的 `packageManager` 字段，由锁文件决定。
- 在远程项目中，命令在远程主机上运行，远程主机须安装 Node.js。
