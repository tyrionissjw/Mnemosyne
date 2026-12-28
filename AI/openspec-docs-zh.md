# OpenSpec 文档

> 来源：https://github.com/Fission-AI/OpenSpec（`docs-lab/`，commit a3a5b04）。MIT 许可证，详见本文件末尾。

## 目录


**开始**

- [安装](#p-installation)
  - [安装](#p-installation--install)
  - [使用你的 AI 助手安装](#p-installation--install-with-your-ai-assistant)
  - [包管理器](#p-installation--package-managers)
  - [检查是否成功](#p-installation--check-it-worked)
  - [安装选项](#p-installation--install-options)
  - [从 npm 切换到独立安装](#p-installation--switch-from-npm-to-the-standalone-install)
  - [更新](#p-installation--updating)
  - [卸载](#p-installation--uninstalling)
- [设置你的项目](#p-setup)
  - [选择 OpenSpec 的位置](#p-setup--pick-where-openspec-lives)
  - [初始化你的项目](#p-setup--initialize-your-project)
  - [init 会安装什么](#p-setup--what-init-installs)
- [快速开始](#p-quickstart)
  - [从空项目开始](#p-quickstart--start-from-an-empty-project)
  - [循环流程一览](#p-quickstart--the-loop-at-a-glance)
  - [不确定该问什么？从 `openspec` 开始](#p-quickstart--not-sure-what-to-ask-start-with-openspec)
  - [第 1 步：探索](#p-quickstart--step-1-explore)
  - [第 2 步：提议](#p-quickstart--step-2-propose)
  - [第 3 步：审查并修正计划](#p-quickstart--step-3-review-and-correct-the-plan)
  - [第 4 步：应用](#p-quickstart--step-4-apply)
  - [第 5 步：归档](#p-quickstart--step-5-archive)
  - [进一步深入](#p-quickstart--going-further)
  - [高级指南](#p-quickstart--advanced-guides)

**自定义**

- [概述](#p-customize)
  - [你可以自定义什么](#p-customize--what-you-can-customize)
  - [不确定该用哪个？](#p-customize--not-sure-which-to-use)
- [Profiles](#p-profiles)
  - [核心集合](#p-profiles--the-core-set)
  - [扩展集合：可选工作流](#p-profiles--expanding-the-set-optional-workflows)
  - [Delivery（在 2.0 中停用）](#p-profiles--delivery-retired-in-20)
  - [切换 profile](#p-profiles--switching-profiles)
- [项目配置](#p-project-config)
  - [工作原理](#p-project-config--how-it-works)
  - [字段](#p-project-config--the-fields)
  - [当 config.yaml 不够用时](#p-project-config--when-configyaml-isnt-enough)
- [生命周期操作](#p-lifecycle-actions)
  - [何时使用生命周期操作](#p-lifecycle-actions--when-to-use-lifecycle-actions)
  - [工作原理](#p-lifecycle-actions--how-it-works)
  - [设置你的第一个操作](#p-lifecycle-actions--set-up-your-first-action)
  - [你的 agent 会收到什么](#p-lifecycle-actions--what-your-agent-receives)
  - [操作何时运行](#p-lifecycle-actions--when-actions-run)
  - [可以实现什么](#p-lifecycle-actions--whats-possible)
  - [编写有效的操作](#p-lifecycle-actions--writing-effective-actions)
  - [须知](#p-lifecycle-actions--good-to-know)
- [Schema](#p-customize-schemas)
  - [Schema 存放位置](#p-customize-schemas--where-schemas-live)
  - [Schema 中包含什么](#p-customize-schemas--whats-in-a-schema)
  - [创建自定义 Schema](#p-customize-schemas--creating-your-own-custom-schema)
  - [编辑你的 fork](#p-customize-schemas--editing-your-fork)
  - [fork 是快照](#p-customize-schemas--a-fork-is-a-snapshot)
  - [共享 Schema](#p-customize-schemas--sharing-schemas)
- [预设](#p-presets)
  - [创建预设](#p-presets--create-a-preset)
  - [关联预设](#p-presets--link-a-preset)
  - [更新预设](#p-presets--update-presets)
  - [在另一台机器上获取预设](#p-presets--get-presets-on-another-machine)
  - [为变更选择预设](#p-presets--choose-a-preset-for-a-change)
  - [将预设与项目设置结合](#p-presets--combine-a-preset-with-your-projects-settings)
  - [停止使用预设](#p-presets--stop-using-presets)

**多仓库（beta）**

- [Store（beta）](#p-stores)
  - [何时需要一个 Store](#p-stores--when-you-need-one)
  - [设置 Store](#p-stores--set-up-a-store)
  - [设置类型](#p-stores--types-of-setups)
  - [使用 Store 时工件创建在哪里](#p-stores--where-artifacts-get-created-when-using-stores)
  - [将仓库的 specs 和 changes 移入 Store](#p-stores--move-a-repos-specs-and-changes-into-the-store)
  - [在 Store 中工作](#p-stores--work-in-the-store)
  - [从另一个 Store 读取 specs](#p-stores--read-specs-from-another-store)
  - [Beta 限制](#p-stores--beta-limits)
- [Worksets（beta）](#p-worksets)
  - [工作原理](#p-worksets--how-it-works)
  - [设置](#p-worksets--set-it-up)
  - [使用：一个变更，两个文件夹](#p-worksets--use-it-one-change-two-folders)
  - [开箱即用的工具](#p-worksets--tools-out-of-the-box)

**参考**

- [技能](#p-skills)
  - [openspec](#p-skills--openspec)
  - [openspec-explore](#p-skills--openspec-explore)
  - [openspec-propose](#p-skills--openspec-propose)
  - [openspec-apply-change](#p-skills--openspec-apply-change)
  - [openspec-update-change](#p-skills--openspec-update-change)
  - [openspec-sync-specs](#p-skills--openspec-sync-specs)
  - [openspec-archive-change](#p-skills--openspec-archive-change)
  - [openspec-new-change](#p-skills--openspec-new-change)
  - [openspec-continue-change](#p-skills--openspec-continue-change)
  - [openspec-ff-change](#p-skills--openspec-ff-change)
  - [openspec-verify-change](#p-skills--openspec-verify-change)
  - [openspec-bulk-archive-change](#p-skills--openspec-bulk-archive-change)
  - [openspec-onboard](#p-skills--openspec-onboard)
- [CLI](#p-cli)
  - [命令](#p-cli--commands)
  - [openspec init](#p-cli--openspec-init)
  - [openspec update](#p-cli--openspec-update)
  - [openspec config](#p-cli--openspec-config)
  - [openspec list](#p-cli--openspec-list)
  - [openspec show](#p-cli--openspec-show)
  - [openspec view](#p-cli--openspec-view)
  - [openspec validate](#p-cli--openspec-validate)
  - [openspec archive](#p-cli--openspec-archive)
  - [openspec new](#p-cli--openspec-new)
  - [openspec status](#p-cli--openspec-status)
  - [openspec instructions](#p-cli--openspec-instructions)
  - [openspec lifecycle](#p-cli--openspec-lifecycle)
  - [openspec templates](#p-cli--openspec-templates)
  - [openspec schemas](#p-cli--openspec-schemas)
  - [openspec schema](#p-cli--openspec-schema)
  - [openspec preset](#p-cli--openspec-preset)
  - [openspec store](#p-cli--openspec-store)
  - [openspec doctor](#p-cli--openspec-doctor)
  - [openspec context](#p-cli--openspec-context)
  - [openspec workset](#p-cli--openspec-workset)
  - [openspec version](#p-cli--openspec-version)
  - [openspec install](#p-cli--openspec-install)
  - [openspec feedback](#p-cli--openspec-feedback)
  - [openspec completion](#p-cli--openspec-completion)
  - [openspec change](#p-cli--openspec-change)
  - [openspec spec](#p-cli--openspec-spec)

**参考 / Schema**

- [概述](#p-schemas-index)
  - [可用 Schema](#p-schemas-index--available-schemas)
- [schema.yaml](#p-schemas-schema-yaml)
  - [位置](#p-schemas-schema-yaml--location)
  - [顶层字段](#p-schemas-schema-yaml--top-level-fields)
  - [工件字段](#p-schemas-schema-yaml--artifact-fields)
  - [Apply 字段](#p-schemas-schema-yaml--apply-fields)
  - [完整示例](#p-schemas-schema-yaml--complete-example)
  - [校验](#p-schemas-schema-yaml--validation)
- [spec-driven](#p-schemas-spec-driven)
  - [工件](#p-schemas-spec-driven--artifacts)
  - [起草顺序](#p-schemas-spec-driven--drafting-order)
  - [示例变更文件夹](#p-schemas-spec-driven--example-change-folder)
  - [proposal.md](#p-schemas-spec-driven--proposalmd)
  - [Delta specs（spec.md）](#p-schemas-spec-driven--delta-specs-specmd)
  - [design.md](#p-schemas-spec-driven--designmd)
  - [tasks.md](#p-schemas-spec-driven--tasksmd)
  - [Apply](#p-schemas-spec-driven--apply)
  - [schema.yaml](#p-schemas-spec-driven--schemayaml)

**参考 / 配置**

- [概述](#p-configuration-index)
- [项目配置（config.yaml）](#p-configuration-config-yaml)
  - [位置](#p-configuration-config-yaml--location)
  - [字段](#p-configuration-config-yaml--fields)
  - [示例](#p-configuration-config-yaml--example)
  - [旧名称](#p-configuration-config-yaml--legacy-names)
- [变更元数据（.openspec.yaml）](#p-configuration-change-metadata)
  - [位置](#p-configuration-change-metadata--location)
  - [字段](#p-configuration-change-metadata--fields)
  - [示例](#p-configuration-change-metadata--example)
  - [校验](#p-configuration-change-metadata--validation)
- [CLI 设置（config.json）](#p-configuration-config-json)
  - [位置](#p-configuration-config-json--location)
  - [字段](#p-configuration-config-json--fields)
  - [示例](#p-configuration-config-json--example)

**参考**

- [支持的工具](#p-supported-tools)
  - [技能存放位置](#p-supported-tools--where-skills-go)
  - [支持矩阵](#p-supported-tools--support-matrix)
  - [关联其他工具](#p-supported-tools--link-another-tool)
  - [各工具说明](#p-supported-tools--per-tool-notes)
- [术语表](#p-glossary)

**升级**

- [升级到 2.1](#p-upgrade-2-1)
  - [有哪些变化](#p-upgrade-2-1--whats-changing)
  - [你会看到什么](#p-upgrade-2-1--what-youll-see)
  - [保留在此项目中](#p-upgrade-2-1--keep-in-this-project)
  - [切换到全局](#p-upgrade-2-1--switch-to-global)
  - [如果脚本会设置你的仓库](#p-upgrade-2-1--if-a-script-sets-up-your-repos)
  - [更新之前](#p-upgrade-2-1--before-you-update)
- [升级到 2.0](#p-upgrade-to-2)
  - [变更内容](#p-upgrade-to-2--what-changes)
  - [升级项目](#p-upgrade-to-2--upgrade-a-project)
  - [update 会做什么](#p-upgrade-to-2--what-update-does)
  - [旧命令及其技能](#p-upgrade-to-2--old-commands-and-their-skills)
  - [你编辑过的命令文件](#p-upgrade-to-2--command-files-you-edited)
  - [你自定义过的技能](#p-upgrade-to-2--skills-you-customized)
  - [为已提交的链接配置 Windows](#p-upgrade-to-2--set-up-windows-for-committed-links)
  - [关联 OpenSpec 不支持的工具](#p-upgrade-to-2--link-a-tool-that-openspec-doesnt)
  - [使用混合版本的团队](#p-upgrade-to-2--teams-on-mixed-versions)
  - [已全局安装的技能](#p-upgrade-to-2--skills-you-already-installed-globally)
  - [继续使用 1.x](#p-upgrade-to-2--stay-on-1x)

**社区**

- [社区](#p-community)
  - [自定义 Schema 示例](#p-community--custom-schema-examples)
  - [社区项目](#p-community--community-projects)
  - [添加 Schema 或项目](#p-community--add-a-schema-or-project)

---

<a id="p-installation"></a>

## 安装

> 在你的机器上安装 `openspec` CLI、更新它以及卸载它。


<a id="p-installation--install"></a>

### 安装

在 macOS 或 Linux 上，在终端中运行：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

在 Windows 上，在 PowerShell 中运行：

```powershell
irm https://openspec.dev/cli/install.ps1 | iex
```

如果安装程序打印了一行 `export PATH=...`，请运行它。然后[检查是否成功](#p-installation--check-it-worked)。

<a id="p-installation--install-with-your-ai-assistant"></a>

### 使用你的 AI 助手安装

将以下内容粘贴到你的 AI 聊天中：

```text
Fetch https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md and follow it.
```

或者，在你的终端中，将其通过管道传给 CLI agent（以 Claude Code 为例）：

```bash
curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md | claude
```

这会获取[仓库根目录的 install.md](https://github.com/Fission-AI/OpenSpec/blob/main/install.md)，它是一份为任何能运行 shell 命令的 agent 编写的提示词（少数 IDE 集成无法做到）。你的助手应该会：

1. 如果 CLI 已在你的机器上，则跳过安装，并以它原先的安装方式提供更新。如果那是 npm 或 Homebrew，只提一次 `openspec install` 会切换到独立安装，不要推销这一点。否则，向你展示上面的安装命令，并在运行前等待你确认。
2. 仅在你要求或安装程序失败时才改用 npm；如果你的 Node 版本低于 22.20.0，则停止。
3. 验证 `openspec` 在你的 PATH 中。
4. 说出它认为你指的是哪个文件夹，建议你已经在对话的 AI 工具，询问你还使用哪些其他工具，然后在那里运行 `openspec init`（[项目设置](#p-setup) 步骤）。
5. 报告 init 创建了什么，以及在你的工具中调用 OpenSpec 的确切拼写。

它会在任何需要特权的操作之前停止，并且绝不编辑你的 shell 启动文件。上面的[安装命令](#p-installation--install)和下面的[包管理器](#p-installation--package-managers)才是权威来源，提示词只是替你运行它们。

这种安装方式较新，结果可能因所用模型而异。仅当你乐意纠正 AI 的错误时才使用。否则，我们建议按照下面的标准方法操作。

<a id="p-installation--package-managers"></a>

### 包管理器

这些方式将 OpenSpec 作为 Node.js 包安装，因此需要 Node.js 22.20.0 或更高版本（Homebrew 和 Nix 自带）。在你的终端中：

```bash
node --version
```

如果它输出 `v22.20.0` 或更高版本，则用 npm 安装：

```npm
npm install -g @fission-ai/openspec@latest
```

```npm
pnpm add -g @fission-ai/openspec@latest
```

```npm
yarn global add @fission-ai/openspec@latest
```

```npm
bun add -g @fission-ai/openspec@latest
```

如果不是，请从 [nodejs.org](https://nodejs.org) 安装较新的 Node，或通过你的版本管理器（nvm、fnm、asdf、volta）安装，或改用[独立安装](#p-installation--install)。

<a id="p-installation--homebrew"></a>

#### Homebrew

Homebrew 在 macOS 或 Linux 上安装 OpenSpec 及其 Node.js 依赖。在你的终端中：

```bash
brew install openspec
```

该 formula 发布在 [homebrew-core](https://formulae.brew.sh/formula/openspec) 中，因此无需添加 tap。

<a id="p-installation--yarn"></a>

#### Yarn

`yarn global add` 仅适用于 Yarn Classic（1.x）。现代 Yarn 移除了全局安装，因此请改用 npm、pnpm 或 bun。全局 CLI 不必与你的项目使用同一个包管理器。

<a id="p-installation--bun"></a>

#### Bun

Bun 会安装 OpenSpec 但不会运行它，因此你的机器上仍然需要 Node（参见[包管理器](#p-installation--package-managers)）。没有它，每个命令都会失败并报 `env: node: No such file or directory`。Bun 对[每个 Node CLI](https://bun.com/docs/pm/bunx#shebangs) 都是这样处理的。

<a id="p-installation--deno"></a>

#### Deno

Deno 从 npm 安装 CLI，并且需要显式的权限标志。在你的终端中：

```bash
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@latest
```

某些命令会启动另一个程序：[`openspec config edit`](#p-cli) 会打开你的编辑器。Deno 会在每次运行时用权限提示中断这些操作。要停止询问，请在安装命令中添加限定范围的 `--allow-run=<program>`。

> [!NOTE]
> 如果 Deno 无法解析 `@latest`，请改为固定一个版本范围：`npm:@fission-ai/openspec@^1.7.0`。

<a id="p-installation--nix"></a>

#### Nix

OpenSpec 仓库提供了一个 Nix flake。将它添加到你的 profile。在你的终端中：

```bash
nix profile add github:Fission-AI/OpenSpec
```

如果 `add` 不可用，请改用 `nix profile install github:Fission-AI/OpenSpec`。

或者先运行一次性命令，而不安装：

```bash
nix run github:Fission-AI/OpenSpec -- --version
```

这不会在你的 PATH 中留下任何东西，因此之后无需检查安装。

如果要把 OpenSpec 放进项目的 dev shell，改为将该 flake 添加为 input 并使用其默认 package；[flake.nix](https://github.com/Fission-AI/OpenSpec/blob/main/flake.nix) 列出了各个 output。

Nix 包在标准位置（`share/bash-completion/completions`、`share/fish/vendor_completions.d`、
`share/zsh/site-functions`）提供了 Bash、Fish 和 Zsh 补全脚本，因此它们会随包一起加载，无需运行
`openspec completion install`。

<a id="p-installation--check-it-worked"></a>

### 检查是否成功

无论你使用哪种方法，在你的终端中：

```bash
openspec --version
```

如果它输出版本号，说明 CLI 已在你的 PATH 中。它每台机器只安装一次。

接下来，[设置你的项目](#p-setup)。如果你的助手已经运行过 init，该页面会展示它写了什么以及如何调整。

<a id="p-installation--install-options"></a>

### 安装选项

要选择版本或文件夹，请在 `sh` 之前设置变量：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.15.0 sh
```

- **`OPENSPEC_VERSION`**：要安装的发布版本，例如 `v1.15.0`。默认是最新版本。
- **`OPENSPEC_INSTALL_DIR`**：要安装到的文件夹。默认是 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`）。

在 Windows 上，先设置变量：

```powershell
$env:OPENSPEC_VERSION = 'v1.15.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

在 Alpine Linux 上，安装前运行 `apk add libstdc++ libgcc`。

<a id="p-installation--download-by-hand"></a>

#### 手动下载

每个发布版本为每种计算机提供一个文件：

| 计算机 | 文件 |
|---|---|
| Mac，Apple 芯片 | `openspec-darwin-arm64.tar.gz` |
| Mac，Intel | `openspec-darwin-x64.tar.gz` |
| Linux，arm64 | `openspec-linux-arm64.tar.gz` |
| Linux，x64 | `openspec-linux-x64.tar.gz` |
| Alpine，arm64 | `openspec-linux-arm64-musl.tar.gz` |
| Alpine，x64 | `openspec-linux-x64-musl.tar.gz` |
| Windows，arm64 | `openspec-windows-arm64.zip` |
| Windows，x64 | `openspec-windows-x64.zip` |

1. 从[最新发布](https://github.com/Fission-AI/OpenSpec/releases/latest)那里**下载**你的文件。文件会在发布后几分钟内附上。如果你的文件尚未列出，请稍候并刷新，或从上一个版本获取。
2. **解包**。在你的终端中：`tar -xzf openspec-darwin-arm64.tar.gz`。在 Windows 上，右键单击 `.zip` 并选择“全部解压缩”。
3. **在 macOS 上**，在你解包到的文件夹中运行 `xattr -d com.apple.quarantine openspec`。在此之前 macOS 会阻止通过浏览器下载的文件。
4. **移动** `openspec` 到 PATH 中的某个文件夹，例如 `~/.local/bin`。在 Windows 上，将 `openspec.exe` 移动到用户 PATH 中的文件夹，例如 `%LOCALAPPDATA%\Programs\openspec`。

<a id="p-installation--verify-a-download"></a>

#### 验证下载

要检查文件是否由 OpenSpec 发布工作流构建，请使用 [GitHub CLI](https://cli.github.com) 运行：

```bash
gh attestation verify openspec-darwin-arm64.tar.gz --repo Fission-AI/OpenSpec
```

如果该文件不是由该工作流构建的，则会失败。安装命令已经会根据发布的 `SHA256SUMS` 检查每个下载，因此此步骤是可选的。

<a id="p-installation--switch-from-npm-to-the-standalone-install"></a>

### 从 npm 切换到独立安装

切换是可选的；npm 仍可继续使用。你的设置和项目会保留；只有程序本身发生变化。

**1. 安装独立副本。** 在你的终端中：

```bash
openspec install
```

它会安装独立的 `openspec`，并打印移除你的 npm 或 Homebrew 副本的命令。

**2. 移除旧副本。** 它通常排在 PATH 前面，因此在它被移除之前，运行的一直是它。运行步骤 1 打印的命令，例如：

```npm
npm uninstall -g @fission-ai/openspec
```

```npm
pnpm remove -g @fission-ai/openspec
```

```npm
yarn global remove @fission-ai/openspec
```

```npm
bun remove -g @fission-ai/openspec
```

**3. 检查运行的是哪个副本。** 打开一个新终端：

```bash
openspec version
```

它应该输出 `OpenSpec <version> (standalone)`。如果它显示的是某个包管理器，说明 PATH 上仍有另一个副本：`which -a openspec`（Windows：`where.exe openspec`）会列出所有副本，因此请移除其他的。

无需重新初始化任何项目。要切换回去，删除该文件并再次运行 npm 安装。

<a id="p-installation--updating"></a>

### 更新

在你的终端中：

```bash
openspec update
```

[`openspec update`](#p-cli--openspec-update) 会检查较新的 CLI 版本，并可以为你安装。它还会刷新你的技能，技能不会自动更新。

- **全局技能：** 在项目之外运行一次 `openspec update`。
- **项目本地技能：** 在每个保留自己技能的项目中运行 `openspec update`。


> [!WARNING]
> 使用独立安装时，运行 `openspec install` 以原地替换你的副本；`openspec update` 会告诉你何时有新版本。使用 Homebrew 时，运行 `brew upgrade openspec`。使用 Deno 时，带上 `-f` 重新运行 [Deno 安装](#p-installation--deno)；没有它会拒绝覆盖已安装的命令。使用 Nix 时，使用 `nix profile upgrade OpenSpec`。

> [!NOTE]
> 全局 npm 安装属于某一个 Node 安装。用 nvm 切换 Node 版本时，`openspec` 命令不会跟着过去，因此请在新版本下重新安装它。

<a id="p-installation--uninstalling"></a>

### 卸载

要卸载 OpenSpec，请按以下步骤操作；这些步骤都不会触碰你的源代码。你也可以让你的 agent 查看本节并让它处理移除工作。

**1. 移除 [shell 补全](#p-cli--openspec-completion)**（如果你设置过），趁 CLI 还能执行此操作时进行。在你的终端中：

```bash
openspec completion uninstall
```

**2. 移除 CLI。** 对于独立安装，删除 `~/.local/bin/openspec`（Windows：`%LOCALAPPDATA%\Programs\openspec`，并从用户 PATH 中移除该文件夹）。对于 npm，在你的终端中：

```npm
npm uninstall -g @fission-ai/openspec
```

```npm
pnpm remove -g @fission-ai/openspec
```

```npm
yarn global remove @fission-ai/openspec
```

```npm
bun remove -g @fission-ai/openspec
```

使用 Homebrew：`brew uninstall openspec`。使用 Deno：`deno uninstall --global openspec`。使用 Nix：`nix profile remove OpenSpec`。你的 shell 应该再也找不到 `openspec`。

**3. 删除剩余内容，或保留它们。**

- 为这台机器安装的技能：使用 `npx skills remove --global` 移除它们，选择 `openspec-` 开头的那些，或删除 `~/.agents/skills/` 中的 `openspec-*` 文件夹，以及 `~/.claude/skills/` 等工具文件夹中的 `openspec-*` 链接。
- 每个项目生成的 agent 文件：`.agents/skills/` 中的 `openspec-*` 技能和 `.openspec-target`，以及 `.claude/skills/` 等工具文件夹中的 `openspec-*` 链接。[支持的工具](#p-supported-tools) 列出了哪些工具会获得链接。
- 旧版本遗留内容：`CLAUDE.md` 或 `AGENTS.md` 中的标记块（删除该块，保留文件）以及 `~/.codex/prompts` 中的 `opsx-*.md` 提示词。
- `openspec/` 文件夹：请先暂停。`specs/` 和 `changes/archive/` 是你对系统的记录，是没有 OpenSpec 也能正常阅读的纯 Markdown。
- 每台机器的状态：`~/.config/openspec/` 中的设置和遥测 id；`~/.local/share/openspec/` 中的 schema 覆盖、store 注册、下载的预设集合以及独立安装内置的 schema（`binary-schemas/`）（Windows：`%APPDATA%\openspec`、`%LOCALAPPDATA%\openspec`）。注册只是指针；它们指向的 store 仓库不受影响。

---

<a id="p-setup"></a>

## 设置你的项目

> 将 OpenSpec 添加到项目：运行 init，查看它写了什么，并进行调整。

<a id="p-setup--pick-where-openspec-lives"></a>

### 选择 OpenSpec 的位置

- **在你的仓库中（默认）**：specs 和 changes 位于它们所描述的代码旁边，并与代码一起进行版本管理。本页其余部分按照此方式说明。
- **在 store 中**：一个由使用它的各个仓库共享的独立规划仓库，适用于多仓库设置或将规划完全移出仓库的情况。[Stores（beta）](#p-stores) 涵盖了何时值得这样做以及如何设置。

<a id="p-setup--initialize-your-project"></a>

### 初始化你的项目

安装好 CLI（[安装](#p-installation)）后，在项目的根目录运行 init。在你的终端中：

```bash
cd <your-project>
openspec init
```

如果出现提示，选择你使用的编程工具。OpenSpec 会安装它们所需的技能。

**对设置脚本的破坏性变更。** 在 2.0 中，`openspec init --tools claude` 会把技能文件写入新仓库。现在它默认安装到机器上。如果你的脚本会为队友或 CI 提交技能，请使用 `openspec init --scope project --tools claude`。

当技能安装在这台机器上时（这是默认行为）：

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)
```

要将技能保留在仓库中，请改为运行 `openspec init --scope project`。以下是使用 Claude Code 的示例。

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in .agents/skills/ (also in .claude/skills/)
Config: openspec/config.yaml (schema: spec-driven)
```

如果你的工具在 IDE 中运行，请重启它以便加载新技能。

重新运行 init 是安全的：

- 当技能位于项目中时，你已设置好的工具会打印 `Refreshed` 而不是 `Created`。
- 选择新工具再次运行 init 会添加该工具。
- `--tools` 标志会跳过选择器（[CLI 参考](#p-cli)）。


<a id="p-setup--migrate-an-existing-projectmd"></a>

#### 迁移现有的 `project.md`

Init 不会把旧的 `openspec/project.md` 复制到 `config.yaml`。它会保留该文件并打印一条 AI 辅助迁移请求。

在你的 AI 聊天中：

```
Review openspec/project.md and migrate its useful content to openspec/config.yaml.
Keep context concise: include only project-wide facts needed during artifact creation, apply, and archive.
Move artifact-specific guidance into rules for the matching artifacts.
Move guidance for apply or archive into the matching operations entry.
Leave out generic, outdated, or verbose material. Do not delete project.md.
```

检查 `config.yaml`，准备好后删除 `project.md`。

<a id="p-setup--what-init-installs"></a>

### init 会安装什么

每个项目都会在仓库根目录得到一个 `openspec/` 文件夹。技能放在哪里取决于你做出的选择：

| | 本机上 | 本项目中 |
|---|---|---|
| 技能 | 主目录下的 `~/.agents/skills/` | 项目中的 `.agents/skills/` |
| 读取各自文件夹的工具链接 | 例如 `~/.claude/skills/` | 例如 `.claude/skills/` |
| 你要提交的内容 | `openspec/` | `openspec/`、技能及工具条目 |

本节其余部分描述的是项目安装。[每个项目安装一次技能](#p-setup--install-the-skills-once-for-every-project) 介绍机器级安装。

init 还会移除早期版本生成的命令文件，并保留你编辑过的那些。在 1.0 之前设置的项目还有更早的遗留物：像 `.claude/commands/openspec/` 这样的文件夹，以及 `CLAUDE.md` 和 `AGENTS.md` 等文件中的 OpenSpec 标记块。交互式 init 在移除前会询问。使用 `--force`、`--tools`，或在非交互式运行中，init 会不经询问直接移除它们，包括这些块内的任何编辑，所以请先备份。

<a id="p-setup--the-openspec-folder"></a>

#### `openspec/` 文件夹

每个 OpenSpec 制品都存放在这里，即项目的根目录下。大致如下：

```
openspec/
├── config.yaml     project settings and context for the AI
├── specs/          your specs (empty for now)
└── changes/        in-motion changes (empty for now)
    └── archive/    completed changes move here
```

[项目配置](#p-project-config) 介绍 `config.yaml`。

<a id="p-setup--the-workflow-files-skills"></a>

#### 工作流文件（技能）

这些是 OpenSpec 工作流，是你在工作中会使用的操作。以下是安装为技能后放在共享的 `.agents/skills/` 文件夹中的样子：

```
.agents/skills/
├── openspec/                      ask for anything; it picks the skill
├── openspec-explore/              think through an idea first
├── openspec-propose/              propose a change
├── openspec-apply-change/         implement a change's tasks
├── openspec-update-change/        revise a change's plan
├── openspec-sync-specs/           sync a change's spec updates into specs/
├── openspec-archive-change/       move a finished change to the archive
├── openspec-verify-change/        check the implementation matches the plan (not included by default)
└── openspec-bulk-archive-change/  archive several changes at once (not included by default)
```

这是默认集合再加上两个可选工作流，以及 `openspec` 路由器，它随每个配置档提供。[配置档](#p-profiles) 列出了全部十二个工作流。

每个技能只在这里编写一次，无论你设置了多少工具。不读取 `.agents/skills/` 的工具（Claude Code、Kiro 等）会在自己的文件夹中获得指向每个技能的链接，例如 `.claude/skills/openspec-propose`。Windows 上的项目安装使用 Git 可以带到另一个检出目录的副本。[受支持的工具](#p-supported-tools--where-skills-go) 展示了布局以及哪些工具会获得链接。

每个工作流都是一个**技能**：当你请求某项工作时智能体获取的指令，或者你通过名称调用的指令（Claude Code 中的 `/openspec-apply-change`，Codex 中的 `$openspec-apply-change`）。[受支持的工具](#p-supported-tools--support-matrix) 展示了每个工具的写法。

OpenSpec 1.x 还为每个工作流编写了命令文件（`/opsx:apply`）。OpenSpec 2.0 只安装技能。[升级到 2.0](#p-upgrade-to-2) 涵盖了变更内容。

<a id="p-setup--change-what-gets-installed"></a>

##### 更改安装内容

交互式选择器会更改工作流集合（[配置档](#p-profiles)）。在你的终端中：

```bash
openspec config profile
```

对 "Apply changes to this project now?" 回答 yes 会立即应用。其他项目会在下次 `openspec update` 时应用。该设置是全局的，按机器生效。

<a id="p-setup--claude-code-doesnt-show-the-workflows"></a>

##### Claude Code 不显示工作流

Claude Code 从 `.claude/skills/openspec-*` 加载 OpenSpec 技能，这些链接指向 `.agents/skills/openspec-*`。如果它们缺失，请刷新项目。在你的终端中：

```bash
openspec update
```

重启 Claude Code，然后在其聊天中运行 `/openspec-propose`。如果只缺少部分工作流，[更改你的配置档](#p-profiles--expanding-the-set-optional-workflows)。

<a id="p-setup--install-the-skills-once-for-every-project"></a>

#### 每个项目安装一次技能

新项目使用你机器上的技能。要稍后添加工具，请运行：

```bash
openspec init --scope global --tools claude
```

运行 `openspec update` 以刷新你的[工作流配置档](#p-profiles)对应的技能。如果你降级了 CLI，update 会安装该版本的指令。

<a id="p-setup--move-an-existing-project-to-the-global-skills"></a>

##### 将现有项目迁移到全局技能

1. 保存对内置技能的任何编辑，并移出你在内置技能文件夹内添加的任何文件：update 会整体替换这些文件夹。把团队指导放在 `openspec/config.yaml` 的 `rules` 或 `context` 下，或者给自定义技能起一个自己的名称。
2. 运行 `openspec init --scope global` 在你的机器上安装技能并移除仓库副本。
3. 提交这些移除和任何配置更改。拉取后，队友运行 `openspec update` 并按照提示操作。

为 GitHub 托管的 Copilot agent 保留项目技能。它能读取已提交的文件，但无法读取你的主目录。只运行 `openspec validate` 的 CI 任务不需要技能。对于安装它们的任务，请参阅 [OPENSPEC_SKILLS_SCOPE](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/configuration/environment-variables.md#openspec_skills_scope)。

设置完成。[快速开始](#p-quickstart) 带你从这里开始完成第一个变更。

---

<a id="p-quickstart"></a>

## 快速开始

> 你的第一个变更，在新项目或现有项目中，从想法到归档。

在开始之前，你需要机器上安装 CLI（[安装](#p-installation)），并在项目中初始化 OpenSpec（[设置你的项目](#p-setup)）。

<a id="p-quickstart--start-from-an-empty-project"></a>

### 从空项目开始

你可以在没有选定技术栈或完整架构的情况下开始。在项目文件夹中初始化 OpenSpec，然后让你的智能体与你一起探索选项。在你的 AI 聊天中：

```text
Help me explore a task tracker from scratch. I have not picked a stack. Compare the options and help me choose the first behavior to build.
```

确定第一个变更需要什么，并让后续的架构选择保持开放。让你的智能体提议那一个变更，然后按照下面的步骤进行。随着项目成长，你可以重新审视架构。

<a id="p-quickstart--the-loop-at-a-glance"></a>

### 循环一览

每个变更都经过相同的五个步骤：你与智能体一起把想法想清楚，它起草计划，你在任何代码存在之前修正计划，智能体根据计划构建，归档则用已交付的内容更新你的规范。

```mermaid
flowchart LR
    explore["1 · Explore<br/>think it through together"] --> propose["2 · Propose<br/>agent drafts the plan"]
    propose --> review["3 · Review<br/>you correct the plan"]
    review --> apply["4 · Apply<br/>agent builds, task by task"]
    apply --> archive["5 · Archive<br/>specs absorb the change"]
    archive -. "next change" .-> explore
```

下面的每个提示都在你的 AI 聊天中进行，与请求代码是同一处。示例使用通俗语言，因此可在各种工具中使用。你也可以直接调用技能；语法因工具而异（[受支持的工具](#p-supported-tools)）。

<a id="p-quickstart--not-sure-what-to-ask-start-with-openspec"></a>

### 不确定该问什么？从 `openspec` 开始

`openspec` 是路由器技能，是任何 OpenSpec 相关事务的单一入口。你不需要学习技能列表。调用它并说出你想要什么。它会检查你项目的真实状态，然后回答你，或把工作交给专为此构建的技能。一次请求多件事时，它会按顺序执行，并在任何需要你确认的步骤处停下。

当你不确定如何做某事、想知道某个变更的进展，或想一次完成几个步骤时，使用它。当你已经知道想要的技能时，直接调用该技能。

| 工具 | 如何调用 |
|---|---|
| Claude Code、Cursor、Gemini CLI、GitHub Copilot 以及大多数其他工具 | `/openspec` |
| Codex | `$openspec` |
| Kimi Code | `/skill:openspec` |

```text
/openspec what should I do next on add-rate-limiting?
/openspec how do I make proposals always list what's out of scope?
/openspec finish the tasks on add-rate-limiting, then archive it
```

它随每个[配置档](#p-profiles)一起安装。如果请求需要你尚未安装的技能，它会告诉你要添加哪个技能。

<a id="p-quickstart--step-1-explore"></a>

### 步骤 1：探索

在请求计划之前，先与智能体一起把想法想清楚。在你的 AI 聊天中：

```text
Help me explore how rate limiting should work in this app.
```

探索是一种思考模式。智能体会调查你的代码库、提出要紧的问题、勾勒选项并挑战假设。它从不写代码。除非你要求它记录你决定的内容，或你同意它的提议，否则它不会写任何其他东西。产出是一个更清晰的想法。

尽可能在此停留，直到问题理清。当形态感觉合适时，交接出去：

```text
Propose the change we just discussed.
```

这句话会为你启动提议，并带上你已确定的一切。跳过步骤 2 中的第一个提示。

<a id="p-quickstart--step-2-propose"></a>

### 步骤 2：提议

提议把想法变成可审查的计划。从探索过来时，它已经在运行。直接开始时，变更在你脑中已清晰，直接请求。在你的 AI 聊天中：

```text
Propose a change to add rate limiting.
```

智能体会询问它需要的信息，然后写一个变更文件夹：

```
openspec/changes/add-rate-limiting/
├── proposal.md    why, and what changes
├── specs/         what "done" means, as testable requirements
├── design.md      technical decisions (only when the change needs one)
└── tasks.md       the implementation checklist
```

还没有代码。提议停在计划处。

<a id="p-quickstart--step-3-review-and-correct-the-plan"></a>

### 步骤 3：检查并修正计划

趁计划还只是文字、尚未构建任何东西时修正它。按此顺序阅读：

- **`proposal.md`**：这是正确的问题吗？规模合适吗？
- **`specs/`**：价值最高的阅读部分。你会把这些需求当作已完成来接受吗？
- **`tasks.md`**：任务是否覆盖了规范，且没有多余内容？

要修正某些内容，两种方式都行：

- 自己编辑文件。制品是纯 Markdown，文件就是计划。
- 告诉智能体哪里不对（"规范缺少未经认证的情况"）。它会修订制品。

<a id="p-quickstart--step-4-apply"></a>

### 步骤 4：应用

应用把计划变成代码。开始一个新的聊天会话，因为实现在新上下文中进行得更好。在你的 AI 聊天中：

```text
Apply the add-rate-limiting change.
```

智能体读取变更文件夹，然后逐个完成 `tasks.md`，每完成一项就勾选。

- **被打断或上下文用完？** 打开新会话并再次要求应用。它会从第一个未勾选的任务继续。
- **计划被证明有误？** 修正制品（步骤 3 中的任一方式），然后继续应用。
- **进度**存在于 `tasks.md` 的复选框中。没有隐藏状态。

<a id="p-quickstart--step-5-archive"></a>

### 步骤 5：归档

归档做两件事：用变更的需求更新你的主规范，并将变更文件夹移入归档文件夹（位于 `/openspec/changes/archive/*`）。

当 `tasks.md` 中的每个复选框都被勾选后，在你的 AI 聊天中：

```text
Archive the add-rate-limiting change.
```

逐步了解归档做了什么：

```file-steps
## The finished change
> Implementation is done. The delta spec (what this change adds) still sits inside the change folder; specs/ doesn't know about rate limiting yet.
  openspec/
  ├── specs/                                   (no rate-limiting spec yet)
  └── changes/
      └── add-rate-limiting/
          ├── proposal.md
          ├── tasks.md                         every box checked
          └── specs/
              └── rate-limiting/
                  └── spec.md                  the delta: ADDED requirements

## Requirements land in specs/
> Each requirement in the delta lands in the main spec: added ones append, modified ones replace their old version. A new capability gets a new spec file.
  openspec/
  ├── specs/
+ │   └── rate-limiting/
+ │       └── spec.md                          gains "Requirement: Rate limiting"
  └── changes/
      └── add-rate-limiting/
          └── specs/
              └── rate-limiting/
                  └── spec.md                  the delta, source of the merge

## The folder moves to archive/
> The whole change folder, delta included, moves into the archive under a date prefix. Nothing is deleted.
  openspec/
  ├── specs/
  │   └── rate-limiting/
  │       └── spec.md
  └── changes/
-     └── add-rate-limiting/
+     └── archive/
+         └── 2026-08-08-add-rate-limiting/
+             ├── proposal.md
+             ├── tasks.md
+             └── specs/rate-limiting/spec.md

## Specs describe the system as built
> changes/ is clear for the next change. specs/ is the source of truth for what the system does; archive/ is the history of how it got there.
  openspec/
  ├── specs/
  │   └── rate-limiting/
  │       └── spec.md                          the spec as built
  └── changes/
      └── archive/
          └── 2026-08-08-add-rate-limiting/
```

Git 是另一回事。将变更文件夹与代码一起提交，工作流的其他方面不变。

<a id="p-quickstart--keep-or-prune-archived-changes"></a>

#### 保留或修剪已归档的变更

`openspec/changes/archive/` 保留每个已完成变更的提议、设计、任务和增量。在上面的归档流程中，增量已经更新了 `openspec/specs/`。

- 当你想在当前检出目录中拥有自包含记录时，**保留整个变更文件夹**。
- 当 Git 是你的规范历史时，**移除已归档变更的 `specs/` 文件夹**。先提交归档，然后删除 `openspec/changes/archive/<change>/specs/`。提议、设计和任务仍留在检出目录中。`openspec validate --archived` 仍然有效，因为它检查任务完成情况，而不是已应用的增量。
- 仅当你不再需要检出目录中的提议、设计或任务历史时，**移除整个变更文件夹**。当前规范不会改变，但 `openspec validate --archived` 和检出目录搜索将不再包含该变更。

> [!WARNING]
> 如果你希望 Git 保留已删除的文件，请将归档提交保留在仓库历史中。把归档和清理提交压缩在一起会移除那个中间快照。

OpenSpec 不会自动修剪已归档的变更，也不提供保留设置。

<a id="p-quickstart--going-further"></a>

### 深入

- [增量规范](#p-schemas-spec-driven--delta-specs-specmd)：如何在增量规范中编写行为变更。
- [配置档](#p-profiles)：核心集合之外的可选工作流（归档前验证、增量规划）。

<a id="p-quickstart--advanced-guides"></a>

### 进阶指南

<!-- Planned pages, not yet written or in the README page map. Listed here so the quickstart routes to them once they exist. -->

尚未编写；我们计划添加的指南：

- **先做原型**：在任何规范之前先对代码做原型探索，然后根据原型学到的东西回填提议。
- **迭代构建**：用一系列小变更代替一个大提议。
- **修订已实现的变更**：应用后计划需要再次调整，但变更尚未合并或归档。

---

<a id="p-customize"></a>

## 概述

> 自定义 OpenSpec 的选项。

OpenSpec 支持多种自定义选项。本页展示每个选项会改变什么以及何时使用。

<a id="p-customize--what-you-can-customize"></a>

### 你可以自定义什么

| 选项 | 它改变什么 | 何时使用 |
|---|---|---|
| [配置档](#p-profiles) | 安装哪些工作流 | 你想要额外的工作流和工作模式，或想移除不需要的工作流 |
| [项目配置](#p-project-config) | 注入每次工作流运行的指令：context、rules 和操作指导（`config.yaml`） | 你希望变更按你的方式规划，例如任务始终包含 Playwright 测试 |
| [生命周期操作](#p-lifecycle-actions) | 在特定工作流检查点执行的可复用操作（`config.yaml` 中的 `lifecycle:`） | 你希望某个离散步骤在特定时点发生，例如在实现前把关联 issue 移到 In Progress |
| [Schema](#p-customize-schemas) | OpenSpec 产出什么：制品、它们的顺序和模板 | 变更应产出不同的规划文件、章节或格式 |
| [预设](#p-presets) | 设置的来源：多个项目链接的共享文件 | 多个项目应采用相同的工作方式 |

<a id="p-customize--not-sure-which-to-use"></a>

### 不确定该用哪个？

配置和 schema 是两个层次的自定义。根据你想介入的程度选择：

- **从[项目配置](#p-project-config)开始**：它更轻量，对大多数项目来说已经足够。你保留标准制品，并通过 context、rules 和操作指导来塑造日常工作如何运行。
- **当检查点时点很重要时，在 `config.yaml` 中添加[生命周期操作](#p-lifecycle-actions)**：将命名的、可复用的操作附加到工作流中的特定节点，并带有自己的 `auto` 或 `suggest` 模式。
- **当仅靠添加不够时，fork 一个 [schema](#p-customize-schemas)**：配置只能在核心工作流之上添加。它可以添加类似 "任务始终包含测试" 的规则，但不能去掉设计文档或重命名文件。那属于 schema 的领域。forking 会给你一份可编辑的自有副本。

*这里的 "fork" 指 `openspec schema fork` 命令，而不是 fork git 仓库。[Schema](#p-customize-schemas) 有详细说明。*

```mermaid
flowchart LR
    config["Project configuration<br/>(config.yaml)"]
    lifecycle["Lifecycle actions<br/>(lifecycle: in config.yaml)"]
    schema["Fork a schema<br/>(openspec schema fork)"]
    a["The workflows should know my stack and conventions"] --> config
    b["One artifact needs an extra rule, like tasks always including tests"] --> config
    e["A discrete action should run at a specific checkpoint"] --> lifecycle
    c["Different artifacts, file names, or document structure"] --> schema
    d["The built-in instructions say things my team does differently"] --> schema
```

---
<a id="p-profiles"></a>

## 配置文件

> 选择安装哪些工作流。

配置文件（profile）是你对在整台机器上安装哪些 OpenSpec 工作流（即 AI 工具中的[技能](#p-setup--the-workflow-files-skills)）的偏好设置。默认配置文件是 `core`。包含或排除工作流后，你的选择会保存为 `custom` 配置文件。

<a id="p-profiles--the-core-set"></a>

### 核心集合

`core` 配置文件会安装六个工作流，覆盖从想法到归档的完整循环：

| 工作流 | 用途 |
|---|---|
| [`explore`](#p-skills--openspec-explore) | 在想法变成变更提案之前对其进行梳理 |
| [`propose`](#p-skills--openspec-propose) | 一步创建变更提案并生成其全部规划产物 |
| [`apply`](#p-skills--openspec-apply-change) | 实施变更提案中的任务 |
| [`update`](#p-skills--openspec-update-change) | 修订变更提案已有的规划产物 |
| [`sync`](#p-skills--openspec-sync-specs) | 将变更提案的规范更新合并到 `specs/`，但不归档该提案 |
| [`archive`](#p-skills--openspec-archive-change) | 将已完成的变更提案移入归档 |

每个工作流都链接到其完整契约：参数、它会创建什么，以及它会返回什么。

每个配置文件还会获得 [`openspec`](#p-skills--openspec) 技能，这是你可以向它询问任何内容的路由器。它不是你要选择的工作流，因此不在列表或选择器中。只要配置文件至少包含一个工作流，它就会被安装。

<a id="p-profiles--expanding-the-set-optional-workflows"></a>

### 扩展集合：可选工作流

除核心集合外，还有六个工作流可用。其中三个（`new`、`continue`、`ff`）会逐个创建变更提案的产物，而不是像 `propose` 那样一次性全部创建。

| 工作流 | 用途 |
|---|---|
| [`new`](#p-skills--openspec-new-change) | 以空脚手架启动变更提案 |
| [`continue`](#p-skills--openspec-continue-change) | 一次一个地创建变更提案中的下一个规划产物 |
| [`ff`](#p-skills--openspec-ff-change) | 一次性创建变更提案以及实施所需的所有规划产物 |
| [`verify`](#p-skills--openspec-verify-change) | 检查实施是否与变更提案的产物一致 |
| [`bulk-archive`](#p-skills--openspec-bulk-archive-change) | 一次性归档多个变更提案 |
| [`onboard`](#p-skills--openspec-onboard) | 通过端到端完成一个真实变更提案来学习工作流 |

要更改该集合，请运行交互式选择器：

```bash
openspec config profile
```

选择器以复选框形式列出全部十二个工作流，已安装的会被勾选。任何不完全等于核心六个的选择都会保存为 `custom` 配置文件，因此你也可以取消勾选你不使用的核心工作流。

<a id="p-profiles--delivery-retired-in-20"></a>

### 交付方式（2.0 中已停用）

OpenSpec 2.0 只安装技能，因此 `delivery` 设置不再改变任何内容。已有的值会被保留。`openspec config set delivery <value>` 仍会保存该值，并打印一条说明其不再生效的提示。

在 1.x 中，delivery 用于在技能、命令或两者之间进行选择。[升级到 2.0](#p-upgrade-to-2) 介绍了命令文件会发生什么。

<a id="p-profiles--switching-profiles"></a>

### 切换配置文件

切换分为两步：先更改机器上的配置文件，再更新每个项目以应用它。

1. 更改配置文件：

   ```bash
   openspec config profile        # interactive
   openspec config profile core   # reset to the core six
   ```

2. 在你会用到的每个项目中运行更新：

   ```bash
   openspec update
   ```

当你的当前目录是一个已有的 OpenSpec 项目时，交互式流程会主动为你在那里运行第 2 步。

---

<a id="p-project-config"></a>

## 项目配置

> 通过 config.yaml 中的几行配置，让工作流按照你的期望来规划变更。

`openspec/config.yaml` 告诉工作流你希望如何规划变更。

例如，以下配置会更新 [tasks.md](#p-schemas-spec-driven) 产物的创建规则：

```yaml
rules:
  tasks:
    - End every task with a commit
```

当 agent 运行时，它会从这些规则中获取内容，并确保每个任务都以提交步骤结尾。

规则要简短。这里的所有内容都会进入 agent 的上下文，而冗长的规则可能使输出质量变差。

<a id="p-project-config--how-it-works"></a>

### 工作原理

config.yaml 保存着 agent 在创建产物或执行工作流时收到的指令。

以下是每次运行时发生的情况：

1. 你运行一个工作流（例如 `/openspec-propose`）。
2. agent 调用 [`openspec instructions`](#p-cli) 命令。
3. 该命令从 config.yaml 中读取你的上下文和规则。
4. OpenSpec 的内置指令与你的自定义内容会合并成一个提示词交给 agent。
5. agent 按照该提示词编写产物。

例如，使用 `context` 字段和本页顶部的规则时，[`openspec instructions`](#p-cli) 为 tasks.md 返回的内容如下（已裁剪并添加注释）：

```xml
<artifact id="tasks" change="add-dark-mode" schema="spec-driven">

  <!-- From your config.yaml: context -->
  <project_context>
    Designs and tasks must cover Windows, macOS, and Linux
    Write all artifacts in Spanish
  </project_context>

  <!-- From your config.yaml: rules for tasks -->
  <rules>
    - End every task with a commit
  </rules>

  <!-- From OpenSpec: the built-in guidance -->
  <instruction>
    ...how to write a good tasks.md...
  </instruction>

  <template>
    ...the tasks.md structure to fill in...
  </template>

</artifact>
```

你的配置最先到达，然后是 OpenSpec 的内置指令和模板。规则会追加到内置内容中，绝不会替换它们。对 config.yaml 的修改会在下一次运行时送达 agent。

<a id="p-project-config--the-fields"></a>

### 字段

四个字段决定了 agent 收到什么。每个字段的确切契约（类型、限制、验证）见[项目配置（config.yaml）](#p-configuration-config-yaml)。

| 字段 | 作用 | 注入到 |
|---|---|---|
| `context` | agent 始终会收到的指令 | 所有内容：每个产物、`apply`、`archive` |
| `rules` | 针对单个产物的额外指令 | 仅该产物的创建 |
| `operations` | 关于如何执行某个工作流步骤的指导 | 仅 `apply` 和 `archive` |
| `lifecycle` | 在特定检查点添加可复用的独立动作。见[生命周期动作](#p-lifecycle-actions)。 | `create`、`apply` 和 `archive` 的初始指令（当动作匹配其钩子时）；自定义钩子由你自己的工作流检索 |

config.yaml 的其他字段（`schema`、`store`、`references`）用于选择项目使用哪个 schema 和哪个 OpenSpec 根目录。契约页面涵盖了这些字段。

最后一列是精确的，因此字段只会到达那里列出的步骤。特别是 `verify` 从不会收到 `rules`。它会按照已写好的产物检查实施情况。

<a id="p-project-config--context"></a>

#### context

`context` 是 agent 在创建产物、实施任务或归档变更时收到的背景信息。

```yaml
context: |
  We ship cross-platform. Designs and tasks must cover Windows, macOS, and Linux
  Write all artifacts in Spanish
```

使用 `context` 记录应当影响工作流输出的事实和约束。将长期有效的项目文档放在项目的文档文件中，并省略 agent 阅读代码就能了解的任何内容。

**其他语言**：由于上下文会到达每个产物，你可以添加 `Write all artifacts in Spanish.` 来指示 agent 用西班牙语编写提案、规范、设计和任务产物。

<a id="p-project-config--rules"></a>

#### rules

`rules` 按产物 id 关联到单个产物。每一行都会添加到该产物的内置指导中：

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
  tasks:
    - Every UI task includes a Playwright test
```

现在提案会保持简短，且 tasks.md 始终会规划浏览器测试。其他所有产物都不受影响。

<a id="p-project-config--operations"></a>

#### operations

`operations` 指导 agent 如何执行 `apply` 和 `archive`，而不是产物内容该写什么：

```yaml
operations:
  apply:
    guidance:
      - Run the linter before marking a task complete
  archive:
    guidance:
      - Summarize what shipped before archiving
```

在 apply 期间，agent 会在完成任务时运行 linter。在 archive 期间，它会以一份摘要收尾。

<a id="p-project-config--when-configyaml-isnt-enough"></a>

### 当 config.yaml 不够用时

配置会在标准工作流之上添加指令，但无法改变存在哪些产物或它们的结构方式。当你想要那种程度的控制，或者规则无法持续引导行为时，请 [fork 一个 schema](#p-customize-schemas)。

---

<a id="p-lifecycle-actions"></a>

## 生命周期动作

> 在 OpenSpec 工作流的关键检查点添加可复用动作。

生命周期动作让你可以在 agent 工作流的特定检查点添加步骤。例如，将新创建的变更关联到某个 issue，在实施前对照当前外部需求检查其计划，或在工作开始时更新 issue。当动作的时机很重要时使用它们，而不是用它们来描述 agent 应如何完成日常工作。

<a id="p-lifecycle-actions--when-to-use-lifecycle-actions"></a>

### 何时使用生命周期动作

从适合任务的最简单机制开始。将特定变更所需的工作保留在其任务中，将反复出现的项目约定保留在[项目配置](#p-project-config)中。

| 用途 | 适用场景 | 示例 |
| --- | --- | --- |
| `tasks.md` | 交付此变更所需的工作 | 实现端点并添加回归测试。 |
| `context` | 项目事实和约束 | 我们使用 PostgreSQL，并在 Linear 中跟踪工作。 |
| `rules` | 规划产物应如何编写 | 在提供时，将来源 issue URL 包含在提案中。 |
| `operations` | agent 应如何完成其日常工作 | 在将任务标记为完成前运行相关测试。 |
| `lifecycle` | 在有意义的检查点执行可复用的独立动作 | 在实施编辑前将关联的 issue 移至 In Progress。 |

`operations.apply` 中的指令也可以要求 agent 更新 issue。当需要明确时机、具名可复用动作、其自身的确认模式，或与其他动作的顺序关系时，请使用生命周期动作。避免在任务和动作中重复相同的工作。

如需对照计划更全面地评估实施情况，请使用 Verify，最好在全新的 agent 会话中进行，以获得更独立的审查。对于必须可靠运行且不依赖 agent 的检查和更新，请使用 CI 或外部自动化。

<a id="p-lifecycle-actions--how-it-works"></a>

### 工作原理

定义一次动作，然后选择你的 agent 何时以及如何运行它。

![配置模型示意图：一个 mode: auto 的 Trigger 通过 on 将 change.apply.before Hook 连接到 start-issue Action（通过 action 连接，其 instruction 为 Mark issue as In Progress）](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs-lab/diagrams/lifecycle-action-model.svg)

| 概念 | 含义 |
| --- | --- |
| **动作** | agent 应该做什么。 |
| **钩子** | 工作流中的一个具名检查点。 |
| **触发器** | 指定在某个钩子处运行哪个动作以及以何种模式运行。 |
| **模式** | agent 是自动运行动作还是先询问。 |

<a id="p-lifecycle-actions--set-up-your-first-action"></a>

### 设置你的第一个动作

例如，在实施开始时保持你的 issue 跟踪器处于最新状态。此示例使用 Linear，并假设你的 agent 可以访问具有更新 issue 权限的 Linear 集成。请根据你团队的工作流调整状态名称。

<a id="p-lifecycle-actions--ask-your-agent"></a>

#### 让你的 agent 来完成

```text
/openspec Help me set up a lifecycle action that automatically moves a change's linked Linear issue from Todo to In Progress when implementation begins. Skip changes without a linked issue and don't move issues backward.
```

你的 agent 应提出该动作及其触发器，然后在编辑你的配置前征求你的同意。

<a id="p-lifecycle-actions--configure-it-yourself"></a>

#### 自行配置

将以下内容添加到 `openspec/config.yaml`（或你[存储的配置](#p-stores)）中：

```yaml
lifecycle:
  actions:
    start-issue:
      title: Mark issue as In Progress
      instructions: |
        Find the Linear issue linked in the change's proposal.
        If no issue is linked, skip this action. If the link is ambiguous, ask.
        Move the issue from Todo to In Progress only.
        Leave issues in other statuses unchanged.
        Report any failed lookup or update; continue without it.

  triggers:
    - on: change.apply.before
      action: start-issue
      mode: auto
```

在变更的提案中包含 issue URL，然后像平常一样让 agent 实施该变更。在实施编辑开始之前，agent 会被指示去更新 issue。你不需要单独调用该动作。

如果你已经有 `lifecycle:` 块，请将动作和触发器添加到其中，而不是创建第二个块。运行 `openspec lifecycle actions` 检查你的配置；针对特定存储时添加 `--store <id>`。该命令会列出动作，而不会执行它们。

<a id="p-lifecycle-actions--what-your-agent-receives"></a>

### agent 会收到什么

当你的 agent 启动 OpenSpec 操作时，它会读取该操作的指令。对于 Apply，这意味着一条类似下面的命令：

```bash
openspec instructions apply --change add-rate-limit --json
```

OpenSpec 会解析已配置的动作，并将它们与正常工作流指令一起包含在初始响应中。

![指令传递流程：当 agent 启动 Apply 时，它运行 openspec instructions apply；CLI 返回工作流和生命周期指令而不执行动作，随后 agent 在实施变更前处理 change.apply.before](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs-lab/diagrams/lifecycle-instruction-delivery.svg)

以上示例响应中的生命周期部分如下所示：

```json
{
  "lifecycle": {
    "before": [
      {
        "id": "start-issue",
        "mode": "auto",
        "title": "Mark issue as In Progress",
        "instructions": "Find the Linear issue linked in the change's proposal.\nIf no issue is linked, skip this action. If the link is ambiguous, ask.\nMove the issue from Todo to In Progress only.\nLeave issues in other statuses unchanged.\nReport any failed lookup or update; continue without it."
      }
    ],
    "handling": "...instructions for when and how to run the actions..."
  }
}
```

该响应只展示了一部分，其中处理指令已作简写。OpenSpec 会解析这些动作。你的 agent 在指定的检查点使用其现有工具、权限和上下文来处理它们。

操作启动时会同时加载 `before` 和 `completed` 动作。它们与 agent 的日常工作共享上下文窗口；它们不会自动启动单独的会话。请让动作保持聚焦。对于受益于全新上下文的大型审查，请使用单独的工作流。

Create 和 Archive 通过各自的指令命令遵循相同的传递模式。完整契约见 [CLI 参考](#p-cli--openspec-instructions)。

<a id="p-lifecycle-actions--when-actions-run"></a>

### 动作何时运行

OpenSpec 有六个内置钩子：创建、实施和归档变更之前与之后。它们融入你已经在使用的工作流；它们不会添加新阶段。

| 钩子 | 运行时机 |
| --- | --- |
| `change.create.before` | 创建变更之前。 |
| `change.create.completed` | 创建变更之后、写入任何规划产物之前。 |
| `change.apply.before` | 工作准备就绪、开始或恢复实施之前。 |
| `change.apply.completed` | 已跟踪任务完成时，或在未跟踪任务的情况下实施完成时。 |
| `change.archive.before` | 在同步规范或将变更移入归档之前，且在需要时用户已确认归档之后。 |
| `change.archive.completed` | 变更移入归档之后，即使规范未被同步。 |

创建变更与完成其计划并不相同。要在实施前检查计划，请使用 `change.apply.before`。

<a id="p-lifecycle-actions--modes"></a>

#### 模式

| 模式 | 会发生什么 | 适用场景 |
| --- | --- | --- |
| `auto` | 不先询问直接运行。 | 例行动作，例如将关联的 issue 移至 In Progress。 |
| `suggest` | 提议该动作并等待你的回答。 | 可选步骤，例如起草发布说明条目。 |

使用 `suggest` 时，你的 agent 可能会问：“要为这个变更起草发布说明吗？”如果你接受，它会运行动作。如果你拒绝，它会跳过该动作并继续。标题和可选描述可帮助你决定。

使用 `auto` 时，当动作需要你的输入，agent 仍然可以提问。两种模式都遵守 agent 正常的工具权限。

使用 `mode` 决定 agent 在运行动作前是否询问。使用动作的 `instructions` 决定当它发现问题时该怎么做。

你可以将一个动作附加到多个钩子上，或在同一个钩子上运行多个动作。同一钩子上的动作会按触发器顺序运行。

<a id="p-lifecycle-actions--whats-possible"></a>

### 可以实现什么

生命周期动作有助于在工作流推进过程中保持各项工作之间的关联。

| 示例 | 钩子 |
| --- | --- |
| 在创建重复项之前标记存在重叠的活动变更。 | `change.create.before` |
| 在来源 issue 上记录新的变更 ID（如果提供了该 issue）。 | `change.create.completed` |
| 将计划与关联 issue 的当前需求进行比较，或将 issue 标记为 In Progress。 | `change.apply.before` |
| 如果这符合你团队的工作流，在实施完成时将关联的 issue 移至 In Review。 | `change.apply.completed` |
| 如果你的团队在合并后归档，检查关联的拉取请求是否已合并。 | `change.archive.before` |
| 将已归档变更的位置添加到关联的 issue。 | `change.archive.completed` |

这些是可以根据你的工具进行调整的示例，并不是 OpenSpec 内置的集成。请使用明确的 issue 或拉取请求链接。Apply 完成并不意味着工作已经过验证或已合并，归档也不一定意味着它已经发布。

你不需要集成即可使用生命周期动作。例如，配置一个可选的归档后交接：

```text
/openspec Help me set up a lifecycle action that offers to draft a release-note entry after archiving a change. If I accept, draft it from the archived artifacts for my review without publishing anything.
```

<a id="p-lifecycle-actions--writing-effective-actions"></a>

### 编写有效的动作

- **让动作保持聚焦：** 明确预期结果、要使用的工具或证据，以及何时跳过。避免大型审查或重复正常工作流的指令。
- **处理缺失的输入和失败：** 说明当 issue 未关联、工具不可用或检查失败时该怎么做。明确是继续还是询问用户。
- **让动作可安全重复：** 写入前检查当前状态，避免重复的评论或链接，并且绝不无意中把 issue 向后移动。

例如，不要使用“更新 issue”，而应使用“找到关联的 issue。如果它处于 Todo，则将其移至 In Progress。其他状态保持不变。报告任何更新失败。”

如果动作需要运行现有脚本，请将命令以及处理其输出的指令放在 `instructions` 中。agent 会使用其可用工具运行该脚本；没有单独的 `command:` 字段。

<a id="p-lifecycle-actions--good-to-know"></a>

### 须知

- **执行：** 动作是给 agent 的指令，不是后台任务或保证投递的事件。直接使用的 CLI 命令（如 `openspec new change` 和 `openspec archive`）不会运行动作。
- **强制力：** 动作可以要求 agent 暂停或报告失败，但 OpenSpec 不会将动作结果作为策略门禁来强制执行。对于必须独立于 agent 运行或阻止合并的检查，请使用 CI。
- **重复运行和中断运行：** 当你恢复 Apply 或重新查看已完成的工作时，动作可能会再次运行。OpenSpec 不会跟踪动作执行，也不会自动重试失败的更新。恢复已有的变更不会重放 Create 动作，而创建失败会跳过 `change.create.completed`。
- **配置：** 工作流使用其初始指令读取时的动作列表。配置编辑会在下一次操作时生效。运行 `openspec lifecycle actions` 来诊断无效配置；返回的生命周期错误会阻止相关编辑。
- **预设：** 如果变更使用[预设](#p-presets)，预设的动作会先于项目的动作运行。同一个动作不能同时出现在两者中且名称相同。

升级 OpenSpec 后，运行 `openspec update` 来刷新你的技能。

确切的语法和验证规则见[配置参考](#p-configuration-config-yaml--lifecycle)，针对具体操作的行为见 [CLI 参考](#p-cli--openspec-instructions)。

在构建你自己的工作流？定义一个 `custom.` 钩子，并使用 [`openspec lifecycle actions --at <hook>`](#p-cli--openspec-lifecycle-actions) 从你自己的技能或编排器中检索其动作。

---

<a id="p-customize-schemas"></a>

## Schemas

> 更改 OpenSpec 产出的内容：产物、它们的顺序以及它们的模板。

schema 定义了 change 提案会产出什么：哪些产物、按什么顺序、来自哪些模板。例如，[spec-driven](#p-schemas-spec-driven) 是默认的内置 schema，它大致按此顺序产出以下四个产物，每个都建立在前一个之上：

```
proposal → specs → design → tasks
```

当你希望这些变成不同的文档时——无论是想要更少的文档、不同的名称，还是不同的结构——fork 一个 schema。

<a id="p-customize-schemas--where-schemas-live"></a>

### schema 存放位置

OpenSpec 按顺序在三个位置查找 schema，并使用它找到的第一个：

1. **你的项目**：`openspec/schemas/`，与仓库一起提交，这样整个团队都能获得它。
2. **你的机器**：macOS 和 Linux 上为 `~/.local/share/openspec/schemas`（如果你设置了 `$XDG_DATA_HOME`，则位于其下），Windows 上为 `%LOCALAPPDATA%\openspec\schemas`。此处的 schema 在你工作的每个项目中都可用。
3. **包内**：内置 schema，如 `spec-driven`，随 openspec 本身一同发布。

同一个名称可以存在于多个位置，更具体的位置优先。`openspec schema which` 会显示正在使用的是哪一份副本：

```
$ openspec schema which spec-driven
Schema: spec-driven
Source: project
Path: /your-project/openspec/schemas/spec-driven

Shadows:
  package: .../openspec/schemas/spec-driven
```

<a id="p-customize-schemas--whats-in-a-schema"></a>

### schema 里有什么

schema 由一个装着普通文件的文件夹定义：一个声明产物的 schema.yaml，以及每个产物各一个模板。下面是内置的 `spec-driven`：

```
spec-driven/
├── schema.yaml
└── templates/
    ├── proposal.md
    ├── spec.md
    ├── design.md
    └── tasks.md
```

- **schema.yaml**：声明每个产物、它生成的文件、它起始的模板、它首先需要什么，以及创建该产物时 agent 收到的指令。每个字段的约定都在 [schema.yaml](#p-schemas-schema-yaml) 中。
- **templates/**：每个产物对应一个 markdown 骨架，由 agent 填充。

下面是 tasks 产物在 schema.yaml 中的条目（已删减）：

```yaml
artifacts:
  - id: tasks
    generates: tasks.md
    description: Implementation checklist with trackable tasks
    template: tasks.md
    instruction: |
      ...what the agent is told when creating tasks.md...
    requires:
      - specs
      - design
```

内置 schema 随 openspec 包一同发布，所以你永远不会就地编辑它们。你通过 fork 来获得自己的副本。

<a id="p-customize-schemas--creating-your-own-custom-schema"></a>

### 创建你自己的自定义 schema

有两种方式可以获得你自己的 schema：

1. **fork 一个现有的 schema** 并编辑你的副本。当现有 schema 已经接近你想要的时，从这里开始，因为它里面的一切都已经能正常工作。
2. **从零开始**：当没有一个合适时，用 `openspec schema init` 搭建一个空 schema。

<a id="p-customize-schemas--fork-an-existing-schema"></a>

#### fork 一个现有的 schema

1. fork 你想作为起点的 schema，从项目根目录运行：

   ```console
   $ openspec schema fork spec-driven

   Note: Schema commands are experimental and may change.
   ✔ Forked 'spec-driven' to 'spec-driven-custom'

   Source: .../openspec/schemas/spec-driven (package)
   Destination: /your-project/openspec/schemas/spec-driven-custom
   ```

   传入第二个参数来指定名称（`openspec schema fork spec-driven team-flow`）。名称使用 kebab-case。

2. 编辑副本：schema.yaml 和模板。[编辑你的 fork](#p-customize-schemas--editing-your-fork) 涵盖了需要更改的内容。

3. 验证它：

   ```bash
   openspec schema validate spec-driven-custom
   ```

   这是在你在某个 change 进行到一半之前，唯一能捕获损坏 schema（缺少模板、YAML 错误、依赖环）的命令。

4. 在 openspec/config.yaml 中让项目指向它。这一步需要你自己做，因为 fork 不会改动 config.yaml：

   ```yaml
   schema: spec-driven-custom
   ```

5. 新的 change 提案现在会遵循你的 schema。更早创建的 change 会保留它们开始时使用的 schema。

要在不改动 config.yaml 的情况下替换所有地方的默认值，fork 成相同的名称：`openspec schema fork spec-driven spec-driven`。你项目的副本随后会遮蔽内置版本，正如 [schema 存放位置](#p-customize-schemas--where-schemas-live) 所解释的那样。

<a id="p-customize-schemas--start-from-scratch"></a>

#### 从零开始

`openspec schema init` 会搭建一个新 schema，而不是复制一个：

```console
$ openspec schema init lite --description "Lite flow" --artifacts proposal,tasks

✔ Created schema 'lite'
Schema created at: /your-project/openspec/schemas/lite
Artifacts: proposal, tasks
```

这个脚手架是空白的。产物只能来自内置的四个 id，且生成的模板不包含任何指令，所以在你编写自己的模板之前，agent 得到的指引较少。从这里开始，fork 的步骤同样适用：验证它，然后在 config.yaml 中指向它。

<a id="p-customize-schemas--editing-your-fork"></a>

### 编辑你的 fork

一个 fork 有两类需要编辑的文件：

- **templates/** 更改每个文档的骨架。往 tasks 模板中添加一个章节，每个新建的 tasks.md 都会以它开头。保持第一行的 `#` 标题：产物会继承它，因此每个生成的文件都以带标题的文档开始。
- **schema.yaml** 更改工作流本身：存在哪些产物、每个产物首先需要什么，以及创建它时 agent 收到的指令。

例如，要为更精简的流程去掉设计文档：

1. 从 schema.yaml 中删除 `design` 条目。
2. 从 `tasks` 的 `requires` 列表中移除 `design`。
3. 验证：

   ```console
   $ openspec schema validate spec-driven-custom

   ✓ Schema 'spec-driven-custom' is valid
   ```

跳过第 2 步，验证会捕获它：

```console
✗ Schema 'spec-driven-custom' has errors:
  error: Invalid dependency reference in artifact 'tasks': 'design' does not exist
```

每次手动编辑后都要验证。否则损坏的 schema 会在某个 change 进行到一半时暴露出来，届时工作流会请求一个并不存在的文件。与 config.yaml 一样，schema 的编辑会在下一次运行时到达 agent。

<a id="p-customize-schemas--a-fork-is-a-snapshot"></a>

### fork 是一个快照

`openspec update` 会刷新已安装的 skills，且从不触碰 `openspec/schemas/`。你的 fork 会完全保持你离开时的状态继续工作，这也意味着当内置 schema 演进时，它不再获得改进。若想以后再接收这些改进，请用新名称重新 fork 内置 schema，并把差异移植过来。

<a id="p-customize-schemas--sharing-schemas"></a>

### 共享 schema

共享 schema 就是复制它的文件夹。

- **与你的团队**：提交 `openspec/schemas/`，仓库中的每个人都会使用它。
- **跨项目**：把该文件夹放入 [schema 存放位置](#p-customize-schemas--where-schemas-live) 中的用户级目录。
- **来自社区**：浏览 [自定义 schema 示例](#p-community--custom-schema-examples)。把它复制到 `openspec/schemas/<name>`，它就会像你自己的 schema 一样正常工作。

我们正在开发一个 schema 注册表，包括公开的和私有的，以便可以按名称安装 schema，而不必手动复制。

---

<a id="p-presets"></a>

## Presets

> 在多个项目中使用同一套 OpenSpec 设置。

preset 是一个 YAML 文件，存放一套 OpenSpec 设置：一个 schema，加上任何 context、rules、operation 指引和 lifecycle actions。你把 preset 保存在一个地方，称为 preset collection，并在每个使用它们的项目中链接它们。

> [!IMPORTANT]
> 在你链接 preset 之前，项目中的每个成员都必须 [更新 OpenSpec](#p-installation)，它的 CI 也必须如此。较旧的版本会忽略该链接而不发出警告。

<a id="p-presets--create-a-preset"></a>

### 创建 preset

如果你的项目已经具备了你想要的设置，把它变成一个 preset。否则，自己写一个。

<a id="p-presets--use-your-projects-setup"></a>

#### 使用你项目的设置

在你的项目中运行这个命令，提供 preset 的名称和 preset collection 的文件夹：

```bash
openspec preset extract strict-tdd ../openspec-presets
```

OpenSpec 会做三件事：

- 把你的 `rules`、`operations`、`lifecycle` 和默认 schema 移到 preset 中。
- 把该 preset 链接到你的项目。
- 如果进行中的 change 使用该 schema，则将其切换到该 preset。

你的 `context` 保留在你的项目中。

<a id="p-presets--write-one-yourself"></a>

#### 自己写一个

**1. 创建 preset collection。** 它是一个文件夹，其 `presets/` 中存放你的 preset：

```
openspec-presets/
├── presets/
│   └── strict-tdd.yaml
└── schemas/
    └── tdd/
        ├── schema.yaml
        └── templates/
            └── ...
```

只有当某个 preset 使用 [你自己的 schema](#p-customize-schemas) 时，你才需要 `schemas/`。

**2. 编写 preset。** 使用与 `config.yaml` 相同的格式：

```yaml
schema: spec-driven

rules:
  tasks:
    - Write a failing test before each implementation task
```

文件名就是 preset 的名称，使用 kebab-case。每个 preset 都必须设置 `schema`。

<a id="p-presets--link-a-preset"></a>

### 链接 preset

> [!WARNING]
> 在链接 preset 之前先阅读它。你的 agent 会遵循它的指令，并且不经询问就运行它的 `auto` lifecycle actions。

在你的项目中运行这个命令，提供 preset 的名称和 preset collection 的仓库：

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets
```

这会把该 preset 添加到 `openspec/config.yaml`，使用仓库的最新提交：

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd]
```

提交那个文件。项目中工作的每个人都会获得该 preset 的同一个版本。

[配置参考](#p-configuration-config-yaml--presets) 解释了每个字段。

<a id="p-presets--try-a-preset-before-you-share-it"></a>

#### 在分享之前先试用 preset

从你机器上的一个文件夹链接它：

```bash
openspec preset add strict-tdd ../openspec-presets
```

对 preset 的编辑会在你下一次命令执行时生效。

`config.yaml` 会从它自己的文件夹计算并写入该文件夹的路径，例如 `../../openspec-presets`。如果你给出的是绝对路径，它就会使用那个路径。

当 preset 准备就绪时，把 preset collection 推送到 git 仓库。然后再次用该仓库的 URL 运行 `openspec preset add`，这样该链接对你的队友也能用。

<a id="p-presets--update-presets"></a>

### 更新 preset

把你的项目迁移到其 preset 的最新版本：

```bash
openspec preset update
```

这会更新 `openspec/config.yaml`，并打印出变更内容，以便你把它放进 pull request。进行中的 change 也会使用新版本。

在链接一个在你链接之后才添加到 preset collection 的 preset 之前，请先更新。`openspec preset add` 会到你项目已经链接的那次提交中查找 preset。

<a id="p-presets--get-presets-on-another-machine"></a>

### 在另一台机器上获取 preset

OpenSpec 会为你下载 preset。当队友拉取你的项目后，他们的下一条 OpenSpec 命令会下载它所链接的 preset collection。

- **私有仓库**：OpenSpec 使用你现有的 Git 凭据。
- **CI**：如果 preset collection 是私有的，给该 job 授予它的读取权限，例如使用 deploy key。
- **沙箱中的 agent**：如果你的 agent 无法联网，在你自己的终端中运行 `openspec list` 来下载 preset。
- **无法访问互联网**：改为把一个仓库克隆作为本地文件夹来链接。

<a id="p-presets--choose-a-preset-for-a-change"></a>

### 为 change 选择 preset

新的 change 会使用你链接的第一个 preset：

```bash
openspec new change add-login
```

要使用另一个，请指定它的名称：

```bash
openspec new change add-login --preset lightweight-tdd
```

要不使用任何 preset，改为指定一个 schema：

```bash
openspec new change add-login --schema spec-driven
```

一个 change 会保留它的 preset 直到被归档。要查看它使用的是哪个，运行 `openspec status --change add-login`：

```
Change: add-login
Schema: spec-driven
Preset: strict-tdd
```

当某个 change 正在使用某个 preset 时，不要解除链接。在重新链接该 preset 之前，作用于该 change 的命令会停止工作。

<a id="p-presets--combine-a-preset-with-your-projects-settings"></a>

### 把 preset 与项目的设置结合

一个 change 会同时使用它 preset 的设置和你项目的设置：

| Setting | What a change gets |
| --- | --- |
| `schema` | preset 的 |
| `context` | 先 preset 的，再项目的 |
| `rules` | 先 preset 的，再项目的 |
| `operations` | 先 preset 的，再项目的 |
| `lifecycle` | 先 preset 的 actions，再项目的 |

没有 preset 的 change 只使用你项目的设置。

给每个 lifecycle action 一个独有的名称。如果某个 preset 和你的项目使用了同一个名称，你的 agent 会停下来并通知你。要查看它们全部，运行 `openspec lifecycle actions`。

<a id="p-presets--stop-using-presets"></a>

### 停止使用 preset

**1. 保留 schema。** 如果进行中的某个 change 使用了来自你 preset collection 的 schema，把该 schema 的文件夹复制到项目中的 `openspec/schemas/`。

**2. 切换你的 change。** 在每个进行中的 change 的 `.openspec.yaml` 中，用 `schema` 替换 `preset`：

```yaml
schema: spec-driven
```

**3. 解除 preset 的链接。** 从 `openspec/config.yaml` 中移除 `presets`。如果要保留某个 preset 的其他任何设置，把它们复制到该文件中。

---
<a id="p-stores"></a>

## Stores（测试版）

> 规划跨越多个仓库的变更：一个 store，多个仓库。

OpenSpec 通常位于单个仓库内部：一个 `openspec/` 文件夹，就放在它所规划的代码旁边。store 把这个文件夹移入一个独立的仓库，多个代码仓库可以共享它。

在每台机器上完成一次性的设置之后，`status`、`new change` 和 `archive` 等命令就可以从任意目录针对该 store 工作。

```
         team-plans  (a store: OpenSpec in its own repo)
         ├── .openspec-store/store.yaml   the store's name
         └── openspec/
             ├── specs/
             └── changes/
                   ▲
                   │ set up once on each machine,
                   │ shared by pushing and cloning like any repo
     ┌─────────────┼─────────────┐
     │             │             │
 web-app       api-server     mobile-app
(code repo)   (code repo)    (code repo)
```

你像共享代码一样用 git 共享 store：自己提交、推送、拉取和审查。spec 和 change 像代码一样获得分支和 pull request。

<a id="p-stores--when-you-need-one"></a>

### 何时需要一个 store

使用 store 的两种常见原因：

- **前端和后端在分开的仓库中**：一个功能同时涉及两者，而规划需要单一归属地，而不是分成两半。

  ```
        shop-plans  (store)
        └── openspec/changes/add-discounts/    one plan for the feature
                  ▲
        ┌─────────┴─────────┐
        │                   │
    storefront             api
  (frontend repo)     (backend repo)
  ```

- **一个产品，多个客户端仓库**：Android、iOS 和 web 从各自的仓库发布，但共享同一种预期行为。spec 描述的是行为而非实现，因此一份 spec 就能服务这三者。

  ```
          product-specs  (store)
          └── openspec/specs/checkout/spec.md    the expected behavior
                    ▲
      ┌─────────────┼─────────────┐
      │             │             │
  android-app    ios-app       web-app
  (code repo)   (code repo)   (code repo)
  ```

你可以拥有不止一个 store，不过我们建议尽量少。

<a id="p-stores--set-up-a-store"></a>

### 设置 store

由一个人创建 store，然后其他人加入它。

1. **创建 store**（由一个人完成，每个团队一次）。运行 `openspec store setup` 并回答提示：

   ```bash
   # run from anywhere; it asks what to create and where
   openspec store setup
   ```
   
   它会问三个问题：
   
   - **Store name**：`team-plans`
   - **Where should this store live?**：预填为 `~/openspec/<name>`，按 Enter 接受，或输入另一个路径
   - **Create this store?**：显示即将创建的内容，回答 `Yes`
   
   然后它会报告创建了哪些内容：
   
   ```yaml
   Store ready: team-plans
   Location: ~/openspec/team-plans
   OpenSpec root: ready
   Registry: registered
   
   Next: run normal OpenSpec commands against this store, for example:
     openspec new change <change-id> --store team-plans
   Share this store by committing and pushing it like any Git repo.
   ```

2. **推送到你的 git 托管平台。** 先在托管平台上创建一个空的 `team-plans` 仓库。设置过程不会添加 git remote，所以先把 store 连接到该仓库，再推送：

   ```bash
   # connect the store to the empty repo on your git host
   cd ~/openspec/team-plans
   git remote add origin git@github.com:acme/team-plans.git

   # publish it
   git push -u origin main
   ```
   
3. **加入 store**（每个队友，每台机器一次）：
   
   ```bash
   # get the store onto your machine
   git clone git@github.com:acme/team-plans.git ~/openspec/team-plans
   
   # tell OpenSpec where it lives
   openspec store register ~/openspec/team-plans
   ```

   ```yaml
   Store registered: team-plans
   Location: /Users/you/openspec/team-plans
   OpenSpec root: ready
   Registry: registered
   ```
   
   注册会告诉你的机器这个 store 位于何处。store 的名称已经随仓库提交在其中，位于 `.openspec-store/store.yaml`。设置过程已经注册了创建者的副本，因此只有克隆出来的副本需要这一步。
   
4. **确认已生效**，从任意目录：
   
   ```bash
   # any OpenSpec command reaches the store by name
   openspec status --store team-plans
   ```

   ```yaml
   Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
   No active changes. Create one with: openspec new change <name> --store team-plans
   ```
   
<a id="p-stores--types-of-setups"></a>

### 设置类型

OpenSpec 有三种设置。本页其余部分使用这些名称：

- **repo-local**：OpenSpec 位于你的仓库内部，不使用 store。默认方式。
- **store-only**：你的仓库不保留自己的 spec 或 change。一切都放在 store 中。
- **store-optional**：你的项目有自己的 `openspec/` 文件夹，同时在你要求时也可以访问某个 store。

<a id="p-stores--the-default-openspec-inside-your-repo-repo-local"></a>

#### 默认方式：OpenSpec 位于你的仓库内部（`repo-local`）

`openspec init` 会在你的代码旁边放一个 `openspec/` 文件夹，该仓库的 spec 和 change 就存放在那里。不涉及 store。这是 [设置你的项目](#p-setup) 所讲解的设置方式，大多数项目永远不需要另一种。

```
web-app  (code repo)
└── openspec/
    ├── specs/
    └── changes/
```

<a id="p-stores--openspec-outside-your-repo-in-a-store-store-only"></a>

#### OpenSpec 位于你的仓库之外，放在一个 store 中（`store-only`）

仓库不保留自己的 spec 或 change。它规划的一切都放在 store 中，仓库配置里的一行把它们连接起来。

当同一个团队构建所有仓库并在一处做规划时很常见。[上面的示例](#p-stores--when-you-need-one) 全都是这种形态。

```
team-plans  (store)
└── openspec/
    ├── specs/       the repo's specs live here
    └── changes/     its changes too
          ▲
          │ store: team-plans   (the connecting line)
web-app  (code repo)
└── openspec/
    └── config.yaml    nothing else
```

<a id="p-stores--openspec-in-your-repo-and-in-a-store-store-optional"></a>

#### OpenSpec 同时位于你的仓库和 store 中（`store-optional`）

仓库对其自身的工作仍然是 repo-local，而 store 保存共享的 spec 和 change。在仓库内部，OpenSpec 使用你项目的 `openspec/` 文件夹，只有在你传入 `--store` 时才会访问 store。

当一个仓库在 store 出现之前就已使用 OpenSpec，或者一个基本独立的仓库只是偶尔涉及共享工作时，很常见。

```
team-plans  (store)
└── openspec/          the shared specs and changes
          ▲
          │ only when you pass --store team-plans
web-app  (code repo)
└── openspec/          this repo's own
    ├── config.yaml
    ├── specs/
    └── changes/
```

仓库可以从 repo-local 起步，之后再把它的 spec 和 change 移入 store。[把仓库的 spec 和 change 移入 store](#p-stores--move-a-repos-specs-and-changes-into-the-store) 演示了具体做法。

<a id="p-stores--where-artifacts-get-created-when-using-stores"></a>

### 使用 store 时产物创建在何处

当你使用 store 时，OpenSpec 还必须决定产物创建在何处。这取决于你的设置：

- **store-only**（你的项目只写入 store）：所有产物都创建在 store 中。下面的 `store:` 行记录了这一点。
- **store-optional**（你的项目有自己的 `openspec/` 文件夹，同时也使用 store）：产物创建在你的项目中，除非你在请求中指明 store，或为该 change 传入 `--store`。你的 agent 随后会在整个工作流程中携带这个标志。

OpenSpec 将产物写入两个位置之一：你项目的 `openspec/` 文件夹，或 store 的文件夹。它按这个顺序选择，第一个适用的选项生效：

1. **命令上的 `--store <id>`。** 选择指定的 store。OpenSpec 使用该 store 当前的 checkout，如有需要再使用项目的 [专用 checkout](#p-stores--using-stores-with-git-worktrees)，否则使用已注册的 checkout。如果所需的专用 checkout 不可用，命令会失败。
2. **你项目的 `openspec/` 文件夹。** 如果你的项目有自己的 `specs/` 或 `changes/` 文件夹，OpenSpec 会使用它们。
3. **你项目中的 `store:` 行。** store-only 项目记录其 store 的方式。
4. **你机器上的 `defaultStore`。** 以上都不适用时的兜底。

如果以上都不适用，而你有已注册的 store，命令会失败并列出它们。当某个 store 的 id 与你的仓库在其 `origin` remote 中的名称相匹配时，错误信息会指明该 store 以及选择它的 `store:` 行。OpenSpec 从不自行按名称挑选 store，因为不同组织中的仓库可能重名。

当 OpenSpec 选定一个 store 时，它会在命令输出之前打印 `Using OpenSpec root: ...`。

<a id="p-stores--the-store-line-store-only-projects"></a>

#### `store:` 行（store-only 项目）

在你项目的 `openspec/config.yaml` 中声明 store：

```yaml
# web-app/openspec/config.yaml
store: team-plans
```

你或你的 agent 在你项目内运行的一切现在都使用该 store，无需输入标志：

```bash
# inside web-app, connected
openspec status
```

```yaml
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
No active changes. Create one with: openspec new change <name> --store team-plans
```

- **没有这一行**：在 store-only 项目中运行普通命令，OpenSpec 会停下并报错，列出你已注册的 store。
- **提交它**：克隆你项目的队友也会获得 store 设置。使用默认的共享 checkout 时，他们需要在自己的机器上注册该 store（[设置 store 的第 3 步](#p-stores--set-up-a-store)）。对于独立 checkout，参见 [将 store 与 Git worktree 配合使用](#p-stores--using-stores-with-git-worktrees)。
- **与真实文件夹并存**：如果你的项目同时还有 `specs/` 或 `changes/` 文件夹，OpenSpec 会使用它们并忽略这一行，同时给出警告。

<a id="p-stores--install-integrations-in-a-store-only-repo"></a>

#### 在 store-only 仓库中安装集成

从代码仓库的根目录运行 init，以安装 AI 工具集成文件，而不把规划迁回该仓库：

```bash
# inside web-app, at the repository root
openspec init --scope project --tools claude
```

- **集成文件**：写入代码仓库。如果不带 `--scope project`，新的设置会把 skills 放到你的机器上，而仓库什么都得不到。
- **`openspec/config.yaml`**：逐字节保留，包括 `store:` 行。
- **`openspec/specs/` 和 `openspec/changes/`**：不会在代码仓库中创建。

OpenSpec 拒绝在代码仓库的子目录中运行此命令。请从仓库根目录运行。

OpenSpec 在此处也拒绝 `--language`，因为语言属于外部 store 的配置。请在 store 根目录运行 init，或直接编辑该配置。

<a id="p-stores--using-stores-with-git-worktrees"></a>

#### 将 store 与 Git worktree 配合使用

默认情况下，store-only 项目的 Git worktree 使用 store 的同一个 checkout。两个分别在 `web-app` 中处理 `feat/auth` 和 `feat/billing` 的 agent 可能会同时修改 `team-plans` 中 `main` 上的 spec 和 change。

**共享 store checkout（默认）**

```
web-app worktrees                Store checkout

Session A (feat/auth)    ──┐
                           ├── team-plans (main)
Session B (feat/billing) ──┘
```

使用专用 checkout 时，每个 worktree 可以使用自己独立的 store checkout。你的 agent 可以在两个仓库中处理不同的分支。

**专用 store checkout**

```
web-app worktrees                Store checkouts

Session A (feat/auth)    ───── team-plans (feat/auth)

Session B (feat/billing) ───── team-plans (feat/billing)
```

store 分支不必与代码分支一致。你或你的 agent 自行选择使用哪些分支。

<a id="p-stores--enable-dedicated-checkouts"></a>

##### 启用专用 checkout

你项目 `openspec/config.yaml` 中的 `checkout` 设置有两个可选值：

| Value | Which checkout of the store is used? |
| --- | --- |
| `shared` (default) | The checkout registered on your machine. |
| `dedicated` | The checkout set up for this worktree or clone. |

省略 `checkout` 或使用 `store: team-plans` 会保持共享 checkout。

要使用专用 checkout，先 [升级 OpenSpec 并刷新你的 agent skills](#p-installation--updating)。运行 `openspec update` 来刷新 skills。较旧的 CLI 版本不支持 `store:` 的映射形式。

然后在你的代码仓库中设置并提交以下内容：

```yaml
# web-app/openspec/config.yaml
store:
  id: team-plans
  checkout: dedicated
```

继续像往常一样请你的 agent 提出、应用和归档 change。第一次在某个 worktree 或克隆中使用 OpenSpec 时，你的 agent 会设置一个 store checkout。OpenSpec 会为该项目目录记住这个 checkout，因此同一目录中的新会话会复用它。

如果设置失败，或之前绑定的 checkout 丢失，你的 agent 会报告该问题。OpenSpec 不会回退到共享 checkout。

<a id="p-stores--working-with-dedicated-checkouts"></a>

##### 使用专用 checkout 工作

你和你的 agent 仍然在 store 仓库中提交、拉取、推送和合并变更。OpenSpec 不会同步仓库或清理 checkout。

**删除 worktree 之前：** 请你的 agent 检查其 store checkout 中是否有未提交或未推送的变更并予以保留。如果 store checkout 位于 worktree 内，删除 worktree 可能会一并删除它。

如果你想手动选择或更改 checkout，参见 [`openspec store bind`](#p-cli--openspec-store-bind) 和 [`openspec store unbind`](#p-cli--openspec-store-unbind)。

<a id="p-stores--defaultstore-on-your-machine"></a>

#### 你机器上的 `defaultStore`

如果你使用的每个项目都使用同一个 store，就设置一次。当 OpenSpec 找不到标志、找不到本地 `openspec/` 文件夹、也找不到 `store:` 行时，会回退到它：

```bash
# use team-plans whenever nothing else names a store
openspec config set defaultStore team-plans

# undo it
openspec config unset defaultStore
```

**保持本地执行的命令。** `init`、`update`、`templates`、`schemas` 以及 `openspec schema` 子命令只作用于当前目录，不接受 `--store`。

<a id="p-stores--move-a-repos-specs-and-changes-into-the-store"></a>

### 把仓库的 spec 和 change 移入 store

要把一个仓库从 repo-local 转为 store-only：

1. 把仓库 `openspec/specs/` 和 `openspec/changes/` 中的所有内容移到 store 中相同的文件夹下。
2. 删除现在已为空的文件夹，使仓库的 `openspec/` 文件夹中只剩 `config.yaml`。
3. 把 `store:` 行添加到该 `config.yaml`。

现在在仓库内运行 `openspec status` 会以 `Using OpenSpec root: team-plans` 开头。

<a id="p-stores--work-in-the-store"></a>

### 在 store 中工作

工作流程不会改变，对你和你的 agent 都是如此。propose、apply 和 archive 照旧运行。唯一的区别是产物创建在何处，[上一节](#p-stores--where-artifacts-get-created-when-using-stores) 涵盖了这一点。

在 store-only 仓库内部创建 change，它会落到 store 中：

```bash
# inside web-app; the store: line routes this to team-plans
openspec new change add-login
```

```yaml
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
Created change 'add-login' at /Users/you/openspec/team-plans/openspec/changes/add-login/
Schema: spec-driven
Next: openspec status --change add-login --store team-plans
```

- **它去了哪里**：进入 store 仓库，而不是你的代码旁边。
- **共享它**：在你提交并推送 store 仓库之前，该 change 只存在于你的 checkout 中。队友拉取后就能看到。工作流程写入的每个产物都是如此。
- **文档中的路径**：凡是文档显示 `openspec/` 路径的地方，在 store 设置中那个文件夹就是 store 的文件夹。

当产物创建到意料之外的位置时，`openspec doctor` 会检查你的设置而不做任何更改，并为每个发现打印修复方法：

```bash
# check the current root and its stores
openspec doctor
```

```yaml
Doctor

Root
  Location: /Users/you/openspec/team-plans
  OpenSpec root: ok
  Store: team-plans (metadata ok)

References
  (none declared)
```

当你想要同样的画面但不需要这些检查时，`openspec context` 会列出当前目录所配合使用的根目录和 store。

要在同一个编辑器窗口中打开 store 和一个仓库，好让你的 agent 能读取两者，参见 [Worksets（测试版）](#p-worksets)。

<a id="p-stores--read-specs-from-another-store"></a>

### 从另一个 store 读取 spec

你的仓库可以保留自己的 `openspec/` 文件夹，同时仍让你的 agent 读取另一个 store 的 spec。在仓库的 `openspec/config.yaml` 中的 `references:` 下声明该 store：

```yaml
# api-server/openspec/config.yaml
references:
  - team-plans
```

引用是只读的。你的工作留在你的仓库中，引用只改变告知你的 agent 的内容。OpenSpec 从已注册的 checkout 读取被引用的 store，即使你的项目使用专用 checkout。

当工作流程创建产物时，其指令会获得一个被引用 store 的 spec 索引，每项都带一行摘要和获取它的确切命令：

```xml
<referenced_stores>
<!-- Read-only upstream context. Fetch what you need; cite what you use. -->
Store team-plans (/Users/you/openspec/team-plans):
  - payments: Rules for charging and refunding customers.
  Fetch: openspec show <spec-id> --type spec --store team-plans
</referenced_stores>
```

引用也可以携带该 store 的克隆 URL，用于尚未拥有该 store 的机器：

```yaml
references:
  - team-plans
  - { id: design-system, remote: "git@github.com:acme/design-system.git" }
```

声明了 URL 之后，`openspec doctor` 会把缺失的 store 变成一条可粘贴的修复命令：

```yaml
# output wrapped to fit
References
  - team-plans: ok (/Users/you/openspec/team-plans)
  - design-system: Referenced store 'design-system' is not registered on this machine.
    Fix: git clone -- git@github.com:acme/design-system.git '/Users/you/openspec/design-system' &&
         openspec store register '/Users/you/openspec/design-system' --id design-system
```

<a id="p-stores--beta-limits"></a>

### 测试版限制

- **形态可能变化**：命令名称、标志和文件格式可能在不同版本之间变化。升级后请重新阅读本页。
- **有意不提供同步**：OpenSpec CLI 不会克隆、拉取或推送你的 store。过时的 checkout 在你拉取之前会显示过时的 spec，而引用读取的是磁盘上现有的内容。
- **每个 store 名称对应一个已注册 checkout**：在一个已经注册的名称下注册第二个文件夹会失败，并提示先运行 `openspec store unregister`。专用 checkout 不需要注册。

---

<a id="p-worksets"></a>

## Worksets（测试版）

> 在同一个编辑器窗口中打开 store 以及使用它的仓库，让你的 agent 同时看到两者。

使用 store 时，你的 agent 所需的上下文分散在多个文件夹中。spec 和 change 位于 store 中，而代码位于各个仓库中。在一个仓库中启动的 agent 只能读取和 grep 该仓库，别的都读不到，因此它只能基于一半的信息工作。

Worksets 是 OpenSpec 为此提供的工具。workset 是一份已保存、命名的文件夹列表，你可以一起打开它们。本页假设 store 已设置好，并已在你的机器上注册。[Stores（测试版）](#p-stores) 涵盖了那部分内容。

<a id="p-worksets--how-it-works"></a>

### 工作原理

- **它是什么**：一份命名的文件夹列表，仅保存在你的机器上。不会向成员文件夹写入任何内容，也不会提交任何内容。
- **打开时做什么**：OpenSpec 根据该列表生成一个 `.code-workspace` 文件，并在其中启动你的编辑器。每个成员文件夹都位于同一个窗口中。
- **你能得到什么**：编辑器的搜索，以及你在该窗口内运行的任何 agent，都能读取每个成员文件夹。agent 可以在同一个会话中 grep store 的 spec 和仓库的代码。
- **它不改变什么**：命令使用哪个 `openspec/` 文件夹。那仍然遵循 [产物创建在何处](#p-stores--where-artifacts-get-created-when-using-stores)。

<a id="p-worksets--set-it-up"></a>

### 设置它

1. **保存 workset**（每台机器一次）。把仓库和 store 列为成员，并指定用来打开它们的工具：

   ```bash
   # save a named list of folders you open together
   openspec workset create platform \
     --member ~/src/web-app \
     --member ~/openspec/team-plans \
     --tool code
   ```

   ```yaml
   Saved workset 'platform' (2 members) to your machine.
   Open it any time with: openspec workset open platform
   ```

2. **每次开始工作时打开它**：

   ```bash
   # open every member in one VS Code window
   openspec workset open platform
   ```

`openspec workset list` 显示你保存的内容，`openspec workset remove <name>` 删除一个 workset 而不触碰成员文件夹：

```yaml
platform  (opens in VS Code)
  web-app     /Users/you/src/web-app
  team-plans  /Users/you/openspec/team-plans
```

<a id="p-worksets--use-it-one-change-two-folders"></a>

### 使用它：一个 change，两个文件夹

假设 `add-login` change 位于 `team-plans` store 中，而它的代码位于 `web-app` 中。打开 `platform` workset 并请你的 agent 实现该 change。在那一个会话中，它可以：

- 读取 `team-plans/openspec/changes/add-login/` 以及旁边的 spec
- 编辑 `web-app/` 中的代码
- 在 `web-app` 内部运行 `openspec` 命令

没有 workset 时，agent 只能看到它启动时所在的那一个文件夹。

<a id="p-worksets--tools-out-of-the-box"></a>

### 开箱即用的工具

- **VS Code**（`--tool code`）和 **Cursor**（`--tool cursor`）：内置。各自打开一个窗口，包含所有成员文件夹。
- **终端中的 Claude Code 和 Codex**：在该流程重构期间，暂时停用其作为 workset 打开器的功能。`--tool claude` 或 `--tool codex` 会停下并报错说明这一点，并引导你使用 VS Code 或 Cursor。
- **其他编辑器**：在 [CLI 设置（config.json）](#p-configuration-config-json) 的 `openers` 键下添加它们。

---

<a id="p-skills"></a>

## 技能

> 每一个 OpenSpec 技能：参数、它创建什么，以及它如何回应。

<!-- 2026-08-11 起草：每条由一名子代理负责，各自对照
src/core/templates/workflows/ 中的工作流模板核实每一项论断；由主会话组装并统一校对
。术语：使用"change proposal"（变更提案），绝不单用"change"（用户决定，
2026-08-11）。结构（经用户审阅）：引言要点定义 Core/Optional，然后一张索引
表（Skill / Job / Type），再接一组平铺的 H2 条目，与
cli.md 的结构一致——不设分组小节。每条目的写法：一句职责说明，然后一张
两列键值表（表头行为 "Contract | Description"，所有条目统一）
，承载纯粹的输入/输出契约，
每个事实一行：Arguments（你传入什么；每个单元格自身包含其
可选/歧义行为）/ Creates（写入的确切路径；始终说明代码
边界）/ Response（代理反馈什么以及在哪里停止）。不写判断性
行：除职责说明外不写何时使用，不写 Not-for 路由，不写指南链接
（由指南链接到此处，而非反向）。ff 的职责写的是 "create a change proposal"（创建变更提案），
因为其模板会无条件搭建一个新的（若名称已存在则重定向），
这与旧的"剩余产物"表述相矛盾。所示路径为
默认单仓库布局，不加额外说明：参考页陈述的是默认情况，
而"store 移动规划主目录"这一事实应由 multi-repo/stores.md 讲解（
各工具命令拼写的说明同样留在 setup.md 和 supported-tools.md；
用户于 2026-08-11 删去了同时承载这两者的 NOTE）。H2 条目同时充当站点的
右侧目录栏 TOC，也是指南深层链接的锚点。源文件不含 frontmatter：sync-docs.mjs 将 H1 提升为 title，将 > 行提升为
description（README 在其页面索引中逐字固定该 > 行）。以下内容被有意
排除，每一项在别处都有归属：各工具的命令拼写和语法
（reference/supported-tools.md）、示例记录（quickstart 和指南）、提示和
何时使用的判断（归指南所有）、故障排查（help/troubleshooting.md）、
旧版 /openspec:* 命令（help/legacy/migration.md）。来源：旧的 docs/commands.md
按 sources.md 映射到此处；其中无依据的说法（apply "runs tests"、bulk-archive
的名称参数、固定的 tasks.md 文件名）已对照模板核实并删除。
技能名称来自 WORKFLOW_TO_SKILL_DIR（src/core/profile-sync-drift.ts）以及
src/core/templates/workflows/ 中的模板；core 集合见 src/core/profiles.ts:14。"Optional"
是文档中的集合标签（原为 "Expanded"；于 2026-08-12 更名：产品中唯一存储的
profile 值为 core 和 custom，因此 "expanded" 会被读作第三种 profile）。-->

每个技能都是一个文件夹。你的代理会先读取其中的 `SKILL.md`。有些技能还带有一个 `references/` 文件夹，包含额外细节。代理仅在任务需要时才打开参考文件，因此技能可以承载更多内容而不挤占你代理的上下文。`openspec update` 会让文件夹中的每个文件保持最新。

技能分为两个集合：

- **Core**：默认安装，主要的规划循环。
- **Optional**：仅在你添加它们时通过 [Profiles](#p-profiles) 安装。

`openspec` 路由器不属于任何一个集合。它随每个 profile 一同提供。

每个技能都期望项目已经使用 OpenSpec。在它的第一个会写入任何内容的步骤之前，技能会检查是否存在已解析的 root。不存在 root 时的行为取决于该技能是如何被触发的：

- **自动选择**：你的代理自行选择了该技能，而你没有点名 OpenSpec。它会放弃 OpenSpec 并正常回答你的请求，就像未安装 OpenSpec 时那样。
- **显式 OpenSpec 请求**：你点名了 OpenSpec，或按名称调用了该技能。它会在写入前停止并询问如何继续：在此运行 `openspec init`、用 `--store <id>` 指定一个 store，或在不使用 OpenSpec 的情况下继续。它会等待你的回答。

按名称调用技能总是属于第二种情况。若项目的 `openspec/config.yaml` 指定了本机无法解析的 store（未注册，或 `store:` 行格式错误），它不会被当作未初始化：技能会停止并显示该 store 错误及其修复方法。在这两种情况下，任何技能都不会自行创建 `openspec/` 目录。下面的条目描述每个技能在 root 就位后做了什么。

| 技能 | 职责 | 类型 |
|---|---|---|
| [openspec](#p-skills--openspec) | 路由器。向它询问任何事，它要么回答，要么把请求转交给合适的技能 | 始终安装 |
| [openspec-explore](#p-skills--openspec-explore) | 在想法成为变更提案之前把它想清楚 | Core |
| [openspec-propose](#p-skills--openspec-propose) | 一步创建一个变更提案及其全部规划产物 | Core |
| [openspec-apply-change](#p-skills--openspec-apply-change) | 实现变更提案的任务 | Core |
| [openspec-update-change](#p-skills--openspec-update-change) | 修订变更提案的计划 | Core |
| [openspec-sync-specs](#p-skills--openspec-sync-specs) | 将变更提案的 spec 更新合并到 `specs/`，而不归档它 | Core |
| [openspec-archive-change](#p-skills--openspec-archive-change) | 将已完成的变更提案移至归档 | Core |
| [openspec-new-change](#p-skills--openspec-new-change) | 以一个空脚手架开始一个变更提案 | Optional |
| [openspec-continue-change](#p-skills--openspec-continue-change) | 一次一个地创建下一个规划产物 | Optional |
| [openspec-ff-change](#p-skills--openspec-ff-change) | 一遍创建变更提案及实现所需的每一个产物 | Optional |
| [openspec-verify-change](#p-skills--openspec-verify-change) | 检查实现是否符合计划 | Optional |
| [openspec-bulk-archive-change](#p-skills--openspec-bulk-archive-change) | 一次归档多个变更提案 | Optional |
| [openspec-onboard](#p-skills--openspec-onboard) | 通过端到端完成一个真实的变更提案来学习工作流 | Optional |

下面的每个条目都会指明负责下一步的技能。无论你的 profile 是什么，技能读到的内容都一样，因此它不能假定下一个技能存在。某一步骤属于另一个技能时，它要么在运行时检查（"如果该技能已安装，否则……"），要么遵循 CLI 打印的恢复步骤。你得到哪个集合由 [Profiles](#p-profiles) 决定。

<a id="p-skills--openspec"></a>

### openspec

路由器，任何与 OpenSpec 相关事项的单一入口。当你不知道需要哪个技能时从这里开始。可以询问任何事。它检查你的项目状态，然后回答或把请求转交给执行该事项的技能。单靠模型必须去猜测 OpenSpec 的文件夹和命令。路由器为它提供了这张地图。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个问题（"add-auth 进展如何？"）、一个工作流，或按顺序排列的多个步骤（"实现 add-auth，然后归档它"）。 |
| **Creates** | 不直接创建任何内容。它将工作委派给适当的技能。 |
| **Response** | 回答问题或按顺序运行请求的工作流。对于状态类问题，它说明当前进展并提出下一步而不启动它。当某一步需要你的输入或需要你尚未安装的技能时停止，并说明如何继续。 |

<a id="p-skills--openspec-explore"></a>

### openspec-explore

在想法成为变更提案之前把它想清楚。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个主题：一个想法、一个问题、一项比较，或一个已有变更提案的名称，以便结合上下文探索。什么都不提供时，它进入探索模式。 |
| **Creates** | 默认不创建任何内容。它只读取和调查。应请求时它会记录洞见：在 `openspec/changes/<name>/` 下新建变更提案，或更新已有变更提案的 proposal、design、specs 或 tasks。绝不编写代码。 |
| **Response** | 一场开放对话，没有必需输出。当思路成形时，它总结问题、方法、未决问题和下一步，并提出记录它们。由你决定。实现绝不从这里开始。 |

<a id="p-skills--openspec-propose"></a>

### openspec-propose

一步创建一个变更提案并生成其全部规划产物。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个 kebab-case 名称（`add-dark-mode`）或一段纯描述。两者都不提供时会询问。 |
| **Creates** | `openspec/changes/<name>/`，包含 schema 定义的每个产物，按依赖顺序生成（spec-driven：proposal、spec deltas、design、tasks）。绝不编写代码。 |
| **Response** | 已创建的产物，可供审阅，以及下一步。到此停止；实现等待 `openspec-apply-change`。 |

<a id="p-skills--openspec-apply-change"></a>

### openspec-apply-change

实现变更提案的任务，沿着列表推进直到完成或受阻。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个变更提案名称（`add-auth`），可选。如果目标不明确，它列出活动中的变更提案并请你选择。 |
| **Creates** | 代码：每个任务所要求的最小改动，写入你的项目文件。在变更提案中，任务一完成就在承载该任务的任务文件里勾选每个已完成任务（`- [ ]` 改为 `- [x]`）。schema 可能跨多个文件跟踪任务。 |
| **Response** | 每个任务的进度，然后是总体计数（M 个任务中完成 N 个）。全部完成：建议使用 `openspec-archive-change`。因缺少产物而受阻：显示这些产物以及 CLI 的 `instruction` 字段给出的恢复步骤。任务不清晰或出错：暂停并询问。 |

<a id="p-skills--openspec-update-change"></a>

### openspec-update-change

修订变更提案现有的规划产物，并保持它们彼此
一致。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个变更提案名称，可选，加上你想要的修订。未说明修订时，它运行一次一致性审查：对照检查各产物是否存在矛盾、缺口和重复。 |
| **Creates** | 编辑已存在的产物文件。一个例外：对于以 glob 表示、例如 `specs/**/*.md` 且已至少有一个文件的产物，在你确认路径后，它可以添加一个缺失的配套文件。对于尚无文件的产物，它展示如何用 `openspec instructions` 创建下一个就绪的产物。绝不编写代码。 |
| **Response** | 展示每项拟议修订，并且只在你确认后才写入，一次一个产物。最后给出已修订的内容和下一步；实现等待 `openspec-apply-change`。 |

<a id="p-skills--openspec-sync-specs"></a>

### openspec-sync-specs

将一个变更提案的 spec 更新合并到 `specs/`，而不归档它。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个变更提案名称，可选。你也可以指定其部分 delta specs，此时只同步这些部分。 |
| **Creates** | 为每个 delta spec 编辑或创建 `openspec/specs/<capability-path>/spec.md`，将新增、修改、删除和重命名的需求合并到主 spec。绝不编写代码。 |
| **Response** | 在更新后的 specs 通过校验后，给出按能力分列的摘要，说明新增、修改、删除或重命名的需求。变更提案保持活动状态；归档等待 `openspec-archive-change`。 |

<a id="p-skills--openspec-archive-change"></a>

### openspec-archive-change

将已完成的变更提案移至归档。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个变更提案名称，可选。 |
| **Creates** | 将变更提案文件夹移至 `openspec/changes/archive/YYYY-MM-DD-<name>/`（若名称已以日期开头则不再添加日期）。经你批准，它先同步尚未同步的 delta specs。安装有 `openspec-sync-specs` 时，它运行该工作流。否则，它自行将 delta specs 合并到主 specs。绝不编写代码。 |
| **Response** | 在产物或任务不完整时，归档前发出警告并询问；存在 delta specs 时询问是否同步。最后给出摘要：名称、schema、归档位置、spec 同步状态以及任何警告。 |

<a id="p-skills--openspec-new-change"></a>

### openspec-new-change

以一个空脚手架开始一个变更提案。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个 kebab-case 名称（`add-user-auth`）或一段纯描述，仅在非默认工作流时再加一个 schema 名称。两者都不提供时会询问你想构建什么。 |
| **Creates** | `openspec/changes/<name>/`，作为空脚手架：尚无产物，绝不编写代码。 |
| **Response** | 脚手架的名称和位置、工作流的产物顺序、状态（M 个中完成 0 个）以及第一个产物的模板。起草产物等待 `openspec-continue-change`。 |

<a id="p-skills--openspec-continue-change"></a>

### openspec-continue-change

在变更提案中逐个创建下一个规划产物。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个变更提案名称，可选。如果仍不明确，它请你从最近修改的变更提案中选择。 |
| **Creates** | schema 顺序中下一个就绪的单一产物，写入变更提案文件夹。每次运行一个产物，绝不编写代码。 |
| **Response** | 已创建的产物、进度（M 个中完成 N 个）以及因此解锁的产物。规划完成时它会说明；实现转由 `openspec-apply-change` 处理。 |

<a id="p-skills--openspec-ff-change"></a>

### openspec-ff-change

一遍创建变更提案及实现所需的每一个规划产物。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个 kebab-case 名称或一段纯描述。两者都不提供时会询问。如果指定的变更提案已存在，它建议改为继续该提案。 |
| **Creates** | `openspec/changes/<name>/` 以及实现所需的每一个规划产物，按依赖顺序生成（spec-driven：proposal、specs、design、tasks），仅省略标记为跳过或有条件的产物。绝不编写代码。 |
| **Response** | 变更提案的名称和位置、创建的每个产物，以及任何被跳过的有条件产物及原因。到此停止；实现等待 `openspec-apply-change`。 |

<a id="p-skills--openspec-verify-change"></a>

### openspec-verify-change

检查实现是否与变更提案的产物一致。

| 契约 | 描述 |
|---|---|
| **Arguments** | 一个变更提案名称，可选。不明确时会询问，并列出具有 tasks 产物的变更提案。 |
| **Creates** | 不创建任何内容。它读取变更提案的产物和代码库。验证仅作报告。 |
| **Response** | 一份报告：Completeness、Correctness 和 Coherence 的记分卡，随后是 CRITICAL、WARNING 和 SUGGESTION 问题及建议，最后是归档就绪评估。它不做任何更改，也不归档。 |

<a id="p-skills--openspec-bulk-archive-change"></a>

### openspec-bulk-archive-change

一次归档多个变更提案。

| 契约 | 描述 |
|---|---|
| **Arguments** | 无。它列出活动中的变更提案，请你选择任意数量，并有一个全选选项。若没有活动的变更提案，它会说明并停止。 |
| **Creates** | 为每个被归档的变更提案创建 `openspec/changes/archive/YYYY-MM-DD-<name>/`（已有日期的名称保留其前缀）。每个变更提案的 spec deltas 先通过 `openspec-sync-specs` 同步。绝不编写代码。 |
| **Response** | 每个变更提案的状态表，以及针对整批的一个确认，然后是已归档、已跳过和失败的摘要，外加 spec 同步结果。当两个变更提案涉及同一个 spec 时，它检查代码库并按从旧到新的顺序同步已实现的 deltas。 |

<a id="p-skills--openspec-onboard"></a>

### openspec-onboard

通过端到端完成一个真实的变更提案来学习工作流。

| 契约 | 描述 |
|---|---|
| **Arguments** | 无。它扫描你的代码库寻找小型入门任务，请你选择一个或描述你自己的任务。 |
| **Creates** | 为所选任务创建一个真实的变更提案，一次一个产物，然后在你确认实现后编写真实代码。最后归档该变更提案。 |
| **Response** | 带解说的全流程演示，中途暂停等待你的输入：探索、创建、构建每个产物、实现、归档。最后给出回顾并指向 `openspec-propose`。大约需要 15 到 20 分钟。 |

---

<a id="p-cli"></a>

## CLI

> `openspec` 终端命令。

<!-- 安装、更新和卸载 CLI 本身的内容位于 installation.md。 -->

<a id="p-cli--commands"></a>

### 命令

**设置**

| 命令 | 作用 |
|---|---|
| [`openspec init`](#p-cli--openspec-init) | 在项目中初始化 OpenSpec。 |
| [`openspec update`](#p-cli--openspec-update) | 更新 OpenSpec 已安装的指令文件。 |
| [`openspec config`](#p-cli--openspec-config) | 查看并更改全局配置。 |

**变更与 specs**

| 命令 | 作用 |
|---|---|
| [`openspec list`](#p-cli--openspec-list) | 列出变更，或用 `--specs` 列出 specs。 |
| [`openspec show`](#p-cli--openspec-show) | 以 markdown 或 JSON 打印一个变更或 spec。 |
| [`openspec view`](#p-cli--openspec-view) | specs 和变更的单屏仪表盘。 |
| [`openspec validate`](#p-cli--openspec-validate) | 检查变更和 spec 的结构性问题。 |
| [`openspec archive`](#p-cli--openspec-archive) | 将已完成的变更移至归档并更新主 specs。 |

**工作流与 schema**

你的代理在工作流中运行其中大部分命令。

| 命令 | 作用 |
|---|---|
| [`openspec new`](#p-cli--openspec-new) | 创建一个新的变更目录。 |
| [`openspec status`](#p-cli--openspec-status) | 一个或每个活动变更的产物完成状态。 |
| [`openspec instructions`](#p-cli--openspec-instructions) | 用于创建产物或变更、应用、归档的指令。 |
| [`openspec lifecycle`](#p-cli--openspec-lifecycle) | 列出为每个 hook 配置的生命周期动作。 |
| [`openspec templates`](#p-cli--openspec-templates) | 某个 schema 的产物解析后的模板路径。 |
| [`openspec schemas`](#p-cli--openspec-schemas) | 列出可用的工作流 schema。 |
| [`openspec schema`](#p-cli--openspec-schema) | 检查、分叉或创建 schema（实验性）。 |
| [`openspec preset`](#p-cli--openspec-preset) | 将 preset 链接到项目。 |

**多仓库（beta）**

| 命令 | 作用 |
|---|---|
| [`openspec store`](#p-cli--openspec-store) | 创建并管理 store：在你的机器上注册的独立 OpenSpec 仓库。 |
| [`openspec doctor`](#p-cli--openspec-doctor) | 报告解析到的 OpenSpec root 的关系健康状况。 |
| [`openspec context`](#p-cli--openspec-context) | 打印解析到的 OpenSpec root 的工作上下文。 |
| [`openspec workset`](#p-cli--openspec-workset) | 组合、保留并打开个人工作视图。 |

**实用工具**

| 命令 | 作用 |
|---|---|
| [`openspec version`](#p-cli--openspec-version) | 报告已安装的版本，并可选地检查更新。 |
| [`openspec install`](#p-cli--openspec-install) | 安装独立的 `openspec`，它无需 Node.js 即可运行。 |
| [`openspec feedback`](#p-cli--openspec-feedback) | 提交关于 OpenSpec 的反馈。 |
| [`openspec completion`](#p-cli--openspec-completion) | 安装或生成 shell 补全。 |

**已弃用**

| 命令 | 作用 |
|---|---|
| [`openspec change`](#p-cli--openspec-change) | 用于变更的 show、list 和 validate 的名词形式。CLI 会发出警告并指向动词优先的命令。 |
| [`openspec spec`](#p-cli--openspec-spec) | 用于 spec 的 show、list 和 validate 的名词形式，带有相同的警告。 |

每条命令都接受 `-h, --help`。不带参数的 `openspec` 命令还接受：

- `-V, --version`：打印 CLI 版本。
- `--no-color`：禁用彩色输出。

<a id="p-cli--openspec-init"></a>

### openspec init

在项目中初始化 OpenSpec。

```bash
openspec init                        # current directory, interactive tool picker
openspec init --tools claude,cursor  # set up specific tools, no prompts
openspec init --tools none           # openspec/ structure only, no tool files
```

不带 `--tools` 时，init 会在交互式终端中提示你选择工具。在非交互式终端中，它会配置它在项目中检测到的工具。如果未检测到任何工具，它会以退出码 1 退出并列出有效的 id，除非已安装[全局 skills](#p-setup--install-the-skills-once-for-every-project)：此时项目会使用这些全局 skills。

**仅存储仓库**

当 `openspec/config.yaml` 包含 `store:` 行且仓库中没有本地 specs 或 changes 时，从仓库根目录运行 init：

```bash
# install Claude Code integration files in the code repo
openspec init --scope project --tools claude
```

- **集成文件**：写入代码仓库中。
- **`openspec/config.yaml`**：逐字节保留。
- **`openspec/specs/` 和 `openspec/changes/`**：不在代码仓库中创建。

从子目录运行 init 会以退出码 1 退出，并提示你从仓库根目录运行。`--language` 也会以退出码 1 退出，因为语言属于外部存储的配置。请在存储根目录运行 init，或直接编辑该配置。

**参数**

| 参数 | 说明 |
|---|---|
| `path` | 要初始化的项目目录。默认：当前目录。不存在时创建。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--tools <tools>` | 逗号分隔的[工具 id](#p-supported-tools)、`all` 或 `none`。跳过提示。不带 `--force` 时，如果 init 会丢弃对全局 skill 的编辑，则以退出码 1 退出。 |
| `--language <language>` | 向新项目配置添加一条语言指令。当仓库的 `store:` 行指向外部存储时被拒绝。 |
| `--force` | 清理遗留文件并丢弃受影响的全局 skill 编辑，无需询问。 |
| `--profile <profile>` | 覆盖本次运行的全局配置 profile：`core`（标准工作流集合）或 `custom`（保存在全局配置中的工作流）。 |
| `--no-animation` | 显示静态欢迎界面而非动画界面。 |
| `--copilot-cloud`, `--no-copilot-cloud` | 写入或不写入 GitHub 托管 Copilot agent 所需的文件。它们需要项目中的 skills。参见 [GitHub Copilot](#p-supported-tools--github-copilot)。 |
| `--scope <scope>` | 为这台机器安装 skills（`global`）或将它们与仓库一同提交（`project`）。 |

已有项目若拥有自己的 skills，会保留它们，除非你指定 `--scope global`。

切换到全局 skills 时，OpenSpec 会先安装它们，再删除你项目中的副本。

对于新项目，OpenSpec 按以下顺序选择 skills 的安装位置。

1. `--scope`
2. `OPENSPEC_SKILLS_SCOPE`
3. 机器的 `skillsScope` 设置

默认情况下，skills 会全局安装，除非你的工具需要项目 skills，或你启用了托管 Copilot。

**输出**

当 skills 安装在项目中（`--scope project`）时，OpenSpec 会将它们一次性写入 `.agents/skills/`。需要它们的工具会在自己的文件夹中获得链接。Windows 使用副本。

```
▌ OpenSpec structure created
✔ Setup complete for Claude Code

OpenSpec Setup Complete

Created: Claude Code
7 skills in .agents/skills/ (also in .claude/skills/)
Config: openspec/config.yaml (schema: spec-driven)

Getting started:
  Start your first change: /openspec-propose "your idea"
```

当 skills 安装在当前机器上时，摘要行会显示 `7 skills in ~/.agents/skills/ for every project on this machine`，且项目只包含 `openspec/`。

`--tools none` 仅创建 `openspec/` 文件夹，不配置任何工具。对于已初始化的项目，init 会就地重写已安装的文件，摘要会显示 `Refreshed: Claude Code` 以及 `Config: openspec/config.yaml (exists)`。

**退出码**

- `0`：设置完成。
- `1`：无效的 `--tools`、`--profile` 或 `--scope` 值（或 `OPENSPEC_SKILLS_SCOPE`），非交互式运行且未检测到工具且未指定 `--tools`，全局安装失败或所选工具均无法使用该安装，或无效的仅存储调用。

<a id="p-cli--openspec-update"></a>

### openspec update

更新 OpenSpec 已安装的指令文件。

```bash
openspec update             # refresh tools whose files are older than the CLI
openspec update --force     # rewrite files even when they're current
openspec update --dry-run   # list what an update would change, and change nothing
```

**哪些 skills 会被更新**

Update 会安装与当前 CLI 版本匹配的 skills。

| 你的 skills 安装位置 | 在哪里运行 `openspec update` |
|---|---|
| 在你的项目中 | 在该项目中 |
| 全局 | 在项目外，或在使用全局 skills 的项目中 |

更新项目 skills 会保留全局 skills 不变，除非你选择切换。

**切换到全局 skills**

使用此命令[将现有项目迁移到全局 skills](#p-upgrade-2-1--switch-to-global)，即使已保存项目偏好设置也是如此。

```bash
openspec init --scope global
```

如果你的项目拥有自己的 skills 且尚未保存偏好设置，`openspec update` 也会在终端中提供此选项。按 Enter 将 skills 保留在项目中。自动化更新会将 skills 保留在原处。

**被编辑过的全局 skills**

在替换或删除你已编辑过的全局 skill 文件或无法验证的文件之前，OpenSpec 会先询问。

拒绝会使你的全局和项目 skills 均保持不变。使用 `--force` 可不经询问丢弃这些编辑，包括在脚本中。

**参数**

| 参数 | 说明 |
|---|---|
| `path` | 要更新的项目目录。默认：当前目录。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--force` | 即使 skills 已是最新也重写它们。丢弃受影响的全局编辑而不切换 scope。 |
| `--dry-run` | 显示将发生的变化，不写入文件也不提问。跳过 CLI 升级检查。 |
| `--json` | 以 JSON 打印 dry-run 结果。需要 `--dry-run`。 |

设置 `OPENSPEC_NO_UPDATE_CHECK=1` 以跳过 CLI 升级提示。

**预览更新**

查看 OpenSpec 将添加、更新或删除哪些文件。

```bash
openspec update --dry-run
```

```
2 file(s) would change:
  update  .agents/skills/openspec-propose/SKILL.md  (openspec)
  add     ~/.config/openspec/config.json  (openspec)
```

预览还会显示如果你选择切换可能会变化的全局 skills。使用 `--dry-run --force` 预览强制更新。

**JSON 输出**

`--dry-run --json` 将计划打印为单个 JSON 文档。

```json
{
  "changes": [
    { "path": ".agents/skills/openspec-propose/SKILL.md", "action": "update", "tool": "openspec" },
    { "path": "~/.config/openspec/config.json", "action": "add", "tool": "openspec" }
  ],
  "notes": [],
  "failures": [],
  "asks": false
}
```

| 字段 | 内容 |
|---|---|
| `changes[].path` | 相对于项目的路径。项目外的文件（例如全局配置）使用 `~/...` 或主目录外的绝对路径。 |
| `changes[].action` | `add`、`update` 或 `delete`。新字节与旧字节相同的文件不会被列出。 |
| `changes[].tool` | 文件所属的已配置工具，例如 `claude`。不属于任何单个工具的文件为 `openspec`：`.agents/skills/` 中的共享 skills、全局配置，以及遗留产物清理。 |
| `globalSkills` | 仅当全局 skills 可能变化时出现。参见下方示例。 |
| `notes[]` | 用于提示和警告的 `{ code, message }`。普通刷新时为空。 |
| `failures[]` | OpenSpec 在写入前可检测到的每个问题的 `{ tool, error }`。其他工具仍会被纳入计划。 |
| `asks` | 交互式更新是否会提示用户。使用 `--force` 时始终为 `false`。不包括 CLI 升级提示。 |

即使 `asks` 为 `false`，也要检查退出码和 `failures`。

**全局 skill 变化**

计划的这一部分会显示可能替换已编辑全局 skill 的更新。

```json
{
  "globalSkills": {
    "write": "possible",
    "changes": [
      {
        "path": "~/.agents/skills/openspec-propose/SKILL.md",
        "action": "update",
        "edit": "edited"
      }
    ]
  }
}
```

| `globalSkills` 中的字段 | 内容 |
|---|---|
| `write` | 全局变化是自动发生还是需要做出选择。 |
| `changes[]` | 每个受影响文件的 `path`、`action` 和 `edit` 状态。 |
| `toolSelectionPending` | 当你尚未选择工具时为 `true`。仅显示共享 skill 文件。 |

| `write` | 含义 |
|---|---|
| `definite` | OpenSpec 计划自动进行这些更改。 |
| `possible` | 这些更改取决于你对提示的回答。 |

| `edit` | 含义 |
|---|---|
| `clean` | 未检测到编辑，或文件是新的。 |
| `edited` | 文件与已知的已安装版本不同。 |
| `unknown` | OpenSpec 无法验证文件是否已被编辑。 |

使用 `--force` 时，`edited` 和 `unknown` 文件都可能出现在 `definite` 更新中。

**错误**

规划前的失败仍会打印一个 JSON 文档，其中包含空计划以及一个 `status` 数组，数组包含 `severity`、`code`（`update_error`）和 `message`。退出码为 1。

**输出**

当每个工具的文件都与 CLI 版本匹配时：

```
✓ All 1 tool(s) up to date (v1.7.0)
  Tools: claude

Use --force to refresh files anyway.
```

当某个工具的文件来自较旧的 CLI 时（或使用 `--force`，此时会改为打印 `Force updating 1 tool(s): claude`）：

```
Updating 1 tool(s): claude (1.6.0 → 1.7.0)

✔ Updated Claude Code

✓ Updated: Claude Code (v1.7.0)
Tools: Claude Code
```

涉及基于 IDE 的工具（例如 Cursor 或 Kiro）的更新会以 `Restart your IDE to refresh skills.` 结尾。

如果没有 `openspec/` 目录或全局安装，update 会失败。

```
✖ Error: No OpenSpec directory found. Run 'openspec init' first.
```

**退出码**

| 退出码 | 含义 |
|---|---|
| `0` | 更新完成、无需更新任何内容，或已生成 dry-run 计划。 |
| `1` | 更新失败或无法生成 dry-run 计划。 |

如果你拒绝必需的替换或 OpenSpec 无法提示批准，update 会以 `1` 退出。

dry run 可能以 `0` 退出，但仍会在 `failures` 中报告问题。

<a id="p-cli--openspec-config"></a>

### openspec config

查看并更改全局配置。

```bash
openspec config list                  # see current settings
openspec config set profile core      # change one value
openspec config profile               # interactive workflow picker
```

| 子命令 | 作用 |
|---|---|
| `path` | 打印配置文件位置。 |
| `list` | 显示所有当前设置。 |
| `get <key>` | 打印单个值，原始且可脚本化。 |
| `set <key> <value>` | 设置值，并强制转换其类型。 |
| `unset <key>` | 移除键，使其默认值生效。 |
| `reset` | 将所有配置重置为默认值。 |
| `edit` | 在 `$EDITOR` 中打开配置文件。 |
| `profile [name]` | 配置安装哪些工作流。 |

配置对你的机器是全局的，以 JSON 形式存储在 `config path` 指向的位置：若已设置，则为 `$XDG_CONFIG_HOME/openspec/config.json`，否则为 `~/.config/openspec/config.json`（macOS、Linux）或 `%APPDATA%\openspec\config.json`（Windows）。每个子命令都接受 `--scope <scope>`，但目前只有 `global` 可用。任何其他 scope 都会以退出码 1 退出，并显示 `Error: Project-local config is not yet implemented`。

<a id="p-cli--openspec-config-path"></a>

#### openspec config path

```bash
openspec config path
```

```
/Users/you/.config/openspec/config.json
```

<a id="p-cli--openspec-config-list"></a>

#### openspec config list

```bash
openspec config list          # readable settings plus profile summary
openspec config list --json   # raw config as JSON
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印配置对象。 |

**输出**

先列出每项设置，再显示 profile 摘要。它将 profile 标记为显式或默认，并将 `delivery` 标记为已废弃：

```
featureFlags: {}
profile: core
delivery: skills

Profile settings:
  profile: core (default)
  delivery: skills (retired in 2.0, ignored)
  workflows: propose, explore, apply, update, sync, archive (from core profile)
```

<a id="p-cli--openspec-config-get"></a>

#### openspec config get

```bash
openspec config get profile
```

**参数**

| 参数 | 说明 |
|---|---|
| `key` | 要读取的键。使用点号访问嵌套值（`featureFlags.workspaces`）。 |

**输出**

原始值，可直接用于脚本。对象会以紧凑 JSON 打印：

```
core
```

**退出码**

- `0`：已打印值。
- `1`：键没有值，且不打印任何内容。

<a id="p-cli--openspec-config-set"></a>

#### openspec config set

```bash
openspec config set profile core
openspec config set featureFlags.workspaces true
```

**参数**

| 参数 | 说明 |
|---|---|
| `key` | 要写入的键，嵌套值使用点号。 |
| `value` | 新值。`true`/`false` 会转为布尔值，数字字符串会转为数字。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--string` | 将值存储为字符串，跳过类型强制转换。 |
| `--allow-unknown` | 允许 schema 不认识的键。 |

**输出**

```
Set featureFlags.workspaces = true
```

`delivery` 仍会被接受，以便旧脚本继续工作，但它不再改变任何内容（[升级到 2.0](#p-upgrade-to-2)）：

```
Set delivery = "skills"
Note: delivery no longer changes anything; OpenSpec 2.0 installs skills only.
```

未知键和无效值会在保存任何内容之前以退出码 1 失败：

```
Error: Invalid configuration key "bogus.key". Unknown top-level key "bogus".
Use "openspec config list" to see available keys.
Pass --allow-unknown to bypass this check.
```

```
Error: Invalid configuration - profile: Invalid option: expected one of "core"|"custom"
```

如果配置文件存在但不包含 JSON 对象——无论是因为它根本不是有效 JSON，还是因为其根为其他类型（如 `null` 或数组）——`config set`、`config unset` 和 `config profile` 都会以退出码 1 退出并保持文件不变。使用 `openspec config edit` 修复它，或用 `openspec config reset --all` 替换它：

```
Error: /home/you/.config/openspec/config.json could not be parsed, so it was left unchanged.
Fix it with "openspec config edit", or reset it with "openspec config reset --all".
```

在修复之前，遥测以及 `openspec update` 中的后台更新检查会保持关闭。显式的 `openspec version --check` 仍会运行。

<a id="p-cli--openspec-config-unset"></a>

#### openspec config unset

```bash
openspec config unset profile
```

移除键，使默认值重新生效。具有内置默认值的键始终计为已设置，因此即使你从未设置它们，也会报告成功：

```
Unset profile (reverted to default)
```

完全没有值的键会打印 `Key "featureFlags.nothere" was not set`。两种情况都以 0 退出。无法解析的配置文件会改为以 1 退出，与 `config set` 相同。

<a id="p-cli--openspec-config-reset"></a>

#### openspec config reset

```bash
openspec config reset --all      # asks for confirmation
openspec config reset --all -y   # no prompt
```

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 必需。重置所有内容。 |
| `-y, --yes` | 跳过确认提示。 |

**输出**

```
Configuration reset to defaults
```

不带 `--all` 时，它会以退出码 1 退出并打印用法行。

**退出码**

- `0`：重置完成，或你在提示时回答否。
- `1`：缺少 `--all`。
- `130`：提示被 Ctrl-C 取消。

<a id="p-cli--openspec-config-edit"></a>

#### openspec config edit

```bash
openspec config edit
```

在 `$EDITOR` 中打开配置文件（回退到 `$VISUAL`），若文件缺失则先用默认值创建它。编辑器关闭时会验证文件。无效 JSON 或无效配置会以退出码 1 退出。

编辑器值可以带有参数和带引号的路径，例如 `code --wait` 或 `"/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" -w`。它会被拆分为单词而不经过 shell，因此 `$VAR`、`~` 和 `;` 会按字面传递。无法启动或以非零退出的编辑器会打印一行错误并以退出码 1 退出。

未配置编辑器时，它以退出码 1 退出：

```
Error: No editor configured
Set the EDITOR or VISUAL environment variable to your preferred editor
Example: export EDITOR=vim
```

<a id="p-cli--openspec-config-profile"></a>

#### openspec config profile

```bash
openspec config profile        # interactive picker (needs a terminal)
openspec config profile core   # apply the core profile directly
```

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 可选的 profile 名称。仅存在 `core`。它选择 core 工作流。 |

不带名称时，交互式选择器会显示你当前的工作流，允许你更改它们（复选框列表），打印差异，并在 OpenSpec 项目内提供为你运行 `openspec update` 的选项。在终端外，它以退出码 1 退出：

```
Interactive mode required. Use `openspec config profile core` or set config via environment/flags.
```

**输出**

更改后的配置不会到达项目，直到它们更新：

```
Config updated. Run `openspec update` in your projects to apply.
```

**退出码**

- `0`：已保存 profile，或你保留了当前设置。
- `1`：未知 profile、无终端，或提供的 `openspec update` 失败。
- `130`：选择器被 Ctrl-C 取消。
<a id="p-cli--openspec-list"></a>

### openspec list

列出变更，或使用 `--specs` 列出规范。

```bash
openspec list                    # active changes, most recently modified first
openspec list --archived         # archived changes
openspec list --all              # active and archived changes
openspec list --specs            # specs with requirement counts
openspec list --json             # machine-readable, includes the resolved root
```

这些行来自已解析根目录下的 `openspec/changes/` 和 `openspec/specs/`。默认的变更列表会跳过 `openspec/changes/archive/`。

**选项**

| 标志 | 作用 |
|---|---|
| `--specs` | 列出规范而不是变更。 |
| `--changes` | 列出变更。这是默认行为。 |
| `--archived` | 仅列出已归档的变更。不能与 `--specs` 组合使用。 |
| `--all` | 列出活动中的和已归档的变更。不能与 `--specs` 组合使用。优先于 `--archived`。 |
| `--sort <order>` | `recent`（最近修改优先）或 `name`。默认：`recent`。规范始终按名称排序。 |
| `--json` | 输出 JSON 而不是表格。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

每个变更一行：名称、任务状态、最后修改时间。状态列显示 `No tasks`、`2/5 tasks` 或 `✓ Complete`。

```
Changes:
  add-rate-limit     No tasks      just now
```

`--all` 将活动中的和已归档的变更分组在各自的标题下。每组采用选定的排序方式：

```
Changes:
  add-rate-limit     No tasks      just now

Archived Changes:
  2026-08-10-add-login     ✓ Complete    2d ago
```

```
Specs:
  api     requirements 1
```

`--json` 会添加任务计数以及取值为 `no-tasks`、`in-progress` 或 `complete` 的 `status`：

```json
{
  "changes": [
    {
      "name": "add-rate-limit",
      "completedTasks": 0,
      "totalTasks": 0,
      "lastModified": "2026-08-11T13:44:40.171Z",
      "status": "no-tasks"
    }
  ],
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

使用 `--archived` 或 `--all` 时，每个变更对象都包含一个 `archived` 布尔值。合并后的数组采用选定的排序方式。当已归档变更的受跟踪任务文件中存在未勾选的任务时，它仍可能具有 `in-progress` 状态。不带这两个标志时，JSON 结构保持不变。

空列表会输出 `No active changes found.`、`No archived changes found.`、`No changes found.` 或 `No specs found.`，并且仍以 0 退出。

变更是指直接位于 `openspec/changes/` 下的目录。与规范不同，变更不能嵌套在命名空间文件夹中。像 `changes/mobile/` 这样仅包裹一个变更（`changes/mobile/refresh-token/`）的文件夹会被列出，状态为 `not a change`，随后是一条警告，指出其中的嵌套目录。`--json` 用 `nested` 数组标记该条目，并添加一个顶层的 `warnings` 数组。`show`、`status`、`validate` 和 `archive` 会以相同消息拒绝该文件夹。要修复它，请将变更上移，并把命名空间并入其名称：

```bash
mv openspec/changes/mobile/refresh-token openspec/changes/mobile-refresh-token
rmdir openspec/changes/mobile
```

**退出码**

- `0`：已输出列表，即使为空。
- `1`：未找到 OpenSpec 根目录（在项目之外，且未提供 `--store`）。

<a id="p-cli--openspec-show"></a>

### openspec show

打印变更或规范，支持 markdown 或 JSON。

```bash
openspec show add-rate-limit              # change: prints proposal.md
openspec show add-rate-limit --diff       # change: append requirement diffs
openspec show api                         # spec: prints spec.md
openspec show api --json --no-scenarios   # spec JSON without scenario text
```

未提供名称时，show 会询问要查看变更还是规范，然后列出可选项。在非交互式终端中，它会以 1 退出，并改为打印直接用法形式。

**参数**

| 参数 | 说明 |
|---|---|
| `item-name` | 要显示的变更或规范，按文件夹名称指定（`add-rate-limit`、`api`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 输出结构化 JSON 而不是原始 markdown。 |
| `--type <change\|spec>` | 当变更和规范同名时选择类型。 |
| `--no-interactive` | 从不提示：缺少名称会变为错误。 |
| `--deltas-only` | JSON，变更：将输出限制为增量。变更 JSON 已经是仅有增量，因此输出与普通 `--json` 相同。 |
| `--requirements-only` | `--deltas-only` 的已弃用别名。在 stderr 上发出警告。 |
| `--diff` | 变更：追加每个需求的增量差异。对规范忽略并发出警告。 |
| `--requirements` | JSON，规范：保留需求文本，清空 `scenarios` 数组。 |
| `--no-scenarios` | JSON，规范：与 `--requirements` 输出相同。 |
| `-r, --requirement <id>` | JSON，规范：按从 1 开始的位置输出单个需求。不能与 `--requirements` 组合使用。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而不是当前项目。 |

不适用于已解析类型的标志会被忽略，并在 stderr 上发出警告。

**输出**

文本模式是原始透传：变更输出其 `proposal.md`，规范输出其 `spec.md`。

```
# Add rate limiting

## Why
Unauthenticated clients can exhaust the API.

## What Changes
- Add per-client rate limiting to the public API.
```

对于变更，`--diff` 先输出 proposal，然后是一个 `Specifications Changed (diffs)` 小节。ADDED 需求包含其完整文本。REMOVED 需求保留作者编写的 Reason 和 Migration。RENAMED 需求显示 FROM 和 TO。MODIFIED 需求显示与对应主需求的统一差异。

如果 MODIFIED 标题仅在折叠大小写或空白后才匹配，输出会同时包含差异和一条警告，说明归档匹配是精确匹配。如果主规范或需求缺失，输出会发出警告并打印完整的增量块。没有文本差异的 MODIFIED 块会打印 `(no textual changes)`。

带 `--json` 的变更呈增量结构：

```json
{
  "id": "add-rate-limit",
  "title": "Add rate limiting",
  "deltaCount": 1,
  "deltas": [
    {
      "spec": "api",
      "operation": "ADDED",
      "description": "Add requirement: The API SHALL limit each client to 100 requests per minute.",
      "requirement": {
        "name": "Rate limit",
        "text": "The API SHALL limit each client to 100 requests per minute.",
        "scenarios": [
          {
            "name": "Client exceeds the limit",
            "rawText": "- **WHEN** a client sends its 101st request within a minute\n- **THEN** the API responds 429"
          }
        ]
      },
      ...
    }
  ],
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

每个需求携带其 `name`，即 `Requirement:` 之后的标题文本。这是归档用于匹配 MODIFIED、REMOVED 和 RENAMED 条目的名称。每个场景携带其 `name`，即 `Scenario:` 之后的标题文本。任一标题末尾的一串 `#` 不属于名称。

`--json --diff` 保持此顶层结构。MODIFIED 增量会获得一个 `diff` 字符串、一个 `warning` 字符串，或两者兼有。其他操作保持不变。空的 `diff` 字符串表示主块和增量块在文本上完全相同。

带 `--json` 的规范列出其需求及场景。需求与场景携带与变更 JSON 相同的 `name` 字段：

```json
{
  "id": "api",
  "title": "api",
  "overview": "Public HTTP API behavior.",
  "requirementCount": 1,
  "requirements": [
    {
      "name": "Health endpoint",
      "text": "The API SHALL expose a health endpoint.",
      "scenarios": [
        {
          "name": "Health check succeeds",
          "rawText": "- **WHEN** a client requests GET /health\n- **THEN** the API responds 200"
        }
      ]
    }
  ],
  "metadata": {
    "version": "1.0.0",
    "format": "openspec"
  },
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

未知名称会提示相近的匹配项：`Unknown item 'does-not-exist'. Did you mean: add-rate-limit, api?`。同时匹配变更和规范的名称会报错并要求提供 `--type`。

**退出码**

- `0`：已输出条目。
- `1`：名称未知或有歧义、在终端外未提供名称、`-r` 索引越界、`--requirements` 与 `-r` 组合，或 `--diff` 无法读取增量或主规范。

<a id="p-cli--openspec-view"></a>

### openspec view

打印一屏展示的规范与变更仪表板。

```bash
openspec view   # project summary in one screen
```

view 打印一次仪表板后退出。它不读取任何按键。变更按任务进度分组：Draft（尚无任务）、Active（任务进行中，带进度条和百分比）、Completed（所有任务均已勾选）。规范列表附带需求计数，从多到少排序。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

```
OpenSpec Dashboard

════════════════════════════════════════════════════════════
Summary:
  ● Specifications: 1 specs, 1 requirements
  ● Draft Changes: 1
  ● Active Changes: 0 in progress
  ● Completed Changes: 0

Draft Changes
────────────────────────────────────────────────────────────
  ○ add-rate-limit

Specifications
────────────────────────────────────────────────────────────
  ▪ api                            1 requirement

════════════════════════════════════════════════════════════

Use openspec list --changes or openspec list --specs for detailed views
```

当任何变更存在进行中的任务时，会出现一行 `Task Progress` 摘要。

每个活动中的变更还会在其任务进度条下方显示其 schema 和产物状态：

```text
    └─ [spec-driven] proposal✓ specs→ design→ tasks✓
```

| 标记 | 产物状态 |
|---|---|
| `✓` | 其输出已存在。即使任务清单未完成，已存在的 tasks 产物也算完成。 |
| `→` | 可以创建。 |
| 无标记 | 被缺失的依赖阻塞。 |
| `(skipped)` | 该变更跳过它。 |

如果无法加载工作流，view 会打印警告，并让该变更的任务进度保持可见。运行 `openspec status --change <name>` 可单独检查该工作流。执行 `openspec view --store <id>` 后，请将相同的 `--store <id>` 传递给 status。

**退出码**

- `0`：已输出仪表板。
- `1`：未找到 OpenSpec 根目录（在项目之外，且未提供 `--store`）。

<a id="p-cli--openspec-validate"></a>

### openspec validate

检查变更和规范的结构性问题。

```bash
openspec validate add-rate-limit   # one change or spec, by name
openspec validate --all            # every change and spec
```

未提供名称且未提供批量标志时，validate 会提示你选择条目。在非交互式终端中，它会以 1 退出，并改为打印批量标志。

**参数**

| 参数 | 说明 |
|---|---|
| `item-name` | 要验证的变更或规范，按文件夹名称指定（`add-rate-limit`、`api`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 验证每个变更和规范，并在存在时验证 `openspec/config.yaml` 中的 `lifecycle:` 块。 |
| `--changes` | 验证每个变更。 |
| `--specs` | 验证每个规范。 |
| `--archived` | 检查已归档变更中的任务完成情况，而不验证其已应用的规范增量。 |
| `--strict` | 将警告视为失败。 |
| `--type <change\|spec>` | 当变更和规范同名时选择类型。 |
| `--json` | 输出结构化报告而不是文本。 |
| `--report <mode>` | 批量输出：`full`（默认）或 `findings`。需要显式的批量作用域。 |
| `--concurrency <n>` | 批量运行中的最大并行验证数。默认：`OPENSPEC_CONCURRENCY`，否则为 6。 |
| `--no-interactive` | 从不提示：名称缺失或有歧义会变为错误。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

批量运行会为每个条目打印一行状态，随后是任何发现项，最后以总计结束：

```
✓ change/add-rate-limit
✓ spec/api
Totals: 2 passed, 0 failed (2 items)
```

使用 `--all` 且 config.yaml 中存在 `lifecycle:` 块时，运行会添加一个 `config/lifecycle` 条目。在 `--json` 中它带有 `"id": "lifecycle"` 和 `"type": "config"`，并且 `summary.byType` 会新增一个 `config` 条目。失败的块会列出每个问题，并指出解释该问题的命令：

```
✓ change/add-rate-limit
✗ config/lifecycle
  ✗ [ERROR] lifecycle: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Totals: 1 passed, 1 failed (2 items)
Details: openspec lifecycle actions
```

`--changes`、`--specs` 以及单条目运行从不检查 `lifecycle:`。

**任务复选框发现项**

进度只统计复选框，不统计其他内容，因此以普通项目符号编写的任务文件会被读作零个任务：`openspec list` 和 `openspec status` 报告没有工作，`openspec archive` 也没有可标记为未完成的内容。Validate 会对每个列出工作却不含任何复选框的受跟踪任务文件报告 `WARNING`：

```text
⚠ [WARNING] tasks.md: This change counts as 0 tasks: no line in its tracked task files is a checkbox, so "openspec list" and "openspec status" report no work and "openspec archive" has nothing to flag as incomplete. Write each task as "- [ ] 1.1 Description".
```

仅当变更的整个受跟踪集合中完全没有复选框时才会触发该警告。真实清单旁的一份纯文本文件不会被报告，而编写中的变更只要出现一个复选框就会保留其进度。`--strict` 会将警告变为失败。行号位于 `--json` 报告中。

围栏代码块、HTML 注释、YAML front matter 和缩进代码不会被扫描，因此粘贴的终端示例绝不会被误认为任务列表。

**归档合并发现项**

对于变更，validate 会在不写入文件的情况下，针对当前主规范运行 archive 的合并构建器。它会把合并冲突（例如缺失的 `MODIFIED` 目标或冲突的 `ADDED` 需求）报告为 `INFO`：

```text
ℹ [INFO] api/spec.md: Archive would refuse this delta: api MODIFIED failed for header "### Requirement: Rate limiting" - not found
```

即使验证通过，这些发现项也会在文本和 JSON 输出中出现。`INFO` 从不改变退出码，包括在 `--strict` 下：缺失的目标可能属于尚未归档的同级变更。已同步到主规范中的增量遵循 archive 现有的合并规则。

此检查不会运行 archive 后续的合并规范验证或退役检查。一份干净的报告并不能保证 archive 会成功。

如果合并预检无法启动，一条 `INFO` 发现项会解释原因。现有验证发现项和退出码保持不变。

失败的条目会列出每个问题及其修复方法：

```
Change 'add-rate-limit' has issues
✗ [ERROR] api/spec.md: ADDED "Rate limiting" must include at least one scenario
Next steps:
  - Ensure change has deltas in specs/: use headers ## ADDED/MODIFIED/REMOVED/RENAMED Requirements
  - Each requirement MUST include at least one #### Scenario: block
  - Debug parsed deltas: openspec show add-rate-limit --json --deltas-only
```

`--json` 为本次运行打印一份报告：

```json
{
  "items": [
    {
      "id": "add-rate-limit",
      "type": "change",
      "valid": true,
      "issues": [],
      "durationMs": 2
    }
  ],
  "summary": {
    "totals": {
      "items": 1,
      "passed": 1,
      "failed": 0
    },
    "byType": {
      "change": {
        "items": 1,
        "passed": 1,
        "failed": 0
      }
    }
  },
  "version": "1.0",
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

`issues` 条目携带 `ERROR`、`WARNING` 或 `INFO` 的 `level`。

**退出码**

- `0`：每个已验证条目均通过，包括空的批量作用域。
- `1`：某个条目失败、报告请求无效、`openspec/config.yaml` 无法读取或不是有效 YAML，或运行失败（例如名称未知或没有 OpenSpec 根目录）。无法读取或解析的配置会在检查任何条目之前停止运行；在 `--json` 下，它会作为单个 `status` 条目报告，代码为 `unreadable_config` 或 `unparseable_config`。

<a id="p-cli----report-fullfindings"></a>

#### --report full|findings

选择显式批量验证作用域的输出：

- **`full`**：每个条目。这是默认值。显式指定 `--report full` 会保持现有输出结构，不添加报告元数据。
- **`findings`**：仅包含有问题的条目，包括带警告或信息但仍通过的条目。每个条目仍会被验证。总计、严格模式行为和退出码保持不变。

```bash
openspec validate --all --report findings
openspec validate --archived --report findings --json
```

**作用域**

| 标志 | Findings 的 `report.scope` |
|---|---|
| `--all` | `all` |
| `--changes` | `changes` |
| `--specs` | `specs` |
| `--changes --specs`，或带任一标志的 `--all` | `all` |
| `--archived` | `archived` |

两种显式报告模式都会拒绝位置参数形式的条目名称、缺失的批量作用域，或归档作用域与活动作用域的组合。

<a id="p-cli--findings-text-output"></a>

##### 发现项文本输出

**人类可读输出**：stdout 打印 `Scope: <scope> (<count> items)`，然后打印总计。当没有带问题的条目时：

```text
Scope: all (2 items)
No item findings.
Totals: 2 passed, 0 failed (2 items)
```

带问题的条目标签、严重级别标签、路径和消息会打印到 stderr。活动作用域失败在总计之后保留 `Details:` 重跑提示。现有的根目录横幅和进度输出可能出现在报告之前。

<a id="p-cli--findings-json-output"></a>

##### 发现项 JSON 输出

`--report findings --json` 打印一份文档。此示例有两个干净条目：

```json
{
  "report": {
    "kind": "validation-findings",
    "version": "1.0",
    "scope": "all",
    "returnedItems": 0,
    "totalItems": 2
  },
  "itemFindings": [],
  "summary": {
    "totals": { "items": 2, "passed": 2, "failed": 0 },
    "byType": {
      "change": { "items": 1, "passed": 1, "failed": 0 },
      "spec": { "items": 1, "passed": 1, "failed": 0 }
    }
  },
  "root": { "path": "/Users/you/projects/my-app", "source": "nearest" }
}
```

- **`report.kind` 和 `report.version`**：标识 `validation-findings` 结构，版本为 `1.0`。没有顶层的 `version` 或 `items`。
- **`report.returnedItems` 和 `report.totalItems`**：分别统计返回的记录数和所有已验证条目数。
- **`itemFindings`**：`issues` 数组非空的完整条目记录。包含 `ERROR`、`WARNING` 和 `INFO` 问题。每条记录保留 `id`、`type`、`valid`、`issues` 和 `durationMs`。已归档条目使用 `type: "change"`。
- **`summary`**：完整运行的总计和按类型计数，而不是返回子集的计数。空作用域的总计为零并以 0 退出。
- **`root`**：与完整报告相同的已选根目录元数据。

**记录保留**：返回的条目保持其在完整报告中的顺序，以及条目或问题上的任何附加字段。过滤不会重写消息或位置，包括可选的 `line` 和 `column` 字段。

**命令失败**：根目录选择或条目发现失败会保留现有的 `status` 诊断并以 1 退出。它们不会返回已完成的发现项报告或成功的空报告。

<a id="p-cli--invalid-report-requests"></a>

##### 无效的报告请求

两种显式报告模式都会在根目录选择或条目发现之前拒绝以下请求：

- 不受支持的报告值，包括空字符串。
- 位置参数形式的条目名称，即使带有批量标志。
- 没有显式的批量作用域。
- `--archived` 与 `--all`、`--changes` 或 `--specs` 组合。

在 JSON 模式下，被拒绝的请求以 1 退出，仅包含一个单元素的 `status` 数组。它没有 `root` 或报告负载：

```bash
openspec validate --all --report bogus --json
```

```json
{
  "status": [
    {
      "severity": "error",
      "code": "invalid_validation_report_request",
      "message": "Unknown validation report 'bogus'.",
      "fix": "Use --report full|findings with --all, --changes, --specs, or --archived, without an item name. Do not combine archived and active scopes."
    }
  ]
}
```

人类可读模式将错误打印到 stderr。没有值的裸 `--report` 是 Commander 语法错误，会输出到 stderr，包括在带 `--json` 时；它不使用此诊断信封。

<a id="p-cli--filter-a-full-report-externally"></a>

##### 在外部过滤完整报告

如需自定义 JSON 视图，可使用 `jq` 或 PowerShell 过滤完整报告。这些脚本示例会保留验证退出码，并保持命令错误文档不变。

在 Bash 中使用 `jq`：

```bash
if validation_json=$(openspec validate --all --json); then
  validation_exit=0
else
  validation_exit=$?
fi
printf '%s\n' "$validation_json" |
  jq 'if has("items") then .items |= map(select(.issues | length > 0)) else . end'
exit "$validation_exit"
```

在 PowerShell 中：

```powershell
$validationJson = openspec validate --all --json
$validationExit = $LASTEXITCODE
$validationReport = $validationJson | ConvertFrom-Json
if ($validationReport.PSObject.Properties.Name -contains 'items') {
  $validationReport.items = @($validationReport.items | Where-Object { $_.issues.Count -gt 0 })
}
$validationReport | ConvertTo-Json -Depth 100
exit $validationExit
```

这些自定义视图保留完整报告的键，但省略干净条目。它们既不是完整的 full-v1 报告，也不是带版本的 `--report findings` 结构。
<a id="p-cli--openspec-archive"></a>

### openspec archive

将已完成的变更移至归档并更新主规范。

与 AI 代理协作时，请使用 [archive skill](#p-skills--openspec-archive-change)。CLI 应用固定的合并规则，可能会拒绝该 skill 能在上下文中调和的规范变更。

**维护模式：** 我们会修复确定性合并实现中的缺陷，但不计划添加新的合并特性。现有的 CLI 工作流仍受支持。我们计划替换该合并实现，并在做出破坏性变更之前为脚本和 CI 提供迁移路径。参见 [#2033](https://github.com/Fission-AI/OpenSpec/issues/2033)。

```bash
openspec archive add-rate-limit -y                # archive one change, merge its deltas
openspec archive add-rate-limit -y --skip-specs   # archive without touching the specs
```

不带名称时，archive 会提示你选择一个变更。在非交互式终端中，它会以 1 退出并打印重新运行的命令。

**Arguments**

| Argument | What it is |
|---|---|
| `change-name` | 要归档的变更，按文件夹名称指定（`add-rate-limit`）。 |

**Options**

| Flag | Effect |
|---|---|
| `-y, --yes` | 对每个确认都回答是：规范更新、未完成的任务、跳过的验证。 |
| `--skip-specs` | 归档而不触碰主规范（基础设施、工具或仅文档的变更）。 |
| `--no-validate` | 跳过验证。archive 会先请你确认，`-y` 会替你回答。 |
| `--json` | 打印结构化结果而不是文本。需要 `--yes` 来确认规范更新。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根，而不是当前项目。 |

**Output**

成功运行会报告任务状态、预览规范更新、应用更新，并给出归档文件夹名称：

```
Task status: ✓ Complete

Specs to update:
  api: update
Applying changes to openspec/specs/api/spec.md:
  + 1 added
Totals: + 1, ~ 0, - 0, → 0
Specs updated successfully.
Change 'add-rate-limit' archived as '2026-08-11-add-rate-limit'.
```

变更文件夹会整体移动到 `openspec/changes/archive/2026-08-11-add-rate-limit/`，其名称前加上当天的日期。每个 delta 合并到对应的主规范中：上面 ADDED 的需求被追加到 `openspec/specs/api/spec.md`。不带 `-y` 时，archive 会显示预览并在更新前询问。拒绝更新仍会归档该变更，只是不动规范。

使用 `--json --yes` 时：

```json
{
  "archive": {
    "change": "add-rate-limit",
    "archivedAs": "2026-08-11-add-rate-limit",
    "path": "/Users/you/projects/my-app/openspec/changes/archive/2026-08-11-add-rate-limit",
    "specsUpdated": true,
    "totals": {
      "added": 1,
      "modified": 0,
      "removed": 0,
      "renamed": 0
    }
  },
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

Archive 会先验证变更，并拒绝未通过验证的变更：

```
Validation errors in change delta specs:
  ✗ ADDED "Rate limiting" must include at least one scenario

Validation failed. Please fix the errors before archiving.
To skip validation (not recommended), use --no-validate flag.
```

未完成的任务只会警告，不会阻止。交互式 archive 会询问是否继续，而 `-y` 会自动继续：

```
Task status: 1/2 tasks
Warning: 1 incomplete task(s) found. Continuing due to --yes flag.
```

**Exit codes**

- `0`：变更已归档，无论是否更新了规范。
- `1`：验证失败、变更名称未知，或需要确认但无法读取回答。

<a id="p-cli--openspec-new"></a>

### openspec new

创建一个新的变更目录。

```bash
openspec new change add-caching                                # metadata only
openspec new change add-search --goal "Users can search docs"  # record a goal
```

`new` 只有一个子命令 `new change <name>`。它创建 `openspec/changes/<name>/`，其中包含单个 [`.openspec.yaml` 元数据文件](#p-configuration-change-metadata)：

```yaml
schema: spec-driven
created: 2026-08-11
```

在链接了 [presets](#p-presets) 的项目中，该文件使用 `preset` 而不是 `schema`。

这里不会脚手架生成产物（proposal、specs、design、tasks）。你稍后编写它们，`openspec status` 会告诉你下一个是哪个。

**Arguments**

| Argument | What it is |
|---|---|
| `name` | 变更的文件夹名称（`add-caching`）。 |

**Options**

| Flag | Effect |
|---|---|
| `--description <text>` | 同时在变更目录中创建一个包含此文本的 `README.md`。 |
| `--goal <text>` | 在 `.openspec.yaml` 中存入一行 `goal:`。 |
| `--preset <name>` | 该变更使用的 [Preset](#p-presets)。默认值：`openspec/config.yaml` 中链接的第一个。 |
| `--schema <name>` | 该变更的工作流 schema，不使用 preset。默认值：`spec-driven`，即唯一内置的 schema。不能与 `--preset` 同时使用。 |
| `--json` | 以 JSON 而不是文本打印创建的变更。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根，而不是当前项目。 |

**Output**

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching
```

如果该变更使用 preset，`Preset:` 行会跟随在 `Schema:` 之后，下面的 JSON 在 `change` 中会有一个 `preset` 字段。

当没有找到 `openspec/` 目录时，`new change` 会在你当前所在的位置创建一个，并说明这一点：

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching

Note: no OpenSpec root was found here, so one was created at openspec/.
Run `openspec init` to finish setting this project up, or delete that directory if you meant a different project.
```

该提示与其他人类可读输出一起写入 stdout，在 `--json` 下永远不会出现。

在已存在 `openspec/` 的项目中使用 `--json` 时：

```json
{
  "change": {
    "id": "add-caching",
    "path": "/Users/you/projects/my-app/openspec/changes/add-caching",
    "metadataPath": "/Users/you/projects/my-app/openspec/changes/add-caching/.openspec.yaml",
    "schema": "spec-driven"
  },
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

当没有找到 `openspec/` 目录且 `new change` 创建了一个时，JSON 结构相同。`root.path` 是你运行命令所在的目录，`root.source` 为 `implicit`：

```json
"root": {
  "path": "/Users/you/projects/my-app",
  "source": "implicit"
}
```

**Exit codes**

- `0`：变更已创建。
- `1`：变更已存在、schema 未知、preset 未链接，或同时使用了 `--preset` 和 `--schema`。

<a id="p-cli--openspec-status"></a>

### openspec status

报告单个变更或所有活动变更的产物完成状态。

```bash
openspec status --change add-rate-limit          # checklist view
openspec status --change add-rate-limit --json   # structured report
openspec status --all                            # every active change
openspec status --all --json                     # one batch report
```

当存在活动变更时，必须恰好使用 `--change` 或 `--all` 之一。两者都不用，status 会以 1 退出并列出可用的变更，即使只有一个变更也是如此：

```text
✖ Error: Missing required option --change (or --all for every active change). Available changes:
  add-rate-limit
```

当项目没有活动变更时，status 会打印 `No active changes. Create one with: openspec new change <name>`，且即使不使用任何标志也以 0 退出。使用 `--all --json` 时，同样的空状态为 `{ "changes": [], "message": "No active changes.", "root": ... }`。

**Options**

| Flag | Effect |
|---|---|
| `--change <id>` | 要报告的变更，按文件夹名称指定。 |
| `--all` | 报告所有活动变更，按名称排序。不能与 `--change` 同时使用。 |
| `--schema <name>` | 覆盖该变更的 schema。未知名称会报错。 |
| `--json` | 打印结构化报告而不是文本。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根，而不是当前项目。 |

**Output**

一个 schema 产物的清单：`[x]` 已完成，`[ ]` 可写，`[-]` 在其依赖的产物存在之前被阻塞。

```
Change: add-rate-limit
Schema: spec-driven
Change root: /Users/you/projects/my-app/openspec/changes/add-rate-limit
Progress: 2/4 artifacts complete

[x] proposal
[x] specs
[ ] design
[-] tasks (blocked by: design)

Next: openspec instructions design --change "add-rate-limit" --json
```

如果该变更使用 [preset](#p-presets)，`Preset:` 行会跟随在 `Schema:` 之后，JSON 中也有 `preset` 字段。

`Next:` 行指出推动该变更前进的那一条命令，因此 `openspec status` 足以在新会话中重新接手一个变更。在规划尚未完成时，它会指出下一个就绪的产物；当所有规划产物都存在后，它会指出 `openspec instructions apply`：

```
[x] proposal
[x] specs
[x] design
[x] tasks

All planning artifacts complete!
Next: openspec instructions apply --change "add-rate-limit" --json
```

当解析出的根是 store 时，它会带上 `--store <id>`，并给出与 JSON `nextSteps` 句子相同的命令。

`--json` 会添加每个产物的依赖、解析后的文件路径以及建议的下一步。节选：

```json
{
  "changeName": "add-rate-limit",
  "schemaName": "spec-driven",
  "isComplete": false,
  "nextSteps": [
    "Run openspec instructions design --change \"add-rate-limit\" --json before writing that artifact."
  ],
  "artifacts": [
    {
      "id": "proposal",
      "outputPath": "proposal.md",
      "status": "done",
      "requires": []
    },
    {
      "id": "design",
      "outputPath": "design.md",
      "status": "ready",
      "requires": [
        "proposal"
      ]
    },
    {
      "id": "tasks",
      "outputPath": "tasks.md",
      "status": "blocked",
      "requires": [
        "specs",
        "design"
      ],
      "missingDeps": [
        "design"
      ]
    }
  ]
}
```

使用 `--all --json` 时，`changes` 包含每个变更的相同状态对象，但不含每个变更的 `root`。所选根在外层信封中只出现一次。此示例对上面显示的每个变更状态字段进行了裁剪：

```json
{
  "changes": [
    {
      "changeName": "add-rate-limit",
      "schemaName": "spec-driven",
      "artifacts": []
    }
  ],
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

如果某个变更无法加载，批处理会继续。其条目包含 `changeName` 和一个 `status` 诊断，而其他条目仍可用。该命令以 1 退出（JSON 模式也如此），这样 CI 就不会把不完整的报告当作成功。JSON 输出仍是一份可解析的文档。

**Exit codes**

- `0`：所有请求的状态都已打印；空的 `--all` 报告也以 0 退出。
- `1`：请求的某个变更加载失败、缺少 `--change` 或 `--all`、两个标志同时使用、变更不存在，或 schema 覆盖值未知。

<a id="p-cli--openspec-instructions"></a>

### openspec instructions

打印用于创建产物或变更、应用或归档的指令。代理会在工作流中运行它，以获取下一步的指令文本。

```bash
openspec instructions create                             # inputs for creating a new change
openspec instructions proposal --change add-rate-limit   # how to write one artifact
openspec instructions apply --change add-rate-limit      # how to implement the change
openspec instructions archive --change add-rate-limit    # inputs for archiving
```

**Arguments**

| Argument | What it is |
|---|---|
| `artifact` | schema 中的产物 id（`spec-driven` 中为 `proposal`、`specs`、`design`、`tasks`），或保留字 `create`、`apply` 和 `archive`。使用 `--change` 时，`create` 改为读取名为 `create` 的 schema 产物。 |

**Options**

| Flag | Effect |
|---|---|
| `--change <id>` | 要为其生成指令的变更。除 `create` 外均必填。 |
| `--schema <name>` | 覆盖该变更的 schema。与 `create` 一起使用时，不要用 preset。 |
| `--preset <name>` | 仅用于 `create`：该变更将使用的 [preset](#p-presets)。默认值：`openspec/config.yaml` 中链接的第一个。不能与 `--schema` 同时使用。 |
| `--json` | 打印结构化对象而不是文本。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根，而不是当前项目。 |

**Output**

产物形式会打印一个指令块：任务、要写入的文件、如何编写、该产物的模板，以及完成后会解锁什么。

```
<artifact id="proposal" change="add-rate-limit" schema="spec-driven">

<task>
Create the proposal artifact for change "add-rate-limit".
Initial proposal document outlining the change
</task>

<output>
Write to: /Users/you/projects/my-app/openspec/changes/add-rate-limit/proposal.md
</output>

<instruction>
Create the proposal document that establishes WHY this change is needed.
...
```

`apply` 会打印上下文文件、任务进度和工作指令：

```
## Apply: add-rate-limit
Schema: spec-driven

### Context Files
- proposal: /Users/you/projects/my-app/openspec/changes/add-rate-limit/proposal.md
- specs: /Users/you/projects/my-app/openspec/changes/add-rate-limit/specs/api/spec.md
- tasks: /Users/you/projects/my-app/openspec/changes/add-rate-limit/tasks.md

### Progress
1/3 complete

### Tasks
- [x] 1.1 Add rate limit middleware
- [ ] 1.2 Return 429 with Retry-After header
- [ ] 1.3 Add tests for burst traffic

### Instruction
Read context files, work through pending tasks, mark complete as you go.
Pause if you hit blockers or need clarification.

No project context or operation guidance configured.
```

如果该变更使用 [preset](#p-presets)，每种形式都包含该 preset 的设置。它还会打印一行 `Preset:`，其 JSON 中也有 `preset` 字段。

当缺少必需的产物时，`apply` 改为报告 `### ⚠️ Blocked` 并列出它们。`archive` 会打印变更名称以及配置中的任何项目上下文和操作指引。若未配置任何内容，它只会说明这一点，别无其他。

使用 `--json` 时，每种形式返回一个对象。产物形式开头如下：

```json
{
  "changeName": "add-rate-limit",
  "artifactId": "proposal",
  "schemaName": "spec-driven",
  "changeDir": "/Users/you/projects/my-app/openspec/changes/add-rate-limit",
  ...
```

接着是 `outputPath`、`existingOutputPaths`、完整的 `instruction` 和 `template` 字符串、`dependencies`、`unlocks` 和 `root`。`apply` 形式包含 `contextFiles`、`progress`、`trackingFiles`、`tasks`（已弃用）、`taskTrackingConfigured`、`state`（`blocked`、`ready`、`all_done`）和 `instruction`。

`create` 不需要变更。它会打印项目上下文，使用 `--json` 时返回 `context`（若有）、`root` 以及下面的生命周期字段。找不到 OpenSpec 根时，它以 1 退出，JSON 带有 `"root": null` 和一个 `status` 诊断。

`trackingFiles` 列出每个保存该变更任务的文件的绝对路径。在那里读取并勾选任务，并从 `progress`（`total`、`complete`、`remaining`）获取计数。当 schema 不跟踪任务或尚无被跟踪文件存在时，该列表为空。

```json
"progress": { "total": 3, "complete": 1, "remaining": 2 },
"trackingFiles": [
  "/Users/you/projects/my-app/openspec/changes/add-rate-limit/tasks.md"
]
```

`tasks` 已弃用。它会一直保留到下一个主版本（[#2487](https://github.com/Fission-AI/OpenSpec/issues/2487)）；请改用 `trackingFiles` 和 `progress`。

每个 `tasks` 条目包含 `id`、`description`、`done`、`sourcePath` 和 `line`。`sourcePath` 是提供该任务的被跟踪文件的绝对路径。`line` 是该文件中任务复选框的从 1 开始的行号。`description` 是任务的完整文本：换行到多行的任务会作为一行返回，并去掉末尾的 `\` 换行符。

`taskTrackingConfigured` 始终是布尔值：当 schema 设置了非空的 [`apply.tracks`](#p-schemas-schema-yaml--tracks) 时为 `true`，即使没有文件匹配；否则为 `false`。如果匹配到的跟踪文件无法读取，`unavailableTrackingFiles` 包含其绝对 `path` 和错误 `reason`，且该文件仍列在 `trackingFiles` 中。当所有匹配文件都可读时，省略 `unavailableTrackingFiles`。可读文件仍会贡献到 `tasks` 和 `progress`，但在所有匹配文件都被读取之前，`state` 不能为 `all_done`。

**Lifecycle fields**

当为该步骤的 hooks 配置了 [生命周期操作](#p-lifecycle-actions) 时，`create`、`apply` 和 `archive` 会添加可选的 `lifecycle` 字段：

| Field | What it holds |
|---|---|
| `before` | `change.<step>.before` 的操作，按触发顺序排列。 |
| `completed` | `change.<step>.completed` 的操作，按触发顺序排列。 |
| `handling` | 给代理的说明：何时运行每个操作以及如何遵循其模式。措辞可能随版本变化。 |

每个操作在设置时包含 `id`、`mode`、`title`、`instructions` 和 `description`。没有任何操作的 checkpoint 会被省略，没有任何触发匹配时则省略 `lifecycle`。

```json
"lifecycle": {
  "before": [
    {
      "id": "check-requirements",
      "mode": "suggest",
      "title": "Check linked requirements before implementation",
      "description": "Flag missing or conflicting requirements from the linked issue.",
      "instructions": "Read the change's planning artifacts and its linked issue.\n..."
    }
  ],
  "handling": "..."
}
```

当 `lifecycle:` 块无效时，输出改为携带 `lifecycleError`，包含 `message`、`issues`（每个问题一个字符串）和 `fix`。输出的其余部分不变，命令仍以 0 退出。文本输出会在 `### Lifecycle Actions` 或 `### Lifecycle Config Error` 下打印相同信息。

**How built-in workflows use these fields**

- Create hooks 适用于所有五个创建者工作流：New、Propose、Fast-forward、已确认的 Explore 捕获和 Onboard。创建失败会跳过完成，恢复已有变更不会重放 Create 操作。
- 被阻塞的 Apply 会跳过两个 checkpoint。暂停的 Apply 会跳过完成。已完成的 Apply 只再次运行完成。
- 归档取消或预检冲突会跳过两个 checkpoint。批量归档分别处理每个变更。完成在成功移动之后执行，即使没有规范同步。
- 初次 Archive 或 Bulk Archive 的指令读取失败可以不带操作继续，但返回的 `lifecycleError` 会阻止相关写入。
- 内置工作流使用初始操作的操作列表。

**Exit codes**

- `0`：指令已打印。
- `1`：未知产物、未知变更、未知 schema、未链接的 preset，或缺少 `--change`。每个错误都会列出有效值。找不到 OpenSpec 根时，`create` 以 1 退出。

<a id="p-cli--openspec-lifecycle"></a>

### openspec lifecycle

检查在 `openspec/config.yaml` 中 `lifecycle:` 下配置的[生命周期操作](#p-lifecycle-actions)。它有一个子命令。

<a id="p-cli--openspec-lifecycle-actions"></a>

#### openspec lifecycle actions

按 hook 列出配置的操作。它不运行任何内容，也不启动任何 agent。

```bash
openspec lifecycle actions                                    # every hook with a trigger
openspec lifecycle actions --at change.apply.before           # one hook, with instructions
openspec lifecycle actions --at change.apply.before --json    # one hook, for skills and scripts
```

**选项**

| 标志 | 作用 |
|---|---|
| `--at <hook>` | 按触发顺序显示一个 hook 的操作，及其指令。接受内置 hook 或 `custom.` hook。 |
| `--json` | 输出结构化对象而非文本。 |
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而非当前项目。 |

**输出**

不使用 `--at` 时，每个有触发器的 hook 按首次触发器出现的顺序列出，其操作按触发顺序编号：

```text
Lifecycle actions (/Users/you/projects/my-app)

change.apply.before
  1. check-requirements (suggest): Check linked requirements before implementation
     Flag missing or conflicting requirements from the linked issue.

Show one hook with its instructions: openspec lifecycle actions --at <hook>
```

未配置任何内容时，它打印 `No lifecycle actions are configured.` 并以 0 退出。使用 `--json` 时返回 `root` 和 `hooks`，后者是 `{ hook, actions }` 的列表。

使用 `--at` 时，文本形式会以 `|` 行添加每个操作的指令。没有触发器的有效 hook 打印 `No lifecycle actions are configured for <hook>.`。JSON 形式返回 `hook`、`root` 和 `actions`：

```json
{
  "hook": "change.apply.before",
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  },
  "actions": [
    {
      "id": "check-requirements",
      "mode": "suggest",
      "title": "Check linked requirements before implementation",
      "description": "Flag missing or conflicting requirements from the linked issue.",
      "instructions": "Read the change's planning artifacts and its linked issue.\n..."
    }
  ]
}
```

在链接了[预设](#p-presets)的项目中，每个预设的操作跟在项目操作之后，位于 `Preset:` 行下方：

```text
Preset: strict-tdd

change.apply.completed
  1. verify-tests (auto): Run the whole test suite
```

使用 `--json` 时，`presets` 列表包含每个预设的 `name` 及其 `hooks`，或在 `--at` 下为其 `actions`。操作无法使用的预设在对应位置改为包含 `error`，命令仍以 0 退出。

对于没有触发器的有效 hook，`actions` 为 `[]`。没有 `title` 的操作返回其 id 作为标题。

无效的 hook 名称或无效的 `lifecycle:` 块会打印每个问题及修复方法：

```text
Error: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Fix: Fix lifecycle: in /Users/you/projects/my-app/openspec/config.yaml, then check it with openspec lifecycle actions.
```

使用 `--json` 时，失败会返回 `status` 列表而非 `actions`。每个条目都有一个 `code`。hook 错误使用 `invalid_lifecycle_hook`，配置错误使用 `invalid_lifecycle_config`。根目录选择错误使用各自的代码，例如当本地根目录不存在且存在已注册 store 时使用 `no_root_with_registered_stores`。

**退出码**

- `0`：已列出操作，包括空列表。
- `1`：无效的 hook 名称、无效的 `lifecycle:` 块或根目录选择错误。

<a id="p-cli--openspec-templates"></a>

### openspec templates

打印某个 schema 的 artifacts 解析后的模板路径。

```bash
openspec templates          # default schema: spec-driven
openspec templates --json   # map of artifact ids to paths
```

**选项**

| 标志 | 作用 |
|---|---|
| `--schema <name>` | 要解析的 schema。默认：`spec-driven`。 |
| `--json` | 打印 artifact id 到模板路径的 JSON 映射。 |

**输出**

```
Schema: spec-driven
Source: package

proposal:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/proposal.md
specs:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/spec.md
design:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/design.md
tasks:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/tasks.md
```

`Source` 标明 schema 解析自何处：`project`（项目中的 `openspec/schemas/`）、`user`（全局覆盖）或 `package`（内置于 CLI）。project 优先于 user，user 优先于 package。

```json
{
  "proposal": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/proposal.md",
    "source": "package"
  },
  "specs": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/spec.md",
    "source": "package"
  },
  "design": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/design.md",
    "source": "package"
  },
  "tasks": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/tasks.md",
    "source": "package"
  }
}
```

**退出码**

- `0`：已打印路径。
- `1`：未知 schema。错误会列出可用的 schema。

<a id="p-cli--openspec-schemas"></a>

### openspec schemas

列出可用的工作流 schema。

```bash
openspec schemas          # names, descriptions, artifact order
openspec schemas --json   # machine-readable, for agent use
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 输出（供 agent 使用）。 |

**输出**

```
Available schemas:

  spec-driven
    Default OpenSpec workflow - proposal → specs → design → tasks
    Artifacts: proposal → specs → design → tasks
```

来自项目的 schema 标记为 `(project)`，全局覆盖标记为 `(user override)`。

```json
[
  {
    "name": "spec-driven",
    "description": "Default OpenSpec workflow - proposal → specs → design → tasks",
    "artifacts": [
      "proposal",
      "specs",
      "design",
      "tasks"
    ],
    "source": "package"
  }
]
```

**退出码**

- `0`：已列出 schema。
- `1`：无法读取 schema 列表。

<a id="p-cli--openspec-schema"></a>

### openspec schema

检查、fork 或创建 schema（实验性）。每个子命令都会先在 stderr 上打印 `Note: Schema commands are experimental and may change.`。

```bash
openspec schema which spec-driven          # where a schema resolves from
openspec schema fork spec-driven my-flow   # copy a schema into the project
openspec schema init my-schema             # create a schema from scratch
```

| 子命令 | 作用 |
|---|---|
| `which` | 显示 schema 解析自何处。 |
| `validate` | 检查 schema 的结构和模板。 |
| `fork` | 将现有 schema 复制到项目中以便自定义。 |
| `init` | 创建新的项目本地 schema。 |

schema 从三个位置解析。首个匹配项生效：

| 来源 | 位置 |
|---|---|
| `project` | 当前项目中的 `openspec/schemas/`。 |
| `user` | `~/.local/share/openspec/schemas/`（遵循 `XDG_DATA_HOME` 和 Windows `%LOCALAPPDATA%`）。 |
| `package` | CLI 自带的 schema。`spec-driven` 位于此处。 |

<a id="p-cli--openspec-schema-which"></a>

#### openspec schema which

显示 CLI 将使用 schema 的哪个副本。

```bash
openspec schema which spec-driven
openspec schema which --all        # every schema, grouped by source
```

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 要查找的 schema。除非设置了 `--all`，否则为必需。两者都未提供时，which 以 1 退出。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 列出每个 schema 及其解析来源。 |
| `--json` | 以 JSON 打印解析结果。 |

**输出**

```
Schema: spec-driven
Source: package
Path: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven
```

当较高优先级的副本遮蔽另一个副本时，`Shadows:` 部分会列出被隐藏的副本。使用 `--json` 时：

```json
{
  "name": "my-flow",
  "source": "project",
  "path": "/Users/you/projects/my-app/openspec/schemas/my-flow",
  "shadows": []
}
```

未知名称会以 1 退出并列出可用的 schema。

<a id="p-cli--openspec-schema-validate"></a>

#### openspec schema validate

检查 schema 的结构和模板。

```bash
openspec schema validate spec-driven   # one schema, from any source
openspec schema validate               # every project-local schema
```

它会验证 `schema.yaml` 存在且可解析、结构符合 schema 格式、每个 artifact 的模板文件都存在于 schema 的 `templates/` 目录中，以及依赖图不存在环或未知引用（包括 `apply.requires` 中的）。如果某个 `apply.tracks` 值不等于任何 artifact 的 `generates` 值，会打印一行 `warning:`，但不会使验证失败，因为此时 OpenSpec 无法判断该文件属于哪个 artifact 的进度。

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印结构化报告而非文本。 |
| `--verbose` | 打印每个验证步骤。 |

**输出**

```
✓ Schema 'spec-driven' is valid
```

不提供名称时，每个项目 schema 在 `Validation Results:` 标题下各占一行。失败的 schema 会列出其问题，且运行以 1 退出：

```
✗ Schema 'my-schema' has errors:
  error: Template file 'tasks.md' not found for artifact 'tasks'
```

<a id="p-cli--openspec-schema-fork"></a>

#### openspec schema fork

将现有 schema 复制到项目中以便自定义。

```bash
openspec schema fork spec-driven my-flow
```

**参数**

| 参数 | 说明 |
|---|---|
| `source` | 要复制的 schema，可来自任意来源位置。 |
| `name` | 副本的名称。Kebab-case（`my-workflow`）。默认：`<source>-custom`。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--force` | 覆盖已存在的目标 schema。 |
| `--json` | 以 JSON 打印结果。 |

**输出**

```
✔ Forked 'spec-driven' to 'my-flow'

Source: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven (package)
Destination: /Users/you/projects/my-app/openspec/schemas/my-flow
```

fork 的结果位于 `openspec/schemas/`，且其 `schema.yaml` 中的 `name:` 字段会被改写为新名称：

```
openspec/schemas/my-flow/
├── schema.yaml
└── templates/
    ├── design.md
    ├── proposal.md
    ├── spec.md
    └── tasks.md
```

目标已存在时会报错，除非传入 `--force`。保留源名称的 fork 会遮蔽原始 schema。

<a id="p-cli--openspec-schema-init"></a>

#### openspec schema init

创建带有起始模板的新项目本地 schema。

```bash
openspec schema init my-schema --description "Lightweight flow" --artifacts proposal,tasks
```

在交互式终端中，若既没有 `--description` 也没有 `--artifacts`，init 会提示输入描述、选择 artifact 清单，以及是否将该 schema 设为项目默认。在终端之外则使用下方默认值。

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 新 schema 的名称。Kebab-case（`my-workflow`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--description <text>` | schema 描述。默认：`Custom workflow schema for <name>`。 |
| `--artifacts <list>` | 逗号分隔的 artifact ID，取自 `proposal`、`specs`、`design`、`tasks`。默认：全部四个。 |
| `--default` | 将 `schema: <name>` 写入现有的 `openspec/config.yaml` 或 `openspec/config.yml`。若两者都不存在则创建 `openspec/config.yaml`。新的变更使用此 schema。 |
| `--no-default` | 跳过关于默认值的提示。 |
| `--force` | 覆盖同名的现有 schema。 |
| `--json` | 以 JSON 打印结果。 |

schema 创建与 `--default` 配置更新是一个操作。如果 OpenSpec 无法验证或写入配置，则配置和任何现有 schema 都保持不变。

**输出**

```
✔ Created schema 'my-schema'

Schema created at: /Users/you/projects/my-app/openspec/schemas/my-schema

Artifacts: proposal, tasks
```

磁盘上的布局：

```
openspec/schemas/my-schema/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

`schema.yaml` 将选中的 artifacts 及其依赖连接起来。当包含 `tasks` 时，它还会获得一个跟踪 `tasks.md` 的 `apply` 阶段。使用 `openspec new --schema my-schema` 来使用该 schema。

<a id="p-cli--openspec-preset"></a>

### openspec preset

将[预设](#p-presets)链接到项目。

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets   # link a preset
openspec preset update                                                    # move to the latest version
openspec preset extract strict-tdd ../openspec-presets                    # make a preset from your project
```

| 子命令 | 作用 |
|---|---|
| `add <preset...> <repo-or-path>` | 从仓库或本地文件夹链接预设。 |
| `update [repo]` | 将已链接的预设移到其仓库的最新提交。 |
| `extract <preset> <path>` | 将项目的设置移入新预设。 |

在通过 `store:` 选择 store 的仓库中，这些命令会更改该 store 的配置。

<a id="p-cli--openspec-preset-add"></a>

#### openspec preset add

在 `openspec/config.yaml` 中链接预设。

```bash
openspec preset add strict-tdd lightweight-tdd https://github.com/acme/openspec-presets
```

**参数**

| 参数 | 说明 |
|---|---|
| `preset` | 预设的名称。可提供一个或多个。 |
| `repo-or-path` | 预设集合：git 仓库的 URL，或本机上文件夹的路径。 |

仓库按其默认分支上的最新提交进行链接。如果项目已链接该仓库，其提交保持不变。要链接比该提交更新的预设，请先运行 [`openspec preset update`](#p-cli--openspec-preset-update)。

文件夹按你提供的路径类型进行链接。相对路径保存为该文件夹相对于包含 `config.yaml` 的文件夹的路径，绝对路径按原样保存。

如果一个预设已从本地文件夹链接，从仓库添加它会替换该链接。否则，链接同名的第二个预设会报错。

**输出**

```
Linked strict-tdd, lightweight-tdd from https://github.com/acme/openspec-presets at 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e.
New changes now use the preset strict-tdd instead of the schema spec-driven.
```

**退出码**

- `0`：预设已链接。
- `1`：预设无法下载或使用，或其名称已被占用。`config.yaml` 保持不变。

<a id="p-cli--openspec-preset-update"></a>

#### openspec preset update

将已链接的预设移到其仓库默认分支的最新提交。

```bash
openspec preset update                                          # every linked repo
openspec preset update https://github.com/acme/openspec-presets # one repo
```

从本地文件夹链接的预设保持不变。[`openspec update`](#p-cli--openspec-update) 不会更新预设。

**输出**

以 Markdown 描述已链接的预设及其 schema 中发生了什么变化。标题仅列出发生变化的预设：

````
Updated https://github.com/acme/openspec-presets
from 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
to b7d1f0c25e8a4936d0c1b2a3f4e5d6c7b8a90123

Changes to strict-tdd:

```diff
diff --git old/presets/strict-tdd.yaml new/presets/strict-tdd.yaml
index 0b9d9f4..0f1c7aa 100644
--- old/presets/strict-tdd.yaml
+++ new/presets/strict-tdd.yaml
@@ -2,4 +2,4 @@ schema: spec-driven
 
 rules:
   tasks:
-    - Write a failing test first
+    - Write a failing test before each implementation task
```
````

**退出码**

- `0`：预设已是最新。
- `1`：无法访问某个仓库，或某个预设的最新版本无法使用。`config.yaml` 保持不变。

<a id="p-cli--openspec-preset-extract"></a>

#### openspec preset extract

将项目的设置移入新预设，并链接该预设。

```bash
openspec preset extract strict-tdd ../openspec-presets
```

**参数**

| 参数 | 说明 |
|---|---|
| `preset` | 预设的名称，使用 kebab-case。 |
| `path` | 预设集合的文件夹。若不存在，OpenSpec 会创建它。 |

| 设置部分 | 处理方式 |
|---|---|
| `rules`、`operations`、`lifecycle` | 移至预设。 |
| 默认 schema | 如果位于 `openspec/schemas/`，则移至预设集合；如果位于机器的全局文件夹，则复制。 |
| `context`、其他 schema | 保留在项目中。 |
| 进行中的变更 | 使用默认 schema 的变更会切换到该预设。 |

**输出**

```
Created the preset strict-tdd: /Users/you/openspec-presets/presets/strict-tdd.yaml
Changes that now use it: add-login

The preset is linked by its path, which works only on this machine. Once you push /Users/you/openspec-presets to a git repo, link it from there:
  openspec preset add strict-tdd <repo>
```

未切换的变更会丢失已移走的设置。OpenSpec 会在警告中列出它们。

**退出码**

- `0`：预设已创建并链接。
- `1`：预设的名称或 schema 已被占用，或项目配置无效。不会更改任何内容。

<a id="p-cli--openspec-store"></a>

### openspec store

创建并管理 store：在您的机器上注册的独立 OpenSpec 仓库。

```bash
openspec store setup team-context --path ~/openspec/team-context   # create and register
openspec store register ~/stores/design-system                     # register an existing checkout
openspec store list                                                # see what's registered
```

注册信息保存在每台机器的注册表中：`~/.local/share/openspec/stores/registry.yaml`，如果设置了 `XDG_DATA_HOME`，则为 `$XDG_DATA_HOME/openspec/stores/registry.yaml`。每个子命令都接受 `--json`，用于打印结构化报告而非文本。以缺失或未知子命令运行 `openspec store` 会以 1 退出并列出子命令。

| 子命令 | 作用 |
|---|---|
| `setup [id]` | 创建 store 文件夹并注册它。 |
| `register [path]` | 注册现有的 store 文件夹。 |
| `unregister <id>` | 忘记注册信息。文件夹保留在磁盘上。 |
| `bind <path>` | 将 store checkout 绑定到此项目。 |
| `unbind` | 取消绑定 store checkout，不删除文件。 |
| `remove <id>` | 忘记注册信息并删除文件夹。 |
| `list`（别名 `ls`） | 列出已注册的 store。 |
| `doctor [id]` | 检查已注册 store 的注册信息、元数据和 Git 状态。 |

<a id="p-cli--openspec-store-setup"></a>

#### openspec store setup

创建 store 文件夹并注册它。

```bash
openspec store setup team-context --path ~/openspec/team-context
```

在交互式终端中，setup 会提示输入缺失的名称和位置，并在创建任何内容前进行确认。在非交互式环境下，缺少名称或 `--path` 会以 1 退出并给出需要传入的 flag。对已注册的 store 重新运行 setup 会报告 `Registry: already registered`。

当 `--path` 位于另一个 Git 仓库内时，setup 会以 `store_setup_inside_git_repo` 退出 1，因为在那里初始化 store 会导致仓库嵌套。`--no-init-git` 不创建仓库，因此跳过该检查。当你的主目录本身是一个 Git 仓库（例如 dotfiles 仓库）时，可以用它把 store 保留在 `~/openspec/<id>`。

**参数**

| 参数 | 说明 |
|---|---|
| `id` | store 名称。它会成为你传给 `--store` 的 id。 |

**选项**

| Flag | 效果 |
|---|---|
| `--path <path>` | store 应存放的文件夹（`~` 会展开）。 |
| `--init-git` | 初始化带有初始提交的 Git 仓库。默认。 |
| `--no-init-git` | 跳过所有 Git 操作：不初始化，不创建初始提交。 |
| `--remote <url>` | 记录在 `store.yaml` 中的规范克隆源。 |

**输出**

```
Store ready: team-context
Location: /Users/you/stores/team-context
OpenSpec root: ready
Registry: registered

Next: run normal OpenSpec commands against this store, for example:
  openspec new change <change-id> --store team-context
Share this store by committing and pushing it like any Git repo.
```

`--json` 报告创建了什么以及在哪里注册：

```json
{
  "store": {
    "id": "design-system",
    "root": "/Users/you/stores/design-system",
    "metadata_path": "/Users/you/stores/design-system/.openspec-store/store.yaml"
  },
  "registry": {
    "path": "/Users/you/.local/share/openspec/stores/registry.yaml",
    "registered": true,
    "already_registered": false
  },
  "git": {
    "is_repository": true,
    "initialized": true,
    "committed": true
  },
  "created_files": [
    "openspec/",
    "openspec/specs/",
    "openspec/changes/",
    "openspec/changes/archive/",
    "openspec/config.yaml",
    "openspec/specs/.gitkeep",
    "openspec/changes/archive/.gitkeep",
    ".openspec-store/store.yaml"
  ],
  "status": []
}
```

<a id="p-cli--openspec-store-register"></a>

#### openspec store register

注册现有的 store 文件夹，例如你克隆的队友的 store。

```bash
openspec store register ~/stores/design-system
```

该文件夹必须包含健康的 `openspec/` 根目录。存在 `.openspec-store/store.yaml` 时，register 会复用其中记录的 id。没有它时，register 会在创建该元数据前询问。在非交互式终端外，请改用 `--yes`。一台机器每个 store id 只能注册一个 checkout。同一 id 下的第二个路径，或同一路径下的第二个 id，都会以 1 退出。

**参数**

| 参数 | 说明 |
|---|---|
| `path` | 要注册的 store 文件夹（`~` 会展开）。必填。 |

**选项**

| Flag | 效果 |
|---|---|
| `--id <id>` | Store id。默认为元数据或文件夹名称。 |
| `--yes` | 为健康的 OpenSpec 根目录确认创建 store 标识元数据。 |

**输出**

```
Store registered: design-system
Location: /Users/you/stores/design-system
OpenSpec root: ready
Registry: registered
```

`--json` 打印与 `store setup --json` 相同结构的文档。

<a id="p-cli--openspec-store-unregister"></a>

#### openspec store unregister

忘记注册信息。文件夹保留在磁盘上。

```bash
openspec store unregister design-system
```

```
Unregistered store: design-system
Files kept at: /Users/you/stores/design-system
```

<a id="p-cli--openspec-store-bind"></a>

#### openspec store bind

记录此项目目录使用的 store checkout。

```bash
openspec store bind openspec/.local/team-plans
```

项目的 `openspec/config.yaml` 必须使用 [`checkout: dedicated`](#p-configuration-config-yaml--store) 声明该 store。从项目根目录或任意子文件夹运行它。

**参数**

| 参数 | 含义 |
|---|---|
| `path` | 所声明 store 的一个 checkout。相对路径从当前目录解析。 |

**选项**

| Flag | 效果 |
|---|---|
| `--json` | 以 JSON 打印结果。 |

绑定信息本地存储在 `openspec/.local/store-checkout.yaml`。

**输出**

```
Bound store 'team-plans' for /Users/you/work/web-app to /Users/you/work/web-app/openspec/.local/team-plans
Binding file: /Users/you/work/web-app/openspec/.local/store-checkout.yaml
```

```json
{
  "store": "team-plans",
  "project": "/Users/you/work/web-app",
  "path": "/Users/you/work/web-app/openspec/.local/team-plans",
  "binding": "/Users/you/work/web-app/openspec/.local/store-checkout.yaml",
  "changed": true,
  "status": []
}
```

再次绑定相同路径会以 0 退出并返回 `"changed": false`。

**失败情况**

每种失败都会以 1 退出且不写入绑定。

| 代码 | 原因 |
|---|---|
| `store_bind_no_project` | 当前目录之上没有 `openspec/` 项目。 |
| `store_bind_not_dedicated` | 项目未使用 `checkout: dedicated` 声明 store。 |
| `store_bind_not_a_pointer_project` | 项目拥有自己的 `specs/` 或 `changes/` 文件夹。 |
| `store_bind_not_a_checkout` | `path` 不存在，或不是健康的 OpenSpec 根目录（其 `.openspec-store/store.yaml` 应指定所声明的 store）。 |
| `store_bind_registered_checkout` | `path` 是该 store 的已注册 checkout。 |
| `store_bind_already_bound` | 项目已绑定到另一路径，或已有无法读取的绑定。请先运行 `openspec store unbind`。 |
| `store_checkout_project_mismatch` | 命令在嵌套于项目内的 Git checkout 中运行。 |

<a id="p-cli--openspec-store-unbind"></a>

#### openspec store unbind

从本项目中取消绑定 store checkout，不删除任何文件。

```bash
openspec store unbind
```

**选项**

| Flag | 效果 |
|---|---|
| `--json` | 以 JSON 打印结果。 |

**输出**

```
Removed the store checkout binding for /Users/you/work/web-app. The checkout at /Users/you/work/web-app/openspec/.local/team-plans was not deleted.
```

```json
{
  "project": "/Users/you/work/web-app",
  "path": "/Users/you/work/web-app/openspec/.local/team-plans",
  "removed": true,
  "status": []
}
```

没有绑定时，它以 0 退出并打印 `No store checkout binding for <project>.`

<a id="p-cli--openspec-store-remove"></a>

#### openspec store remove

忘记注册信息并删除文件夹。

```bash
openspec store remove design-system --yes
```

交互式情况下，remove 会在删除前询问。使用 `--json` 或在交互式终端外时，删除需要 `--yes`：

```
Error: Pass --yes to delete store files non-interactively.
Fix: openspec store remove design-system --yes
```

当文件夹缺少匹配的 store 元数据，或其中包含另一个已注册 store（例如作为 Git 子模块 vendored 的 store）时，remove 会以 1 退出且不删除任何内容。此时错误为 `store_remove_contains_registered_store`：请先运行 `openspec store unregister <nested-id>`，或运行 `openspec store unregister <id>` 以忘记该 store 而不删除文件。

**选项**

| Flag | 效果 |
|---|---|
| `--yes` | 确认删除本地 store 文件夹。 |

**输出**

```
Removed store: design-system
Deleted: /Users/you/stores/design-system
```

<a id="p-cli--openspec-store-list"></a>

#### openspec store list

列出已注册的 store。`ls` 是别名。

```bash
openspec store list
```

```
OpenSpec stores (2)

ID              Location
design-system   /Users/you/stores/design-system
team-context    /Users/you/stores/team-context
```

没有任何注册时，list 打印 `No stores registered.` 以及接下来要运行的 setup 和 register 命令。

<a id="p-cli--openspec-store-doctor"></a>

#### openspec store doctor

检查已注册 store 的注册信息、元数据和 Git 状态。

```bash
openspec store doctor                # every registered store
openspec store doctor team-context  # one store
```

**输出**

```
Store doctor

team-context
  Location: /Users/you/stores/team-context
  OpenSpec root: ok
  Metadata: ok
  Git: repository detected (commits: yes, uncommitted changes: no, remote: none)
  Issues: none
```

**退出码**

- `0`：报告已打印，即使某个 store 报告了问题。
- `1`：报告无法运行（例如未知的 store id）。
<a id="p-cli--openspec-doctor"></a>

### openspec doctor

报告解析后的 OpenSpec 根目录的关系健康状况。

```bash
openspec doctor                       # nearest openspec/ root above your cwd
openspec doctor --store team-context  # a registered store as the root
```

Doctor 是只读的：它从不克隆、同步或修复。它报告根目录是否健康，以及 `openspec/config.yaml` 中声明的每个引用是否在本机可解析。如果当前工作目录之上没有根目录，也没有指定 `--store`，它以退出码 1 结束并列出你已注册的 store。

**选项**

| Flag | Effect |
|---|---|
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而非当前项目。 |
| `--json` | 以 JSON 输出健康报告。 |

**输出**

```
Doctor

Root
  Location: /Users/you/projects/my-app
  OpenSpec root: ok

References
  - team-context: ok (/Users/you/stores/team-context)
```

使用 `--store` 时，根目录即为该 store，报告中会多出一行 store 信息：

```
Using OpenSpec root: team-context (/Users/you/stores/team-context)
Doctor

Root
  Location: /Users/you/stores/team-context
  OpenSpec root: ok
  Store: team-context (metadata ok)

References
  (none declared)
```

```json
{
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest",
    "healthy": true,
    "status": []
  },
  "store": null,
  "references": [
    {
      "store_id": "team-context",
      "root": "/Users/you/stores/team-context",
      "status": []
    }
  ],
  "status": []
}
```

在包含[专用 store 检出](#p-stores--using-stores-with-git-worktrees)的项目中，`doctor` 会显示该检出和绑定文件。JSON 的 `root` 中包含 `binding`：

```
Root
  Location: /Users/you/work/web-app/openspec/.local/team-plans
  OpenSpec root: ok
  Store: team-plans (metadata ok)
  Bound checkout: /Users/you/work/web-app/openspec/.local/team-plans
  Binding file: /Users/you/work/web-app/openspec/.local/store-checkout.yaml
```

**退出码**

- `0`：报告已输出，包括报告中列出问题时。
- `1`：未解析到根目录（当前工作目录之上没有 `openspec/` 且没有 `--store`）、`--store` id 未知，或专用项目没有可用的绑定。

<a id="p-cli--openspec-context"></a>

### openspec context

输出解析后的 OpenSpec 根目录的工作上下文：根目录以及 `openspec/config.yaml` 中声明的每个被引用 store，各自附带一条 fetch 命令。

```bash
openspec context                       # nearest openspec/ root above your cwd
openspec context --store team-context  # a registered store as the root
openspec context --json                # agent brief
```

在本机无法解析的引用会归入 `Not available on this machine` 部分，各自附带一条修复方法。

**选项**

| Flag | Effect |
|---|---|
| `--store <id>` | 使用已注册的 store 作为 OpenSpec 根目录，而非当前项目。 |
| `--json` | 以 JSON 输出 agent brief。 |
| `--code-workspace <path>` | 同时为该集合写入一个 VS Code workspace 文件。 |
| `--force` | 覆盖已存在的 `--code-workspace` 文件。 |

**输出**

```
Working context for my-app (/Users/you/projects/my-app)

OpenSpec root
  my-app  /Users/you/projects/my-app

Referenced stores
  team-context  /Users/you/stores/team-context
    Fetch: openspec show <spec-id> --type spec --store team-context
```

使用 `--store` 时，该 store 即为整个集合：

```
Using OpenSpec root: team-context (/Users/you/stores/team-context)
Working context for team-context (/Users/you/stores/team-context)

OpenSpec root
  team-context  /Users/you/stores/team-context

No references declared; the working set is this root alone.
```

```json
{
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest",
    "role": "openspec_root"
  },
  "members": [
    {
      "role": "referenced_store",
      "id": "team-context",
      "path": "/Users/you/stores/team-context",
      "fetch": "openspec show <spec-id> --type spec --store team-context",
      "status": []
    }
  ],
  "status": []
}
```

**写入 workspace 文件**

`--code-workspace` 会在你指定的路径写入一个 VS Code workspace 文件：根目录一个文件夹，每个可用的被引用 store 一个 `ref:<id>` 文件夹。不可用的引用会被跳过，并在摘要行中列出名称：`Wrote /Users/you/projects/my-app/openspec.code-workspace (2 folders)`。摘要输出到 stderr，因此 `--json` 的 stdout 保持为单个 JSON 文档。若文件已存在，除非传入 `--force`，否则以退出码 1 结束。

```json
{
  "folders": [
    {
      "name": "my-app",
      "path": "/Users/you/projects/my-app"
    },
    {
      "name": "ref:team-context",
      "path": "/Users/you/stores/team-context"
    }
  ]
}
```

**退出码**

- `0`：报告已输出。
- `1`：未解析到根目录（当前工作目录之上没有 `openspec/` 且没有 `--store`），或 `--code-workspace` 写入被拒绝。

<a id="p-cli--openspec-workset"></a>

### openspec workset

组合、保存并打开个人工作视图。workset 是一份已保存的、具名的文件夹列表，供你一起跨文件夹工作。

```bash
openspec workset create checkout --member ~/projects/checkout-api --member web=~/projects/checkout-web
openspec workset list
openspec workset remove checkout --yes
```

| Subcommand | What it does |
|---|---|
| `create [name]` | 组合并保存一个由你选择文件夹组成的具名工作视图。 |
| `list`, `ls` | 显示已保存的 workset 及其成员。 |
| `open <name>` | 在你的工具中打开已保存的 workset（编辑器窗口或 agent 会话）。 |
| `remove <name>` | 删除已保存的 workset（成员文件夹绝不会被改动）。 |

workset 完全是本地的：

- 其状态存放在一个文件夹中：`~/.local/share/openspec/worksets/`（设置时使用 `$XDG_DATA_HOME/openspec/worksets/`；Windows 上为 `%LOCALAPPDATA%\openspec\worksets\`）。
- 不会向成员文件夹写入任何内容，也不会提交或共享任何内容。
- 删除该文件夹即可清除所有痕迹。

<a id="p-cli--openspec-workset-create"></a>

#### openspec workset create

保存一个由文件夹组成的具名工作视图。

```bash
openspec workset create checkout \
  --member ~/projects/checkout-api \
  --member web=~/projects/checkout-web
```

在交互式终端中，create 会提示补充 flag 未提供的所有内容：名称、逐个文件夹、工具，然后询问是否立即打开该 workset。在非交互环境中，缺少名称或成员会报错。名称已存在始终会报错，请先将其删除。

**参数**

| Argument | What it is |
|---|---|
| `name` | workset 名称。Kebab-case：小写字母、数字、单个连字符。在非交互终端中为必填项。 |

**选项**

| Flag | Effect |
|---|---|
| `--member <member>` | 成员文件夹，格式为 `<path>` 或 `<name>=<path>`，可重复使用。第一个为主成员。路径必须是已存在的文件夹，标签默认取该文件夹自身的名称。 |
| `--tool <id>` | 打开此 workset 时首选使用的工具。内置 id：`code`（VS Code）、`cursor`（Cursor）。`claude` 和 `codex` 暂时禁用。 |
| `--json` | 以 JSON 输出已保存的 workset。 |

**输出**

```
Saved workset 'checkout' (2 members) to your machine.
Open it any time with: openspec workset open checkout
```

<a id="p-cli--openspec-workset-list"></a>

#### openspec workset list

显示已保存的 workset 及其成员，按名称排序。

```bash
openspec workset list   # alias: ls
```

**选项**

| Flag | Effect |
|---|---|
| `--json` | 以 JSON 输出 workset。 |

**输出**

每个 workset 输出一个区块：名称、其工具（若有），然后每个成员一行 `name  path`。若未保存任何内容，list 输出 `No worksets saved. Create one with: openspec workset create`。

```
checkout
  checkout-api  /Users/you/projects/checkout-api
  web           /Users/you/projects/checkout-web
checkout-tool  (opens in VS Code)
  checkout-api  /Users/you/projects/checkout-api
```

使用 `--json` 时：

```json
{
  "worksets": [
    {
      "name": "checkout",
      "members": [
        {
          "name": "checkout-api",
          "path": "/Users/you/projects/checkout-api"
        },
        {
          "name": "web",
          "path": "/Users/you/projects/checkout-web"
        }
      ]
    }
  ],
  "status": []
}
```

<a id="p-cli--openspec-workset-open"></a>

#### openspec workset open

在你的工具中打开已保存的 workset。编辑器类工具（`code`、`cursor`）会获得一个生成的 `.code-workspace` 文件。随后打开窗口，命令返回。CLI agent 类工具（`claude`、`codex`）会接管此终端并附带所有成员。由于该流程正在重构，它们暂时被禁用，因此目前 workset 在 IDE 中打开。

```bash
openspec workset open checkout                # saved tool, or a prompt
openspec workset open checkout --tool cursor  # this tool just this once
```

**参数**

| Argument | What it is |
|---|---|
| `name` | 要打开的 workset。 |

**选项**

| Flag | Effect |
|---|---|
| `--tool <id>` | 仅此次使用该工具打开。 |

没有 `--tool` 也没有已保存的工具时，open 会提示你选择一个已安装的工具。在非交互终端中则以退出码 1 结束。

- 已不存在的成员文件夹会被跳过并给出警告。主成员缺失时，下一个存活的成员在此次打开中成为主成员。当所有成员文件夹都不存在时，打开失败。
- `--json` 会被拒绝：open 将终端交给工具，没有 JSON 模式。
- 启动失败时，错误信息末尾会给出手动方式：workspace 文件的路径和成员列表。

**退出码**

- 与工具一致：命令以工具自身的退出码退出，信号则变为 `128+n`（Ctrl-C 之后为 `130`）。
- `1`：未知 workset、没有可用的成员文件夹，或没有可用的工具。

<a id="p-cli--openspec-workset-remove"></a>

#### openspec workset remove

删除已保存的 workset 及其生成的 `.code-workspace` 文件。成员文件夹绝不会被改动。

```bash
openspec workset remove checkout --yes
```

在交互式终端中，remove 会显示该 workset 并请你确认。使用 `--json` 或在非终端环境中，需要传入 `--yes`，否则以退出码 1 结束。

**选项**

| Flag | Effect |
|---|---|
| `--yes` | 非交互式确认删除。 |
| `--json` | 以 JSON 输出删除结果。 |

**输出**

```
Removed workset 'checkout'. Member folders were not touched.
```

<a id="p-cli--openspec-version"></a>

### openspec version

报告正在运行的 OpenSpec 版本以及此副本的安装方式。

```bash
openspec version                 # local version and install details
openspec version --json          # structured local report
openspec version --check         # also check for an update
openspec version --check --json  # structured local and update report
```

不带 `--check` 时，此命令仅在本地运行，不发起任何网络请求。它可以在 OpenSpec 项目之外工作。现有的 `openspec --version` 标志仍然是最短形式，只打印裸版本号。

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print one versioned JSON document instead of text. |
| `--check` | Check for a newer release. npm, project and source installs ask the configured npm registry. The standalone install asks GitHub releases instead (see below). |

**Output**

对于全局 npm 安装：

```text
OpenSpec 1.13.2 (npm, global)
```

安装范围是 `global`、`project`、用于 npx 等临时运行器的 `temporary`、用于检出副本的 `source`，或用于[独立安装](#p-installation--install)的 `standalone`。OpenSpec 会省略无法识别的详细信息，而不是进行猜测。

`--json` 将未知的详细信息保留为显式的 `null` 值：

```json
{
  "schemaVersion": 1,
  "version": "1.13.2",
  "install": {
    "location": "/opt/homebrew/lib/node_modules/@fission-ai/openspec",
    "packageManager": "npm",
    "scope": "global"
  }
}
```

使用 `--check` 时，如果有可用更新，会添加最新版本以及一个命令（当 OpenSpec 能为该安装确定安全命令时）：

```text
OpenSpec 1.13.2 (npm, global)
Update available: 1.14.0
  npm install -g @fission-ai/openspec@latest
```

```json
{
  "schemaVersion": 1,
  "version": "1.13.2",
  "install": {
    "location": "/opt/homebrew/lib/node_modules/@fission-ai/openspec",
    "packageManager": "npm",
    "scope": "global"
  },
  "update": {
    "status": "available",
    "latest": "1.14.0",
    "command": "npm install -g @fission-ai/openspec@latest",
    "canSelfUpgrade": true
  }
}
```

更新状态值：

| Status | Meaning |
|---|---|
| `available` | A safe version newer than the running version can be installed. |
| `current` | The check completed and found no newer version. |
| `disabled` | `OPENSPEC_NO_UPDATE_CHECK` is set, or (npm installs only) a registry override was rejected. `latest` is `null`. |
| `offline` | The registry or GitHub was unavailable, refused the request (for example a rate limit), or returned an unusable response. `latest` is `null`. |

对于独立安装，更新命令是 `openspec install`，检查会匹配该命令能够获取的内容：GitHub 上附带 `SHA256SUMS` 的最新稳定版本。几分钟前发布但文件尚未附上的版本不会被提供。npm 注册表设置不适用于此检查。

由于 `--check` 是显式请求，即使遥测已关闭（`DO_NOT_TRACK`、`OPENSPEC_TELEMETRY=0`、`telemetry.enabled: false`）以及在 CI 中，它也会运行。只有 `OPENSPEC_NO_UPDATE_CHECK` 会关闭它，或者对于 npm 安装，被拒绝的非 HTTPS 注册表覆盖会关闭它。`openspec update` 中的后台检查对所有这些情况仍然保持关闭。被禁用和离线的检查仍以 0 退出，因为更新可用性只是建议性的。此命令从不升级 OpenSpec；`canSelfUpgrade` 仅报告现有的 `openspec update` 路径是否能安全升级此副本。

**Exit codes**

- `0`：已打印本地报告，包括被禁用或离线的更新检查。
- `1`：命令语法无效，例如不支持的 `--upgrade` 选项。

<a id="p-cli--openspec-install"></a>

### openspec install

安装独立的 `openspec`。从 npm 或 Homebrew 安装运行它会切换到独立安装，从独立安装运行它则会原地升级。

```bash
openspec install          # newest release
openspec install 1.15.0   # a specific release
```

它运行[安装脚本](#p-installation--install)，该脚本会选择文件全部附上且适合你机器的最新版本，并对照该版本的 `SHA256SUMS` 进行校验：

- **从包管理器**：安装到 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`），并打印移除旧副本的命令，例如 `npm uninstall -g @fission-ai/openspec`。它绝不会自行移除该副本。
- **从独立安装**：在原地以自身名称替换正在运行的文件。

之后它会说明 `openspec` 现在运行的是哪个副本，因为位于 PATH 更靠前的包管理器副本会继续运行，直到你将其移除。

**Arguments**

| Argument | What it is |
|---|---|
| `version` | Release to install, like `1.15.0`. Optional; defaults to the latest. |

`OPENSPEC_INSTALL_DIR` 和 `OPENSPEC_INSTALL_NAME` 可选择其他文件夹或文件名。

**Exit codes**

- `0`：已安装。
- `1`：版本不是发布版本，或者下载或安装失败。你当前的副本会保持原样。

<a id="p-cli--openspec-feedback"></a>

### openspec feedback

提交关于 OpenSpec 的反馈。

```bash
openspec feedback "Validate output is hard to scan"
openspec feedback "Archive fails on Windows" --body "Steps: init, propose, archive. Error: EPERM."
```

CLI 通过你的 `gh` CLI 将你的消息作为 GitHub issue 归档到 `Fission-AI/OpenSpec` 仓库。标题变为 `Feedback: <message>`。正文使用 bug 表单的标题：你的消息位于 `What happened` 下，你的 `--body` 文本位于 `Details` 下，以及一个 `Minimal steps to reproduce` 部分，要求你添加步骤，因为 CLI 无法填写这些内容。页脚会添加 CLI 版本、平台和时间戳。该 issue 会获得 `feedback` 标签。如果仓库未定义该标签，CLI 会不带该标签重试并告知你。

**Arguments**

| Argument | What it is |
|---|---|
| `message` | One-line summary. Becomes the issue title. Required. |

**Options**

| Flag | Effect |
|---|---|
| `--body <text>` | Longer description added to the issue body. |

**Output**

成功时：

```
✓ Feedback submitted successfully!
Issue URL: https://github.com/Fission-AI/OpenSpec/issues/1234
```

如果未安装 `gh`，或 `gh` 未登录，则不会提交任何内容。CLI 会在 `--- FORMATTED FEEDBACK ---` 标记之间打印格式化后的反馈，然后打印一个链接，该链接会打开 bug 报告表单，并已填入标题、发生了什么（你的消息和 `--body` 文本）、CLI 版本和环境（平台和 Node 版本）。你在浏览器中完成表单的其余部分。未登录路径会添加 `To auto-submit in the future: gh auth login`。

**Exit codes**

- `0`：已创建 issue，或已运行手动提交回退方案（未安装 `gh`，或 `gh` 未登录）。
- `1`：未提供消息。
- `gh` 自身的代码：`gh` 在身份验证后失败（网络、速率限制、issues 已禁用）。CLI 会先重新打印你的反馈和手动提交 URL。

<a id="p-cli--openspec-completion"></a>

### openspec completion

安装或生成 shell 补全。

```bash
openspec completion install        # detect your shell, install, wire up config
openspec completion generate zsh   # print the script to stdout
```

支持的 shell：`zsh`、`bash`、`fish`、`powershell`。每个子命令都接受一个可选的 shell 参数。省略它时，CLI 会从环境检测你的 shell。

| Subcommand | What it does |
|---|---|
| `generate [shell]` | Print the completion script to stdout. |
| `install [shell]` | Write the script and configure your shell startup file. |
| `uninstall [shell]` | Remove the script and the config block. |

通过 Nix 安装时，补全已就位：flake 包将 Bash、Fish 和 Zsh 脚本放在标准位置，因此不需要 `install`（[安装](#p-installation--nix)）。

<a id="p-cli--openspec-completion-generate"></a>

#### openspec completion generate

打印脚本，不写入任何内容。

```
#compdef openspec

# Zsh completion script for OpenSpec CLI
# Auto-generated - do not edit manually

_openspec() {
  local context state line
  typeset -A opt_args
...
```

<a id="p-cli--openspec-completion-install"></a>

#### openspec completion install

写入脚本并编辑你的 shell 配置。配置编辑位于 `# OPENSPEC:START` 和 `# OPENSPEC:END` 标记之间。现有脚本会先备份（`.backup-<timestamp>` 副本）。

| Shell | Script location | Config edited |
|---|---|---|
| zsh | `~/.zsh/completions/_openspec` | `$ZDOTDIR/.zshrc` when `ZDOTDIR` is an absolute path, otherwise `~/.zshrc` |
| bash | `~/.local/share/bash-completion/completions/openspec` | `~/.bashrc` |
| fish | `~/.config/fish/completions/openspec.fish` | None: fish auto-loads it. |
| powershell | `OpenSpecCompletion.ps1` beside your profile | `$PROFILE` |

如果安装了 Oh My Zsh，脚本会改为放入 `$ZSH_CUSTOM/completions/_openspec`（默认 `~/.oh-my-zsh/custom/completions/_openspec`）。

相对路径或以 `~` 开头的 `ZDOTDIR` 会被忽略，并改为编辑 `~/.zshrc`。当脚本已是最新时再次运行 install，仍会将配置块添加到 zsh 读取的 `.zshrc` 中。

**Options**

| Flag | Effect |
|---|---|
| `--verbose` | Also print the installed path, any backup path, and which config file was edited. |

**Output**

```
✓ Completion script installed and .zshrc configured successfully

Restart your shell or run: exec zsh
```

<a id="p-cli--openspec-completion-uninstall"></a>

#### openspec completion uninstall

移除脚本和带标记的配置块。它会在修改你的配置前询问（默认：否）。

对于 zsh，它会清理 install 编辑的 `.zshrc`，并且在较旧的安装于 `ZDOTDIR` 下留下了配置块时，也会清理 `~/.zshrc`。如果某个配置块无法移除，uninstall 会指出该文件并以 1 退出。

**Options**

| Flag | Effect |
|---|---|
| `-y, --yes` | Skip confirmation prompts. |

**Output**

```
✓ Completion script removed from /Users/you/.zsh/completions/_openspec. Removed OpenSpec configuration from ~/.zshrc
```

**Exit codes**

- `0`：脚本已生成、安装或移除。取消的 uninstall 也以 0 退出。
- `1`：shell 不受支持或未检测到，或者某个安装或卸载步骤失败。

<a id="p-cli--openspec-change"></a>

### openspec change

`show`、`list` 和 `validate` 的已弃用名词形式。每次运行都会发出警告并指向动词优先的命令，然后仍然执行：

```
Warning: The "openspec change ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec list", "openspec validate --changes").
Warning: "openspec change list" is deprecated. Use "openspec list".
add-rate-limit
```

| Deprecated | Use instead |
|---|---|
| `openspec change show <name>` | `openspec show <name>` |
| `openspec change list` | `openspec list` |
| `openspec change validate <name>` | `openspec validate <name>` (all changes: `openspec validate --changes`) |

动词优先的章节记录了这些标志。

<a id="p-cli--openspec-spec"></a>

### openspec spec

`show`、`list` 和 `validate` 的已弃用名词形式。每次运行都会发出警告并指向动词优先的命令，然后仍然执行：

```
Warning: The "openspec spec ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec show", "openspec validate --specs").
api
```

| Deprecated | Use instead |
|---|---|
| `openspec spec show <id>` | `openspec show <id>` |
| `openspec spec list` | `openspec list --specs` |
| `openspec spec validate <id>` | `openspec validate <id>` (all specs: `openspec validate --specs`) |

动词优先的章节记录了这些标志。

---

<a id="p-schemas-index"></a>

## Overview

> 每个可用的工作流 schema 及其定义的工件。

<!-- This group states the formats. How schemas shape artifacts and how to
change or write one is customize/schemas.md's job. -->

schema 定义变更提案生成哪些工件以及以什么顺序生成。在磁盘上，它是一个包含 schema.yaml 的文件夹。该文件的每个字段都在 [schema.yaml](#p-schemas-schema-yaml) 页面上。

<a id="p-schemas-index--available-schemas"></a>

### Available schemas

CLI 自带一个 schema：

| Schema | Artifacts |
|---|---|
| [spec-driven](#p-schemas-spec-driven) (default) | `proposal`, `specs`, `design`, `tasks` |

项目可以添加自己的 schema，机器可以全局覆盖。这些文件夹位于何处以及哪个副本优先，请参阅 schema.yaml 的 [Location](#p-schemas-schema-yaml--location) 章节。

在终端中，[`openspec schemas`](#p-cli--openspec-schemas) 会打印你的项目能看到的所有 schema。

---

<a id="p-schemas-schema-yaml"></a>

## schema.yaml

> schema 定义的每个字段，用于阅读或编写 schema。

`schema.yaml` 列出工作流创建的规划文件。它还定义它们的顺序以及向实现的交接。

<a id="p-schemas-schema-yaml--location"></a>

### Location

项目 schema 位于 `openspec/schemas/<name>/` 下：

```text
openspec/schemas/review-first/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

OpenSpec 会在三个位置检查该目录。第一个匹配的生效。

| Copy | Directory |
|---|---|
| **1. Project** | `<project>/openspec/schemas/<name>/` |
| **2. User, macOS and Linux** | `~/.local/share/openspec/schemas/<name>/` |
| **2. User, Windows** | `%LOCALAPPDATA%\openspec\schemas\<name>\` |
| **3. Package** | The schemas installed with the CLI |

如果设置了 `XDG_DATA_HOME`，用户目录在所有平台上都会移到 `$XDG_DATA_HOME/openspec/schemas/<name>/`。

目录名是 `--schema`、`config.yaml` 和 [`.openspec.yaml`](#p-configuration-change-metadata--schema) 使用的查找键。如果 `name` 字段与目录名不同，OpenSpec 仍使用目录名进行查找。

[`openspec schema which <name>`](#p-cli--openspec-schema-which) 会打印活动目录以及它隐藏的任何低优先级副本。

<a id="p-schemas-schema-yaml--top-level-fields"></a>

### Top-level fields

| Field | Contract |
|---|---|
| `name` | **Required.** A non-empty string stored as the schema name. Lookup still uses the directory name. |
| `version` | **Required.** A positive integer stored as the schema revision. The value doesn't change OpenSpec's behavior. |
| `description` | An optional string printed by `openspec schemas`. With no value, the schema has no description. |
| `artifacts` | **Required.** A non-empty list of [artifact entries](#p-schemas-schema-yaml--artifact-fields). |
| `apply` | Optional [apply settings](#p-schemas-schema-yaml--apply-fields). With no block, OpenSpec uses the [apply defaults](#p-schemas-schema-yaml--apply-defaults). |

<a id="p-schemas-schema-yaml--artifact-fields"></a>

### Artifact fields

`artifacts` 下的每个条目定义一个规划文件或一组文件。

| Field | Contract |
|---|---|
| `id` | **Required.** A unique, non-empty string used in dependencies, project rules, commands, and apply settings. |
| `generates` | **Required.** A relative path or glob telling the agent where to write the artifact inside the change folder. |
| `description` | **Required.** A string that labels the artifact in instructions sent to the agent. |
| `template` | **Required.** A relative path to the artifact's format in the schema's `templates/` folder. |
| `instruction` | Optional guidance telling the agent what content to produce. |
| `requires` | A list of artifact IDs that must be complete first. Default: `[]`. |

<a id="p-schemas-schema-yaml--generates"></a>

#### `generates`

路径从变更文件夹开始。对于名为 `add-auth` 的变更：

```yaml
generates: proposal.md
```

工件位于此处：

```text
openspec/changes/add-auth/proposal.md
```

glob 可以匹配多个文件：

```yaml
generates: specs/**/*.md
```

这会匹配 `openspec/changes/add-auth/specs/` 下的 Markdown 文件。

OpenSpec 在 `generates` 中识别这些 glob 形式：

- **通配符和字符类**：包含 `*`、`?` 或 `[` 的值，例如 `specs/**/*.md` 和 `review-[ab].md`。
- **花括号展开**：例如 `review-{api,ui}.md` 这样的备选项，以及 `file-{1..3}.md` 这样的范围。
- **Extglob**：例如 `@(proposal|design).md`、`+(proposal|design).md` 和 `!(proposal|design).md` 这样的模式。

**字面文件名**：单独的前导 `!` 不会构成 glob。使用 `generates: '!review.md'` 来命名该文件。普通括号如 `(proposal|design).md` 以及单元素花括号如 `review-{api}.md` 也保持字面意义。

OpenSpec 会拒绝绝对路径、包含 `..` 段的路径，以及花括号或括号嵌套超过 16 层的 glob，例如 `{a,{b,{c,...}}}`。实际模式只需要一到两层。它还会拒绝花括号展开后超过 1,024 个模式的 glob，例如 `{a,b}` 重复十一次或像 `file-{1..5000}.md` 这样的范围。错误信息为 `Artifact output pattern expands to more than 1024 patterns`。实际模式只展开为少数几个。

<a id="p-schemas-schema-yaml--completion"></a>

##### Completion

OpenSpec 检查输出是否存在。它不会读取文件来判断工件是否完成。

| `generates` value | Complete when |
|---|---|
| `proposal.md` | That file exists. |
| `specs/**/*.md` | The glob matches at least one file. |

<a id="p-schemas-schema-yaml--template"></a>

#### `template`

路径从 schema 的 `templates/` 文件夹开始。在 `review-first` schema 中：

```yaml
template: proposal.md
```

OpenSpec 读取此文件：

```text
openspec/schemas/review-first/templates/proposal.md
```

OpenSpec 将模板内容作为输出格式提供给 agent。它不会将模板复制到变更文件夹中。

OpenSpec 会拒绝绝对路径和包含 `..` 段的路径。

<a id="p-schemas-schema-yaml--requires"></a>

#### `requires`

- **依赖项**：`requires` 中的每个 ID 都必须命名同一 schema 中的另一个工件。
- **就绪状态**：工件在其所有依赖项完成后变为就绪。
- **无效图**：缺失的 ID、重复的 ID 以及依赖循环会导致验证失败。
- **并列**：当多个工件就绪时，它们在 `artifacts` 中的顺序决定 OpenSpec 先返回哪一个。

<a id="p-schemas-schema-yaml--apply-fields"></a>

### Apply fields

`apply` 定义在实现开始之前必须存在的内容。

| Field | Contract |
|---|---|
| `requires` | **Required.** A non-empty list of artifacts that must exist before apply instructions become ready. |
| `tracks` | An optional relative path or glob for Markdown task files in the change folder. Default: `null`. |
| `instruction` | Optional guidance sent to the agent when apply is ready. OpenSpec uses built-in guidance by default. |

工件的 `requires` 控制规划顺序。`apply.requires` 控制 apply 指令何时就绪。

<a id="p-schemas-schema-yaml--tracks"></a>

#### `tracks`

路径从变更文件夹开始。对于名为 `add-auth` 的变更，`tracks: tasks.md` 读取：

```text
openspec/changes/add-auth/tasks.md
```

像 `tracks: "**/tasks.md"` 这样的 glob 会读取每个匹配的文件，例如 `backend/tasks.md` 和 `frontend/tasks.md`。OpenSpec 会合并它们的任务和进度。对工件的 `generates` 字段使用相同的值，以便 status 和 list 跟踪相同的文件。`generates` 中的花括号限制（16 层深度、1,024 个展开模式）在此同样适用。

如果没有文件匹配，或匹配的文件不包含带任务文本的复选框，apply 会保持阻塞。OpenSpec 会统计这些复选框形式：

```markdown
- [ ] Pending task
- [x] Completed task
* [X] Completed task
+ [ ] Pending task
1. [ ] Pending task
2) [x] Completed task
```

任何 Markdown 列表标记都可以：`-`、`*`、`+`，或最多九位数字后跟 `.` 或 `)`。允许前导空格。任务文本可以换行到下面的行。OpenSpec 将换行后的行读取为任务的一部分，直到空行、标题、代码围栏或另一个列表项。spec-driven 页面的 [tasks.md 章节](#p-schemas-spec-driven--tasksmd)定义了默认 schema 生成的更严格格式。

被跟踪的文件驱动 apply 状态：

- **`blocked`**：没有文件匹配，或者没有可读文件包含带任务文本的复选框。
- **`ready`**：至少有一个任务待处理，或者某个匹配的文件无法读取而另一个文件提供了任务。
- **`all_done`**：所有被跟踪任务都已勾选，并且每个匹配的文件都已读取。

如果匹配的文件无法读取，apply 会保留可读文件中的任务和进度，但不会将该变更标记为 `all_done`。[Apply JSON 输出](#p-cli--openspec-instructions)会指出每个不可用的文件及其原因。

OpenSpec 会拒绝绝对路径和包含 `..` 段的路径。

<a id="p-schemas-schema-yaml--apply-defaults"></a>

#### Apply defaults

| Behavior | Default |
|---|---|
| Required artifacts | Every artifact in the schema |
| Progress tracking | No tracked file |
| Agent guidance | Built-in apply guidance |

<a id="p-schemas-schema-yaml--complete-example"></a>

### Complete example

```yaml
name: review-first
version: 1
description: Proposal and implementation checklist

artifacts:
  - id: proposal
    generates: proposal.md
    description: Why the change is needed and what it affects
    template: proposal.md
    instruction: |
      Explain the problem, the proposed change, and its impact.
    requires: []

  - id: tasks
    generates: tasks.md
    description: Trackable implementation checklist
    template: tasks.md
    instruction: |
      Break the approved proposal into ordered implementation tasks.
    requires:
      - proposal

apply:
  requires:
    - tasks
  tracks: tasks.md
  instruction: |
    Work through the pending tasks and mark each one complete.
```

<a id="p-schemas-schema-yaml--validation"></a>

### Validation

[`openspec schema validate <name>`](#p-cli--openspec-schema-validate) 检查：

- 字段类型和必填字段
- 相对路径
- 工件 ID、依赖项和循环
- `apply.requires` ID：每个都必须是 schema 中的工件
- 模板文件

包含未知 `apply.requires` ID 的 schema 无法加载，因此使用它的每个命令都会报告错误。

当 `apply.tracks` 不完全等于某个工件的 `generates` 值时，验证会发出警告但不会失败。OpenSpec 通过比较这两个字符串来找到被跟踪的工件，因此其他任何情况都会使其无法判断该文件属于哪个工件的进度。这包括像 `task.md` 这样的拼写错误，以及 `tracks: tasks/main.md` 与 `generates: tasks/*.md` 相对的情况——此时 glob 确实会生成该文件，但字符串仍然不同。apply 无论如何都会继续读取该文件，但 `openspec list` 和 `openspec status` 会改为统计 `tasks.md`。

验证不会捕获这些错误：

| Mistake | What happens |
|---|---|
| A field is misspelled, such as `instrution` | OpenSpec ignores it. Validation doesn't report the typo. |
| `name` differs from the schema directory | Validation passes. OpenSpec still uses the directory name for lookup. |

---

<a id="p-schemas-spec-driven"></a>

## spec-driven

> 默认工作流的工件：它们的顺序、格式以及生成的变更文件夹。

`spec-driven` 是 OpenSpec 内置的默认 schema。[schema.yaml](#p-schemas-schema-yaml) 定义了它设置的字段。

<a id="p-schemas-spec-driven--artifacts"></a>

### Artifacts

工作流起草四个工件：

| Artifact | File | Purpose |
|---|---|---|
| [`proposal`](#p-schemas-spec-driven--proposalmd) | `proposal.md` | Why the change is needed |
| [`specs`](#p-schemas-spec-driven--delta-specs-specmd) | `specs/<capability-path>/spec.md`, one per capability | What behavior changes |
| [`design`](#p-schemas-spec-driven--designmd) | `design.md` | How to build it |
| [`tasks`](#p-schemas-spec-driven--tasksmd) | `tasks.md` | The implementation checklist |

<a id="p-schemas-spec-driven--drafting-order"></a>

### Drafting order

```text
             ┌─ specs ──┐
proposal ────┤          ├── tasks ── apply
             └─ design ─┘
```

提案优先。规格和设计随后以任意顺序进行，而任务需要两者。一旦 `tasks.md` 就位，实现（[apply](#p-schemas-spec-driven--apply)）就开始。

可以跳过两个工件：

- **`design`**：当[其条件](#p-schemas-spec-driven--designmd)都不适用时，agent 会省略它并仍然起草 `tasks`。
- **`specs`**：在变更的 `.openspec.yaml` 中设置 [`skip_specs: true`](#p-configuration-change-metadata--skip_specs)。

<a id="p-schemas-spec-driven--example-change-folder"></a>

### Example change folder

一个名为 `add-user-auth` 的变更，所有工件均已起草：

```text
openspec/changes/add-user-auth/
├── .openspec.yaml      change metadata, written when the change is created
├── proposal.md
├── specs/
│   └── user-auth/
│       └── spec.md     one delta spec per capability
├── design.md
└── tasks.md
```

<a id="p-schemas-spec-driven--proposalmd"></a>

### proposal.md

说明为什么需要这项变更。

<a id="p-schemas-spec-driven--structure"></a>

#### Structure

agent 作为输出格式接收的模板（[templates/proposal.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/proposal.md)）：

```md
# Proposal

## Why

<!-- Explain the motivation for this change. What problem does this solve? Why now? -->

## What Changes

<!-- Describe what will change. Be specific about new capabilities, modifications, or removals. -->

## Capabilities

### New Capabilities
<!-- Capabilities being introduced. Name each capability for a cohesive system
     behavior that can own related requirements as the system evolves. Do not name
     implementation tasks or proposal sections. Avoid broad catch-all names. Use
     kebab-case for path segments you introduce (e.g., user-auth or identity/user-auth)
     that follow the project's existing spec organization. Each creates
     specs/<capability-path>/spec.md. -->
- `<capability-path>`: <brief description of what this capability covers>

### Modified Capabilities
<!-- Existing capabilities whose REQUIREMENTS are changing (not just implementation).
     Only list here if spec-level behavior changes. Each needs a delta spec file.
     Use the exact existing path under openspec/specs/. Leave empty if no requirement
     changes. A change with no capabilities at all (pure refactor, tooling, docs)
     must set `skip_specs: true` in its .openspec.yaml - openspec validate rejects
     a zero-delta change without that marker. Do not invent a requirement just to
     satisfy validation. -->
- `<existing-capability-path>`: <what requirement is changing>

## Impact

<!-- Affected code, APIs, dependencies, systems -->
```

<a id="p-schemas-spec-driven--instructions"></a>

#### Instructions

agent 起草此产物时收到的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

```md
Create the proposal document that establishes WHY this change is needed.

Sections:
- **Why**: 1-2 sentences on the problem or opportunity. What problem does this solve? Why now?
- **What Changes**: Bullet list of changes. Be specific about new capabilities, modifications, or removals. Mark breaking changes with **BREAKING**.
- **Capabilities**: Identify which specs will be created or modified:
  - **New Capabilities**: List capabilities being introduced. Each becomes a new `specs/<capability-path>/spec.md`. Name each capability for a durable system behavior (for example, `user-auth`), not the work in this change (for example, `add-login-endpoint`). Choose a cohesive boundary that can own related requirements as the system evolves; avoid broad catch-all capabilities. Use kebab-case for path segments you introduce (e.g., `user-auth` or `identity/user-auth`) and follow the project's existing spec organization.
  - **Modified Capabilities**: List existing capabilities whose REQUIREMENTS are changing. Only include if spec-level behavior changes (not just implementation details). Each needs a delta spec file. Use the exact existing path under `openspec/specs/`. Leave empty if no requirement changes.
- **Impact**: Affected code, APIs, dependencies, or systems.

IMPORTANT: The Capabilities section is critical. It creates the contract between
proposal and specs phases. Research existing specs before filling this in:
run `openspec list --specs` for the project's capability inventory, then
`openspec show "<spec-id>" --type spec --json --no-scenarios` for any that
look related - that returns a capability's purpose and requirement texts
without pulling whole spec files into context. Append `--store "<id>"` to
both commands only for a registered standalone store, and keep `--type
spec`: a change and a spec sharing a name is otherwise an ambiguous-item
error. `openspec list` without `--specs` lists in-flight changes, not
specs - it never shows what the project already covers. Reuse an existing
capability's exact path instead of introducing a near-duplicate name.
The filtered read is only an overview. Before deciding what is already
covered or what should change, read each relevant spec in full, including
scenarios, with `openspec show "<spec-id>" --type spec` (same `--store` rule).
Each capability listed here will need a corresponding spec file.

Every change must either declare at least one capability (new or
modified) or explicitly opt out of specs: `openspec validate` rejects a
change with zero deltas unless the change's `.openspec.yaml` sets
`skip_specs: true`. Use `skip_specs: true` only when no spec-level
behavior changes (pure refactor, tooling, docs) - specs describe
behavior, so if behavior does not change, no spec should change either.
Do not invent a requirement just to satisfy validation.

Keep it concise (1-2 pages). Focus on the "why" not the "how" -
implementation details belong in design.md.

This is the foundation - specs, design, and tasks all build on this.
```

<a id="p-schemas-spec-driven--delta-specs-specmd"></a>

### Delta specs (spec.md)

定义行为发生哪些变化，提案列出的每个 capability 对应一个 delta spec。

每个 delta spec 都是其 capability 文件夹内的 `spec.md`。`openspec validate` 和 `openspec archive` 会拒绝写入 `specs/` 下任何其他文件中的 delta 章节，例如 `specs/user-auth.md`，因为 archive 从不合并它们。

<a id="p-schemas-spec-driven--structure-1"></a>

#### Structure

agent 作为输出格式接收的模板（[templates/spec.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/spec.md)）：

```md
# Spec Delta

## Purpose
<!-- New capabilities only: one or two sentences (50+ characters) on what this capability is for. Delete this section for an existing capability. -->

## ADDED Requirements

### Requirement: <!-- requirement name -->
<!-- requirement text -->

#### Scenario: <!-- scenario name -->
- **WHEN** <!-- condition -->
- **THEN** <!-- expected outcome -->
```

<a id="p-schemas-spec-driven--instructions-1"></a>

#### Instructions

agent 起草此产物时收到的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

````md
Create specification files that define WHAT the system should do.

A spec is a behavior contract, not an implementation plan.

Good spec content:
- Observable behavior users or downstream systems rely on
- Inputs, outputs, and error conditions
- External constraints (security, privacy, reliability, compatibility)
- Scenarios that can be tested or explicitly validated

Avoid in specs:
- Internal class/function names
- Library or framework choices
- Step-by-step implementation details
- Detailed execution plans (those belong in design.md or tasks.md)

Quick test: if the implementation can change without changing externally
visible behavior, it likely does not belong in the spec.

Create one spec file per capability listed in the proposal's Capabilities section.
`<capability-path>` is the spec directory relative to `specs/` (for example,
`user-auth` or `identity/user-auth`). Preserve the full path:
- New capabilities: use the exact path from the proposal at `specs/<capability-path>/spec.md`. Any path segment newly introduced in the proposal must be kebab-case. Follow the project's existing organization; do not add a new domain level when the project uses a flat layout.
- Modified capabilities: use the exact existing path from `openspec/specs/<capability-path>/` when creating the delta at `specs/<capability-path>/spec.md`. Run `openspec list --specs` to confirm that path before writing the delta, appending `--store "<id>"` only for a registered standalone store - a mistyped or invented path targets a capability that does not exist rather than the one you meant. Do not move or rename the capability.

Write the spec files one at a time, so the user sees progress and an
interrupted run keeps the files it already wrote:
- Before writing anything, compare the capabilities the proposal lists
  with the `specs/<capability-path>/spec.md` files that already exist,
  and start with the first capability that has no file. Do not rewrite
  an existing file unless the user asks you to.
- Before each file, say in one line which capability you are writing.
- Write each file as soon as you have drafted it. Do not plan every file
  before writing the first.
- Stop when every capability the proposal lists has its file.

There must be at least one spec file unless the change's `.openspec.yaml`
sets `skip_specs: true` (no spec-level behavior change) - `openspec validate`
rejects a zero-delta change without that marker. If the proposal lists no
capabilities and `skip_specs` is not set, revisit the proposal first.

Delta operations (use ## headers):
- **ADDED Requirements**: New capabilities
- **MODIFIED Requirements**: Changed behavior - MUST include full updated content
- **REMOVED Requirements**: Deprecated features - MUST include **Reason** and **Migration**
- **RENAMED Requirements**: Name changes only - use FROM:/TO: format

Format requirements:
- Each requirement: `### Requirement: <name>` followed by description
- Use SHALL/MUST for normative requirements (avoid should/may)
- Each scenario: `#### Scenario: <name>` with WHEN/THEN format
- **CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently.
- Every requirement MUST have at least one scenario.
- Every scenario MUST have a WHEN/GIVEN step (its trigger) and a THEN step (its outcome). A scenario with only AND lines or plain prose still counts as a scenario, but `openspec validate` flags it as a warning: normal validation still passes, but `openspec validate --strict` fails on it.
- Keep each requirement's description (the text between `### Requirement:` and its first scenario) to 500 characters or fewer. `openspec validate` flags longer descriptions in ADDED requirements and in the main spec. This is a warning: normal validation still passes, but `openspec validate --strict` fails on it. When writing a new requirement, state one behavior per requirement: move examples and edge cases into scenarios, and split a requirement that covers several behaviors into separate `### Requirement:` blocks, each with its own scenarios. Under MODIFIED, keep the existing requirement block whole; never split, trim or rewrite existing text just to meet the length. Split an existing long requirement only when the user asks for it, in a change made for that purpose: under MODIFIED, keep its header and every scenario and cut its description down to one behavior without changing its meaning, then add each behavior you removed as its own ADDED requirement with its own scenarios.

New capabilities only: the delta spec's first section is `## Purpose` -
one or two sentences (50+ characters, or `openspec validate --strict`
reports it as too brief) describing what the capability is for. Archive
copies it into the main spec it creates; without it the new main spec is
left with a `TBD ... Update Purpose after archive` placeholder to fill in
by hand. Do NOT add `## Purpose` to a delta for an existing capability -
that spec already has one and the delta's is ignored. To change an
existing capability's Purpose - including a leftover `TBD` placeholder -
edit `<planningHome.root>/openspec/specs/<capability-path>/spec.md`
directly. `planningHome.root` comes from the `openspec instructions ...
--json` response. Always use it rather than a repo-relative path: it
resolves to the store whenever the change lives in one - whether that
came from `--store`, a project `store:` pointer, or a global default
store - and to the current repository otherwise. Do not try to work out
which case applies; the field already has.

MODIFIED requirements workflow:
1. Locate the existing requirement in `<planningHome.root>/openspec/specs/<capability-path>/spec.md` (the same store-aware root as above)
2. Copy the ENTIRE requirement block (from `### Requirement:` through all scenarios)
3. Paste under `## MODIFIED Requirements` and edit to reflect new behavior
4. Ensure header text matches exactly (whitespace-insensitive)

Common pitfall: Using MODIFIED with partial content loses detail at archive time.
If adding new concerns without changing existing behavior, use ADDED instead.

Example (a new capability, so its first section is `## Purpose`):
```
# Spec Delta

## Purpose

Lets users take their data out of the product in a portable format.

## ADDED Requirements

### Requirement: User can export data
The system SHALL allow users to export their data in CSV format.

#### Scenario: Successful export
- **WHEN** user clicks "Export" button
- **THEN** system downloads a CSV file with all user data

## REMOVED Requirements

### Requirement: Legacy export
**Reason**: Replaced by new export system
**Migration**: Use new export endpoint at /api/v2/export
```

Specs should be testable - each scenario is a potential test case.
````

<a id="p-schemas-spec-driven--designmd"></a>

### design.md

说明如何实现这项变更。仅在变更需要时才起草。

<a id="p-schemas-spec-driven--structure-2"></a>

#### Structure

agent 作为输出格式接收的模板（[templates/design.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/design.md)）：

```md
# Design

## Context

<!-- Current state and constraints that shape the approach. See proposal.md for motivation - don't restate it -->

## Goals / Non-Goals

**Goals:**
<!-- What this design aims to achieve -->

**Non-Goals:**
<!-- What is explicitly out of scope -->

## Decisions

<!-- Key design decisions with rationale and alternatives considered -->

## Risks / Trade-offs

<!-- Known risks and trade-offs -->
```

<a id="p-schemas-spec-driven--instructions-2"></a>

#### Instructions

agent 起草此产物时收到的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

```md
Create the design document that explains HOW to implement the change.

When to include design.md (create only if any apply):
- Cross-cutting change (multiple services/modules) or new architectural pattern
- New external dependency or significant data model changes
- Security, performance, or migration complexity
- Ambiguity that benefits from technical decisions before coding

Sections:
- **Context**: Only the current state and constraints needed to explain the approach. Reference the proposal for motivation instead of restating it (e.g., "See proposal.md - Why").
- **Goals / Non-Goals**: What this design achieves and explicitly excludes. Don't restate the proposal's scope - add only design-level boundaries.
- **Decisions**: Key technical choices with rationale (why X over Y?). Include alternatives considered for each decision.
- **Risks / Trade-offs**: Known limitations, things that could go wrong. Format: [Risk] → Mitigation
- **Migration Plan**: Steps to deploy, rollback strategy (if applicable)
- **Open Questions**: Unknowns that can safely be answered later without
  changing the specs, the approach, or the task breakdown. Omit if none.

Open questions are for genuinely deferrable unknowns, not decisions you
skipped. If a question would change the specs, the chosen approach, or
the task breakdown, resolve it now - ask the user instead of guessing.

Focus on architecture and approach, not line-by-line implementation.
The proposal covers why and what; design covers how. Reference the
proposal for motivation and, once written, the specs for requirements -
if a section would only restate them, point to them instead.

Good design docs explain the "why" behind technical decisions.
```

<a id="p-schemas-spec-driven--tasksmd"></a>

### tasks.md

将实现拆分为可勾选的任务。[apply](#p-schemas-spec-driven--apply) 在此处跟踪进度。

<a id="p-schemas-spec-driven--structure-3"></a>

#### Structure

agent 作为输出格式接收的模板（[templates/tasks.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/tasks.md)）：

```md
# Tasks

## 1. <!-- Task Group Name -->

- [ ] 1.1 <!-- Task description -->
- [ ] 1.2 <!-- Task description -->

## 2. <!-- Task Group Name -->

- [ ] 2.1 <!-- Task description -->
- [ ] 2.2 <!-- Task description -->
```

<a id="p-schemas-spec-driven--instructions-3"></a>

#### Instructions

agent 起草此产物时收到的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

````md
Create the task list that breaks down the implementation work.

Before writing tasks, check design.md for Open Questions. If any of them
would change what gets built, resolve them with the user first - do not
bake an unstated assumption into the task list.

**IMPORTANT: Follow the template below for tracked tasks.** The apply phase parses
checkbox format to track progress. A box holding only `x` counts as done,
upper or lower case and with any spacing, so `- [ x]` is done too. Every
other marker, including `- [~]`, `- [-]` and an empty `- []`, reads as
unfinished. A line with no checkbox is not tracked at all.

Guidelines:
- Group related tracked tasks under ## numbered headings
- Each tracked task MUST be a checkbox: `- [ ] X.Y Task description`
- Tasks should be small enough to complete in one session
- Order tasks by dependency (what must be done first?)
- Track implementation and verification work that can be completed before
  archive. If the requested workflow includes archive or work that requires
  this change to be archived, preserve those steps as plain bullets in an
  optional `## Workflow follow-up` section at the end of tasks.md. These
  bullets are reference information outside tracked task progress.
- Each task MUST state how to verify completion (a test, command,
  observable behavior, or delivered artifact). Put the verification in
  that task's checkbox description. Use a separate verification task only
  when it checks broader integration or system behavior that spans
  multiple implementation tasks.
- Each task group MUST land the tests and documentation its own work
  calls for. Do NOT collect testing or documentation into a final group -
  when a late group first exercises work from an early one, the failures
  cascade back through every group in between and force rework. A group
  whose work calls for neither, such as scaffolding or dependency setup,
  carries neither. A final group is for integration checks only, not for
  the tests and docs an earlier group owed.

Example:
```
# Tasks

## 1. Setup

- [ ] 1.1 Create new module structure and verify expected files are present
- [ ] 1.2 Add dependencies to package.json and verify package installation succeeds

## 2. Core Implementation

- [ ] 2.1 Implement data export function and verify the export test passes
- [ ] 2.2 Add CSV formatting utilities and verify unit tests cover quoting and delimiters
- [ ] 2.3 Document the export API in docs/export.md and verify the documented command runs as written
```

When applicable, append workflow follow-up as plain bullets, for example:
```
## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Verify the archived result.
```

Reference specs for what needs to be built, design for how to build it.
````

<a id="p-schemas-spec-driven--apply"></a>

### Apply

从规划到实现的交接。Apply 是推进 `tasks.md` 的阶段，而不是一个产物。

- **Starts**: 当 `tasks.md` 存在且至少列出一个任务时开始。
- **Tracks**: `tasks.md` 中的复选框。勾选它们就是进度记录。
- **Ends**: 所有复选框都已勾选。随后 OpenSpec 会建议归档该变更。

<a id="p-schemas-spec-driven--settings"></a>

#### Settings

apply 设置（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

```yaml
apply:
  requires: [tasks]
  tracks: tasks.md
  # instruction: shown below
```

<a id="p-schemas-spec-driven--instructions-4"></a>

#### Instructions

实现开始时发送给 agent 的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

```md
Read context files, work through pending tasks, mark complete as you go.
Pause if you hit blockers or need clarification.
```

<a id="p-schemas-spec-driven--schemayaml"></a>

### schema.yaml

完整的 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)，其中省略了指令正文。每条指令都在其上方对应章节中完整展示。

```yaml
name: spec-driven
version: 1
description: Default OpenSpec workflow - proposal → specs → design → tasks
artifacts:
  - id: proposal
    generates: proposal.md
    description: Initial proposal document outlining the change
    template: proposal.md
    # instruction: shown in full under proposal.md above
    requires: []

  - id: specs
    generates: "specs/**/*.md"
    description: Detailed specifications for the change
    template: spec.md
    # instruction: shown in full under Delta specs above
    requires:
      - proposal

  - id: design
    generates: design.md
    description: Technical design document with implementation details
    template: design.md
    # instruction: shown in full under design.md above
    requires:
      - proposal

  - id: tasks
    generates: tasks.md
    description: Implementation checklist with trackable tasks
    template: tasks.md
    # instruction: shown in full under tasks.md above
    requires:
      - specs
      - design

apply:
  requires: [tasks]
  tracks: tasks.md
  # instruction: shown in full under Apply above
```

---

<a id="p-configuration-index"></a>

## 概览

> 所有会改变 OpenSpec 行为的文件和设置，以及它们各自所在的位置。

| 文件 | 所在位置 | 控制内容 |
| --- | --- | --- |
| [项目配置 (config.yaml)](#p-configuration-config-yaml) | `openspec/config.yaml` | 该项目进行规划时所使用的 schema、上下文和规则 |
| [变更元数据 (.openspec.yaml)](#p-configuration-change-metadata) | `openspec/changes/<name>/.openspec.yaml` | 单个变更的工作流 schema、目标、范围以及规格例外 |
| [CLI 设置 (config.json)](#p-configuration-config-json) | `~/.config/openspec/config.json`（Windows 上路径不同） | openspec CLI 在你的机器上的行为方式 |
| 环境变量 | 你的 shell 或 CI 环境 | 遥测退出选项，以及配置目录和数据目录的位置 |
| Stores | `~/.local/share/openspec/stores/`（Windows 上路径不同） | 多仓库 store 背后的注册表和元数据 |
| [下载的预设集合](#p-configuration-config-yaml--downloads) | `~/.local/share/openspec/presets/`（Windows 上路径不同） | 你的项目从 git 仓库关联的预设 |

---

<a id="p-configuration-config-yaml"></a>

## 项目配置 (config.yaml)

> openspec/config.yaml 的每一个字段：该项目进行规划时所使用的 schema、上下文和规则。

<a id="p-configuration-config-yaml--location"></a>

### 位置

每个 OpenSpec 项目都将其配置文件保存在项目根目录的 `openspec/config.yaml`。

<a id="p-configuration-config-yaml--fields"></a>

### 字段

| 键 | 类型 | 必需 | 作用 |
| --- | --- | --- | --- |
| `schema` | string | 是 | 该项目中变更所遵循的工作流 schema |
| `context` | string | 否 | 注入到每个 artifact、apply 和 archive 中 |
| `rules` | map: artifact ID → list of strings | 否 | 添加到某个 artifact 内置指南中的额外规则 |
| `operations` | map: operation → guidance list | 否 | 针对 apply 和 archive 工作的建议性指南 |
| `store` | string or map | 否 | 当此 openspec/ 仅含配置时使用的备用 OpenSpec 根目录 |
| `references` | list | 否 | 其规格会被索引到指令中的 store |
| `skillsScope` | string: `project` | 否 | 团队将此仓库用于保存 OpenSpec 的 skills |
| `lifecycle` | map: `actions`, `triggers` | 否 | 挂载到工作流钩子上的 agent 操作 |
| `presets` | list | 否 | 该项目中的变更可以使用的预设 |

无效字段从不会导致命令失败。每个字段都会被单独校验，错误的值会被丢弃并给出警告。无法读取或不是有效 YAML 的文件会被忽略并给出警告，但 `openspec validate` 例外，它会以状态码 1 退出，以便 CI 捕获该问题。

有两个字段会进行严格校验：[`lifecycle`](#p-configuration-config-yaml--validation) 和 [`presets`](#p-configuration-config-yaml--presets)。

这些字段中应当填写什么内容，详见 [项目配置](#p-project-config)。

<a id="p-configuration-config-yaml--schema"></a>

#### schema

该项目中每个变更所遵循的工作流 schema。有效值为 `spec-driven` 或项目自定义的 schema 名称。运行 [`openspec schemas`](#p-cli--openspec-schemas) 可列出可用的 schema 名称。

<a id="p-configuration-config-yaml--context"></a>

#### context

自由文本，会注入到每个 artifact 的指令中，并提供给 apply 和 archive 使用。上限为 50KB，超出上限的值会被忽略并给出警告。

<a id="p-configuration-config-yaml--rules"></a>

#### rules

针对单个 artifact 的额外规则，会添加到 schema 的内置指南中：

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
```

artifact ID 不限于内置名称，因此自定义 schema 中的 artifact 也可以作为键。

<a id="p-configuration-config-yaml--operations"></a>

#### operations

针对 apply 和 archive 工作如何开展的建议性指南，与 artifact 规则相分离：

```yaml
operations:
  apply:
    guidance:
      - Keep test summaries concise
```

只会读取 `apply` 和 `archive`。

<a id="p-configuration-config-yaml--store"></a>

#### store

一个用作 OpenSpec 根目录的 store id，仅当此 openspec/ 目录仅含配置（没有 specs/ 或 changes/）时才会被参考。它是一种备用方案，绝不会覆盖现有配置。完整的解析顺序见 [根目录解析](#p-stores--where-artifacts-get-created-when-using-stores)。

该值可以是一个 store id，或者一个映射：

```yaml
store:
  id: team-plans
  checkout: dedicated
```

| 键 | 类型 | 必需 | 含义 |
|---|---|---|---|
| `id` | string | 是 | store id。 |
| `checkout` | `shared` 或 `dedicated` | 否 | 该项目使用该 store 的哪个 checkout。默认 `shared`。 |

- **`shared`**：使用已注册的 checkout（默认）。直接写 `store: team-plans` 含义相同。
- **`dedicated`**：使用通过 [`openspec store bind`](#p-cli--openspec-store-bind) 绑定到该项目的 checkout。

未知的键或 checkout 值均视为无效。旧版 CLI 不支持映射形式。

有关设置和故障排除，请参阅 [在 Git worktree 中使用 stores](#p-stores--using-stores-with-git-worktrees)。

<a id="p-configuration-config-yaml--references"></a>

#### references

该项目工作所依据的规格所属的 store id。每个 store 的规格索引（id、摘要、获取命令）会被添加到指令输出中。规格内容绝不会被内联，也绝不会影响根目录解析。条目可以是 store id，也可以是包含 `id` 和可选 `remote` 克隆源的映射：

```yaml
references:
  - platform-specs
  - id: billing-specs
    remote: git@github.com:acme/billing-specs.git
```

<a id="p-configuration-config-yaml--skillsscope"></a>

#### skillsScope

`skillsScope: project` 记录了你的团队将此仓库用于保存 OpenSpec 的 skills。当你选择 **Keep in this project** 时，`openspec update` 会写入该项；一旦文件被提交并拉取，它就不再询问。如果之后想将仓库迁移到[全局 skills](#p-setup--move-an-existing-project-to-the-global-skills)，请运行 `openspec init --scope global`，它也会移除这一行。手动删除该行不会迁移任何内容：update 会再次询问该问题。

<a id="p-configuration-config-yaml--lifecycle"></a>

#### lifecycle

具名的 agent 操作（`actions`）以及它们所挂载的钩子（`triggers`）。OpenSpec 将匹配的操作返回给请求某个钩子的 skills 和命令，而自身不执行任何操作。这些操作的用途详见 [Lifecycle 操作](#p-lifecycle-actions)。

```yaml
lifecycle:
  actions:
    check-requirements:
      title: Check linked requirements before implementation
      description: Flag missing or conflicting requirements from the linked issue.
      instructions: |
        Read the change's planning artifacts and its linked issue.
        If no issue is linked, skip this action.
        Report missing or conflicting requirements and ask how to proceed.
        If the issue cannot be accessed, report that limitation.
  triggers:
    - on: change.apply.before
      action: check-requirements
      mode: suggest
```

`lifecycle` 仅接受 `actions` 和 `triggers` 这两个键。二者均为可选。

<a id="p-configuration-config-yaml--actions"></a>

##### actions

从操作 id 到操作的映射。操作 id 采用 kebab-case（`check-requirements`）。

| 键 | 约定 |
| --- | --- |
| `instructions` | 必需。agent 所遵循的非空字符串。 |
| `title` | 可选。agent 在提供该操作时显示的非空字符串。默认为操作 id。 |
| `description` | 可选。与标题一同显示的非空字符串。 |

<a id="p-configuration-config-yaml--triggers"></a>

##### triggers

一个列表。每个触发器将一个操作挂载到一个钩子上。

| 键 | 约定 |
| --- | --- |
| `on` | 必需。钩子名称：内置钩子或自定义钩子。 |
| `action` | 必需。`lifecycle.actions` 中的操作 id。 |
| `mode` | 必需。`suggest`（提供并等待用户的答复，仅在用户接受后才执行）或 `auto`（不询问直接执行）。 |

内置钩子为 `change.create.before`、`change.create.completed`、`change.apply.before`、`change.apply.completed`、`change.archive.before` 和 `change.archive.completed`。自定义钩子为 `custom.` 后接以点分隔的 kebab-case 片段，例如 `custom.security-review.completed`。

同一钩子上的操作保持其触发器的顺序。一个操作可以在多个钩子上拥有触发器。

<a id="p-configuration-config-yaml--validation"></a>

##### 校验

以下任意情况都会使整个 `lifecycle:` 块无效：

- 在文件顶层多次写入 `lifecycle:`
- `lifecycle:` 内部存在无法加载的 YAML 别名，例如 `*missing`
- 任意层级出现未知键，包括未来字段如 `command:`
- 触发器上的 `policy`，目前尚不支持
- 重复的操作 id，包括重复的 YAML 键
- 两个具有相同 `on` 和 `action` 的触发器
- 触发器缺少 `on`、`action` 或 `mode`
- 触发器的 `action` 指向了 `lifecycle.actions` 中不存在的操作
- `mode` 不是 `suggest` 或 `auto`
- 缺少或为空的 `instructions`，或者为空的 `title` 或 `description`
- 操作 id 不是 kebab-case
- 钩子名称既非内置，也不以 `custom.` 开头，或自定义钩子格式错误（`custom.`、`custom..foo`、`custom.Foo`）

无效的块不会加载任何操作：

- `openspec lifecycle actions` 以状态码 1 退出并列出每个问题。
- `openspec validate --all` 会在失败的 `config/lifecycle` 项上报告这些问题并以状态码 1 退出。
- `openspec instructions create`、`openspec instructions apply --change <id>` 和 `openspec instructions archive --change <id>` 会报告无效的块，但仍以状态码 0 退出。使用 `--json` 时，它们会返回 `lifecycleError` 代替 `lifecycle`，且输出的其余部分保持不变。在文本模式下，它们会在 `### Lifecycle Config Error` 下打印这些问题。

不使用 lifecycle 配置的命令（例如 `openspec list`、`openspec status`、`openspec archive`，以及针对特定 artifact 的 `openspec instructions <artifact> --change <id>`）会忽略 `lifecycle:` 块，无论其是否有效。

<a id="p-configuration-config-yaml--stores"></a>

##### Stores

对于根目录是一个 [store](#p-stores) 的项目，`lifecycle:` 仅从该 store 的 `openspec/config.yaml` 读取。仓库配置与 store 配置绝不会合并。

通过 `store:` 选择该 store 的仓库 `config.yaml` 不能携带 `lifecycle:`。其中的该块会被报告为无效，并提示将其移至该 store 的配置中。

<a id="p-configuration-config-yaml--presets"></a>

#### presets

该项目中的变更可以使用的预设。预设的用途详见 [预设](#p-presets)。

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd, lightweight-tdd]
  - path: ../../my-presets
    use: [experimental]
```

每个条目对应一个预设集合，来自 git 仓库或本地文件夹：

| 键 | 约定 |
| --- | --- |
| `repo` | 对于 git 仓库必需。不带用户名或密码的 HTTPS URL，或不带密码的 SSH URL。 |
| `sha` | 对于 git 仓库必需。要使用的提交的完整哈希。 |
| `path` | 对于本地文件夹必需。该文件夹的绝对路径，或相对于存放 `config.yaml` 的文件夹的路径。 |
| `use` | 必需。要关联的预设名称，至少一个。 |

列表中的第一个预设是新变更的默认预设。

名称必须与预设集合 `presets/` 文件夹中的文件完全匹配，包括大写字母。两个同名的预设不能被关联。

<a id="p-configuration-config-yaml--preset-files"></a>

##### 预设文件

预设是预设集合中的 `presets/<name>.yaml`。它可以设置以下字段：

| 键 | 约定 |
| --- | --- |
| `schema` | 必需。预设集合 `schemas/` 文件夹中的某个 schema 名称，或某个内置 schema 的名称。若两者同名，则使用预设集合中的那个。 |
| `context`, `rules`, `operations`, `lifecycle` | 可选。与 `config.yaml` 中相同。 |

任何其他字段都会导致错误。

<a id="p-configuration-config-yaml--downloads"></a>

##### 下载

OpenSpec 使用 Git 将每个提交下载一次，存放到其数据目录中的 `presets` 文件夹：

| 平台 | 文件夹 |
| --- | --- |
| macOS, Linux | `~/.local/share/openspec/presets/` |
| Windows | `%LOCALAPPDATA%\openspec\presets\` |

如果设置了 `XDG_DATA_HOME`，则在所有平台上该文件夹为 `$XDG_DATA_HOME/openspec/presets/`。你可以随时删除它。

<a id="p-configuration-config-yaml--errors"></a>

##### 错误

任何已关联预设的问题都会使使用该项目的命令中止，直到你修复该问题或移除该关联。这包括在 `config.yaml` 中 OpenSpec 会以警告忽略的预设值，例如不是列表的 `rules`。使用 `--json` 时，错误的 `code` 以 `preset_` 开头。`openspec init`、`openspec update` 和 `openspec doctor` 仍可运行。

<a id="p-configuration-config-yaml--stores-1"></a>

##### Stores

对于根目录是一个 [store](#p-stores) 的项目，`presets` 从该 store 的 `openspec/config.yaml` 读取。通过 `store:` 选择该 store 的仓库 `config.yaml` 不能设置 `presets`。

<a id="p-configuration-config-yaml--example"></a>

### 示例

一个填写完整的 config.yaml：

```yaml
schema: spec-driven

context: |
  Designs and tasks must cover Windows, macOS, and Linux
  Write all artifacts in Spanish

rules:
  proposal:
    - Keep proposals under 500 words
    - Always state what is out of scope
  tasks:
    - Break tasks into chunks of max 2 hours

operations:
  apply:
    guidance:
      - Keep test summaries concise
  archive:
    guidance:
      - Summarize the archive outcome before finishing
```

<a id="p-configuration-config-yaml--legacy-names"></a>

### 旧版名称

当 `config.yaml` 不存在时，会读取 `openspec/config.yml` 作为别名。当两个文件都存在时，`config.yaml` 优先，`config.yml` 被忽略。`openspec init` 会创建 `config.yaml`。

---
<a id="p-configuration-change-metadata"></a>

## 变更元数据（.openspec.yaml）

> 每个变更所保存元数据的受支持字段与校验规则。

<a id="p-configuration-change-metadata--location"></a>

### 位置

每个变更都将其元数据保存在 `openspec/changes/<change-name>/.openspec.yaml`，与其工件放在一起。创建变更时会写入该文件，并填入 `created` 以及 `schema` 或 `preset` 之一。

<a id="p-configuration-change-metadata--fields"></a>

### 字段

| 键 | 类型 | 必填 | 作用 |
| --- | --- | --- | --- |
| `schema` | string | 除非设置了 `preset` | 此变更遵循的工作流 schema |
| `preset` | string | 否 | 此变更使用的预设，用以替代 schema |
| `created` | string, YYYY-MM-DD | 否 | 记录变更的创建日期 |
| `goal` | string | 否 | 记录此变更打算完成的事情 |
| `affected_areas` | string 列表 | 否 | 记录此变更预计会涉及的领域 |
| `initiative` | map：`store` 与 `id` | 否 | 记录此变更所属的 initiative |
| `skip_specs` | boolean | 否 | 声明此变更不产生 spec 增量，因此零增量也能通过校验 |
| `retire_capabilities` | boolean | 否 | 授权 archive 删除被此变更清空的能力 |

<a id="p-configuration-change-metadata--schema"></a>

#### schema

此变更遵循的工作流 schema。它在创建变更时设置，并优先于项目配置，因此即使之后 `openspec/config.yaml` 发生变化，变更仍保持其 schema。运行 [`openspec schemas`](#p-cli--openspec-schemas) 可列出可用的 schema 名称。

<a id="p-configuration-change-metadata--preset"></a>

#### preset

此变更所使用的[预设](#p-presets)名称。变更从预设中获取其 schema，因此无需 `schema`。若两者都设置，则会忽略 `schema`。

该预设必须在 `openspec/config.yaml` 中链接。若未链接，作用于该变更的命令会以错误停止。

<a id="p-configuration-change-metadata--initiative"></a>

#### initiative

此变更所属的 initiative，由一个 store id 和一个 initiative id 表示，均为 kebab-case：

```yaml
initiative:
  store: platform-specs
  id: unify-billing
```

除 `store` 和 `id` 之外的键都会被拒绝。当前没有任何命令读取该链接。

<a id="p-configuration-change-metadata--skip_specs"></a>

#### skip_specs

声明此变更故意不产生 spec 增量：如纯重构、工具或文档变更。设置后，校验接受零增量，且本会生成 spec 文件的工件被视为完成。若在 specs/ 下已存在 spec 文件时设置它，则会产生校验错误。

<a id="p-configuration-change-metadata--retire_capabilities"></a>

#### retire_capabilities

授权 archive 退役某个能力。当此变更的 REMOVED 增量移除某个能力最后一个需求时，archive 会删除该能力的主 spec，而不是停止。此标志存在是因为该删除只能从 git 中恢复，因此仍由作者决定。

<a id="p-configuration-change-metadata--extension-keys"></a>

#### 扩展键

以小写 `x-` 开头的顶层键归你所有，用于其他工具或团队在变更旁保存的数据，例如跟踪器 id 或所有者：

```yaml
schema: spec-driven
x-tracker: SB-5497
x-jiraKey: ABC-1
x-owner:
  team: payments
```

- **名称**：小写 `x-` 前缀后跟至少一个字符，任何位置都不得有空白。前缀之后可以是任意大小写或拼写，因此 `x-jiraKey` 和 `x-trackerID` 符合要求。`X-Tracker`、单独的 `x-` 和 `x- tracker` 不符合，会被报告为未知键。
- **值**：任意 YAML 值。OpenSpec 不读取也不校验它，它不改变任何行为。
- **范围**：仅限顶层。`initiative` 内的 `x-` 键仍会被拒绝，与该处的任何其他键一样。
- **校验**：扩展键从不被报告为未知键，因此携带它们的变更可通过 `openspec validate --strict`。
- **归档**：文件随变更原样移动，包括扩展键。

<a id="p-configuration-change-metadata--example"></a>

### 示例

一个填写完整的 .openspec.yaml：

```yaml
schema: spec-driven
created: 2026-08-14
goal: Add magic-link login to the API
affected_areas:
  - auth
  - api
```

<a id="p-configuration-change-metadata--validation"></a>

### 校验

每当命令写入或读取该文件时都会对其进行校验。写入未通过校验会抛出异常且不写入任何内容。读取现有文件时，若遇到无效 YAML、违反契约的字段或不可用的 schema 名称，则会失败。文件缺失不是错误，此时变更被视为没有元数据。

与 [config.yaml](#p-configuration-config-yaml) 不同，错误的值绝不会被丢弃并给出警告。元数据错误会停止命令。

- **未知顶层键**：OpenSpec 忽略它们。`status`、`instructions`、`validate` 和 `archive` 会报告它们没有作用。JSON 输出在结构化结果中携带该警告。[扩展键](#p-configuration-change-metadata--extension-keys)不属于未知键，从不会被报告。
- **严格校验**：`openspec validate --strict` 将未知键警告视为失败。仅多出扩展键的变更可通过。

---

<a id="p-configuration-config-json"></a>

## CLI 设置（config.json）

> config.json 的每个字段：openspec CLI 在你机器上的行为方式。

<a id="p-configuration-config-json--location"></a>

### 位置

CLI 将其机器级设置保存在 macOS 和 Linux 上的 `~/.config/openspec/config.json`，以及 Windows 上的 `%APPDATA%\openspec\config.json`。若设置了 `$XDG_CONFIG_HOME`，它在所有平台上都优先。`openspec config` 命令读取并编辑它。

<a id="p-configuration-config-json--fields"></a>

### 字段

| 键 | 类型 | 必填 | 作用 |
| --- | --- | --- | --- |
| `profile` | string：`core` 或 `custom` | 否 | 选择 `openspec init` 安装的工作流集合 |
| `delivery` | string：`both`、`skills` 或 `commands` | 否 | 在 2.0 中退役：会被读取，但不再改变任何行为 |
| `workflows` | string 列表 | 否 | `custom` 配置会安装的工作流列表 |
| `featureFlags` | map：标志 → boolean | 否 | 布尔特性开关 |
| `defaultStore` | string | 否 | 用于根解析的机器级后备 store |
| `skillsScope` | string：`global` 或 `project` | 否 | 在没有技能的 `openspec init` 项目中，把技能放在何处 |
| `openers` | map：工具 id → 设置 | 否 | 工作集可在其中打开的工具，以及每个工具的启动方式 |
| `telemetry` | map | 否 | 遥测退出设置、匿名 id 和通知已读状态 |

<a id="p-configuration-config-json--profile"></a>

#### profile

`openspec init` 安装哪套工作流。默认为 `core`：propose、explore、apply、update、sync 和 archive。设置为 `custom` 则改为只安装 `workflows` 列表。

<a id="p-configuration-config-json--delivery"></a>

#### delivery

在 OpenSpec 2.0 中退役，2.0 只安装技能。该值仍会被接受并读取，使旧配置保持有效，但它不再改变 `init` 和 `update` 安装的内容。默认为 `skills`。在 1.x 中它用于在技能、斜杠命令或两者之间选择（[升级到 2.0](#p-upgrade-to-2)）。

<a id="p-configuration-config-json--workflows"></a>

#### workflows

`custom` 配置安装的工作流；当配置为 `core` 时被忽略。有效 id：`propose`、`explore`、`new`、`continue`、`apply`、`update`、`ff`、`sync`、`archive`、`bulk-archive`、`verify`、`onboard`。

<a id="p-configuration-config-json--featureflags"></a>

#### featureFlags

以标志名为键的布尔开关，通过 `openspec config set featureFlags.<flag> true` 设置。当前 CLI 不读取任何标志。

<a id="p-configuration-config-json--defaultstore"></a>

#### defaultStore

用于根解析的机器级后备 store id，仅在没有 `--store` 标志、本地 `openspec/` 或项目 `store:` 指针可解析时才被查询。完整的解析顺序见[根解析](#p-stores--where-artifacts-get-created-when-using-stores)。

<a id="p-configuration-config-json--skillsscope"></a>

#### skillsScope

设置 `openspec config set skillsScope project` 可使此机器上新建的仓库将技能保存在项目内。默认值为 `global`。已有技能的项目会保留它们。要切换某个仓库，请参见[设置](#p-setup--install-the-skills-once-for-every-project)。

<a id="p-configuration-config-json--openers"></a>

#### openers

工作集可在其中打开的工具，以工具 id 为键。在终端中使用 `openspec config edit` 编辑全局 `config.json` 里的 `openers`。

| 字段 | 契约 |
| --- | --- |
| `style` | `workspace-file` 或 `attach-dirs`。新工具必填；内置工具可选。 |
| `label` | 在工具选择器中显示的非空字符串。新工具默认使用其 id。 |
| `command` | 非空的可执行文件名或路径。新工具默认使用其 id。将参数放在 `args` 中，而不是此字符串中。 |
| `args` | 在 workspace 文件或附加标志之前传入的字符串数组。新工具默认为 `[]`。 |
| `attach_flag` | 对于 `attach-dirs`，与每个成员路径配对的非空字符串。新工具默认为 `--add-dir`。对 `workspace-file` 忽略。 |

**内置覆盖：** `code`、`cursor`、`claude` 和 `codex` 会保留你省略的任何字段。设置 `args` 会替换整个参数列表；`[]` 会将其清空。

**启动样式：** `workspace-file` 将生成的 `.code-workspace` 路径传给可执行文件。`attach-dirs` 为每个成员（包括主成员）传入一个标志/路径对。

**可用性：** `attach-dirs` 打开器（包括 Claude Code 和 Codex）默认被禁用。你无法通过 `--tool` 选择或保存它们，且 OpenSpec 拒绝打开已指定此类工具的工作集。配置覆盖不会启用 `attach-dirs` 启动样式。

**校验：** 未知字段、无效类型，以及没有 `style` 的新工具，会在工作集命令读取 openers 表时失败。

此示例添加 VS Code Insiders，并在内置 VS Code 打开器启动时传入 `--new-window`：

```json
{
  "openers": {
    "code-insiders": {
      "style": "workspace-file",
      "label": "VS Code Insiders"
    },
    "code": {
      "args": ["--new-window"]
    }
  }
}
```

相应的 `code-insiders` 或 `code` 可执行文件必须已安装并在 `PATH` 上可用。

<a id="p-configuration-config-json--telemetry"></a>

#### telemetry

CLI 存储你的匿名 id 以及是否已显示首次运行通知。将 `telemetry.enabled` 设为 `false` 可禁用遥测。你也可以在环境中使用 `OPENSPEC_TELEMETRY=0` 或 `DO_NOT_TRACK=1` 退出。

<a id="p-configuration-config-json--example"></a>

### 示例

一个填写完整的 config.json：

```json
{
  "profile": "core",
  "featureFlags": {},
  "telemetry": {
    "anonymousId": "5f8a2c1e-4b6d-4f9a-9c3d-7e1b2a8d4c6f",
    "noticeSeen": true
  }
}
```

---

<a id="p-supported-tools"></a>

## 受支持的工具

> OpenSpec 支持哪些 AI 编码工具，以及如何调用每个工具的技能。

矩阵中的每个工具都运行相同的 OpenSpec 工作流，以技能形式安装。较早
版本还会写入命令文件。[升级到 2.0](#p-upgrade-to-2) 介绍了它们会
怎样。

<a id="p-supported-tools--where-skills-go"></a>

### 技能存放位置

新项目默认使用机器范围的技能。使用 `--scope project` 时，安装器写入 `.agents/skills/`，并为需要自己文件夹的工具提供每个技能的链接或副本。

一个为 Claude Code、Cursor 和 Codex 设置的项目：

```
my-project/
├── .agents/skills/
│   ├── .openspec-target           the tools set up here, one per line
│   └── openspec-propose/SKILL.md  the one copy every tool reads
└── .claude/
    └── skills/openspec-propose    link to ../../.agents/skills/openspec-propose
```

Cursor 和 Codex 会自行读取 `.agents/skills/`，因此无需其他操作。

项目安装不会改动 `skills-lock.json`。

`.openspec-target` 让 `openspec update` 知道设置了哪些工具以及哪些归 OpenSpec 所有。每一行是以下之一：

| 行 | 含义 |
|---|---|
| `<tool>` | 在此项目中设置的工具，例如 `cursor`。 |
| `<tool> own-files` | OpenSpec 为工具在其自有文件夹中提供了链接，例如 `claude own-files`。删除该文件夹后，`update` 会移除该工具。 |

Vercel 的 `skills` 包将技能放在每个 agent 读取的文件夹中。Windows 上的项目安装使用副本。运行 `openspec init --help` 获取完整列表，包括 AiderDesk（`aider-desk`）等工具。现有 OpenSpec ID 仍然有效：Claude Code 使用 `claude`，Devin Desktop 使用 `windsurf`。

使用全局范围时，工具共享 `~/.agents/skills/` 或从其各自的全局 skills 文件夹读取。Eve 和 PromptScript 需要项目范围。

对于安装器列表之外的工具，使用 `--tools agents` 或该工具现有的 OpenSpec ID。Veai 在任一范围内都读取通用文件夹。GigaCode 文档说明的是项目文件夹。对于 EasyCode，请保留可用的逐技能链接，或[将技能链接](#p-supported-tools--link-another-tool)到其自有文件夹。

<a id="p-supported-tools--support-matrix"></a>

### 支持矩阵

调用方式以 apply 工作流为例展示。每个工作流遵循相同形式。
将 id 传给 `openspec init --tools <id>` 可跳过选择器（[CLI](#p-cli)）。

| 工具 | `--tools` id | 技能 | 技能调用 |
|---|---|---|---|
| Amp | `amp` | `.agents/skills/` | `/openspec-apply-change` |
| Antigravity | `antigravity` | `.agents/skills/` | `/openspec-apply-change` |
| AtomCode | `atomcode` | `.agents/skills/` | `/openspec-apply-change` |
| Auggie (Augment CLI) | `auggie` | `.agents/skills/` (also in `.augment/skills/`) | `/openspec-apply-change` |
| IBM Bob | `bob` | `.agents/skills/` (also in `.bob/skills/`) | `/openspec-apply-change` |
| Claude Code | `claude` | `.agents/skills/` (also in `.claude/skills/`) | `/openspec-apply-change` |
| Cline | `cline` | `.agents/skills/` | `/openspec-apply-change` |
| CodeArts | `codeartsagent` | `.agents/skills/` (also in `.codeartsdoer/skills/`) | `/openspec-apply-change` |
| CodeBuddy Code (CLI) | `codebuddy` | `.agents/skills/` (also in `.codebuddy/skills/`) | `/openspec-apply-change` |
| Code Studio | `codestudio` | `.agents/skills/` (also in `.codestudio/skills/`) | `/openspec-apply-change` |
| Codex | `codex` | `.agents/skills/` | `$openspec-apply-change` |
| Continue | `continue` | `.agents/skills/` (also in `.continue/skills/`) | `/openspec-apply-change` |
| CoStrict | `costrict` | `.agents/skills/` | `/openspec-apply-change` |
| Crush | `crush` | `.agents/skills/` (also in `.crush/skills/`) | `/openspec-apply-change` |
| Cursor | `cursor` | `.agents/skills/` | `/openspec-apply-change` |
| DeepSeek Harness | `dsh` | `.agents/skills/` | `/openspec-apply-change` |
| Devin Desktop (formerly Windsurf) | `devin` | `.agents/skills/` (also in `.devin/skills/`) | `/openspec-apply-change` |
| EasyCode | `easycode` | `.agents/skills/` | `/openspec-apply-change` |
| Factory Droid | `factory` | `.agents/skills/` | `/openspec-apply-change` |
| ForgeCode | `forgecode` | `.agents/skills/` (also in `.forge/skills/`) | `/openspec-apply-change` |
| Gemini CLI | `gemini` | `.agents/skills/` | `/openspec-apply-change` |
| GigaCode | `gigacode` | `.agents/skills/` | `/openspec-apply-change` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `/openspec-apply-change` |
| Grok Build | `grok` | `.agents/skills/` (also in `.grok/skills/`) | `/openspec-apply-change` |
| GSD | `gsd` | `.agents/skills/` | ask for `openspec-apply-change` |
| Hermes Agent | `hermes` | `.agents/skills/` (also in `.hermes/skills/`) | `/openspec-apply-change` |
| iFlow | `iflow` | `.agents/skills/` (also in `.iflow/skills/`) | `/openspec-apply-change` |
| Junie | `junie` | `.agents/skills/` (also in `.junie/skills/`) | `/openspec-apply-change` |
| Kilo Code | `kilocode` | `.agents/skills/` | `/openspec-apply-change` |
| Kimi Code | `kimi` | `.agents/skills/` | `/skill:openspec-apply-change` |
| Kiro | `kiro` | `.agents/skills/` (also in `.kiro/skills/`) | `/openspec-apply-change` |
| Lingma | `lingma` | `.agents/skills/` (also in `.lingma/skills/`) | `/openspec-apply-change` |
| MiniMax Code | `minimax-code` | `.agents/skills/` (also in `.minimax/skills/`) | `/openspec-apply-change` |
| Mistral Vibe | `vibe` | `.agents/skills/` (also in `.vibe/skills/`) | `/openspec-apply-change` |
| Oh My Pi | `oh-my-pi` | `.agents/skills/` | `/openspec-apply-change` |
| OpenCode | `opencode` | `.agents/skills/` | `/openspec-apply-change` |
| Pi | `pi` | `.agents/skills/` | `/openspec-apply-change` |
| Qoder | `qoder` | `.agents/skills/` (also in `.qoder/skills/`) | `/openspec-apply-change` |
| Qwen Code | `qwen` | `.agents/skills/` (also in `.qwen/skills/`) | `/openspec-apply-change` |
| Rovo Dev CLI | `rovodev` | `.agents/skills/` (also in `.rovodev/skills/`) | ask for `openspec-apply-change` |
| Trae | `trae` | `.agents/skills/` (also in `.trae/skills/`) | `/openspec-apply-change` |
| [Veai](https://veai.ru/docs/veai/download) | `veai` | `.agents/skills/` | `/openspec-apply-change` |
| Warp | `warp` | `.agents/skills/` | `/openspec-apply-change` |
| ZCode | `zcode` | `.agents/skills/` (also in `.zcode/skills/`) | `/openspec-apply-change` |
| Zoo Code | `roocode` | `.agents/skills/` (also in `.roo/skills/`) | `/openspec-apply-change` |
| Other / Universal | `agents` | `.agents/skills/` | `/openspec-apply-change` |

- **技能调用**：工具是否将技能注册为可键入的条目，是工具自身的行为。
  该列显示 OpenSpec 在生成文件中以及 init 打印的提示中所使用的拼写。
  若键入后无反应，请查阅你的工具文档。

<a id="p-supported-tools--link-another-tool"></a>

### 链接另一个工具

读取 `.agents/skills/` 的工具无需任何操作：在 init 时选择 `agents`（[其他 / 通用](#p-supported-tools--other--universal-shared-agents-skills)）。只读取自己文件夹的工具，可以通过一个链接指向共享副本。在你的终端中，从项目根目录执行：

```bash
mkdir -p .mytool
ln -s ../.agents/skills .mytool/skills
```

在 Windows 上，于命令提示符中：

```
mkdir .mytool
mklink /J .mytool\skills .agents\skills
```

使用全局技能时，请改在用户主目录中创建链接：`ln -s ~/.agents/skills ~/.mytool/skills`。

将 `.mytool` 替换为你的工具的文件夹。若该工具已有自己的 `skills/` 文件夹，则改为逐个链接技能：`ln -s ../../.agents/skills/openspec-propose .mytool/skills/openspec-propose`。

**提交链接**：Git 将链接作为链接存储。使用 Windows 的队友应运行 `git config --global core.symlinks true`（或用 `git clone -c core.symlinks=true <url>` 克隆）并启用开发者模式，以便能够创建链接。否则每个链接会被检出为一个很小的文本文件，`openspec update` 会将其替换为技能的普通副本。用 `mklink /J` 创建的目录联接不会作为链接提交；需在每台机器上重新创建。

<a id="p-supported-tools--per-tool-notes"></a>

### 各工具说明

未在此列出的工具，其行为与该工具所在行所述完全一致。

<a id="p-supported-tools--amazon-q-developer-retired"></a>

#### Amazon Q Developer（已退役）

OpenSpec 2.0 不再支持 Amazon Q Developer：它无法加载技能，且 AWS 正
在将其退役以转向 Kiro。`openspec init --tools amazon-q` 会以该消息
停止。在为它设置的项目中，`openspec update` 会移除 OpenSpec 写入
`.amazonq/` 的提示和技能，并保留并列出你编辑过的内容。请改用 Kiro：
`openspec init --tools kiro`。

<a id="p-supported-tools--antigravity"></a>

#### Antigravity

- **当前文件夹**：Antigravity v1.20.5 及更高版本从 `.agents/` 读取工作区技能和
  工作流。
- **旧版文件夹**：在 OpenSpec 写入替代表后，会从 `.agent/` 移除等价的
  已生成文件。自定义文件和已更改的生成文件会留在
  `.agent/` 中供你审阅。
- **共享技能**：Antigravity 与其他所有工具读取相同的 `.agents/skills/` 副本。
  OpenSpec 在 2.0 之前写入 `.agents/workflows/` 的工作流会在更新时
  移除。
- **全局技能**：对于[机器范围安装](#p-setup--install-the-skills-once-for-every-project)，
  `skills` 包将 Antigravity 的技能保存在 `~/.gemini/config/skills/`，
  作为指向共享副本的链接或副本。`openspec update` 会使它们保持最新。

<a id="p-supported-tools--cline"></a>

#### Cline

技能是 `.agents/skills/` 中的共享副本。OpenSpec 在 2.0 之前写入
`.clinerules/workflows/` 的工作流会在更新时移除；你在那里的自有规则会
保持不变。

<a id="p-supported-tools--codex"></a>

#### Codex

- **CLI 与 IDE 扩展**：将 `$openspec-propose` 与你的想法一起提及，或运行
  `/skills` 选择技能。Codex 不识别 `/openspec-propose`
  （[上游 issue](https://github.com/openai/codex/issues/11817)）。
- **桌面应用**：在侧边栏中打开 Skills 并选择 `openspec-propose`。
  [OpenAI 的技能文档](https://learn.chatgpt.com/docs/build-skills)
  介绍了这两种界面。
- **共享文件夹**：Codex 与其他所有工具读取相同的 `.agents/skills/` 副本。
  技能之间以技能名称（`openspec-apply-change`）相互引用，Codex
  通过 `$openspec-apply-change` 调用它。
- **旧版路径**：旧版本安装到 `.codex/skills/` 下的技能会在
  下一次 `openspec update` 时迁移。

<a id="p-supported-tools--deepseek-harness"></a>

#### DeepSeek Harness

- **项目根**：DSH 使用最近的 `.git` 祖先目录，或在 Git 之外使用当前目录。
  在那里运行 `openspec init --tools dsh`。对于嵌套的 OpenSpec 项目，
  将其 `.agents/skills/` 目录的绝对路径添加到 DSH 的 `customSkillDirs`。
  若名称重叠，Git 根目录的技能仍然优先
  （[上游发现规则](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/skill/skill-filesystem)）。
- **旧副本**：2.0 之前遗留的 `.dsh/skills/` 副本会优先于
  `.agents/skills/`。`openspec update` 会移除未改动过的副本，并报告你
  更改过的副本。

<a id="p-supported-tools--devin-desktop-formerly-windsurf"></a>

#### Devin Desktop（原 Windsurf）

- **两个 agent**：Devin Desktop 和 Devin Local 都运行共享技能。
  OpenSpec 在 2.0 之前写入 `.devin/workflows/` 的工作流会在更新时移除。
- **更名**：`--tools windsurf` 仍解析为 `devin`。在旧版 `.windsurf/` 文件夹中
  存有 OpenSpec 文件的项目，会在下一次
  `openspec update` 时被提供迁移选项。

<a id="p-supported-tools--github-copilot"></a>

#### GitHub Copilot

- **技能**：Copilot 加载 `.agents/skills/openspec-*/SKILL.md`。以
  `/openspec-<skill>` 调用技能。在 CLI 中，若某技能消失但其文件仍存在，
  请运行 `/skills reload`，然后运行 `/skills info openspec-propose` 以确认发现结果。在
  IDE 中，请重启它。
- **旧提示文件**：OpenSpec 在 2.0 之前写入的 `.github/prompts/opsx-*.prompt.md`
  文件会在更新时移除。

<a id="p-supported-tools--gsd"></a>

#### GSD

- **项目技能**：GSD 从
  [`.agents/skills/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/skills.md) 读取 OpenSpec 工作流。
- **调用**：要求 GSD 使用 `openspec-<workflow>` 技能。GSD 也可以通过其技能发现设置
  选择匹配的技能。
- **无 subagent 文件**：[`.gsd/agents/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/subagents.md)
  包含 GSD 的 subagent 定义。OpenSpec 不会将工作流技能写入那里。

<a id="p-supported-tools--hermes-agent"></a>

#### Hermes Agent

OpenSpec 将每个技能链接到项目的 `.hermes/skills/` 文件夹中。Hermes
v2026.6.5 及更高版本会在你信任该仓库后加载该文件夹：在项目内运行
`hermes skills trust`。在此之前，Hermes 会显示通知，说明它
发现了项目技能但未加载它们。在较旧版本上，请改为将项目的
`.hermes/skills/` 文件夹添加到 `~/.hermes/config.yaml` 中的 `skills.external_dirs`。
init 会在安装后打印此提醒。

<a id="p-supported-tools--minimax-code"></a>

#### MiniMax Code

项目安装使用 `.minimax/skills/`。全局安装使用 `~/.minimax/skills/`。

<a id="p-supported-tools--warp"></a>

#### Warp

- **OpenSpec 声明的内容**：`.warp/` 中没有任何内容。不会创建或编辑
  Warp 设置和 `WARP.md`。

<a id="p-supported-tools--other--universal-shared-agents-skills"></a>

#### 其他 / 通用（共享 `.agents` 技能）

- **适用条件**：任何读取共享 `.agents/skills/` 文件夹的工具，
  包括矩阵中没有对应行的工具。当你的
  助手未被列出时，应选择此项。init 选择器的搜索框可通过 `universal`、
  `other`、`generic`、`custom`、`proprietary`、`unlisted`、`unsupported`、
  `vendor-neutral` 或 `agents.md` 找到它。
- **与其他工具并用**：每个工具都读取同一棵技能树。`.openspec-target`
  列出项目中设置的工具。要移除某个工具，请删除其文件夹（或者，对于没有
  自有文件夹的工具，删除其在 `.openspec-target` 中的行）。
- **自定义技能**：选择与 OpenSpec 内置技能不同的名称。更新会用当前运行 CLI 版本的指令替换内置技能，并保留单独命名的技能不动。
- **`AGENTS.md`**：不会创建或编辑。目标是 `.agents/` 文件夹，而不是
  该文件。

---

<a id="p-glossary"></a>

## 术语表

> 每个 OpenSpec 术语，每项一行。

OpenSpec 复用了一些在 git、CI 和 agent 工具中含义不同的词。每行给出 OpenSpec 中的含义。最后一列在可用之处链接到更多细节。

| 术语 | 定义 | 更多 |
|---|---|---|
| **Apply** | 实现变更提案中的任务。技能：`openspec-apply-change`。 | [应用变更](#p-skills--openspec-apply-change) |
| **Archive** | 完成变更提案：将其增量合并到主 specs 并将其文件夹移到 `openspec/changes/archive/`。 | [快速开始](#p-quickstart) |
| **Artifact** | 变更提案内的规划文档：`proposal.md`、增量 specs、`design.md`、`tasks.md`。不是构建产物。 | [工件](#p-schemas-spec-driven--artifacts) |
| **Capability** | 系统的一个行为领域。每个能力在 `openspec/specs/<capability>/spec.md` 有一个 spec。 | [能力](#p-schemas-spec-driven--proposalmd) |
| **Change proposal** | 一个工作单元：`openspec/changes/<name>/` 下存放其规划工件的文件夹。常简写为 "change"。不是 git commit。 | [提案](#p-quickstart--step-2-propose) |
| **Command** | 在 OpenSpec 1.x 中，工作流的可键入入口（`/opsx:propose`、`/opsx-propose`）。OpenSpec 2.0 只安装技能。 | [受支持的工具](#p-supported-tools) |
| **Continue** | 为现有变更提案创建下一个规划工件。技能：`openspec-continue-change`。 | [技能](#p-skills) |
| **Delivery** | 在 1.x 中，工作流的安装方式：作为技能、命令或两者。在 2.0 中退役。 | [升级到 2.0](#p-upgrade-to-2) |
| **Delta spec** | 变更提案内的 spec，仅在 `ADDED`、`MODIFIED`、`REMOVED` 和 `RENAMED` 标题下列出变化内容。 | [增量 specs](#p-schemas-spec-driven--delta-specs-specmd) |
| **Explore** | 在提案前与 agent 一起深入思考一个想法。不写代码。技能：`openspec-explore`。 | [探索想法](#p-skills--openspec-explore) |
| **Fast-forward** | 一次创建包含所有规划工件的变更提案，可立即实现。技能：`openspec-ff-change`。不是 git fast-forward。 | [技能](#p-skills) |
| **Legacy workflow** | OPSX 之前的 `/openspec:*` 命令。 |  |
| **Loop** | 变更提案所经历的循环：探索、提案、审阅、应用、归档。 | [快速开始](#p-quickstart) |
| **Main specs** | `openspec/specs/` 树：系统当前已商定的行为。归档会将增量合并进它。尚无 spec 的能力会从其 `ADDED` 需求获得一个。 | [归档](#p-quickstart--step-5-archive) |
| **OpenSpec root** | 命令解析并操作的 `openspec/` 树：你仓库的，或某个 store 的。 | [Store](#p-stores--where-artifacts-get-created-when-using-stores) |
| **OPSX** | 当前的 OpenSpec 工作流系统。其 1.x 命令使用 `/opsx:` 前缀。 |  |
| **Preset** | 项目链接的共享 OpenSpec 设置：一个 schema，加上任意上下文、规则、指导和生命周期动作。 | [预设](#p-presets) |
| **Preset collection** | 存放预设及其所用 schema 的 git 仓库或文件夹。 | [预设](#p-presets) |
| **Profile** | init 安装哪些工作流：`core` 或 `custom`。 | [配置](#p-profiles) |
| **Propose** | 一步创建变更提案并生成其所有规划工件。技能：`openspec-propose`。 | [快速开始](#p-quickstart) |
| **Registry** | 机器级的已注册 store 列表，位于 `registry.yaml`。不是包注册表。 | [CLI](#p-cli--openspec-store) |
| **Requirement** | 系统必须具备的一个行为，使用 SHALL 书写：spec 中的 `### Requirement:`。 | [增量 specs](#p-schemas-spec-driven--delta-specs-specmd) |
| **Scenario** | 需求下的可测试示例，采用 WHEN/THEN 形式。 | [增量 specs](#p-schemas-spec-driven--delta-specs-specmd) |
| **Schema** | 变更提案生成哪些工件以及按何顺序生成的定义。不是 JSON Schema。 | [Schema](#p-schemas-index) |
| **Skill** | 工作流的指令，安装到你的 AI 工具读取的位置（`.agents/skills/`、...）。 | [技能](#p-skills) |
| **Spec** | 描述某个能力当前行为的文件，位于 `openspec/specs/<capability>/spec.md`。 | [归档](#p-quickstart--step-5-archive) |
| **spec-driven** | 默认 schema：提案，然后增量 specs，然后设计，然后任务。 | [spec-driven](#p-schemas-spec-driven) |
| **Store** | 在你机器上注册的独立 OpenSpec 仓库，用于跨仓库规划。不是数据存储。 | [Store（beta）](#p-stores) |
| **Sync** | 将已实现的增量合并到主 specs 而不归档。技能：`openspec-sync-specs`。 | [技能](#p-skills) |
| **Template** | schema 为每个工件提供的起始内容。 | [Schema](#p-customize-schemas) |
| **Update** | 作为技能（`openspec-update-change`）：修订变更提案的规划工件。作为 CLI 命令（`openspec update`）：刷新 OpenSpec 已安装的文件。 | [更新变更](#p-skills--openspec-update-change)、[CLI](#p-cli) |
| **Verify** | 在归档前检查实现是否与变更提案的工件一致。技能：`openspec-verify-change`。 | [技能](#p-skills) |
| **Workflow** | 一个具名的 OpenSpec 动作（propose、apply、archive、...），作为技能安装到你的 AI 工具中。 | [设置你的项目](#p-setup) |
| **Workset** | 一个私有的本地文件夹组，在同一工具中一起打开。不是 store，且不共享任何内容。 | [工作集（beta）](#p-worksets) |

---
<a id="p-upgrade-2-1"></a>

## 升级到 2.1

> OpenSpec 2.1 支持面向编码代理的全局技能。有哪些变化，以及如何应对。

**简而言之：** OpenSpec 现在可以全局安装其技能，因此你机器上的每个项目都会使用相同的技能。要升级，请更新 CLI，并在每个仓库中运行 `openspec update`。它会提出一个问题，在你回答之前不会有任何变化。

<a id="p-upgrade-2-1--whats-changing"></a>

### 正在发生的变化

随着越来越多的团队采用 Vercel 的 `skills` 安装器，它正成为一种在各种编码工具中安装技能的常见方式。OpenSpec 也在采用它，这样我们就能花更少的时间维护安装器代码，而把更多时间用于改进技能本身。

迁移到 Vercel 的安装器后，OpenSpec 原生支持**全局技能安装**。你的编码代理可以在不同项目之间使用相同的 OpenSpec 技能。

<a id="p-upgrade-2-1--what-youll-see"></a>

### 你会看到什么

下次你在一个拥有自己 OpenSpec 技能的仓库中运行 `openspec update` 时，你会看到以下选择：

```text
Where should OpenSpec keep this project’s skills?

❯ Keep in this project   Keep the skills in this repo.
  Switch to global       Install the skills globally, for every project on this machine.
```

在你做出选择之前不会有任何变化。在 CI 中或通过代理运行不会有提问：update 会在技能当前所在的位置刷新它们。

<a id="p-upgrade-2-1--keep-in-this-project"></a>

### 保留在此项目中

按回车。技能会保留在你的仓库中。

1. 提交 `openspec/config.yaml`。它记录你的选择，这样就不会再询问你的队友。

如果 GitHub 托管的 Copilot 代理从仓库中读取技能，请选择此项。你之后可以用 `openspec init --scope global` 切换。

<a id="p-upgrade-2-1--switch-to-global"></a>

### 切换到全局

我们建议大多数团队选择此项。技能会全局安装在你的机器上，仓库中的副本会被删除。

1. 提交被删除的文件。
2. 每位队友拉取代码，运行 `openspec update`，并在它提议在其机器上设置技能时回答 **Yes**。

在脚本中，用 `openspec init --tools <ids>` 代替第 2 步。在切换仓库之前，先升级所有人的 CLI：较早的版本只认识项目技能。

<a id="p-upgrade-2-1--if-a-script-sets-up-your-repos"></a>

### 如果你的仓库由脚本设置

在 2.0 中，在新仓库里运行 `openspec init --tools claude` 会把技能写入该仓库。现在它会把技能全局安装。要把技能保留在你的项目仓库中，请加上 `--scope project`：

```bash
openspec init --scope project --tools claude
```

<a id="p-upgrade-2-1--before-you-update"></a>

### 更新之前

- **编辑过内置技能？** update 会替换内置技能文件夹。请先保存你的编辑，以及你在其中添加的任何文件。`openspec update --dry-run` 会显示将会发生的变化。
- **已经运行过 `npx skills add`？** 保留该安装并运行 `openspec update`。

从 1.x 升级而来？[升级到 2.0](#p-upgrade-to-2) 涵盖了其余内容。

---

<a id="p-upgrade-to-2"></a>

## 升级到 2.0

> OpenSpec 2.0 有哪些变化，以及如何迁移项目。

已经在 2.0？[升级到 2.1](#p-upgrade-2-1) 是你需要的简短页面。

若要从 1.x 升级，请更新 CLI，然后在每个项目中运行 `openspec update`。OpenSpec 会刷新其内置技能并移除旧的生成命令。它会保留你编辑过的命令文件。

> [!WARNING]
> `update` 会整体替换 `.agents/skills/` 中的每个内置技能文件夹，且不保留副本。你在其中所做的编辑以及你添加到其中的任何文件都会被无声删除。请先保存它们：[你自定义的技能](#p-upgrade-to-2--skills-you-customized)。`openspec update --dry-run` 会显示将会发生的变化。

<a id="p-upgrade-to-2--what-changes"></a>

### 变化内容

| | 1.x | 2.0 |
|---|---|---|
| 技能的存放位置 | 每个工具自己的文件夹中各有一份副本 | 在 `.agents/skills/` 中放一份副本，并为需要它的工具提供链接 |
| 命令文件（`/opsx:propose`） | 安装在技能旁边 | 已移除。请使用技能，它们做同样的工作 |
| `delivery` 设置 | 技能、命令或两者 | 已弃用：一切都是技能 |
| Amazon Q Developer | 提示文件和技能 | 已弃用：它无法加载技能。`update` 会移除其 OpenSpec 文件；请使用 Kiro |

[受支持的工具](#p-supported-tools--where-skills-go)展示了新布局以及哪些工具会获得链接。

<a id="p-upgrade-to-2--upgrade-a-project"></a>

### 升级项目

请先提交你的工作，以便可以回退到该状态。该提交也是你在 `.agents/skills/` 的技能中所做任何编辑的唯一副本。`git stash` 无法保存升级本身，因为 git 无法暂存一个变成了链接的文件夹。

**1. 更新 CLI**，按你安装它的方式（[更新](#p-installation--updating)）。

**2. 在每个项目中运行 update。** 在你的终端中：

```bash
openspec update
```

在终端中，它会询问把技能存放在哪里。[升级到 2.1](#p-upgrade-2-1) 涵盖两种回答。

**3. 提交结果。**

再次运行 `update` 不会产生任何变化。

<a id="p-upgrade-to-2--what-update-does"></a>

### update 会做什么

- **项目技能**：安装器会写入 `.agents/skills/`，并将每个技能放到所选工具可以读取的位置。在 Windows 上它使用副本。
- **旧的技能副本**：较早版本写入每个工具文件夹的副本会被移除。
- **命令文件**：较早版本生成的命令文件会被移除。
- **你编辑过的旧命令**：update 会保留它们并列出来供审查。
- **OpenSpec 安装的技能**：就地刷新，与每次 1.x 更新一样。对其中一个所做的编辑会被替换。
- **链接**：绝不会跟随到项目之外。
- **全局技能**：仅当项目使用全局技能时才会更新。
- **项目之外的其他变化**：`update` 可能会更改你的全局配置和已知项目列表。只有在使用 `--force` 或经过你确认时，它才会移除 `~/.codex/prompts/` 中的旧 OpenSpec 提示。

<a id="p-upgrade-to-2--old-commands-and-their-skills"></a>

### 旧命令及其技能

每个 1.x 命令都有一个具有相同指令的技能：

| 1.x 命令 | 2.0 技能 |
|---|---|
| `/opsx:propose` | `openspec-propose` |
| `/opsx:explore` | `openspec-explore` |
| `/opsx:apply` | `openspec-apply-change` |
| `/opsx:update` | `openspec-update-change` |
| `/opsx:sync` | `openspec-sync-specs` |
| `/opsx:archive` | `openspec-archive-change` |
| `/opsx:new` | `openspec-new-change` |
| `/opsx:continue` | `openspec-continue-change` |
| `/opsx:ff` | `openspec-ff-change` |
| `/opsx:verify` | `openspec-verify-change` |
| `/opsx:bulk-archive` | `openspec-bulk-archive-change` |
| `/opsx:onboard` | `openspec-onboard` |

你也可以直接提出需求（“propose a change to add dark mode”）。要按名称调用技能，在 Claude Code 和大多数其他工具中输入 `/openspec-propose`，或在 Codex 中输入 `$openspec-propose`。[受支持的工具](#p-supported-tools--support-matrix)列出了每种工具的写法。

<a id="p-upgrade-to-2--command-files-you-edited"></a>

### 你编辑过的命令文件

`update` 只会移除与 OpenSpec 生成的命令文件匹配的文件。它会保留你改动过的文件并将其列出：

```
Kept 1 command file that does not match what OpenSpec generated (likely edited):
  .claude/commands/opsx/apply.md
Move anything worth keeping into the skill, then delete by hand.
```

你的工具可能仍会将保留的文件显示为一个命令。当你把需要的内容移走后，请将其删除。

在 1.0 之前设置的项目有较旧的文件，例如 `.claude/commands/openspec/`。如果它们与早先版本相比未发生变化，`update` 会直接移除而不询问。否则它会先询问，而非交互式运行会保留它们不动。使用 `--force` 时，无论是否编辑过，它都会直接移除而不询问，所以请先备份。

<a id="p-upgrade-to-2--skills-you-customized"></a>

### 你自定义的技能

在更新前保存对内置技能的编辑，以及你在内置技能文件夹中添加的任何文件。OpenSpec 会用与你 CLI 版本对应的指令替换其中的每个文件夹。

要让自定义内容在更新后保留下来，请将其放在 `update` 不会写入的位置：

- **项目指令**：`openspec/config.yaml` 中的 `context` 和 `rules` 可以在不编辑技能的情况下把你的指令提供给代理（[项目配置](#p-project-config)）。
- **你自己的技能**：一个名称不同于任何内置技能名的技能，例如 `.agents/skills/team-propose/`。`update` 永远不会触碰它。

<a id="p-upgrade-to-2--set-up-windows-for-committed-links"></a>

### 为提交的链接配置 Windows

这些链接会像任何其他文件一样被提交。使用 Windows 的队友需要两项设置才能将它们作为链接检出：

**1. 在 git 中启用链接。** 在你的终端中：

```bash
git config --global core.symlinks true
```

或者使用 `git clone -c core.symlinks=true <url>` 克隆。

**2. 在 Windows 设置中打开开发人员模式**，这样才能创建链接。

如果没有这些设置，每个链接都会作为一个小文本文件被检出。`openspec update` 会用技能的普通副本替换它。

<a id="p-upgrade-to-2--link-a-tool-that-openspec-doesnt"></a>

### 关联 OpenSpec 不支持的工具

大多数工具会直接读取 `.agents/skills/`。如果你的工具只读取自己的文件夹，[关联其他工具](#p-supported-tools--link-another-tool)展示了将其指向共享副本的一条命令。

<a id="p-upgrade-to-2--teams-on-mixed-versions"></a>

### 使用混合版本的团队

在将仓库切换到全局技能之前，先升级团队的 CLI。较早的 CLI 只认识项目技能。如果队友针对相同的已安装技能运行不同版本，每次 update 都会恢复该 CLI 自身版本的指令。

<a id="p-upgrade-to-2--skills-you-already-installed-globally"></a>

### 你已全局安装的技能

**使用 `npx skills add` 安装了官方技能？** 保留该安装并运行 `openspec update`。它会为你的配置文件刷新内置工作流。

**手动设置了全局技能？** 请保存所有编辑，并将自定义技能移到它们自己的名称下。在切换之前，移除你从仓库指向主文件夹的任何链接。使用 `openspec init --scope global --tools <id>` 来设置该工具支持的路径。

<a id="p-upgrade-to-2--stay-on-1x"></a>

### 继续使用 1.x

你不必立即升级。1.x 会保持原样继续工作。按你安装它的固定住它。

在 npm 上，在你的终端中：

```npm
npm install -g @fission-ai/openspec@1
```

```npm
pnpm add -g @fission-ai/openspec@1
```

```npm
yarn global add @fission-ai/openspec@1
```

```npm
bun add -g @fission-ai/openspec@1
```

使用独立安装时，指定版本（[安装选项](#p-installation--install-options)）：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.17.0 sh
```

在 Windows 上（PowerShell）：

```powershell
$env:OPENSPEC_VERSION = 'v1.17.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

当 `openspec update` 提议升级 CLI 时，请拒绝。要停止该提议，请设置 `OPENSPEC_NO_UPDATE_CHECK=1`。

---

<a id="p-community"></a>

## 社区

> 探索由 OpenSpec 社区构建的工作流和工具。

这些 schema 和项目由各自独立维护，并未获得 OpenSpec 的认可。有关设置和支持，请参阅各个仓库。

<a id="p-community--custom-schema-examples"></a>

### 自定义 schema 示例

按照仓库的安装说明尝试一个 schema。要了解如何创建和分享你自己的 schema，请参阅 [Schema](#p-customize-schemas)。

| Schema | 它添加了什么 |
|---|---|
| [intent-driven](https://github.com/intent-driven-dev/openspec-schemas/tree/main/openspec/schemas/intent-driven) | 捕获变更意图，并将架构决策记录为 ADR。 |
| [nanopm](https://github.com/nmrtn/nanopm/tree/main/openspec-schema) | 将产品审计、战略和 PRD 输入到 OpenSpec 的提案、设计和任务中。 |
| [epic-driven](https://github.com/IvanFeric/openspec-epic-driven/tree/main/openspec/schemas/epic-driven) | 将 epic 拆分为子 story，并跟踪它们的进度。 |
| [superpowers-bridge](https://github.com/JiangWay/openspec-schemas/tree/main/superpowers-bridge) | 将 OpenSpec 的规划产物连接到 Superpowers 的执行技能。 |
| [anvil](https://github.com/jikkujoyce/openspec-schemas/tree/main/schemas/anvil) | 加入对抗性审查，并将规格场景映射到测试，同时跟踪测试是否通过。 |
| [egm](https://github.com/lutfi-zain/openspec-schema-egm) | 在实现之前使用多轮对抗性审查。 |
| [e2e-runbooks](https://github.com/Lukk17/openspec-schemas/tree/master/openspec/schemas/e2e-runbooks) | 定义可重复的端到端测试操作手册，并记录每次运行。 |
| [ml-research](https://github.com/idealo/openspec-schemas/tree/main/openspec/schemas/ml-research) | 围绕评估标准和记录的研究发现来组织机器学习实验。 |
| [secure-by-design](https://github.com/imsatinath/openspec-secure-by-design/tree/main/secure-by-design) | 根据每个变更的风险，用威胁建模、安全规划和漏洞检查来扩展默认工作流。 |
| [code-migration](https://github.com/ryukirin/openspec-code-migration/tree/main/skills/migration-setup/schema/code-migration) | 帮助将旧系统迁移到新语言或新栈，同时保留现有行为。 |
| [specwright](https://github.com/sh1ny/specwright/tree/main/schemas/specwright) | 根据变更的复杂度调整设计和审查的深度，并将测试映射到需求。 |
| [ks-gated](https://github.com/MiLoe255/ks-kompass/tree/main/schemas/ks-gated) | 要求每个变更在任务之前按关键性和 AI 委派级别分类，并让代理在实现前请人确认。 |
| [spec-driven-with-beads](https://github.com/mehmood-baryalai/openspec-schemas/tree/main/openspec/schemas/spec-driven-with-beads) | 在 Beads（`bd`）中跟踪任务并按依赖顺序推进，在变更关闭前检查规格场景，并为后续会话保存经验教训。 |

<a id="p-community--community-projects"></a>

### 社区项目

| 项目 | 它添加了什么 |
|---|---|
| [OpenSpec Workbench](https://github.com/VeryComplexAndLongName/OpenSpec-UI) | 用于在对 OpenSpec 变更运行和监督代理的桌面与 Web UI。 |
| [openspec-guard](https://github.com/guillaume-flambard/spec-guard) | 报告哪些 OpenSpec 场景已被 Vitest 或 Jest 测试覆盖的 CLI 和 GitHub Action。 |
| [rightcommit](https://github.com/rightcommit/rightcommit/blob/main/ADD-OPENSPEC.md) | 在自托管工具中配合 Claude Code、Codex 或 Pi 运行 OpenSpec 工作流，可选审查提案。 |
| [opsx-board](https://github.com/uzi0espil/opsx-board) | 用于跟踪变更进度、token 用量、拉取请求和后续步骤的 Claude Code 仪表板。 |
| [SpecTater](https://github.com/morhaf-ko/spectater) | 在浏览器中审查 OpenSpec 产物，并将反馈直接发送给你的编码代理。 |
| [herdr-openspec](https://github.com/optioni/herdr-openspec) | 用于在你的代理旁边浏览 OpenSpec 变更、产物和任务进度的终端仪表板。 |
| [openspec-steward](https://github.com/codecicada/openspec-steward) | 自动化变更工作流，并使用 CI 检测缺失场景和规格漂移的 Claude Code 插件。 |
| [living-architecture](https://github.com/MotleyAI/living-architecture) | 用于使用 OpenSpec 规划变更并对照 LikeC4 架构模型检查代码的 Claude Code 插件和 CLI。 |
| [spec-ctx](https://github.com/sonqh/spec-ctx) | 为需求和场景分配稳定 ID，并为代理提供每个任务相关规格的 CLI。 |
| [harness-sample](https://github.com/ccalabro/harness-sample) | 展示代理如何协作，同时将规格审批交由人类完成的 Python 示例项目。 |

<a id="p-community--add-a-schema-or-project"></a>

### 添加 schema 或项目

用 OpenSpec 做了什么？我们很想看到。

要被列入名单，你的 schema 或项目必须有一个公开仓库、一个开源许可证，以及有文档记录的 OpenSpec 用法。它必须在不依赖专有托管服务的情况下工作；可选的托管服务是可以的。

[提交 issue](https://github.com/Fission-AI/OpenSpec/issues/new/choose)，附上名称、仓库链接、许可证，以及一句描述用户可以用它做什么的话。请保持事实性，避免宣传性声明、推荐链接和跟踪链接。

更新或移除条目也请使用相同的流程。

---

## License

MIT License

Copyright (c) 2025 FISSION AI INC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
