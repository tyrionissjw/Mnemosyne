# OpenSpec 官方文档（中文全集）

> 本文档为 OpenSpec 官方文档的完整中文翻译，收录左侧目录中的全部 25 个页面（含 `Schemas` 与 `Configuration` 两个折叠分组下的 7 个子页面），按侧边栏顺序编排。

- **来源**：[openspec.dev/docs](https://openspec.dev/docs) 及其子页面；正文取自站点提供的 `llms-full.txt`（站点 "Copy Markdown" 全文），并与各页 HTML 核对。
- **授权**：原项目采用 **MIT License**，Copyright (c) 2025 FISSION AI INC。MIT 允许复制、修改与再分发（含翻译），条件为保留版权与许可声明，故本文件照录全文并在此注明来源。
- **翻译约定**：正文与标题译为中文；命令、代码、路径、配置项、JSON/YAML 示例、模板与提示词原文、HTML 注释、命令行输出示例保持原文，以免破坏可执行性。原站 npm / pnpm / yarn / bun 切换标签已全部展开写出（共 4 组）。
- **链接处理**：所有站内文档链接改写为文件内锚点跳转；图片等站点资源改为绝对 URL；外部链接原样保留。
- **抓取时间**：2026-12-28。

---

## 目录

- **开始**
  - [安装](#p-installation)
    - [安装](#h-installation-install)
    - [借助 AI 助手安装](#h-installation-install-with-your-ai-assistant)
    - [包管理器](#h-installation-package-managers)
    - [检查是否安装成功](#h-installation-check-it-worked)
    - [安装选项](#h-installation-install-options)
    - [从 npm 切换到独立安装版](#h-installation-switch-from-npm-to-the-standalone-install)
    - [更新](#h-installation-updating)
    - [卸载](#h-installation-uninstalling)
  - [设置项目](#p-setup)
    - [选择 OpenSpec 放在哪里](#h-setup-pick-where-openspec-lives)
    - [初始化项目](#h-setup-initialize-your-project)
    - [Init 安装了什么](#h-setup-what-init-installs)
  - [快速开始](#p-quickstart)
    - [从空项目开始](#h-quickstart-start-from-an-empty-project)
    - [闭环一览](#h-quickstart-the-loop-at-a-glance)
    - [不知道该问什么？从 `openspec` 开始](#h-quickstart-not-sure-what-to-ask-start-with-openspec)
    - [第 1 步：探索](#h-quickstart-step-1-explore)
    - [第 2 步：提出提案](#h-quickstart-step-2-propose)
    - [第 3 步：评审并修正计划](#h-quickstart-step-3-review-and-correct-the-plan)
    - [第 4 步：实现](#h-quickstart-step-4-apply)
    - [第 5 步：归档](#h-quickstart-step-5-archive)
    - [更进一步](#h-quickstart-going-further)
    - [进阶指南](#h-quickstart-advanced-guides)
- **自定义**
  - [自定义概览](#p-customize)
    - [可以自定义什么](#h-customize-what-you-can-customize)
    - [不确定该用哪个？](#h-customize-not-sure-which-to-use)
  - [Profiles（工作流集合）](#p-profiles)
    - [核心集合](#h-profiles-the-core-set)
    - [扩展集合：可选工作流](#h-profiles-expanding-the-set-optional-workflows)
    - [Delivery（2.0 中已废弃）](#h-profiles-delivery-retired-in-20)
    - [切换 profile](#h-profiles-switching-profiles)
  - [项目配置](#p-project-config)
    - [工作原理](#h-project-config-how-it-works)
    - [字段](#h-project-config-the-fields)
    - [当 config.yaml 不够用时](#h-project-config-when-configyaml-isnt-enough)
  - [生命周期动作](#p-lifecycle-actions)
    - [什么时候用生命周期动作](#h-lifecycle-actions-when-to-use-lifecycle-actions)
    - [工作原理](#h-lifecycle-actions-how-it-works)
    - [配置第一个动作](#h-lifecycle-actions-set-up-your-first-action)
    - [智能体收到什么](#h-lifecycle-actions-what-your-agent-receives)
    - [动作何时运行](#h-lifecycle-actions-when-actions-run)
    - [能做到什么](#h-lifecycle-actions-whats-possible)
    - [写出有效的动作](#h-lifecycle-actions-writing-effective-actions)
    - [需要知道的事](#h-lifecycle-actions-good-to-know)
  - [自定义 Schema](#p-customize-schemas)
    - [Schema 放在哪里](#h-customize-schemas-where-schemas-live)
    - [Schema 里有什么](#h-customize-schemas-whats-in-a-schema)
    - [创建自己的自定义 schema](#h-customize-schemas-creating-your-own-custom-schema)
    - [编辑你的分叉](#h-customize-schemas-editing-your-fork)
    - [分叉是一份快照](#h-customize-schemas-a-fork-is-a-snapshot)
    - [共享 schema](#h-customize-schemas-sharing-schemas)
  - [预设（Presets）](#p-presets)
    - [创建预设](#h-presets-create-a-preset)
    - [链接预设](#h-presets-link-a-preset)
    - [更新预设](#h-presets-update-presets)
    - [在另一台机器上获取预设](#h-presets-get-presets-on-another-machine)
    - [为某个变更选择预设](#h-presets-choose-a-preset-for-a-change)
    - [预设与项目设置的合并](#h-presets-combine-a-preset-with-your-projects-settings)
    - [停止使用预设](#h-presets-stop-using-presets)
- **多仓库（beta）**
  - [Stores（beta）](#p-stores)
    - [什么时候需要](#h-stores-when-you-need-one)
    - [搭建 store](#h-stores-set-up-a-store)
    - [三种配置形态](#h-stores-types-of-setups)
    - [使用 store 时产物创建在哪里](#h-stores-where-artifacts-get-created-when-using-stores)
    - [把仓库的 spec 和变更移进 store](#h-stores-move-a-repos-specs-and-changes-into-the-store)
    - [在 store 中工作](#h-stores-work-in-the-store)
    - [读取另一个 store 的 spec](#h-stores-read-specs-from-another-store)
    - [Beta 限制](#h-stores-beta-limits)
  - [工作集（Worksets，beta）](#p-worksets)
    - [工作原理](#h-worksets-how-it-works)
    - [配置](#h-worksets-set-it-up)
    - [实战：一个变更，两个文件夹](#h-worksets-use-it-one-change-two-folders)
    - [开箱可用的工具](#h-worksets-tools-out-of-the-box)
- **参考**
  - [技能（Skills）](#p-skills)
    - [openspec](#h-skills-openspec)
    - [openspec-explore](#h-skills-openspec-explore)
    - [openspec-propose](#h-skills-openspec-propose)
    - [openspec-apply-change](#h-skills-openspec-apply-change)
    - [openspec-update-change](#h-skills-openspec-update-change)
    - [openspec-sync-specs](#h-skills-openspec-sync-specs)
    - [openspec-archive-change](#h-skills-openspec-archive-change)
    - [openspec-new-change](#h-skills-openspec-new-change)
    - [openspec-continue-change](#h-skills-openspec-continue-change)
    - [openspec-ff-change](#h-skills-openspec-ff-change)
    - [openspec-verify-change](#h-skills-openspec-verify-change)
    - [openspec-bulk-archive-change](#h-skills-openspec-bulk-archive-change)
    - [openspec-onboard](#h-skills-openspec-onboard)
  - [CLI 命令参考](#p-cli)
    - [命令总览](#h-cli-commands)
    - [openspec init](#h-cli-openspec-init)
    - [openspec update](#h-cli-openspec-update)
    - [openspec config](#h-cli-openspec-config)
    - [openspec list](#h-cli-openspec-list)
    - [openspec show](#h-cli-openspec-show)
    - [openspec view](#h-cli-openspec-view)
    - [openspec validate](#h-cli-openspec-validate)
    - [openspec archive](#h-cli-openspec-archive)
    - [openspec new](#h-cli-openspec-new)
    - [openspec status](#h-cli-openspec-status)
    - [openspec instructions](#h-cli-openspec-instructions)
    - [openspec lifecycle](#h-cli-openspec-lifecycle)
    - [openspec templates](#h-cli-openspec-templates)
    - [openspec schemas](#h-cli-openspec-schemas)
    - [openspec schema](#h-cli-openspec-schema)
    - [openspec preset](#h-cli-openspec-preset)
    - [openspec store](#h-cli-openspec-store)
    - [openspec doctor](#h-cli-openspec-doctor)
    - [openspec context](#h-cli-openspec-context)
    - [openspec workset](#h-cli-openspec-workset)
    - [openspec version](#h-cli-openspec-version)
    - [openspec install](#h-cli-openspec-install)
    - [openspec feedback](#h-cli-openspec-feedback)
    - [openspec completion](#h-cli-openspec-completion)
    - [openspec change](#h-cli-openspec-change)
    - [openspec spec](#h-cli-openspec-spec)
- **Schema 参考**
  - [Schema 概览](#p-schemas)
    - [可用的 schema](#h-schemas-available-schemas)
  - [schema.yaml 字段参考](#p-schemas-schema-yaml)
    - [位置](#h-schemas-schema-yaml-location)
    - [顶层字段](#h-schemas-schema-yaml-top-level-fields)
    - [产物字段](#h-schemas-schema-yaml-artifact-fields)
    - [Apply 字段](#h-schemas-schema-yaml-apply-fields)
    - [完整示例](#h-schemas-schema-yaml-complete-example)
    - [校验](#h-schemas-schema-yaml-validation)
  - [spec-driven schema](#p-schemas-spec-driven)
    - [产物](#h-schemas-spec-driven-artifacts)
    - [起草顺序](#h-schemas-spec-driven-drafting-order)
    - [变更文件夹示例](#h-schemas-spec-driven-example-change-folder)
    - [proposal.md](#h-schemas-spec-driven-proposalmd)
    - [Delta specs（spec.md）](#h-schemas-spec-driven-delta-specs-specmd)
    - [design.md](#h-schemas-spec-driven-designmd)
    - [tasks.md](#h-schemas-spec-driven-tasksmd)
    - [Apply](#h-schemas-spec-driven-apply)
    - [schema.yaml](#h-schemas-spec-driven-schemayaml)
- **配置参考**
  - [配置概览](#p-configuration)
  - [项目配置（config.yaml）](#p-configuration-config-yaml)
    - [位置](#h-configuration-config-yaml-location)
    - [字段](#h-configuration-config-yaml-fields)
    - [示例](#h-configuration-config-yaml-example)
    - [旧名称](#h-configuration-config-yaml-legacy-names)
  - [变更元数据（.openspec.yaml）](#p-configuration-change-metadata)
    - [位置](#h-configuration-change-metadata-location)
    - [字段](#h-configuration-change-metadata-fields)
    - [示例](#h-configuration-change-metadata-example)
    - [校验](#h-configuration-change-metadata-validation)
  - [CLI 设置（config.json）](#p-configuration-config-json)
    - [位置](#h-configuration-config-json-location)
    - [字段](#h-configuration-config-json-fields)
    - [示例](#h-configuration-config-json-example)
- **独立页面**
  - [支持的工具](#p-supported-tools)
    - [技能放在哪里](#h-supported-tools-where-skills-go)
    - [支持矩阵](#h-supported-tools-support-matrix)
    - [链接另一个工具](#h-supported-tools-link-another-tool)
    - [各工具说明](#h-supported-tools-per-tool-notes)
  - [术语表](#p-glossary)
- **升级**
  - [升级到 2.1](#p-upgrade-2-1)
    - [变化是什么](#h-upgrade-2-1-whats-changing)
    - [你会看到什么](#h-upgrade-2-1-what-youll-see)
    - [保留在项目中](#h-upgrade-2-1-keep-in-this-project)
    - [切换到全局](#h-upgrade-2-1-switch-to-global)
    - [如果用脚本搭建仓库](#h-upgrade-2-1-if-a-script-sets-up-your-repos)
    - [更新之前](#h-upgrade-2-1-before-you-update)
  - [升级到 2.0](#p-upgrade-to-2)
    - [变化清单](#h-upgrade-to-2-what-changes)
    - [升级一个项目](#h-upgrade-to-2-upgrade-a-project)
    - [Update 做了什么](#h-upgrade-to-2-what-update-does)
    - [旧命令与对应技能](#h-upgrade-to-2-old-commands-and-their-skills)
    - [你编辑过的命令文件](#h-upgrade-to-2-command-files-you-edited)
    - [你定制过的技能](#h-upgrade-to-2-skills-you-customized)
    - [在 Windows 上配置已提交的链接](#h-upgrade-to-2-set-up-windows-for-committed-links)
    - [给 OpenSpec 未覆盖的工具建链接](#h-upgrade-to-2-link-a-tool-that-openspec-doesnt)
    - [版本混杂的团队](#h-upgrade-to-2-teams-on-mixed-versions)
    - [已经全局装好技能的情况](#h-upgrade-to-2-skills-you-already-installed-globally)
    - [继续留在 1.x](#h-upgrade-to-2-stay-on-1x)
- **社区**
  - [社区](#p-community)
    - [自定义 schema 示例](#h-community-custom-schema-examples)
    - [社区项目](#h-community-community-projects)
    - [添加 schema 或项目](#h-community-add-a-schema-or-project)

---

## 开始

<a id="p-installation"></a>

### 安装

<a id="h-installation-install"></a>
#### 安装

在 macOS 或 Linux 的终端中：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

在 Windows 的 PowerShell 中：

```powershell
irm https://openspec.dev/cli/install.ps1 | iex
```

如果安装脚本打印出一行 `export PATH=...`，请执行它。然后[检查是否安装成功](#h-installation-check-it-worked)。

<a id="h-installation-install-with-your-ai-assistant"></a>
#### 借助 AI 助手安装

把下面这段粘贴到你的 AI 对话里：

```text
Fetch https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md and follow it.
```

或者在终端里通过管道交给某个 CLI 智能体（此处以 Claude Code 为例）：

```bash
curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md | claude
```

这会拉取[仓库根目录下的 install.md](https://github.com/Fission-AI/OpenSpec/blob/main/install.md)，它是一份写给任何能执行 shell 命令的智能体的提示词（少数 IDE 集做不到这一点）。你的助手应当会：

1. 如果机器上已经装了 CLI，跳过安装，并按当初的安装方式提供更新建议。如果当初用的是 npm 或 Homebrew，只提一次 `openspec install` 可以切换到独立安装版，不要强推。否则，展示上面的安装命令，并在运行前等待你的确认。
2. 只有在你主动要求、或安装脚本失败时才改用 npm；如果 Node 版本低于 22.20.0 就停止。
3. 确认 `openspec` 在你的 PATH 上。
4. 说出它认为你指的是哪个文件夹，推荐你正在使用的 AI 工具，并询问你还用哪些工具，然后在那里运行 `openspec init`（即[项目设置](#p-setup)这一步）。
5. 报告 init 创建了什么，以及在你的工具里调用 OpenSpec 的确切拼写。

它会在任何需要特权的操作前停下，并且绝不修改你的 shell 启动文件。[上面的安装命令](#h-installation-install)和[下面的包管理器](#h-installation-package-managers)才是唯一依据，这份提示词只是替你执行它们。

这种安装方式是新加的，效果会因所用模型而异。仅在你能接受自行纠正 AI 失误时使用；否则我们建议按下面的标准方式操作。

<a id="h-installation-package-managers"></a>
#### 包管理器

这些方式把 OpenSpec 作为 Node.js 包安装，因此需要 Node.js 22.20.0 或更高版本（Homebrew 和 Nix 会自带）。在终端中：

```bash
node --version
```

如果输出是 `v22.20.0` 或更高，就可以用包管理器安装：

**npm**

```bash
npm install -g @fission-ai/openspec@latest
```

**pnpm**

```bash
pnpm add -g @fission-ai/openspec@latest
```

**yarn**

```bash
yarn global add @fission-ai/openspec@latest
```

**bun**

```bash
bun add --global @fission-ai/openspec@latest
```

如果版本不够，请从 [nodejs.org](https://nodejs.org) 或通过版本管理器（nvm、fnm、asdf、volta）安装更新的 Node，或改用[独立安装](#h-installation-install)。

<a id="h-installation-homebrew"></a>
##### Homebrew

Homebrew 会在 macOS 或 Linux 上安装 OpenSpec 及其 Node.js 依赖。在终端中：

```bash
brew install openspec
```

该 formula 已发布在 [homebrew-core](https://formulae.brew.sh/formula/openspec)，无需额外添加 tap。

<a id="h-installation-yarn"></a>
##### Yarn

`yarn global add` 仅适用于 Yarn Classic（1.x）。现代 Yarn 已移除全局安装，请改用 npm、pnpm 或 bun。全局 CLI 不一定要与项目的包管理器一致。

<a id="h-installation-bun"></a>
##### Bun

Bun 能安装 OpenSpec，但不会运行它，所以你的机器上仍需有 Node（见[包管理器](#h-installation-package-managers)）。否则每条命令都会报 `env: node: No such file or directory`。Bun 对[所有 Node CLI](https://bun.com/docs/pm/bunx#shebangs)都是这么处理的。

<a id="h-installation-deno"></a>
##### Deno

Deno 从 npm 安装 CLI，且需要显式的权限标志。在终端中：

```bash
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@latest
```

有些命令会启动另一个程序：[`openspec config edit`](#p-cli) 会打开你的编辑器。Deno 会在每次运行时用权限提示打断它。要停止询问，可在安装命令里加上限定范围的 `--allow-run=<program>`。

> [!NOTE]
> 如果 Deno 无法解析 `@latest`，改为锁定一个版本范围：`npm:@fission-ai/openspec@^1.7.0`。

<a id="h-installation-nix"></a>
##### Nix

OpenSpec 仓库自带 Nix flake。把它加入你的 profile。在终端中：

```bash
nix profile add github:Fission-AI/OpenSpec
```

如果 `add` 不可用，改用 `nix profile install github:Fission-AI/OpenSpec`。

也可以先只运行一次、不安装：

```bash
nix run github:Fission-AI/OpenSpec -- --version
```

这不会在 PATH 上留下任何东西，因此之后无需检查安装结果。

如果想把 OpenSpec 放进项目的开发 shell，可把该 flake 作为 input 并使用它的默认 package；[flake.nix](https://github.com/Fission-AI/OpenSpec/blob/main/flake.nix) 列出了各个 outputs。

Nix 包会在标准位置附带 Bash、Fish 和 Zsh 的补全脚本（`share/bash-completion/completions`、`share/fish/vendor_completions.d`、`share/zsh/site-functions`），它们随包一起加载，因此无需运行 `openspec completion install`。

<a id="h-installation-check-it-worked"></a>
#### 检查是否安装成功

无论用哪种方式，在终端中：

```bash
openspec --version
```

如果打印出版本号，说明 CLI 已在你的 PATH 上。每台机器只需安装一次。

接下来[设置你的项目](#p-setup)。如果你的助手已经运行过 init，那一页会说明它写了什么以及如何调整。

<a id="h-installation-install-options"></a>
#### 安装选项

要指定版本或目录，请在 `sh` 前设置变量：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.15.0 sh
```

- **`OPENSPEC_VERSION`**：要安装的发行版，例如 `v1.15.0`。默认是最新版本。
- **`OPENSPEC_INSTALL_DIR`**：安装到的文件夹。默认是 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`）。

在 Windows 上要先设置变量：

```powershell
$env:OPENSPEC_VERSION = 'v1.15.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

在 Alpine Linux 上，安装前先运行 `apk add libstdc++ libgcc`。

<a id="h-installation-download-by-hand"></a>
##### 手动下载

每个发行版为每种机器提供一个文件：

| 机器 | 文件 |
|---|---|
| Mac，Apple 芯片 | `openspec-darwin-arm64.tar.gz` |
| Mac，Intel | `openspec-darwin-x64.tar.gz` |
| Linux，arm64 | `openspec-linux-arm64.tar.gz` |
| Linux，x64 | `openspec-linux-x64.tar.gz` |
| Alpine，arm64 | `openspec-linux-arm64-musl.tar.gz` |
| Alpine，x64 | `openspec-linux-x64-musl.tar.gz` |
| Windows，arm64 | `openspec-windows-arm64.zip` |
| Windows，x64 | `openspec-windows-x64.zip` |

1. **下载**：从[最新发行版](https://github.com/Fission-AI/OpenSpec/releases/latest)获取对应文件。文件会在发行版发布几分钟后附上；如果还没列出，稍等并刷新，或从上一版取用。
2. **解压**：在终端中运行 `tar -xzf openspec-darwin-arm64.tar.gz`。在 Windows 上右键 `.zip` 并选择"全部提取"。
3. **在 macOS 上**，于解压目录运行 `xattr -d com.apple.quarantine openspec`。macOS 会拦截从浏览器下载的文件，直到你执行这一步。
4. **移动**：把 `openspec` 放到 PATH 上的某个文件夹，例如 `~/.local/bin`。在 Windows 上把 `openspec.exe` 移到用户 PATH 上的文件夹，例如 `%LOCALAPPDATA%\Programs\openspec`。

<a id="h-installation-verify-a-download"></a>
##### 校验下载文件

要确认某个文件确实由 OpenSpec 的发布工作流构建，可用 [GitHub CLI](https://cli.github.com) 运行：

```bash
gh attestation verify openspec-darwin-arm64.tar.gz --repo Fission-AI/OpenSpec
```

如果该文件不是由该工作流构建的，校验会失败。安装命令已经用发行版的 `SHA256SUMS` 检查过每次下载，所以这一步是可选的。

<a id="h-installation-switch-from-npm-to-the-standalone-install"></a>
#### 从 npm 切换到独立安装版

切换是可选的，npm 版继续可用。你的设置和项目都会保留，变的只是程序本身。

**1. 安装独立版本。** 在终端中：

```bash
openspec install
```

它会安装独立的 `openspec`，并打印用于移除 npm 或 Homebrew 版本的命令。

**2. 移除旧版本。** 旧版通常在 PATH 中排在前面，不删掉它就会一直被优先执行。运行第 1 步打印出的命令，例如：

**npm**

```bash
npm uninstall -g @fission-ai/openspec
```

**pnpm**

```bash
pnpm remove -g @fission-ai/openspec
```

**yarn**

```bash
yarn global remove @fission-ai/openspec
```

**bun**

```bash
bun remove --global @fission-ai/openspec
```

**3. 检查正在运行的是哪个版本。** 打开一个新终端：

```bash
openspec version
```

它应该打印 `OpenSpec <version> (standalone)`。如果显示的是某个包管理器，说明 PATH 上还有另一个副本：`which -a openspec`（Windows：`where.exe openspec`）会列出所有副本，把其余的删掉即可。

任何项目都不需要重新初始化。要切回去，删掉该文件并再次运行 npm 安装即可。

<a id="h-installation-updating"></a>
#### 更新

在终端中：

```bash
openspec update
```

[`openspec update`](#h-cli-openspec-update) 会检查是否有更新的 CLI 版本，并可以替你安装。它还会刷新技能文件，这些文件不会自动更新。

- **全局技能：** 在项目之外运行一次 `openspec update`。
- **项目内技能：** 在每个保留自有技能的项目中运行 `openspec update`。

> [!WARNING]
> 使用独立安装版时，运行 `openspec install` 就地替换你的副本；`openspec update` 会提示有新版本。在 Homebrew 上运行 `brew upgrade openspec`。在 Deno 上带 `-f` 重新执行 [Deno 安装](#h-installation-deno)，否则它不会覆盖已安装的命令。在 Nix 上使用 `nix profile upgrade OpenSpec`。

> [!NOTE]
> 全局 npm 安装隶属于某一套 Node 环境。用 nvm 切换 Node 版本时，`openspec` 命令不会跟着过去，需在新版本下重新安装一次。

<a id="h-installation-uninstalling"></a>
#### 卸载

按下面的步骤卸载 OpenSpec，它们都不会动你的源代码。你也可以让智能体照着这一节自行完成卸载。

**1. 移除 [shell 补全](#h-cli-openspec-completion)**（如果当初配置过），趁 CLI 还能执行这件事。在终端中：

```bash
openspec completion uninstall
```

**2. 移除 CLI。** 对于独立安装版，删除 `~/.local/bin/openspec`（Windows：`%LOCALAPPDATA%\Programs\openspec`，并把该文件夹从用户 PATH 中移除）。对于 npm，在终端中：

**npm**

```bash
npm uninstall -g @fission-ai/openspec
```

**pnpm**

```bash
pnpm remove -g @fission-ai/openspec
```

**yarn**

```bash
yarn global remove @fission-ai/openspec
```

**bun**

```bash
bun remove --global @fission-ai/openspec
```

在 Homebrew 上：`brew uninstall openspec`。在 Deno 上：`deno uninstall --global openspec`。在 Nix 上：`nix profile remove OpenSpec`。此后你的 shell 应该再也找不到 `openspec`。

**3. 清理残留，或者保留。**

- 为本机安装的技能：用 `npx skills remove --global` 移除，选中 `openspec-` 开头的那些；或删除 `~/.agents/skills/` 中的 `openspec-*` 文件夹，以及 `~/.claude/skills/` 之类工具目录里的 `openspec-*` 链接。
- 每个项目生成的智能体文件：`.agents/skills/` 中的 `openspec-*` 技能与 `.openspec-target`，以及 `.claude/skills/` 之类工具目录里的 `openspec-*` 链接。[支持的工具](#p-supported-tools)列出了哪些工具会获得链接。
- 旧版本遗留：`CLAUDE.md` 或 `AGENTS.md` 中的标记块（删掉标记块、保留文件），以及 `~/.codex/prompts` 中的 `opsx-*.md` 提示词。
- `openspec/` 文件夹：先停一下。`specs/` 和 `changes/archive/` 是你对系统的记录，本身就是普通 Markdown，没有 OpenSpec 也能正常阅读。
- 每台机器的状态：`~/.config/openspec/` 中的设置与遥测 ID；`~/.local/share/openspec/` 中的 schema 覆盖、store 注册、已下载的预设集合，以及独立安装版自带的 schema（`binary-schemas/`）（Windows：`%APPDATA%\openspec`、`%LOCALAPPDATA%\openspec`）。注册信息只是指针，它们指向的 store 仓库不会被动到。

<a id="p-setup"></a>

### 设置项目

<a id="h-setup-pick-where-openspec-lives"></a>
#### 选择 OpenSpec 放在哪里

- **放在仓库里（默认）**：spec 和 change 与它们所描述的代码放在一起，并随之一起做版本管理。本页余下内容都按这种方式展开。
- **放在 store 里**：一个独立的规划仓库，由使用它的各个仓库共享，适用于多仓库场景，或者干脆把规划内容完全移出代码仓库。[Stores（beta）](#p-stores)讲了什么时候值得这么做以及如何搭建。

<a id="h-setup-initialize-your-project"></a>
#### 初始化项目

装好 CLI（见[安装](#p-installation)）后，在项目根目录运行 init。在终端中：

```bash
cd <your-project>
openspec init
```

如果出现提示，选择你使用的编码工具。OpenSpec 会安装它们所需的技能。

**设置脚本的破坏性变更。** 在 2.0 中，`openspec init --tools claude` 会把技能文件写进一个新仓库；现在默认安装到机器上。如果你的脚本要为同事或 CI 提交技能文件，请改用 `openspec init --scope project --tools claude`。

技能装在本机（默认）时，输出类似：

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)
```

要把技能留在仓库里，改为运行 `openspec init --scope project`。以下是 Claude Code 的示例：

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in .agents/skills/ (also in .claude/skills/)
Config: openspec/config.yaml (schema: spec-driven)
```

如果你的工具运行在 IDE 中，请重启它以加载新技能。

重复运行 init 是安全的：

- 技能放在项目中时，已配置过的工具会打印 `Refreshed` 而不是 `Created`。
- 再次运行 init 并选中新工具，会添加该工具。
- `--tools` 标志可跳过选择界面（见 [CLI 参考](#p-cli)）。

<a id="h-setup-migrate-an-existing-projectmd"></a>
##### 迁移已有的 `project.md`

Init 不会把遗留的 `openspec/project.md` 复制到 `config.yaml`。它会保留该文件，并打印一条 AI 辅助迁移请求。

在你的 AI 对话中：

```
Review openspec/project.md and migrate its useful content to openspec/config.yaml.
Keep context concise: include only project-wide facts needed during artifact creation, apply, and archive.
Move artifact-specific guidance into rules for the matching artifacts.
Move guidance for apply or archive into the matching operations entry.
Leave out generic, outdated, or verbose material. Do not delete project.md.
```

检查 `config.yaml`，准备好后再删除 `project.md`。

<a id="h-setup-what-init-installs"></a>
#### Init 安装了什么

每个项目都会在仓库根目录得到一个 `openspec/` 文件夹。技能放在哪里取决于你做的选择：

| | 装在本机 | 装在项目里 |
|---|---|---|
| 技能 | 主目录下的 `~/.agents/skills/` | 项目中的 `.agents/skills/` |
| 为读取自有目录的工具建立的链接 | 例如 `~/.claude/skills/` | 例如 `.claude/skills/` |
| 需要提交的内容 | `openspec/` | `openspec/`，以及技能和工具条目 |

本节余下部分描述项目内安装。[为所有项目统一安装一次技能](#h-setup-install-the-skills-once-for-every-project)讲的是整机范围的方式。

Init 还会删除早期版本生成的命令文件，并保留你编辑过的那些。1.0 之前建立的项目还会有更老的残留：`.claude/commands/openspec/` 之类的文件夹，以及 `CLAUDE.md`、`AGENTS.md` 等文件中的 OpenSpec 标记块。交互式 init 在删除前会先询问；使用 `--force`、`--tools` 或在非交互式运行时，init 会不经询问直接删除，包括这些块内的任何编辑内容，因此请先备份。

<a id="h-setup-the-openspec-folder"></a>
##### `openspec/` 文件夹

所有 OpenSpec 产物都放在这里，位于项目根目录。大致如下：

```
openspec/
├── config.yaml     project settings and context for the AI
├── specs/          your specs (empty for now)
└── changes/        in-motion changes (empty for now)
    └── archive/    completed changes move here
```

`config.yaml` 见[项目配置](#p-project-config)。

<a id="h-setup-the-workflow-files-skills"></a>
##### 工作流文件（技能）

这些就是 OpenSpec 的工作流，也就是你日常会用到的动作。以共享目录 `.agents/skills/` 中已安装技能的形式呈现：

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

这是默认集合加两个可选工作流，再加上每个 profile 都会带的 `openspec` 路由器。[Profiles](#p-profiles)列出了全部十二个工作流。

无论你配置了多少工具，每个技能都只在这里写一份。不读取 `.agents/skills/` 的工具（Claude Code、Kiro 等）会在自己的目录里获得指向每个技能的链接，例如 `.claude/skills/openspec-propose`。Windows 上的项目内安装使用副本，以便 Git 能带到另一处 checkout。[支持的工具](#h-supported-tools-where-skills-go)展示了目录结构以及哪些工具会获得链接。

每个工作流都是一个**技能**：当你提出相应工作时，智能体会读取这份指令，你也可以按名字直接调用（Claude Code 中是 `/openspec-apply-change`，Codex 中是 `$openspec-apply-change`）。[支持的工具](#h-supported-tools-support-matrix)列出了每个工具的调用拼写。

OpenSpec 1.x 还会为每个工作流写一个命令文件（`/opsx:apply`）。OpenSpec 2.0 只安装技能。[升级到 2.0](#p-upgrade-to-2)说明了具体变化。

<a id="h-setup-change-what-gets-installed"></a>
###### 修改安装内容

交互式选择器会改变工作流集合（见 [Profiles](#p-profiles)）。在终端中：

```bash
openspec config profile
```

对"Apply changes to this project now?"回答 yes 会立即在当前项目生效。其他项目会在下次 `openspec update` 时同步。该设置是全局的、按机器保存。

<a id="h-setup-claude-code-doesnt-show-the-workflows"></a>
###### Claude Code 里看不到工作流

Claude Code 从 `.claude/skills/openspec-*` 加载 OpenSpec 技能，这些链接指向 `.agents/skills/openspec-*`。如果它们缺失，请刷新项目。在终端中：

```bash
openspec update
```

重启 Claude Code，然后在其对话中运行 `/openspec-propose`。如果只缺部分工作流，请[调整你的 profile](#h-profiles-expanding-the-set-optional-workflows)。

<a id="h-setup-install-the-skills-once-for-every-project"></a>
##### 为所有项目统一安装一次技能

新建项目默认使用机器上的技能。之后要添加工具，运行：

```bash
openspec init --scope global --tools claude
```

运行 `openspec update` 可刷新与你[工作流 profile](#p-profiles)对应的技能。如果降级了 CLI，update 会安装该版本的指令文件。

<a id="h-setup-move-an-existing-project-to-the-global-skills"></a>
###### 把已有项目迁到全局技能

1. 保存对内置技能的所有编辑，并把你添加在内置技能文件夹内的任何文件移出去：update 会整目录替换。团队级指引请放进 `openspec/config.yaml` 的 `rules` 或 `context`，或给自定义技能起一个自己的名字。
2. 运行 `openspec init --scope global`，把技能装到机器上并移除仓库中的副本。
3. 提交这些删除和任何配置改动。同事拉取后运行 `openspec update` 并按提示操作。

GitHub 托管版 Copilot 智能体请保留项目内技能：它能读取已提交的文件，但读不到你的主目录。只运行 `openspec validate` 的 CI 任务不需要技能；需要安装技能的 CI 任务见 [OPENSPEC_SKILLS_SCOPE](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/configuration/environment-variables.md#openspec_skills_scope)。

设置完成。[快速开始](#p-quickstart)将从这里带你走完第一个变更。

<a id="p-quickstart"></a>

### 快速开始

开始之前，你的机器上需要装好 CLI（见[安装](#p-installation)），并在项目中初始化 OpenSpec（见[设置项目](#p-setup)）。

<a id="h-quickstart-start-from-an-empty-project"></a>
#### 从空项目开始

你可以在还没选定技术栈、也没有完整架构时就起步。在项目文件夹里初始化 OpenSpec，然后让智能体陪你一起探索选项。在 AI 对话中：

```text
Help me explore a task tracker from scratch. I have not picked a stack. Compare the options and help me choose the first behavior to build.
```

只定下第一个变更需要什么，把之后的架构选择留白。让智能体就这一个变更提出提案，再按下面的步骤走。随着项目成长，你可以回头再调整架构。

<a id="h-quickstart-the-loop-at-a-glance"></a>
#### 闭环一览

每个变更都经过同样的五步：你和智能体一起把想法想透，它起草计划，你在任何代码存在之前修正计划，智能体据此实现，归档时把实际交付的内容更新进 spec。

```mermaid
flowchart LR
    explore["1 · Explore<br/>think it through together"] --> propose["2 · Propose<br/>agent drafts the plan"]
    propose --> review["3 · Review<br/>you correct the plan"]
    review --> apply["4 · Apply<br/>agent builds, task by task"]
    apply --> archive["5 · Archive<br/>specs absorb the change"]
    archive -. "next change" .-> explore
```

下面每条提示词都放在你的 AI 对话里，和你要代码时是同一个地方。示例用的是日常语言，以便跨工具通用。你也可以直接调用某个技能，语法因工具而异（见[支持的工具](#p-supported-tools)）。

<a id="h-quickstart-not-sure-what-to-ask-start-with-openspec"></a>
#### 不知道该问什么？从 `openspec` 开始

`openspec` 是路由器技能，是通往 OpenSpec 一切能力的单一入口。你不必记技能清单，调用它并说出想做什么即可。它会检查项目的真实状态，然后回答你，或把工作交给专为它而建的技能。一次提多个要求，它会按顺序执行，并在任何需要你确认的步骤停下。

当你不确定怎么做、想知道某个变更进展到哪了、或想连着做完几步时，就用它。已经知道要用哪个技能时，直接调用那个技能。

| 工具 | 调用方式 |
|---|---|
| Claude Code、Cursor、Gemini CLI、GitHub Copilot 及大多数其他工具 | `/openspec` |
| Codex | `$openspec` |
| Kimi Code | `/skill:openspec` |

```text
/openspec what should I do next on add-rate-limiting?
/openspec how do I make proposals always list what's out of scope?
/openspec finish the tasks on add-rate-limiting, then archive it
```

每个 [profile](#p-profiles)都会安装它。如果某个请求需要你尚未安装的技能，它会告诉你要补装哪一个。

<a id="h-quickstart-step-1-explore"></a>
#### 第 1 步：探索

在要计划之前，先和智能体把想法想清楚。在 AI 对话中：

```text
Help me explore how rate limiting should work in this app.
```

探索是一种思考模式。智能体会调研你的代码库、提出关键问题、勾勒选项、挑战假设。它不写代码。除非你要求它记下你们的结论，或在它主动提出时说 yes，否则它什么都不会写。产出是一个更清晰的想法。

问题需要多久，就在这里停多久。当轮廓感觉对了，就交接出去：

```text
Propose the change we just discussed.
```

这一行会替你启动 propose，并带上你们已经敲定的一切。第 2 步的第一条提示词可以跳过。

<a id="h-quickstart-step-2-propose"></a>
#### 第 2 步：提出提案

Propose 把想法变成可评审的计划。从探索过来时，它已经在运行了。冷启动、且心里已经清楚要什么变更时，直接提要求。在 AI 对话中：

```text
Propose a change to add rate limiting.
```

智能体会问清所需信息，然后写出一个变更文件夹：

```
openspec/changes/add-rate-limiting/
├── proposal.md    why, and what changes
├── specs/         what "done" means, as testable requirements
├── design.md      technical decisions (only when the change needs one)
└── tasks.md       the implementation checklist
```

此时还没有代码。Propose 止步于计划。

<a id="h-quickstart-step-3-review-and-correct-the-plan"></a>
#### 第 3 步：评审并修正计划

趁一切还只是文字、什么都还没实现时把计划改对。按这个顺序读：

- **`proposal.md`**：问题对不对，粒度合不合适？
- **`specs/`**：最值得读的部分。你愿意把这些需求当作"完成"吗？
- **`tasks.md`**：任务是否覆盖了 spec，且没有多余内容？

要修正某处，两种方式都行：

- 自己编辑文件。产物就是普通 markdown，文件本身就是计划。
- 告诉智能体哪里不对（例如"spec 少了未认证的场景"）。它会修订产物。

<a id="h-quickstart-step-4-apply"></a>
#### 第 4 步：实现

Apply 把计划变成代码。开一个新的会话，实现工作在干净的上下文窗口里效果更好。在 AI 对话中：

```text
Apply the add-rate-limiting change.
```

智能体读取变更文件夹，然后逐条推进 `tasks.md`，每完成一项就勾掉一项。

- **被打断，或上下文用完了？** 开个新会话，让它再 apply 一次。它会从第一个未勾选的任务继续。
- **发现计划不对？** 修正产物（第 3 步的两种方式都行），然后继续 apply。
- **进度**就记在 `tasks.md` 的复选框里，没有任何隐藏状态。

<a id="h-quickstart-step-5-archive"></a>
#### 第 5 步：归档

归档做两件事：用该变更的需求更新主 spec，并把变更文件夹移进归档目录（`/openspec/changes/archive/*`）。

当 `tasks.md` 里所有框都勾上后，在 AI 对话中：

```text
Archive the add-rate-limiting change.
```

逐步看归档做了什么：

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

Git 是另一回事。把变更文件夹连同代码一起提交即可，工作流的其他部分不变。

<a id="h-quickstart-keep-or-prune-archived-changes"></a>
##### 保留还是清理已归档变更

`openspec/changes/archive/` 会保留每个已完成变更的 proposal、design、tasks 和 delta。在上面那个归档流程里，delta 已经更新过 `openspec/specs/`。

- **保留整个变更文件夹**：当你希望当前 checkout 里有一份自包含的记录时。
- **移除已归档变更的 `specs/` 文件夹**：当 Git 就是你的 spec 历史时。先提交归档，再删除 `openspec/changes/archive/<change>/specs/`。proposal、design 和 tasks 仍留在 checkout 中。`openspec validate --archived` 依旧可用，因为它检查的是任务完成情况，而不是 delta 是否已应用。
- **移除整个变更文件夹**：仅当你不再需要在 checkout 中保留它的 proposal、design 或任务历史时。当前 spec 不会变，但 `openspec validate --archived` 和对 checkout 的搜索不再包含该变更。

> [!WARNING]
> 如果希望 Git 保留被删除的文件，请把归档那次提交留在仓库历史里。把归档提交和清理提交压缩（squash）在一起，会抹掉那个中间快照。

OpenSpec 不会自动清理已归档变更，也不提供保留期设置。

<a id="h-quickstart-going-further"></a>
#### 更进一步

- [Delta specs](#h-schemas-spec-driven-delta-specs-specmd)：如何在 delta spec 里写行为变更。
- [Profiles](#p-profiles)：核心集合之外的可选工作流（归档前校验、增量式规划）。

<a id="h-quickstart-advanced-guides"></a>
#### 进阶指南

<!-- Planned pages, not yet written or in the README page map. Listed here so the quickstart routes to them once they exist. -->

尚未撰写、计划补充的指南：

- **先做原型**：在任何 spec 之前先写代码探路，再根据原型教会你的东西回填 proposal。
- **迭代式构建**：用一连串小变更代替一份大提案。
- **修订已实现的变更**：apply 之后计划需要再动，但变更尚未合并或归档。

## 自定义

<a id="p-customize"></a>

### 自定义概览

OpenSpec 支持多种自定义选项。本页说明每种选项改变什么、什么时候该用。

<a id="h-customize-what-you-can-customize"></a>
#### 可以自定义什么

| 选项 | 改变的内容 | 适用场景 |
|---|---|---|
| [Profiles](#p-profiles) | 安装哪些工作流 | 你想要更多工作流和工作方式，或想去掉不需要的工作流 |
| [项目配置](#p-project-config) | 注入到每次工作流运行中的指令：context、rules 和操作指引（`config.yaml`） | 你希望变更按你的方式规划，比如任务里始终包含 Playwright 测试 |
| [生命周期动作](#p-lifecycle-actions) | 工作流特定检查点上的可复用动作（`config.yaml` 中的 `lifecycle:`） | 你希望某个独立步骤在特定时点发生，比如实现前把关联 issue 移到 In Progress |
| [Schemas](#p-customize-schemas) | OpenSpec 产出什么：产物、顺序及其模板 | 变更应产出不同的规划文件、章节或格式 |
| [预设](#p-presets) | 一套配置从哪来：多个项目共同链接同一个共享文件 | 多个项目应以相同方式工作 |

<a id="h-customize-not-sure-which-to-use"></a>
#### 不确定该用哪个？

配置和 schema 是两个层次的自定义。按你想介入的深度来选：

- **先从[项目配置](#p-project-config)入手**：它更轻量，对大多数项目已经够用。你保留标准产物，通过 context、rules 和操作指引来塑造日常工作如何运行。
- **当检查点时机很重要时，在 `config.yaml` 中加[生命周期动作](#p-lifecycle-actions)**：把一个具名、可复用的动作挂到工作流的特定位置，并带自己的 `auto` 或 `suggest` 模式。
- **当"加"已经不够时，分叉一个 [schema](#p-customize-schemas)**：配置只能在核心工作流之上追加。它可以加一条"任务始终包含测试"这样的规则，但删不掉设计文档，也改不了文件名——那是 schema 的地盘。分叉会给你一份可自行编辑的副本。

*这里的"分叉"指 `openspec schema fork` 命令，不是 fork 一个 git 仓库。详见 [Schemas](#p-customize-schemas)。*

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

<a id="p-profiles"></a>

![[Pasted image 20261230080625.png|520]]

### Profiles（工作流集合）

Profile 是你对机器上要安装哪些 OpenSpec 工作流（即 AI 工具中的[技能](#h-setup-the-workflow-files-skills)）的偏好设置。默认 profile 是 `core`。增删工作流后，你的选择会保存为 `custom` profile。

<a id="h-profiles-the-core-set"></a>
#### 核心集合

`core` profile 安装六个工作流，覆盖从想法到归档的完整闭环：

| 工作流 | 用途 |
|---|---|
| [`explore`](#h-skills-openspec-explore) | 在变成变更提案之前先把想法想清楚 |
| [`propose`](#h-skills-openspec-propose) | 创建变更提案，并一步生成其全部规划产物 |
| [`apply`](#h-skills-openspec-apply-change) | 实现变更提案的任务 |
| [`update`](#h-skills-openspec-update-change) | 修订变更提案已有的规划产物 |
| [`sync`](#h-skills-openspec-sync-specs) | 把变更提案的 spec 更新合并进 `specs/`，但不归档 |
| [`archive`](#h-skills-openspec-archive-change) | 把已完成的变更提案移入归档 |


每一项都链接到它的完整契约：参数、创建的内容、以及返回什么。

每个 profile 还会带上 [`openspec`](#h-skills-openspec) 技能，也就是那个"什么都可以问它"的路由器。它不是你挑选的工作流，因此不在列表或选择器里。只要 profile 至少有一个工作流，它就会被安装。

<a id="h-profiles-expanding-the-set-optional-workflows"></a>
#### 扩展集合：可选工作流

核心集合之外还有六个工作流。其中三个（`new`、`continue`、`ff`）是逐个产物地创建变更提案，而不像 `propose` 那样一次全生成。

| 工作流 | 用途 |
|---|---|
| [`new`](#h-skills-openspec-new-change) | 以空脚手架开始一个变更提案 |
| [`continue`](#h-skills-openspec-continue-change) | 一次创建变更提案中的下一个规划产物 |
| [`ff`](#h-skills-openspec-ff-change) | 一次创建变更提案及实现所需的全部规划产物 |
| [`verify`](#h-skills-openspec-verify-change) | 检查实现是否与变更提案的产物一致 |
| [`bulk-archive`](#h-skills-openspec-bulk-archive-change) | 一次归档多个变更提案 |
| [`onboard`](#h-skills-openspec-onboard) | 通过完整走一遍真实变更提案来学习工作流 |

要修改集合，运行交互式选择器：

```bash
openspec config profile
```

选择器以复选框列出全部十二个工作流，已安装的会被勾选。任何与核心六个不完全一致的选择都会保存为 `custom` profile，因此你也可以取消勾选用不到的核心工作流。

<a id="h-profiles-delivery-retired-in-20"></a>
#### Delivery（2.0 中已废弃）

OpenSpec 2.0 只安装技能，因此 `delivery` 设置不再有任何作用。已有的值会被保留。`openspec config set delivery <value>` 仍会保存该值，并打印一条说明它已无效的提示。

在 1.x 中，delivery 用于在技能、命令或两者之间做选择。[升级到 2.0](#p-upgrade-to-2)说明了命令文件会怎样。

<a id="h-profiles-switching-profiles"></a>
#### 切换 profile

切换分两步：先改机器上的 profile，再逐个更新项目使其生效。

1. 修改 profile：

   ```bash
   openspec config profile        # interactive
   openspec config profile core   # reset to the core six
   ```

2. 在你工作的每个项目中运行更新：

   ```bash
   openspec update
   ```

当当前目录是一个已有的 OpenSpec 项目时，交互式流程会主动提出替你在那里执行第 2 步。

<a id="p-project-config"></a>

### 项目配置

`openspec/config.yaml` 告诉工作流你希望变更如何被规划。

例如，下面这份配置修改了 [tasks.md](#p-schemas-spec-driven) 产物的创建规则：

```yaml
rules:
  tasks:
    - End every task with a commit
```

智能体运行时会读取这些规则，并确保每个任务都以一次提交收尾。

规则要写得简短。这里的一切都会进入智能体的上下文，冗长的规则反而会让输出变差。

<a id="h-project-config-how-it-works"></a>
#### 工作原理

config.yaml 保存的是智能体在创建产物或推进工作流时收到的指令。

每次运行发生的事：

1. 你运行某个工作流（例如 `/openspec-propose`）。
2. 智能体调用 [`openspec instructions`](#p-cli) 命令。
3. 该命令从 config.yaml 读取你的 context 和 rules。
4. OpenSpec 的内置指令与你的自定义内容合并成一条给智能体的提示词。
5. 智能体按这条提示词写出产物。

例如带有 `context` 字段以及本页开头那条规则时，[`openspec instructions`](#p-cli) 针对 tasks.md 返回的内容大致如下（已裁剪并加注）：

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

你的配置排在前面，随后是 OpenSpec 的内置指令和模板。规则是在内置内容之上追加，绝不会替换它们。对 config.yaml 的修改会在下一次运行时到达智能体。

<a id="h-project-config-the-fields"></a>
#### 字段

有四个字段决定智能体收到什么。每个字段的确切契约（类型、限制、校验）见[项目配置（config.yaml）](#p-configuration-config-yaml)。

| 字段 | 作用 | 注入到 |
|---|---|---|
| `context` | 智能体始终会收到的指令 | 一切环节：每个产物、`apply`、`archive` |
| `rules` | 针对某一个产物的追加指令 | 仅该产物的创建过程 |
| `operations` | 关于某个工作流步骤如何执行的指引 | 仅 `apply` 和 `archive` |
| `lifecycle` | 在特定检查点添加可复用的独立动作。见[生命周期动作](#p-lifecycle-actions)。 | 动作钩子匹配时，注入 `create`、`apply`、`archive` 的初始指令；以及你自己的工作流自行取用的自定义钩子 |

config.yaml 的其他字段（`schema`、`store`、`references`）用于选择项目采用哪个 schema、哪个 OpenSpec 根目录，契约页会讲到。

最后一列是精确的，因此一个字段只会到达所列步骤。特别注意，`verify` 从不接收 `rules`：它按产物写成的样子去核对实现。

<a id="h-project-config-context"></a>
##### context

`context` 是智能体在创建产物、执行任务或归档变更时收到的背景信息。

```yaml
context: |
  We ship cross-platform. Designs and tasks must cover Windows, macOS, and Linux
  Write all artifacts in Spanish
```

用 `context` 放那些应当影响工作流产出的事实和约束。长期性的项目文档放在项目自己的文档文件里，智能体读代码就能知道的东西不要写进来。

**换一种语言**：由于 context 会到达每个产物，你可以加一句 `Write all artifacts in Spanish.`，让智能体用西班牙语撰写 proposal、spec、design 和 tasks 产物。

<a id="h-project-config-rules"></a>
##### rules

`rules` 按产物 id 挂到某一个产物上。每一行都会追加到该产物的内置指引中：

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
  tasks:
    - Every UI task includes a Playwright test
```

这样 proposal 会保持简短，tasks.md 则总会规划浏览器测试。其他产物不受影响。

<a id="h-project-config-operations"></a>
##### operations

`operations` 指引的是智能体**如何**执行 `apply` 和 `archive`，而不是产物**写什么**：

```yaml
operations:
  apply:
    guidance:
      - Run the linter before marking a task complete
  archive:
    guidance:
      - Summarize what shipped before archiving
```

apply 期间，智能体在完成任务前会跑 lint；archive 时，会以一段总结收尾。

<a id="h-project-config-when-configyaml-isnt-enough"></a>
#### 当 config.yaml 不够用时

配置是在标准工作流之上追加指令，但改不了有哪些产物、以及它们如何组织。需要这种程度的控制，或者规则无法稳定地引导行为时，就[分叉一个 schema](#p-customize-schemas)。

<a id="p-lifecycle-actions"></a>

### 生命周期动作

生命周期动作让你在智能体工作流的特定检查点插入步骤。例如：把新建的变更关联到某个 issue、在实现前用当前外部需求核对计划、或在工作开始时更新 issue。当**动作的时机**很重要时使用它们，而不是用来描述智能体该如何完成日常工作。

<a id="h-lifecycle-actions-when-to-use-lifecycle-actions"></a>
#### 什么时候用生命周期动作

从能满足需求的最简单机制开始。某个特定变更所需的工作放进它的任务里，反复出现的项目约定放进[项目配置](#p-project-config)。

| 用哪个 | 什么时候 | 示例 |
| --- | --- | --- |
| `tasks.md` | 交付这个变更所需的工作 | 实现该端点并补上回归测试。 |
| `context` | 项目事实与约束 | 我们用 PostgreSQL，用 Linear 跟踪工作。 |
| `rules` | 规划产物该怎么写 | 有来源 issue 时，在 proposal 里附上其 URL。 |
| `operations` | 智能体该如何完成日常工作 | 勾选任务完成前跑相关测试。 |
| `lifecycle` | 在有意义检查点上的可复用、独立动作 | 实现改动开始前把关联 issue 移到 In Progress。 |

`operations.apply` 里的一条指令同样可以让智能体去更新 issue。当你需要明确的时机、具名可复用的动作、它自己的确认模式，或与其他动作的顺序时，才用生命周期动作。避免在任务和动作里重复同一份工作。

要对实现与计划做更广泛的评估，请用 Verify，最好在全新的智能体会话里做，以便评审更独立。对于无论智能体如何都必须可靠执行的检查和更新，请用 CI 或外部自动化。

<a id="h-lifecycle-actions-how-it-works"></a>
#### 工作原理

定义一次动作，再选择智能体在何时、以何种方式运行它。

![Configuration model showing a Trigger with mode: auto connecting the change.apply.before Hook (via on) to the start-issue Action (via action, with instruction Mark issue as In Progress)](https://openspec.dev/docs/diagrams/lifecycle-action-model.svg)

| 概念 | 含义 |
| --- | --- |
| **Action（动作）** | 智能体应该做什么。 |
| **Hook（钩子）** | 工作流中的一个具名检查点。 |
| **Trigger（触发器）** | 指定在某个 hook 上运行哪个 action，以及用什么模式。 |
| **Mode（模式）** | 智能体是自动执行该动作，还是先询问。 |

<a id="h-lifecycle-actions-set-up-your-first-action"></a>
#### 配置第一个动作

举个例子：在实现开始时让 issue 跟踪系统保持同步。这里用 Linear，并假设你的智能体可以访问有更新 issue 权限的 Linear 集成。请按团队工作流调整状态名称。

<a id="h-lifecycle-actions-ask-your-agent"></a>
##### 让智能体来做

```text
/openspec Help me set up a lifecycle action that automatically moves a change's linked Linear issue from Todo to In Progress when implementation begins. Skip changes without a linked issue and don't move issues backward.
```

你的智能体应当先给出动作和触发器方案，再在修改配置前征求你同意。

<a id="h-lifecycle-actions-configure-it-yourself"></a>
##### 自己配置

把以下内容加入 `openspec/config.yaml`（或你的 [store 配置](#p-stores)）：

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

在某个变更的 proposal 里附上 issue URL，然后照常让智能体实现该变更。在实现的编辑动作开始前，智能体会被指示去更新 issue，你无需单独调用这个动作。

如果已经有 `lifecycle:` 块，把动作和触发器加进去，不要另起一个块。运行 `openspec lifecycle actions` 检查配置；针对某个特定 store 时加上 `--store <id>`。该命令只列出动作，不会执行它们。

<a id="h-lifecycle-actions-what-your-agent-receives"></a>
#### 智能体收到什么

智能体启动某个 OpenSpec 操作时，会读取该操作的指令。对 Apply 来说，就是类似这样的命令：

```bash
openspec instructions apply --change add-rate-limit --json
```

OpenSpec 会解析已配置的动作，把它们和正常工作流指令一起放进初始响应中。

![Instruction delivery flow: when the agent starts Apply, it runs openspec instructions apply; the CLI returns workflow and lifecycle instructions without executing the actions, and the agent handles change.apply.before before implementing the change](https://openspec.dev/docs/diagrams/lifecycle-instruction-delivery.svg)

上面那个例子，响应中的 lifecycle 部分大致如下：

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

响应只展示了一部分，handling 的内容做了缩略。OpenSpec 负责解析动作；你的智能体在指定检查点用自己已有的工具、权限和上下文来处理它们。

`before` 和 `completed` 动作都在操作启动时加载。它们与正常工作共用智能体的上下文窗口，不会自动开启独立会话，因此动作要写得聚焦。需要全新上下文的大体量评审，请用单独的工作流。

Create 和 Archive 也通过各自的指令命令遵循同样的下发模式。完整契约见 [CLI 参考](#h-cli-openspec-instructions)。

<a id="h-lifecycle-actions-when-actions-run"></a>
#### 动作何时运行

OpenSpec 有六个内置 hook，分别对应创建、实现、归档变更的前与后。它们嵌入你已有的工作流，不会新增阶段。

| Hook | 运行时机 |
| --- | --- |
| `change.create.before` | 创建变更之前。 |
| `change.create.completed` | 变更创建之后、写入任何规划产物之前。 |
| `change.apply.before` | 工作就绪时，开始或恢复实现之前。 |
| `change.apply.completed` | 被跟踪的任务全部完成，或在无任务跟踪的情况下实现结束时。 |
| `change.archive.before` | 同步 spec 或把变更移入归档之前；在需要用户确认归档时，位于确认之后。 |
| `change.archive.completed` | 变更移入归档之后，即使 spec 未同步也会触发。 |

创建变更不等于完成它的计划。要在实现前检查计划，请用 `change.apply.before`。

<a id="h-lifecycle-actions-modes"></a>
##### 模式

| 模式 | 发生什么 | 适用场景 |
| --- | --- | --- |
| `auto` | 不先询问直接运行。 | 常规动作，例如把关联 issue 移到 In Progress。 |
| `suggest` | 提出该动作并等待你的回答。 | 可选步骤，例如起草一条发布说明条目。 |

`suggest` 下，智能体可能会问："要为这个变更起草发布说明吗？"你接受就运行，拒绝就跳过并继续。标题和可选描述帮你做决定。

`auto` 下，当动作需要你输入时，智能体仍可提问。两种模式都遵守智能体常规的工具权限。

用 `mode` 决定智能体在运行动作前是否询问；用动作的 `instructions` 决定发现问题时该怎么办。

你可以把一个动作挂到多个 hook，也可以在同一个 hook 上跑多个动作。同一 hook 上的动作按触发器顺序执行。

<a id="h-lifecycle-actions-whats-possible"></a>
#### 能做到什么

生命周期动作适合在工作流经各环节推进时保持各项工作彼此连通。

| 示例 | Hook |
| --- | --- |
| 在创建重复项之前，标记出存在重叠的进行中变更。 | `change.create.before` |
| 如果提供了来源 issue，把新的变更 ID 记到该 issue 上。 | `change.create.completed` |
| 把计划与关联 issue 的当前需求做比对，或把 issue 标为 In Progress。 | `change.apply.before` |
| 实现结束时把关联 issue 移到 In Review（若符合团队工作流）。 | `change.apply.completed` |
| 若团队在合并后归档，检查关联 PR 是否已合并。 | `change.archive.before` |
| 把已归档变更的位置补到关联 issue 上。 | `change.archive.completed` |

这些是可以按你的工具改造的示例，不是 OpenSpec 内置的集成。请使用明确的 issue 或 PR 链接。Apply 完成不代表工作已验证或已合并，归档也不一定意味着已经上线。

使用生命周期动作并不需要集成。例如，可以配置一个归档后的可选交接动作：

```text
/openspec Help me set up a lifecycle action that offers to draft a release-note entry after archiving a change. If I accept, draft it from the archived artifacts for my review without publishing anything.
```

<a id="h-lifecycle-actions-writing-effective-actions"></a>
#### 写出有效的动作

- **保持动作聚焦**：写明预期结果、要用的工具或证据、以及何时跳过。避免大范围评审或与正常工作流重复的指令。
- **处理缺失输入和失败**：说明 issue 未关联、工具不可用、检查失败时该怎么做，并指明是继续还是询问用户。
- **让动作可安全重复**：写入前先检查当前状态，避免重复评论或重复链接，绝不无意中把 issue 往回移。

例如，别写"更新 issue"，而写"找到关联的 issue。若处于 Todo，则移到 In Progress。其他状态保持不变。报告任何失败的更新。"

如果动作需要运行现成的脚本，把命令和处理其输出的说明写进 `instructions`。智能体会用它可用的工具来跑，没有单独的 `command:` 字段。

<a id="h-lifecycle-actions-good-to-know"></a>
#### 需要知道的事

- **执行**：动作是给智能体的指令，不是后台任务，也不保证事件一定送达。`openspec new change`、`openspec archive` 这类直接 CLI 命令不会运行动作。
- **强制力**：动作可以要求智能体暂停或报告失败，但 OpenSpec 不会把动作结果当作策略闸门来强制执行。对必须独立于智能体运行、或必须阻止合并的检查，请用 CI。
- **重复与中断的运行**：恢复 Apply 或重访已完成工作时，动作可能再次运行。OpenSpec 不跟踪动作执行，也不会自动重试失败的更新。恢复一个已有变更不会重放 Create 动作，创建失败会跳过 `change.create.completed`。
- **配置**：工作流使用其初始指令读取时拿到的动作列表，配置改动在下一次操作生效。用 `openspec lifecycle actions` 诊断无效配置；返回的 lifecycle 错误会阻止相关编辑。
- **预设**：如果变更使用某个[预设](#p-presets)，预设的动作先于项目的动作运行。同名动作不能同时存在于两处。

升级 OpenSpec 后，运行 `openspec update` 刷新技能。

确切语法和校验规则见[配置参考](#h-configuration-config-yaml-lifecycle)，各操作的具体行为见 [CLI 参考](#h-cli-openspec-instructions)。

在建自己的工作流？定义一个 `custom.` hook，然后用 [`openspec lifecycle actions --at <hook>`](#h-cli-openspec-lifecycle-actions) 从你自己的技能或编排器取回其动作。

<a id="p-customize-schemas"></a>

### 自定义 Schema

Schema 定义一个变更提案会产出什么：哪些产物、以什么顺序、基于哪些模板。例如默认的[内置 schema `spec-driven`](#p-schemas-spec-driven)大致按以下顺序产出四个产物，后一个建立在前一个之上：

```
proposal → specs → design → tasks
```

当你希望这些变成不同的文档——数量更少、名字不同，或结构不同——就分叉一个 schema。

<a id="h-customize-schemas-where-schemas-live"></a>
#### Schema 放在哪里

OpenSpec 按顺序在三个位置查找 schema，使用找到的第一个：

1. **你的项目**：`openspec/schemas/`，随仓库提交，团队所有人都拿得到。
2. **你的机器**：macOS 和 Linux 上是 `~/.local/share/openspec/schemas`（若设置了 `$XDG_DATA_HOME` 则在其下），Windows 上是 `%LOCALAPPDATA%\openspec\schemas`。这里的 schema 在你工作的每个项目中都可用。
3. **软件包**：内置 schema（如 `spec-driven`）随 openspec 自身一起发布。

同一个名字可以存在于多处，越具体的位置优先。`openspec schema which` 会显示正在使用哪一份：

```
$ openspec schema which spec-driven
Schema: spec-driven
Source: project
Path: /your-project/openspec/schemas/spec-driven

Shadows:
  package: .../openspec/schemas/spec-driven
```

<a id="h-customize-schemas-whats-in-a-schema"></a>
#### Schema 里有什么

一个 schema 由一组普通文件定义：一个声明产物的 schema.yaml，以及每个产物各自的模板。内置的 `spec-driven` 如下：

```
spec-driven/
├── schema.yaml
└── templates/
    ├── proposal.md
    ├── spec.md
    ├── design.md
    └── tasks.md
```

- **schema.yaml**：声明每个产物、它生成的文件、起始模板、先决依赖，以及智能体创建它时收到的指令。每个字段的契约见 [schema.yaml](#p-schemas-schema-yaml)。
- **templates/**：每个产物一份 markdown 骨架，由智能体填充。

以下是 schema.yaml 中 tasks 产物的条目（已裁剪）：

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

内置 schema 随 openspec 包一起发布，因此你从不就地编辑它们。要拿到自己的副本，请分叉。

<a id="h-customize-schemas-creating-your-own-custom-schema"></a>
#### 创建自己的自定义 schema

拿到自己的 schema 有两种方式：

1. **分叉现有 schema** 并编辑副本。当某个现有 schema 接近你的需求时从这里开始，因为它里面的一切本来就能用。
2. **从零开始**，当没有一个合适的，用 `openspec schema init` 搭一个空 schema。

<a id="h-customize-schemas-fork-an-existing-schema"></a>
##### 分叉现有 schema

1. 在项目根目录分叉你想作为起点的 schema：

   ```console
   $ openspec schema fork spec-driven

   Note: Schema commands are experimental and may change.
   ✔ Forked 'spec-driven' to 'spec-driven-custom'

   Source: .../openspec/schemas/spec-driven (package)
   Destination: /your-project/openspec/schemas/spec-driven-custom
   ```

   传第二个参数可指定名字（`openspec schema fork spec-driven team-flow`）。名字用 kebab-case。

2. 编辑副本：schema.yaml 和模板。改什么见[编辑你的分叉](#h-customize-schemas-editing-your-fork)。

3. 校验：

   ```bash
   openspec schema validate spec-driven-custom
   ```

   这是唯一能在你做到一半变更之前发现 schema 坏掉（模板缺失、YAML 有误、依赖成环）的命令。

4. 在 openspec/config.yaml 中让项目指向它。这一步要你自己做，因为 fork 不会碰 config.yaml：

   ```yaml
   schema: spec-driven-custom
   ```

5. 此后新的变更提案都遵循你的 schema。更早创建的变更仍沿用开始时的 schema。

要在不碰 config.yaml 的情况下处处替换默认值，就分叉成同名：`openspec schema fork spec-driven spec-driven`。你的项目副本随后会遮蔽内置版本，如 [Schema 放在哪里](#h-customize-schemas-where-schemas-live)所述。

<a id="h-customize-schemas-start-from-scratch"></a>
##### 从零开始

`openspec schema init` 会搭一个新 schema，而不是复制一个：

```console
$ openspec schema init lite --description "Lite flow" --artifacts proposal,tasks

✔ Created schema 'lite'
Schema created at: /your-project/openspec/schemas/lite
Artifacts: proposal, tasks
```

脚手架很简陋。产物只能来自内置的那四个 id，生成的模板不带任何指令，所以在你自己写之前，智能体得到的指引较少。之后分叉流程的步骤照旧：校验，再让 config.yaml 指向它。

<a id="h-customize-schemas-editing-your-fork"></a>
#### 编辑你的分叉

分叉里有两类文件可改：

- **templates/** 改变每份文档的骨架。给 tasks 模板加一个章节，此后每个新 tasks.md 都自带它。第一行要保留 `#` 标题：产物会继承它，因此每个生成文件打开时都是带标题的文档。
- **schema.yaml** 改变工作流本身：有哪些产物、各自的前置依赖，以及智能体创建它时得到的指令。

例如，要去掉设计文档、走更精简的流程：

1. 从 schema.yaml 删除 `design` 条目。
2. 从 `tasks` 的 `requires` 列表里移除 `design`。
3. 校验：

   ```console
   $ openspec schema validate spec-driven-custom

   ✓ Schema 'spec-driven-custom' is valid
   ```

跳过第 2 步，校验就会抓到：

```console
✗ Schema 'spec-driven-custom' has errors:
  error: Invalid dependency reference in artifact 'tasks': 'design' does not exist
```

每次手改之后都要校验。否则坏掉的 schema 会在变更做到一半时暴露出来——某个工作流要求一个并不存在的文件。和 config.yaml 一样，schema 改动在下一次运行时到达智能体。

<a id="h-customize-schemas-a-fork-is-a-snapshot"></a>
#### 分叉是一份快照

`openspec update` 会刷新已安装的技能，且从不触碰 `openspec/schemas/`。你的分叉会一直按你留下的样子工作，这也意味着当内置 schema 演进时，它不再获得改进。之后想吸收这些改进，就以新名字再分叉一次内置版本，把差异移植过去。

<a id="h-customize-schemas-sharing-schemas"></a>
#### 共享 schema

共享 schema 就是复制它的文件夹。

- **与团队共享**：提交 `openspec/schemas/`，仓库里的每个人都用得上。
- **跨自己的项目共享**：把文件夹放到 [Schema 放在哪里](#h-customize-schemas-where-schemas-live)提到的用户级目录。
- **来自社区**：浏览[自定义 schema 示例](#h-community-custom-schema-examples)。复制一份到 `openspec/schemas/<name>`，它就像你自己写的一样可用。

我们正在做 schema 注册表（公开与私有），以便按名字安装 schema，而不必手工复制。

<a id="p-presets"></a>

### 预设（Presets）

预设是一个 YAML 文件，承载一套 OpenSpec 配置：一个 schema，加上任意的 context、rules、操作指引和生命周期动作。你把预设集中放在一个地方，称为预设集合（preset collection），再从每个使用它们的项目里链接过去。

> [!IMPORTANT]
> 在链接预设之前，项目里的每个人都必须先[更新 OpenSpec](#p-installation)，CI 也一样。旧版本会静默忽略这个链接，不给任何警告。

<a id="h-presets-create-a-preset"></a>
#### 创建预设

如果你的项目已经有了想要的配置，就把它变成预设；否则自己写一份。

<a id="h-presets-use-your-projects-setup"></a>
##### 用项目现有配置

在项目中运行，参数为预设名和预设集合的文件夹：

```bash
openspec preset extract strict-tdd ../openspec-presets
```

OpenSpec 会做三件事：

- 把你的 `rules`、`operations`、`lifecycle` 和默认 schema 移进预设。
- 把该预设链接到你的项目。
- 如果进行中的变更用的是那个 schema，把它们也切换到预设。

你的 `context` 仍留在项目里。

<a id="h-presets-write-one-yourself"></a>
##### 自己写一份

**1. 创建预设集合。** 它是一个文件夹，预设放在 `presets/` 下：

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

只有当某个预设用到[你自己的 schema](#p-customize-schemas)时，才需要 `schemas/`。

**2. 编写预设。** 格式与 `config.yaml` 相同：

```yaml
schema: spec-driven

rules:
  tasks:
    - Write a failing test before each implementation task
```

文件名就是预设名，用 kebab-case。每个预设都必须设置 `schema`。

<a id="h-presets-link-a-preset"></a>
#### 链接预设

> [!WARNING]
> 链接之前先读一遍预设。你的智能体会遵循它的指令，并且会不经询问就运行其中 `auto` 模式的生命周期动作。

在项目中运行，参数为预设名和预设集合的仓库：

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets
```

这会按该仓库最新提交把预设加进 `openspec/config.yaml`：

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd]
```

提交这个文件。项目里的每个人都会拿到同一版本的预设。

[配置参考](#h-configuration-config-yaml-presets)解释了每个字段。

<a id="h-presets-try-a-preset-before-you-share-it"></a>
##### 分享前先试用预设

从本机某个文件夹链接它：

```bash
openspec preset add strict-tdd ../openspec-presets
```

对预设的修改会在下一条命令生效。

`config.yaml` 会从自己所在目录记下该文件夹的相对路径，例如 `../../openspec-presets`。如果你给的是绝对路径，记下的就是绝对路径。

预设准备好后，把预设集合推到 git 仓库，再用仓库 URL 重新运行 `openspec preset add`，这样链接对同事也有效。

<a id="h-presets-update-presets"></a>
#### 更新预设

把项目切到预设的最新版本：

```bash
openspec preset update
```

这会更新 `openspec/config.yaml`，并打印改动内容，方便你放进 PR。进行中的变更也会使用新版本。

如果要链接的预设是在你链接之后才加入预设集合的，先执行 update：`openspec preset add` 只在项目当前链接的那个提交上找预设。

<a id="h-presets-get-presets-on-another-machine"></a>
#### 在另一台机器上获取预设

OpenSpec 会替你下载预设。同事拉取你的项目后，下一条 OpenSpec 命令就会下载它所链接的预设集合。

- **私有仓库**：OpenSpec 使用你已有的 Git 凭据。
- **CI**：如果预设集合是私有的，给该任务读取权限，例如用 deploy key。
- **沙箱中的智能体**：如果智能体不能联网，在你自己的终端里运行 `openspec list` 来下载预设。
- **没有网络**：改为把该仓库的一个克隆作为本地文件夹来链接。

<a id="h-presets-choose-a-preset-for-a-change"></a>
#### 为某个变更选择预设

新变更使用你链接的第一个预设：

```bash
openspec new change add-login
```

要用另一个，就点名：

```bash
openspec new change add-login --preset lightweight-tdd
```

不用任何预设，就改为指定 schema：

```bash
openspec new change add-login --schema spec-driven
```

变更会一直保留它的预设，直到被归档。要看它用的是哪个，运行 `openspec status --change add-login`：

```
Change: add-login
Schema: spec-driven
Preset: strict-tdd
```

变更还在用某个预设时，别解除链接。作用于该变更的命令会停摆，直到你重新链接该预设。

<a id="h-presets-combine-a-preset-with-your-projects-settings"></a>
#### 预设与项目设置的合并

一个变更同时使用其预设的设置和项目的设置：

| 设置 | 变更得到什么 |
| --- | --- |
| `schema` | 预设的 |
| `context` | 先预设，后项目 |
| `rules` | 先预设，后项目 |
| `operations` | 先预设，后项目 |
| `lifecycle` | 先预设的动作，后项目的 |

没有预设的变更只使用项目的设置。

给每个生命周期动作起独一无二的名字。如果预设和项目用了同一个名字，智能体会停下来告诉你。运行 `openspec lifecycle actions` 可查看全部动作。

<a id="h-presets-stop-using-presets"></a>
#### 停止使用预设

**1. 保留 schema。** 如果进行中的某个变更使用了预设集合里的 schema，把该 schema 的文件夹复制到项目的 `openspec/schemas/`。

**2. 切换变更。** 在每个进行中变更的 `.openspec.yaml` 里，把 `preset` 换成 `schema`：

```yaml
schema: spec-driven
```

**3. 解除链接。** 从 `openspec/config.yaml` 移除 `presets`。想保留预设里其他设置的，把它们复制进该文件。

## 多仓库（beta）

<a id="p-stores"></a>

### Stores（beta）

OpenSpec 通常位于单个仓库里：一个 `openspec/` 文件夹放在它所规划的代码旁边。Store 会把这个文件夹搬进独立的仓库，让多个代码仓库共享它。

在每台机器上完成一次性设置后，`status`、`new change`、`archive` 之类的命令就能从任意目录作用于该 store。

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

你用 git 共享 store，方式和共享代码一样：自己提交、推送、拉取、评审。Spec 和变更也像代码一样拥有分支和 PR。

<a id="h-stores-when-you-need-one"></a>
#### 什么时候需要

用 store 有两个常见理由：

- **前后端分属不同仓库**：一个功能同时触及两边，计划需要单一归宿，而不是两半。

  ```
        shop-plans  (store)
        └── openspec/changes/add-discounts/    one plan for the feature
                  ▲
        ┌─────────┴─────────┐
        │                   │
    storefront             api
  (frontend repo)     (backend repo)
  ```

- **一个产品、多个客户端仓库**：Android、iOS 和 Web 各自从自己的仓库发版，但共享同一套预期行为。Spec 描述的是行为而非实现，因此一份 spec 服务三者。

  ```
          product-specs  (store)
          └── openspec/specs/checkout/spec.md    the expected behavior
                    ▲
      ┌─────────────┼─────────────┐
      │             │             │
  android-app    ios-app       web-app
  (code repo)   (code repo)   (code repo)
  ```

可以有多个 store，不过我们建议数量尽量少。

<a id="h-stores-set-up-a-store"></a>
#### 搭建 store

一个人创建 store，其他人再各自加入。

1. **创建 store**（一个人，每个团队一次）。运行 `openspec store setup` 并按提示回答：

   ```bash
   # run from anywhere; it asks what to create and where
   openspec store setup
   ```

   它会问三个问题：

   - **Store name**：`team-plans`
   - **Where should this store live?**：预填 `~/openspec/<name>`，回车接受或输入别的路径
   - **Create this store?**：展示将要创建的内容，回答 `Yes`

   然后报告创建结果：

   ```yaml
   Store ready: team-plans
   Location: ~/openspec/team-plans
   OpenSpec root: ready
   Registry: registered

   Next: run normal OpenSpec commands against this store, for example:
     openspec new change <change-id> --store team-plans
   Share this store by committing and pushing it like any Git repo.
   ```

2. **推到 git 托管服务。** 先在你的托管服务上创建空的 `team-plans` 仓库。Setup 不会添加 git remote，因此先把 store 连到该仓库，再推送：

   ```bash
   # connect the store to the empty repo on your git host
   cd ~/openspec/team-plans
   git remote add origin git@github.com:acme/team-plans.git

   # publish it
   git push -u origin main
   ```

3. **加入 store**（每位同事，每台机器一次）：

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

   注册是告诉你的机器这个 store 在哪。store 的名字早已提交在其中，位于 `.openspec-store/store.yaml`。Setup 已经注册了创建者的副本，所以只有克隆来的副本需要这一步。

4. **确认生效**，从任意目录：

   ```bash
   # any OpenSpec command reaches the store by name
   openspec status --store team-plans
   ```

   ```yaml
   Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
   No active changes. Create one with: openspec new change <name> --store team-plans
   ```

<a id="h-stores-types-of-setups"></a>
#### 三种配置形态

OpenSpec 有三种配置形态，本页余下部分使用这些名称：

- **repo-local**：OpenSpec 在你的仓库里，不用 store。默认方式。
- **store-only**：你的仓库不保留自己的 spec 或变更，一切都在 store 里。
- **store-optional**：项目有自己的 `openspec/` 文件夹，同时按需要也能访问 store。

<a id="h-stores-the-default-openspec-inside-your-repo-repo-local"></a>
##### 默认：OpenSpec 在仓库里（`repo-local`）

`openspec init` 把 `openspec/` 文件夹放在代码旁边，该仓库的 spec 和变更就在其中，不涉及 store。这是[设置项目](#p-setup)教的方式，大多数项目永远不需要别的。

```
web-app  (code repo)
└── openspec/
    ├── specs/
    └── changes/
```

<a id="h-stores-openspec-outside-your-repo-in-a-store-store-only"></a>
##### OpenSpec 在仓库之外、store 之中（`store-only`）

仓库不保留自己的 spec 或变更。它所规划的一切都在 store 里，仓库配置中的一行把两者连起来。

当一个团队构建所有仓库、并在一处做规划时很常见。[上面的例子](#h-stores-when-you-need-one)都是这个形态。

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

<a id="h-stores-openspec-in-your-repo-and-in-a-store-store-optional"></a>
##### OpenSpec 同时在仓库和 store 里（`store-optional`）

仓库对自身工作仍是 repo-local，而 store 存放共享的 spec 和变更。在仓库内，OpenSpec 使用项目的 `openspec/` 文件夹，只有在你传 `--store` 时才访问 store。

当一个仓库在 store 出现之前就在用 OpenSpec，或一个基本独立的仓库只是偶尔触及共享工作时，很常见。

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

仓库可以先是 repo-local，之后再把 spec 和变更搬进 store，做法见[把仓库的 spec 和变更移进 store](#h-stores-move-a-repos-specs-and-changes-into-the-store)。

<a id="h-stores-where-artifacts-get-created-when-using-stores"></a>
#### 使用 store 时产物创建在哪里

使用 store 时，OpenSpec 还得决定产物创建在哪里，这取决于你的配置形态：

- **store-only**（项目只往 store 写）：所有产物都在 store 中创建。下面的 `store:` 一行记录了这一点。
- **store-optional**（项目有自己的 `openspec/` 文件夹，同时也用 store）：产物创建在你的项目中，除非你在请求里点名 store，或针对该变更传 `--store`。此后你的智能体会在工作流余下环节带上这个标志。

OpenSpec 把产物写到两个地方之一：项目的 `openspec/` 文件夹，或 store 的。按以下顺序挑选，先适用者胜出：

1. **命令上的 `--store <id>`**：选中指定的 store。OpenSpec 先使用该 store 当前的 checkout，需要时用项目的[专属 checkout](#h-stores-using-stores-with-git-worktrees)，否则用已注册的 checkout。若所需的专属 checkout 不可用，命令失败。
2. **项目的 `openspec/` 文件夹**：如果项目有自己的 `specs/` 或 `changes/` 文件夹，就用它们。
3. **项目里的 `store:` 行**：store-only 项目记录其 store 的方式。
4. **机器上的 `defaultStore`**：以上都不适用时的兜底。

如果都不适用而你又注册了 store，命令会失败并列出它们。当某个 store 的 id 与你仓库 `origin` remote 中的仓库名相同时，报错会点出该 store 以及选中它所需的 `store:` 行。OpenSpec 从不自行按名字挑 store，因为不同组织下的仓库可能同名。

OpenSpec 选中某个 store 时，会在命令输出前打印 `Using OpenSpec root: ...`。

<a id="h-stores-the-store-line-store-only-projects"></a>
##### `store:` 行（store-only 项目）

在项目的 `openspec/config.yaml` 中声明 store：

```yaml
# web-app/openspec/config.yaml
store: team-plans
```

此后你或智能体在项目里运行的命令都使用 store，无需输入标志：

```bash
# inside web-app, connected
openspec status
```

```yaml
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
No active changes. Create one with: openspec new change <name> --store team-plans
```

- **没有这一行**：在 store-only 项目里运行普通命令，OpenSpec 会报错并列出已注册的 store。
- **提交它**：克隆你项目的同事也会得到 store 设置。使用默认的共享 checkout 时，他们需要在自己机器上注册该 store（[搭建 store 的第 3 步](#h-stores-set-up-a-store)）。独立 checkout 见[配合 Git worktree 使用 store](#h-stores-using-stores-with-git-worktrees)。
- **与真实文件夹并存**：如果项目同时有 `specs/` 或 `changes/` 文件夹，OpenSpec 会用它们，并带警告忽略这一行。

<a id="h-stores-install-integrations-in-a-store-only-repo"></a>
##### 在 store-only 仓库里安装集成

从代码仓库根目录运行 init，即可安装 AI 工具集成文件，而不会把规划搬回该仓库：

```bash
# inside web-app, at the repository root
openspec init --scope project --tools claude
```

- **集成文件**：写在代码仓库里。不带 `--scope project` 时，新配置会把技能装到你的机器上，仓库里什么都没有。
- **`openspec/config.yaml`**：逐字节保留，包括 `store:` 行。
- **`openspec/specs/` 和 `openspec/changes/`**：不会在代码仓库中创建。

在代码仓库的子目录里，OpenSpec 会拒绝这条命令，请从仓库根目录运行。

这里也会拒绝 `--language`，因为语言属于外部 store 的配置。请在 store 根目录运行 init，或直接编辑那份配置。

<a id="h-stores-using-stores-with-git-worktrees"></a>
##### 配合 Git worktree 使用 store

默认情况下，store-only 项目的 Git worktree 共用同一个 store checkout。在 `web-app` 里分别处理 `feat/auth` 和 `feat/billing` 的两个智能体，可能都在编辑 `team-plans` 的 `main` 上的 spec 和变更。

**共享 store checkout（默认）**

```
web-app worktrees                Store checkout

Session A (feat/auth)    ──┐
                           ├── team-plans (main)
Session B (feat/billing) ──┘
```

使用专属 checkout 后，每个 worktree 可以有自己的 store checkout，你的智能体就能在两个仓库里各用不同分支。

**专属 store checkout**

```
web-app worktrees                Store checkouts

Session A (feat/auth)    ───── team-plans (feat/auth)

Session B (feat/billing) ───── team-plans (feat/billing)
```

store 分支不一定要与代码分支一致，由你或智能体选择用哪些分支。

<a id="h-stores-enable-dedicated-checkouts"></a>
###### 启用专属 checkout

项目 `openspec/config.yaml` 中的 `checkout` 设置有两个取值：

| 值 | 使用哪个 store checkout？ |
| --- | --- |
| `shared`（默认） | 机器上注册的那个 checkout。 |
| `dedicated` | 为该 worktree 或 clone 建立的 checkout。 |

省略 `checkout` 或写成 `store: team-plans` 都保持共享 checkout。

要用专属 checkout，先[升级 OpenSpec 并刷新智能体技能](#h-installation-updating)，运行 `openspec update` 刷新技能。更早的 CLI 版本不支持 `store:` 的映射形式。

然后在代码仓库里设置并提交：

```yaml
# web-app/openspec/config.yaml
store:
  id: team-plans
  checkout: dedicated
```

照常让智能体 propose、apply、archive 变更即可。它第一次在某个 worktree 或 clone 里使用 OpenSpec 时，会建立一个 store checkout。OpenSpec 会为该目录记住这个 checkout，因此同一目录下的新会话会复用它。

如果建立失败，或先前绑定的 checkout 不见了，智能体会报告问题。OpenSpec 不会退回共享 checkout。

<a id="h-stores-working-with-dedicated-checkouts"></a>
###### 使用专属 checkout

你和你的智能体照旧在 store 仓库里提交、拉取、推送、合并变更。OpenSpec 不负责同步仓库，也不清理 checkout。

**移除 worktree 之前**：让智能体检查其 store checkout 里是否有未提交或未推送的改动并保留下来。如果 store checkout 位于 worktree 内部，移除 worktree 会把它一起删掉。

想手动选择或更改 checkout，见 [`openspec store bind`](#h-cli-openspec-store-bind) 和 [`openspec store unbind`](#h-cli-openspec-store-unbind)。

<a id="h-stores-defaultstore-on-your-machine"></a>
##### 机器上的 `defaultStore`

如果你所有项目都用同一个 store，设一次即可。当找不到标志、本地 `openspec/` 文件夹或 `store:` 行时，OpenSpec 会退回到它：

```bash
# use team-plans whenever nothing else names a store
openspec config set defaultStore team-plans

# undo it
openspec config unset defaultStore
```

**始终作用于本地的命令**：`init`、`update`、`templates`、`schemas` 以及 `openspec schema` 子命令只作用于当前目录，且不接受 `--store`。

<a id="h-stores-move-a-repos-specs-and-changes-into-the-store"></a>
#### 把仓库的 spec 和变更移进 store

把一个仓库从 repo-local 变成 store-only：

1. 把仓库 `openspec/specs/` 和 `openspec/changes/` 里的全部内容，移到 store 中同名文件夹。
2. 删掉现在已空的文件夹，使仓库的 `openspec/` 只剩 `config.yaml`。
3. 在该 `config.yaml` 中加上 `store:` 行。

此后在仓库里运行 `openspec status` 会以 `Using OpenSpec root: team-plans` 开头。

<a id="h-stores-work-in-the-store"></a>
#### 在 store 中工作

无论对你还是对智能体，工作流都不变：propose、apply、archive 照旧运行。唯一区别是产物创建在哪里，[上一节](#h-stores-where-artifacts-get-created-when-using-stores)已说明。

在 store-only 仓库里创建变更，它会落到 store 中：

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

- **去哪了**：进 store 仓库，而不是你的代码旁边。
- **如何共享**：在你提交并推送 store 仓库之前，该变更只存在于你的 checkout 中；同事拉取后才能看到。工作流写下的每个产物同理。
- **文档里的路径**：凡是文档展示 `openspec/` 路径的地方，在 store 配置下指的都是 store 里的那个。

当产物出现在你没料到的地方时，`openspec doctor` 会在不做任何改动的前提下检查配置，并为每个发现打印修复办法：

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

`openspec context` 会列出当前目录所关联的根和 store，适合只想看同样信息、不做检查时用。

想在一个编辑器窗口里同时打开 store 和某个仓库，让智能体能读到两边，见 [Worksets（beta）](#p-worksets)。

<a id="h-stores-read-specs-from-another-store"></a>
#### 读取另一个 store 的 spec

仓库可以保留自己的 `openspec/` 文件夹，同时让智能体读取另一个 store 的 spec。在仓库的 `openspec/config.yaml` 中用 `references:` 声明该 store：

```yaml
# api-server/openspec/config.yaml
references:
  - team-plans
```

引用是只读的。你的工作仍留在自己的仓库，引用只改变智能体被告知的内容。OpenSpec 从被引 store 的已注册 checkout 读取，即使你的项目用的是专属 checkout。

工作流创建产物时，其指令中会多出一份被引 store 的 spec 索引，每条带一行摘要和精确的获取命令：

```xml
<referenced_stores>
<!-- Read-only upstream context. Fetch what you need; cite what you use. -->
Store team-plans (/Users/you/openspec/team-plans):
  - payments: Rules for charging and refunding customers.
  Fetch: openspec show <spec-id> --type spec --store team-plans
</referenced_stores>
```

引用还可以带上该 store 的克隆 URL，供尚未拥有该 store 的机器使用：

```yaml
references:
  - team-plans
  - { id: design-system, remote: "git@github.com:acme/design-system.git" }
```

声明了 URL 后，`openspec doctor` 会把"缺失的 store"变成可直接粘贴的修复命令：

```yaml
# output wrapped to fit
References
  - team-plans: ok (/Users/you/openspec/team-plans)
  - design-system: Referenced store 'design-system' is not registered on this machine.
    Fix: git clone -- git@github.com:acme/design-system.git '/Users/you/openspec/design-system' &&
         openspec store register '/Users/you/openspec/design-system' --id design-system
```

<a id="h-stores-beta-limits"></a>
#### Beta 限制

- **形态可能变化**：命令名、标志和文件格式可能在发行版之间变动。升级后请重读本页。
- **刻意不做同步**：OpenSpec CLI 不会 clone、pull 或 push 你的 store。checkout 过时，spec 就一直是旧的，直到你 pull；引用也只从磁盘上现有的内容读取。
- **每个 store 名只能有一个已注册 checkout**：把一个已注册的名字再注册到第二个文件夹会失败，并提示先运行 `openspec store unregister`。专属 checkout 无需注册。

<a id="p-worksets"></a>

### 工作集（Worksets，beta）

使用 store 时，智能体所需的上下文分散在不同文件夹里：spec 和变更在 store 中，代码在各个仓库里。在某个仓库中启动的智能体只能读取和检索该仓库，别的一概看不到，于是它只能凭半张图工作。

Workset 就是 OpenSpec 为此提供的工具。workset 是一份保存在本机、有名字的文件夹清单，你可以一起打开它们。本页假设 store 已经搭好并在这台机器上注册过，相关步骤见 [Stores（beta）](#p-stores)。

<a id="h-worksets-how-it-works"></a>
#### 工作原理

- **它是什么**：一份具名的文件夹清单，只保存在你的机器上。不会向成员文件夹里写任何东西，也不会提交任何内容。
- **打开时做什么**：OpenSpec 依据清单生成一个 `.code-workspace` 文件，并用编辑器打开它。所有成员文件夹共处一个窗口。
- **你得到什么**：编辑器的搜索，以及你在这个窗口里运行的任何智能体，都能读取所有成员文件夹。智能体可以在一次会话里同时检索 store 的 spec 和仓库的代码。
- **它不改变什么**：命令使用哪个 `openspec/` 文件夹不受影响，仍遵循[使用 store 时产物创建在哪里](#h-stores-where-artifacts-get-created-when-using-stores)。

<a id="h-worksets-set-it-up"></a>
#### 配置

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

2. 每次开始工作时**打开它**：

   ```bash
   # open every member in one VS Code window
   openspec workset open platform
   ```

`openspec workset list` 显示已保存的内容，`openspec workset remove <name>` 删除某个 workset 且不动成员文件夹：

```yaml
platform  (opens in VS Code)
  web-app     /Users/you/src/web-app
  team-plans  /Users/you/openspec/team-plans
```

<a id="h-worksets-use-it-one-change-two-folders"></a>
#### 实战：一个变更，两个文件夹

假设 `add-login` 变更放在 `team-plans` store 里，对应代码在 `web-app`。打开 `platform` workset，让智能体实现这个变更。在同一个会话里它可以：

- 读取 `team-plans/openspec/changes/add-login/` 及旁边的 spec
- 编辑 `web-app/` 里的代码
- 在 `web-app` 内运行 `openspec` 命令

没有 workset 时，智能体只能看到启动时所在的那个文件夹。

<a id="h-worksets-tools-out-of-the-box"></a>
#### 开箱可用的工具

- **VS Code**（`--tool code`）和 **Cursor**（`--tool cursor`）：内置支持，各自会打开一个包含所有成员文件夹的窗口。
- **终端里的 Claude Code 和 Codex**：作为 workset 打开器暂时禁用，相关流程正在重做。`--tool claude` 或 `--tool codex` 会报错说明这一点，并指引你改用 VS Code 或 Cursor。
- **其他编辑器**：在 [CLI 设置（config.json）](#p-configuration-config-json)的 `openers` 键下添加。

## 参考

<a id="p-skills"></a>

### 技能（Skills）

<!-- Drafted 2026-08-11 via one subagent per entry, each verifying every claim against
its workflow template in src/core/templates/workflows/; assembled and uniformity-passed
by the main session. Terminology: "change proposal", never bare "change" (user call,
2026-08-11). Shape (user-reviewed): intro bullets define Core/Optional, then ONE index
table (Skill / Job / Type) and a flat run of H2 entries matching
cli.md's shape - no group sections. Recipe per entry: one-line job sentence, then a
two-column key-value table (header row "Contract | Description", uniform across
entries) holding the pure input/output contract,
one row per fact: Arguments (what you pass; each cell self-contains its
optional/ambiguous behavior) / Creates (exact paths written; always states the code
boundary) / Response (what the agent reports back and where it stops). No judgment
rows: no when-to-use beyond the job sentence, no Not-for routing, no guide links
(guides link here, not the reverse). The ff job says "create a change proposal"
because its template unconditionally scaffolds a new one (redirects if the name
exists), contradicting the old "remaining artifacts" framing. Paths shown are the
default single-repo layout, stated without a caveat: reference pages state defaults,
and the store-moves-the-planning-home fact is multi-repo/stores.md's to teach (the
per-tool command spelling story likewise stays with setup.md and supported-tools.md;
user cut the NOTE carrying both, 2026-08-11). H2 entries double as the site's
right-rail TOC and the anchors guides deep-link. No frontmatter in source: sync-docs.mjs lifts H1 to title and the > line to
description (README pins the > line verbatim in its page index). Deliberately
excluded, each with an owner elsewhere: per-tool command spellings and syntax
(reference/supported-tools.md), example transcripts (quickstart and guides), tips and
when-to-use judgment (guides own it), troubleshooting (help/troubleshooting.md),
legacy /openspec:* commands (help/legacy/migration.md). Source: old docs/commands.md
maps here per sources.md; its unsupported claims (apply "runs tests", bulk-archive
name arguments, fixed tasks.md filename) were checked against templates and dropped.
Skill names from WORKFLOW_TO_SKILL_DIR (src/core/profile-sync-drift.ts) and the
templates in src/core/templates/workflows/; core set src/core/profiles.ts:14. "Optional"
is the docs' set label (was "Expanded"; renamed 2026-08-12: the product's only stored
profile values are core and custom, so "expanded" reads as a third profile). -->

每个技能是一个文件夹。智能体先读它的 `SKILL.md`。有些技能还带一个 `references/` 文件夹存放更细的内容；只有当任务需要时，智能体才会打开某份 reference，因此技能能装下更多信息而不挤占智能体的上下文。`openspec update` 会让文件夹里的每个文件保持最新。

技能分为两个集合：

- **Core（核心）**：默认安装，构成主规划闭环。
- **Optional（可选）**：只有你通过 [Profiles](#p-profiles) 添加时才安装。

`openspec` 路由器不属于任何一个集合，每个 profile 都会带它。

每个技能都假定项目已经在用 OpenSpec。在第一步写操作之前，技能会检查是否已解析出根；没有根时怎么处理，取决于它是怎么被触发的：

- **自动选中**：智能体自行挑了这个技能，你并没有点名 OpenSpec。它会放下 OpenSpec，按没装 OpenSpec 时那样正常回答你的请求。
- **显式的 OpenSpec 请求**：你点名了 OpenSpec 或按名字调用了技能。它会在写入前停下并询问如何继续：在这里运行 `openspec init`、用 `--store <id>` 指向某个 store，或者不用 OpenSpec 继续。它等待你的回答。

按名字调用技能永远属于第二种情况。若项目的 `openspec/config.yaml` 指向一个本机无法解析的 store（未注册，或 `store:` 行格式有误），不视为未初始化：技能会停下并显示 store 错误及其修复办法。两种情况下技能都不会自行创建 `openspec/` 目录。下面各条目描述的是根已就位后每个技能做什么。

| 技能 | 职责 | 类型 |
|---|---|---|
| [openspec](#h-skills-openspec) | 路由器。什么都可以问，它要么回答，要么把请求交给合适的技能 | 始终安装 |
| [openspec-explore](#h-skills-openspec-explore) | 在变成变更提案之前把想法想透 | Core |
| [openspec-propose](#h-skills-openspec-propose) | 一步创建变更提案及其全部规划产物 | Core |
| [openspec-apply-change](#h-skills-openspec-apply-change) | 实现变更提案的任务 | Core |
| [openspec-update-change](#h-skills-openspec-update-change) | 修订变更提案的计划 | Core |
| [openspec-sync-specs](#h-skills-openspec-sync-specs) | 把变更提案的 spec 更新合并进 `specs/` | Core |
| [openspec-archive-change](#h-skills-openspec-archive-change) | 把已完成的变更提案移入归档 | Core |
| [openspec-new-change](#h-skills-openspec-new-change) | 以空脚手架开始一个变更提案 | Optional |
| [openspec-continue-change](#h-skills-openspec-continue-change) | 一次创建一个规划产物 | Optional |
| [openspec-ff-change](#h-skills-openspec-ff-change) | 一次创建变更提案及实现所需的全部规划产物 | Optional |
| [openspec-verify-change](#h-skills-openspec-verify-change) | 检查实现是否与计划一致 | Optional |
| [openspec-bulk-archive-change](#h-skills-openspec-bulk-archive-change) | 一次归档多个变更提案 | Optional |
| [openspec-onboard](#h-skills-openspec-onboard) | 完整走一遍真实变更提案来学习工作流 | Optional |

下面每个条目都会点名负责下一步的技能。技能的内容不随 profile 变化，因此不能假定下一个技能一定存在。某一步属于另一个技能时，它要么在运行时检查（"若安装了该技能，否则……"），要么按 CLI 打印的恢复步骤处理。你能拿到哪个集合由 [Profiles](#p-profiles) 决定。

<a id="h-skills-openspec"></a>
#### openspec

路由器，是通往 OpenSpec 一切能力的单一入口。不知道该用哪个技能时就从这里开始，什么都可以问。它检查项目状态，然后回答，或把请求交给负责该事的技能。模型单干时只能去猜 OpenSpec 的文件夹和命令，路由器给了它这张地图。

| 契约 | 说明 |
|---|---|
| **参数** | 一个问题（"add-auth 到哪一步了？"）、一个工作流，或按顺序的几步（"实现 add-auth，然后归档"）。 |
| **创建** | 不直接创建任何东西，它把工作委派给合适的技能。 |
| **响应** | 回答问题，或按顺序运行所请求的工作流。对状态类问题，它说明当前进展并给出下一步建议，但不会启动它。当某一步需要你输入、或需要你尚未安装的技能时停下，并说明如何继续。 |

<a id="h-skills-openspec-explore"></a>
#### openspec-explore

在变成变更提案之前把想法想透。

| 契约 | 说明 |
|---|---|
| **参数** | 一个主题：想法、问题、对比，或某个已有变更提案的名称以便在上下文中探索。什么都不给时进入探索模式。 |
| **创建** | 默认什么都不创建，只读取和调研。经请求可以记下洞察：在 `openspec/changes/<name>/` 下新建一个变更提案，或更新已有变更提案的 proposal、design、specs、tasks。绝不写代码。 |
| **响应** | 一段不要求固定产出的开放对话。思考成形时，它会总结问题、思路、待解问题和下一步，并提出是否记录。由你决定。此处绝不开始实现。 |

<a id="h-skills-openspec-propose"></a>
#### openspec-propose

一步创建变更提案并生成其全部规划产物。

| 契约 | 说明 |
|---|---|
| **参数** | kebab-case 名称（`add-dark-mode`）或一段自然语言描述。两者都不给时会询问。 |
| **创建** | `openspec/changes/<name>/`，按依赖顺序包含 schema 定义的每个产物（spec-driven：proposal、spec delta、design、tasks）。绝不写代码。 |
| **响应** | 已创建、可供评审的产物，以及下一步。到此为止；实现要等 `openspec-apply-change`。 |

<a id="h-skills-openspec-apply-change"></a>
#### openspec-apply-change

实现变更提案的任务，逐条推进直到完成或被阻塞。

| 契约 | 说明 |
|---|---|
| **参数** | 变更提案名（`add-auth`），可选。目标不明确时，它列出进行中的变更提案让你挑。 |
| **创建** | 代码：每个任务所要求的最小改动，落在你的项目文件里。在变更提案中，任务一完成就在承载它的任务文件里勾选（`- [ ]` 改为 `- [x]`）。schema 可以跨多个文件跟踪任务。 |
| **响应** | 每个任务的进度，然后是总体计数（N/M 任务完成）。全部完成时建议 `openspec-archive-change`。因产物缺失而受阻时，展示它们以及 CLI `instruction` 字段给出的恢复步骤。任务含糊或出错时暂停并询问。 |

<a id="h-skills-openspec-update-change"></a>
#### openspec-update-change

修订变更提案已有的规划产物，并让它们彼此保持一致。

| 契约 | 说明 |
|---|---|
| **参数** | 变更提案名（可选），加上你想要的修订。没有说明修订内容时，它做一致性评审：把产物互相对照，检查矛盾、缺口和重复。 |
| **创建** | 编辑已存在的产物文件。一个例外：对以 glob 书写、且已至少有一个文件的产物（如 `specs/**/*.md`），在你确认路径后可以补一个缺失的配套文件。对尚无任何文件的产物，它展示如何用 `openspec instructions` 创建下一个就绪产物。绝不写代码。 |
| **响应** | 逐条展示拟做的修订，且只在你确认后写入，一次一个产物。最后说明改了什么和下一步；实现要等 `openspec-apply-change`。 |

<a id="h-skills-openspec-sync-specs"></a>
#### openspec-sync-specs

把变更提案的 spec 更新合并进 `specs/`，但不归档。

| 契约 | 说明 |
|---|---|
| **参数** | 变更提案名，可选。也可以点名其 delta spec 的一个子集，只同步那些。 |
| **创建** | 为每个 delta spec 编辑或创建 `openspec/specs/<capability-path>/spec.md`，把新增、修改、移除、重命名的需求合并进主 spec。绝不写代码。 |
| **响应** | 更新后的 spec 通过校验后，按能力给出需求新增、修改、移除、重命名的汇总。变更提案保持活跃；归档要等 `openspec-archive-change`。 |

<a id="h-skills-openspec-archive-change"></a>
#### openspec-archive-change

把已完成的变更提案移入归档。

| 契约 | 说明 |
|---|---|
| **参数** | 变更提案名，可选。 |
| **创建** | 把变更提案文件夹移到 `openspec/changes/archive/YYYY-MM-DD-<name>/`（名字本身已以日期开头时不再加）。经你同意后先同步尚未处理的 delta spec。安装了 `openspec-sync-specs` 时运行那个工作流，否则自己把 delta spec 合并进主 spec。绝不写代码。 |
| **响应** | 在产物或任务不完整时先警告并询问，存在 delta spec 时询问是否同步。最后给出汇总：名称、schema、归档位置、spec 同步状态和所有警告。 |

<a id="h-skills-openspec-new-change"></a>
#### openspec-new-change

以空脚手架开始一个变更提案。

| 契约 | 说明 |
|---|---|
| **参数** | kebab-case 名称（`add-user-auth`）或一段自然语言描述；仅在使用非默认工作流时再加 schema 名。两者都不给时会问你想做什么。 |
| **创建** | `openspec/changes/<name>/` 作为空脚手架：还没有任何产物，绝不写代码。 |
| **响应** | 脚手架的名称与位置、工作流的产物顺序、状态（0/N 完成），以及第一个产物的模板。起草产物要等 `openspec-continue-change`。 |

<a id="h-skills-openspec-continue-change"></a>
#### openspec-continue-change

一次创建变更提案中的下一个规划产物。

| 契约 | 说明 |
|---|---|
| **参数** | 变更提案名，可选。仍有歧义时让你从最近修改过的里面挑。 |
| **创建** | schema 顺序中下一个就绪的那一个产物，写入变更提案文件夹。每次运行只做一个产物，绝不写代码。 |
| **响应** | 创建出的产物、进度（N of M complete），以及它解锁了哪些产物。规划完成时明确说明；实现转到 `openspec-apply-change`。 |

<a id="h-skills-openspec-ff-change"></a>
#### openspec-ff-change

一次创建变更提案及实现所需的全部规划产物。

| 契约 | 说明 |
|---|---|
| **参数** | kebab-case 名称或一段自然语言描述。都不给时会询问。若该名称的变更提案已存在，它会建议改为继续它。 |
| **创建** | `openspec/changes/<name>/` 及实现所需的每个规划产物，按依赖顺序（spec-driven：proposal、specs、design、tasks），只略过标记为 skipped 或条件性的产物。绝不写代码。 |
| **响应** | 变更提案的名称与位置、每个已创建产物，以及被跳过的条件性产物及其原因。到此为止；实现要等 `openspec-apply-change`。 |

<a id="h-skills-openspec-verify-change"></a>
#### openspec-verify-change

检查实现是否与变更提案的产物一致。

| 契约 | 说明 |
|---|---|
| **参数** | 变更提案名，可选。有歧义时会询问，并列出带 tasks 产物的变更提案。 |
| **创建** | 什么都不创建。它读取变更提案的产物和代码库，校验只出报告。 |
| **响应** | 一份报告：Completeness、Correctness、Coherence 的评分卡，随后是 CRITICAL、WARNING、SUGGESTION 级别的问题与建议，最后是归档就绪度评估。它不改动任何东西，也不归档。 |

<a id="h-skills-openspec-bulk-archive-change"></a>
#### openspec-bulk-archive-change

一次归档多个变更提案。

| 契约 | 说明 |
|---|---|
| **参数** | 无。它列出进行中的变更提案，让你选任意数量，并提供"全选"。没有进行中的变更时会说明并停止。 |
| **创建** | 每个被归档的变更提案对应一个 `openspec/changes/archive/YYYY-MM-DD-<name>/`（已带日期的名字保留前缀）。各自的 spec delta 先经 `openspec-sync-specs` 同步。绝不写代码。 |
| **响应** | 每个变更提案一行状态表，整批只需一次确认，然后汇总已归档、已跳过、失败的以及 spec 同步结果。两个变更提案触及同一份 spec 时，它会检查代码库并按最旧优先同步已实现的 delta。 |

<a id="h-skills-openspec-onboard"></a>
#### openspec-onboard

完整走一遍真实变更提案来学习工作流。

| 契约 | 说明 |
|---|---|
| **参数** | 无。它扫描你的代码库找小的入门任务，让你挑一个或自己描述一个。 |
| **创建** | 为选定任务建一个真实变更提案，一次一个产物，在你确认实现后写真实代码，最后归档该变更提案。 |
| **响应** | 全程带讲解、并在需要你输入处暂停：探索、创建、逐个构建产物、实现、归档。最后给出回顾和指向 `openspec-propose` 的指引。约需 15 到 20 分钟。 |

<a id="p-cli"></a>

### CLI 命令参考

<!-- Installing, updating, and uninstalling the CLI itself live in installation.md. -->

<a id="h-cli-commands"></a>
#### 命令总览

**设置**

| 命令 | 作用 |
|---|---|
| [`openspec init`](#h-cli-openspec-init) | 在项目中初始化 OpenSpec。 |
| [`openspec update`](#h-cli-openspec-update) | 更新 OpenSpec 已安装的指令文件。 |
| [`openspec config`](#h-cli-openspec-config) | 查看和修改全局配置。 |

**变更与 spec**

| 命令 | 作用 |
|---|---|
| [`openspec list`](#h-cli-openspec-list) | 列出变更，或用 `--specs` 列出 spec。 |
| [`openspec show`](#h-cli-openspec-show) | 以 markdown 或 JSON 打印某个变更或 spec。 |
| [`openspec view`](#h-cli-openspec-view) | 一屏展示 spec 与变更的仪表盘。 |
| [`openspec validate`](#h-cli-openspec-validate) | 检查变更和 spec 的结构性问题。 |
| [`openspec archive`](#h-cli-openspec-archive) | 把已完成的变更移入归档并更新主 spec。 |

**工作流与 schema**

这些命令大多由你的智能体在工作流中调用。

| 命令 | 作用 |
|---|---|
| [`openspec new`](#h-cli-openspec-new) | 创建新的变更目录。 |
| [`openspec status`](#h-cli-openspec-status) | 一个或所有进行中变更的产物完成状态。 |
| [`openspec instructions`](#h-cli-openspec-instructions) | 获取创建产物或变更、实现、归档的指令。 |
| [`openspec lifecycle`](#h-cli-openspec-lifecycle) | 列出每个 hook 上配置的生命周期动作。 |
| [`openspec templates`](#h-cli-openspec-templates) | 某个 schema 各产物解析后的模板路径。 |
| [`openspec schemas`](#h-cli-openspec-schemas) | 列出可用的工作流 schema。 |
| [`openspec schema`](#h-cli-openspec-schema) | 检查、分叉或创建 schema（实验性）。 |
| [`openspec preset`](#h-cli-openspec-preset) | 把预设链接到项目。 |

**多仓库（beta）**

| 命令 | 作用 |
|---|---|
| [`openspec store`](#h-cli-openspec-store) | 创建和管理 store：注册在本机上的独立 OpenSpec 仓库。 |
| [`openspec doctor`](#h-cli-openspec-doctor) | 报告已解析 OpenSpec 根的关系健康状况。 |
| [`openspec context`](#h-cli-openspec-context) | 打印已解析 OpenSpec 根的工作上下文。 |
| [`openspec workset`](#h-cli-openspec-workset) | 编排、保存并打开个人工作视图。 |

**实用工具**

| 命令 | 作用 |
|---|---|
| [`openspec version`](#h-cli-openspec-version) | 报告已安装版本，并可选择检查更新。 |
| [`openspec install`](#h-cli-openspec-install) | 安装不依赖 Node.js 的独立版 `openspec`。 |
| [`openspec feedback`](#h-cli-openspec-feedback) | 提交关于 OpenSpec 的反馈。 |
| [`openspec completion`](#h-cli-openspec-completion) | 安装或生成 shell 补全。 |

**已废弃**

| 命令 | 作用 |
|---|---|
| [`openspec change`](#h-cli-openspec-change) | 面向变更的 show、list、validate 的名词形式。CLI 会警告并指向动词优先的命令。 |
| [`openspec spec`](#h-cli-openspec-spec) | 面向 spec 的 show、list、validate 的名词形式，同样带警告。 |

每条命令都接受 `-h, --help`。裸命令 `openspec` 还接受：

- `-V, --version`：打印 CLI 版本。
- `--no-color`：关闭彩色输出。

<a id="h-cli-openspec-init"></a>
#### openspec init

在项目中初始化 OpenSpec。

```bash
openspec init                        # current directory, interactive tool picker
openspec init --tools claude,cursor  # set up specific tools, no prompts
openspec init --tools none           # openspec/ structure only, no tool files
```

不带 `--tools` 时，init 会在交互式终端里让你挑选工具；非交互式时则配置它在项目中检测到的工具。都没检测到时以 1 退出并列出合法 id，除非已安装[全局技能](#h-setup-install-the-skills-once-for-every-project)：那样项目就使用那些技能。

**store-only 仓库**

当 `openspec/config.yaml` 含有 `store:` 行、且仓库没有本地 spec 或变更时，从仓库根目录运行 init：

```bash
# install Claude Code integration files in the code repo
openspec init --scope project --tools claude
```

- **集成文件**：写在代码仓库里。
- **`openspec/config.yaml`**：逐字节保留。
- **`openspec/specs/` 和 `openspec/changes/`**：不会在代码仓库中创建。

从子目录运行 init 会以 1 退出，并提示从仓库根目录运行。`--language` 同样以 1 退出，因为语言属于外部 store 的配置。请在 store 根目录运行 init，或直接编辑那份配置。

**参数**

| 参数 | 说明 |
|---|---|
| `path` | 要初始化的项目目录。默认当前目录，不存在则创建。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--tools <tools>` | 逗号分隔的[工具 id](#p-supported-tools)、`all` 或 `none`，跳过提示。没有 `--force` 时，若会丢弃全局技能编辑内容，init 以 1 退出。 |
| `--language <language>` | 给新项目配置加一条语言指令。当仓库的 `store:` 行指向外部 store 时被拒绝。 |
| `--force` | 不经询问清理旧文件、丢弃受影响的全局技能编辑内容。 |
| `--profile <profile>` | 本次运行覆盖全局配置 profile：`core`（标准工作流集合）或 `custom`（全局配置中保存的工作流）。 |
| `--no-animation` | 显示静态欢迎界面，而非动画版。 |
| `--copilot-cloud`, `--no-copilot-cloud` | 写入或不写入 GitHub 托管版 Copilot 智能体所需的文件。它们需要技能放在项目里。见 [GitHub Copilot](#h-supported-tools-github-copilot)。 |
| `--scope <scope>` | 把技能装到这台机器（`global`）或随仓库提交（`project`）。 |

已有项目若自带技能会保留，除非你指定 `--scope global`。

切换到全局技能时，OpenSpec 先装好它们，再移除项目中的副本。

对新项目，OpenSpec 按以下顺序决定技能装在哪里：

1. `--scope`
2. `OPENSPEC_SKILLS_SCOPE`
3. 机器的 `skillsScope` 设置

默认全局安装，除非你的工具要求项目内技能，或你启用了托管版 Copilot。

**输出**

技能放在项目中（`--scope project`）时，OpenSpec 只写一次，到 `.agents/skills/`。需要技能的工具在自有目录里获得链接，Windows 使用副本。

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

技能装在本机时，摘要行变为 `7 skills in ~/.agents/skills/ for every project on this machine`，项目里只有 `openspec/`。

`--tools none` 只创建 `openspec/` 文件夹、不配置任何工具。对已初始化的项目，init 会就地重写已安装文件，摘要显示 `Refreshed: Claude Code` 和 `Config: openspec/config.yaml (exists)`。

**退出码**

- `0`：设置完成。
- `1`：`--tools`、`--profile` 或 `--scope` 值无效（或 `OPENSPEC_SKILLS_SCOPE` 无效）、非交互式运行且未检测到工具也没有 `--tools`、全局安装失败或所选工具都无法使用、或 store-only 调用不合法。

<a id="h-cli-openspec-update"></a>
#### openspec update

更新 OpenSpec 已安装的指令文件。

```bash
openspec update             # refresh tools whose files are older than the CLI
openspec update --force     # rewrite files even when they're current
openspec update --dry-run   # list what an update would change, and change nothing
```

**哪些技能会被更新**

Update 安装与当前 CLI 版本匹配的技能。

| 技能安装位置 | 在哪里运行 `openspec update` |
|---|---|
| 项目内 | 在该项目中 |
| 全局 | 项目之外，或在一个使用全局技能的项目中 |

更新项目技能不会改动全局技能，除非你选择切换。

**切换到全局技能**

即使已经保存了项目偏好，也可以用这条命令[把已有项目迁到全局技能](#h-upgrade-2-1-switch-to-global)。

```bash
openspec init --scope global
```

如果项目有自己的技能、且你尚未保存偏好，在终端里 `openspec update` 也会提供这个选择。按回车保留项目内技能。自动化更新会让技能留在原处。

**编辑过的全局技能**

替换或删除你编辑过的、或 OpenSpec 无法核验的全局技能文件之前，会先询问。

拒绝则全局技能和项目技能都不变。用 `--force` 可不经询问丢弃这些编辑，脚本中同样如此。

**参数**

| 参数 | 说明 |
|---|---|
| `path` | 要更新的项目目录。默认当前目录。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--force` | 即使已是最新也重写技能。丢弃受影响的全局编辑内容，但不切换 scope。 |
| `--dry-run` | 显示将要改动什么，不写文件也不提问。跳过 CLI 升级检查。 |
| `--json` | 把 dry-run 结果打印为 JSON。需要 `--dry-run`。 |

设置 `OPENSPEC_NO_UPDATE_CHECK=1` 可跳过 CLI 升级提议。

**预览更新**

查看 OpenSpec 会添加、更新或删除哪些文件。

```bash
openspec update --dry-run
```

```
2 file(s) would change:
  update  .agents/skills/openspec-propose/SKILL.md  (openspec)
  add     ~/.config/openspec/config.json  (openspec)
```

预览也会显示若你选择切换可能变动的全局技能。用 `--dry-run --force` 预览强制更新。

**JSON 输出**

`--dry-run --json` 把计划打印为一份 JSON 文档。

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
| `changes[].path` | 相对项目的路径。项目外的文件（如全局配置）用 `~/...` 或主目录外的绝对路径。 |
| `changes[].action` | `add`、`update` 或 `delete`。新旧字节完全一致的文件不会列出。 |
| `changes[].tool` | 该文件所属的配置工具，如 `claude`。不专属某个工具的文件标为 `openspec`：`.agents/skills/` 中的共享技能、全局配置、旧产物清理。 |
| `globalSkills` | 仅当全局技能可能变化时存在，见下面例子。 |
| `notes[]` | 提示与警告的 `{ code, message }`。普通刷新时为空。 |
| `failures[]` | OpenSpec 在写入前能发现的每个问题的 `{ tool, error }`，其他工具仍会列入计划。 |
| `asks` | 交互式更新是否会向用户提问。带 `--force` 时恒为 `false`。不含 CLI 升级提示。 |

即使 `asks` 为 `false`，也要检查退出码和 `failures`。

**全局技能改动**

计划的这一部分展示一次可能替换已编辑全局技能的更新。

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
| `write` | 全局改动是自动发生，还是需要你做选择。 |
| `changes[]` | 每个受影响文件的 `path`、`action` 和 `edit` 状态。 |
| `toolSelectionPending` | 尚未选择工具时为 `true`，此时只显示共享技能文件。 |

| `write` | 含义 |
|---|---|
| `definite` | OpenSpec 计划自动执行这些改动。 |
| `possible` | 改动取决于你对某个提示的回答。 |

| `edit` | 含义 |
|---|---|
| `clean` | 未检测到编辑，或该文件是新的。 |
| `edited` | 文件与已知的已安装版本不同。 |
| `unknown` | OpenSpec 无法核验文件是否被编辑过。 |

带 `--force` 时，`edited` 和 `unknown` 文件都可能出现在 `definite` 更新中。

**错误**

在制定计划之前就失败，仍会打印一份 JSON 文档：空计划，加一个含 `severity`、`code`（`update_error`）和 `message` 的 `status` 数组，退出码为 1。

**输出**

每个工具的文件都与 CLI 版本一致时：

```
✓ All 1 tool(s) up to date (v1.7.0)
  Tools: claude

Use --force to refresh files anyway.
```

当某工具的文件来自更早的 CLI（或用了 `--force`，此时改为打印 `Force updating 1 tool(s): claude`）：

```
Updating 1 tool(s): claude (1.6.0 → 1.7.0)

✔ Updated Claude Code

✓ Updated: Claude Code (v1.7.0)
Tools: Claude Code
```

涉及 IDE 类工具（如 Cursor、Kiro）的更新会以 `Restart your IDE to refresh skills.` 收尾。

没有 `openspec/` 目录、也没有全局安装时，update 失败：

```
✖ Error: No OpenSpec directory found. Run 'openspec init' first.
```

**退出码**

| 退出码 | 含义 |
|---|---|
| `0` | 更新完成、无需更新，或已产出 dry-run 计划。 |
| `1` | 更新失败，或无法产出 dry-run 计划。 |

如果你拒绝了一次必需的替换，或 OpenSpec 无法请求批准，update 以 `1` 退出。

dry run 可以退出 `0` 却仍在 `failures` 中报告问题。

<a id="h-cli-openspec-config"></a>
#### openspec config

查看和修改全局配置。

```bash
openspec config list                  # see current settings
openspec config set profile core      # change one value
openspec config profile               # interactive workflow picker
```

| 子命令 | 作用 |
|---|---|
| `path` | 打印配置文件位置。 |
| `list` | 显示全部当前设置。 |
| `get <key>` | 打印单个值，原始、可脚本化。 |
| `set <key> <value>` | 设置一个值，并做类型强制转换。 |
| `unset <key>` | 移除某个键，使其默认值生效。 |
| `reset` | 把所有配置重置为默认值。 |
| `edit` | 用 `$EDITOR` 打开配置文件。 |
| `profile [name]` | 配置安装哪些工作流。 |

配置对整台机器全局有效，以 JSON 存在 `config path` 所指位置：设置了 `$XDG_CONFIG_HOME` 时为 `$XDG_CONFIG_HOME/openspec/config.json`，否则为 `~/.config/openspec/config.json`（macOS、Linux）或 `%APPDATA%\openspec\config.json`（Windows）。每个子命令都接受 `--scope <scope>`，但目前只有 `global` 可用；其他 scope 以 1 退出并报 `Error: Project-local config is not yet implemented`。

<a id="h-cli-openspec-config-path"></a>
##### openspec config path

```bash
openspec config path
```

```
/Users/you/.config/openspec/config.json
```

<a id="h-cli-openspec-config-list"></a>
##### openspec config list

```bash
openspec config list          # readable settings plus profile summary
openspec config list --json   # raw config as JSON
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 把配置对象打印为 JSON。 |

**输出**

先逐项列出设置，再给出 profile 摘要。它会标明 profile 是显式设置还是默认，并标注 `delivery` 已废弃：

```
featureFlags: {}
profile: core
delivery: skills

Profile settings:
  profile: core (default)
  delivery: skills (retired in 2.0, ignored)
  workflows: propose, explore, apply, update, sync, archive (from core profile)
```

<a id="h-cli-openspec-config-get"></a>
##### openspec config get

```bash
openspec config get profile
```

**参数**

| 参数 | 说明 |
|---|---|
| `key` | 要读取的键。用点号访问嵌套值（`featureFlags.workspaces`）。 |

**输出**

裸值，便于脚本使用。对象打印为紧凑 JSON：

```
core
```

**退出码**

- `0`：已打印值。
- `1`：该键没有值，且不打印任何内容。

<a id="h-cli-openspec-config-set"></a>
##### openspec config set

```bash
openspec config set profile core
openspec config set featureFlags.workspaces true
```

**参数**

| 参数 | 说明 |
|---|---|
| `key` | 要写的键，嵌套值用点号。 |
| `value` | 新值。`true`/`false` 转成布尔，数字字符串转成数字。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--string` | 按字符串存值，跳过类型强制转换。 |
| `--allow-unknown` | 允许 schema 不认识的键。 |

**输出**

```
Set featureFlags.workspaces = true
```

`delivery` 仍被接受，因此旧脚本照常可用，但它不再改变任何行为（见[升级到 2.0](#p-upgrade-to-2)）：

```
Set delivery = "skills"
Note: delivery no longer changes anything; OpenSpec 2.0 installs skills only.
```

未知键和无效值会在任何内容保存前以 1 失败：

```
Error: Invalid configuration key "bogus.key". Unknown top-level key "bogus".
Use "openspec config list" to see available keys.
Pass --allow-unknown to bypass this check.
```

```
Error: Invalid configuration - profile: Invalid option: expected one of "core"|"custom"
```

如果配置文件存在但内容不是 JSON 对象——可能是根本不是合法 JSON，也可能根是 `null` 或数组之类——`config set`、`config unset` 和 `config profile` 会以 1 退出且不动文件。用 `openspec config edit` 修复，或用 `openspec config reset --all` 替换：

```
Error: /home/you/.config/openspec/config.json could not be parsed, so it was left unchanged.
Fix it with "openspec config edit", or reset it with "openspec config reset --all".
```

修复之前，遥测和 `openspec update` 中的后台更新检查保持关闭；显式的 `openspec version --check` 仍会执行。

<a id="h-cli-openspec-config-unset"></a>
##### openspec config unset

```bash
openspec config unset profile
```

移除该键，让默认值重新生效。带内置默认值的键永远算作已设置，因此即使你从没设置过，它也会报告成功：

```
Unset profile (reverted to default)
```

完全没有值的键会打印 `Key "featureFlags.nothere" was not set`。两种情况都退出 0。配置文件无法解析时改为以 1 退出，与 `config set` 相同。

<a id="h-cli-openspec-config-reset"></a>
##### openspec config reset

```bash
openspec config reset --all      # asks for confirmation
openspec config reset --all -y   # no prompt
```

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 必填。重置一切。 |
| `-y, --yes` | 跳过确认提示。 |

**输出**

```
Configuration reset to defaults
```

不带 `--all` 时以 1 退出并打印用法行。

**退出码**

- `0`：重置完成，或你在提示处回答了 no。
- `1`：缺少 `--all`。
- `130`：用 Ctrl-C 取消了提示。

<a id="h-cli-openspec-config-edit"></a>
##### openspec config edit

```bash
openspec config edit
```

用 `$EDITOR` 打开配置文件（回退到 `$VISUAL`），若不存在先以默认值创建。编辑器关闭后会校验文件，JSON 无效或配置无效时以 1 退出。

编辑器取值可以带参数和带引号的路径，例如 `code --wait` 或 `"/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" -w`。它不经过 shell 直接按词拆分，因此 `$VAR`、`~`、`;` 都会原样传入。编辑器无法启动、或以非零退出时，打印一行错误并以 1 退出。

没配置编辑器时以 1 退出：

```
Error: No editor configured
Set the EDITOR or VISUAL environment variable to your preferred editor
Example: export EDITOR=vim
```

<a id="h-cli-openspec-config-profile"></a>
##### openspec config profile

```bash
openspec config profile        # interactive picker (needs a terminal)
openspec config profile core   # apply the core profile directly
```

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 可选的 profile 名。目前只有 `core`，用于选中核心工作流。 |

不带名字时，交互式选择器展示当前工作流、让你用复选框列表修改、打印 diff，并在 OpenSpec 项目内提出替你运行 `openspec update`。非终端环境以 1 退出：

```
Interactive mode required. Use `openspec config profile core` or set config via environment/flags.
```

**输出**

配置变更要等项目更新后才生效：

```
Config updated. Run `openspec update` in your projects to apply.
```

**退出码**

- `0`：profile 已保存，或你保留了当前设置。
- `1`：未知 profile、无终端，或所提议的 `openspec update` 失败。
- `130`：用 Ctrl-C 取消了选择器。

<a id="h-cli-openspec-list"></a>
#### openspec list

列出变更，或用 `--specs` 列出 spec。

```bash
openspec list                    # active changes, most recently modified first
openspec list --archived         # archived changes
openspec list --all              # active and archived changes
openspec list --specs            # specs with requirement counts
openspec list --json             # machine-readable, includes the resolved root
```

数据行来自已解析根下的 `openspec/changes/` 和 `openspec/specs/`。默认的变更列表跳过 `openspec/changes/archive/`。

**选项**

| 标志 | 作用 |
|---|---|
| `--specs` | 列出 spec 而非变更。 |
| `--changes` | 列出变更。这是默认行为。 |
| `--archived` | 只列已归档变更。不能与 `--specs` 合用。 |
| `--all` | 列出进行中和已归档变更。不能与 `--specs` 合用，且优先于 `--archived`。 |
| `--sort <order>` | `recent`（最近修改优先）或 `name`。默认 `recent`。spec 始终按名字排序。 |
| `--json` | 打印 JSON 而非表格。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

每个变更一行：名称、任务状态、最后修改时间。状态列为 `No tasks`、`2/5 tasks` 或 `✓ Complete`。

```
Changes:
  add-rate-limit     No tasks      just now
```

`--all` 把进行中与已归档变更分到不同标题下，每组使用所选排序：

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

`--json` 增加任务计数，以及取值为 `no-tasks`、`in-progress`、`complete` 的 `status`：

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

带 `--archived` 或 `--all` 时，每个变更对象都会带一个 `archived` 布尔值，合并后的数组使用所选排序。已归档变更若其被跟踪任务文件里还有未勾选项，仍可能是 `in-progress`。两个标志都不带时，JSON 结构不变。

空列表打印 `No active changes found.`、`No archived changes found.`、`No changes found.` 或 `No specs found.`，并仍以 0 退出。

变更是 `openspec/changes/` 正下方的目录。与 spec 不同，变更不能嵌在命名空间文件夹里。像 `changes/mobile/` 这种只包着一个变更（`changes/mobile/refresh-token/`）的文件夹，会以 `not a change` 状态列出，随后给出点名嵌套目录的警告。`--json` 会给该条目标上 `nested` 数组，并加一个顶层 `warnings` 数组。`show`、`status`、`validate` 和 `archive` 会用同一条消息拒绝该文件夹。修复办法是把变更上移，把命名空间折进名字里：

```bash
mv openspec/changes/mobile/refresh-token openspec/changes/mobile-refresh-token
rmdir openspec/changes/mobile
```

**退出码**

- `0`：列表已打印，即使为空。
- `1`：找不到 OpenSpec 根（在项目外、且没有 `--store`）。

<a id="h-cli-openspec-show"></a>
#### openspec show

以 markdown 或 JSON 打印某个变更或 spec。

```bash
openspec show add-rate-limit              # change: prints proposal.md
openspec show add-rate-limit --diff       # change: append requirement diffs
openspec show api                         # spec: prints spec.md
openspec show api --json --no-scenarios   # spec JSON without scenario text
```

不带名字时，show 会先问是变更还是 spec，再列出候选项让你挑。在非交互式终端中以 1 退出，并打印直接调用形式。

**参数**

| 参数 | 说明 |
|---|---|
| `item-name` | 要展示的变更或 spec，按文件夹名（`add-rate-limit`、`api`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印结构化 JSON 而非原始 markdown。 |
| `--type <change\|spec>` | 当变更与 spec 同名时指定类型。 |
| `--no-interactive` | 绝不提示：缺少名字变成错误。 |
| `--deltas-only` | JSON、变更：把输出限制为 delta。变更 JSON 本就只含 delta，因此输出与单纯 `--json` 相同。 |
| `--requirements-only` | `--deltas-only` 的已废弃别名，在 stderr 上警告。 |
| `--diff` | 变更：追加按需求的 delta diff。对 spec 会带警告忽略。 |
| `--requirements` | JSON、spec：保留需求文字，清空 `scenarios` 数组。 |
| `--no-scenarios` | JSON、spec：与 `--requirements` 输出相同。 |
| `-r, --requirement <id>` | JSON、spec：按从 1 开始的位置输出单条需求。不能与 `--requirements` 合用。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

不适用于所解析类型的标志会被忽略，并在 stderr 上给出警告。

**输出**

文本模式是原样透传：变更打印其 `proposal.md`，spec 打印其 `spec.md`。

```
# Add rate limiting

## Why
Unauthenticated clients can exhaust the API.

## What Changes
- Add per-client rate limiting to the public API.
```

对变更，`--diff` 先打印 proposal，然后是 `Specifications Changed (diffs)` 一节。ADDED 需求附全文，REMOVED 需求保留作者写的 Reason 和 Migration，RENAMED 需求显示 FROM 和 TO，MODIFIED 需求给出相对匹配主需求的统一 diff。

如果某个 MODIFIED 标题只在忽略大小写或空白后才匹配，输出会同时包含 diff 和一条"归档匹配是精确匹配"的警告。主 spec 或需求缺失时，输出会警告并打印完整 delta 块。没有文本差异的 MODIFIED 块打印 `(no textual changes)`。

变更带 `--json` 时是 delta 形态：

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

每条需求带 `name`，即 `Requirement:` 之后的标题文字，归档据此匹配 MODIFIED、REMOVED 和 RENAMED 条目。每个场景带 `name`，即 `Scenario:` 之后的标题文字；两种标题末尾的一串 `#` 不属于名字。

`--json --diff` 保持这个顶层结构，MODIFIED delta 会多出 `diff` 字符串、`warning` 字符串或两者都有，其他 operation 不变。空 `diff` 字符串表示主块与 delta 块文本完全一致。

spec 带 `--json` 时列出其需求与场景，两者带与变更 JSON 相同的 `name` 字段：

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

未知名字会给出相近候选：`Unknown item 'does-not-exist'. Did you mean: add-rate-limit, api?`。某个名字同时匹配变更和 spec 时会报错并要求 `--type`。

**退出码**

- `0`：已打印条目。
- `1`：名字未知或有歧义、终端外没给名字、`-r` 索引越界、`--requirements` 与 `-r` 合用，或 `--diff` 所需的 delta / 主 spec 读不了。

<a id="h-cli-openspec-view"></a>
#### openspec view

一屏打印 spec 与变更的仪表盘。

```bash
openspec view   # project summary in one screen
```

view 打印一次仪表盘就退出，不读取按键。变更按任务进度分组：Draft（还没有任务）、Active（任务进行中，带进度条和百分比）、Completed（所有任务已勾选）。Spec 带需求计数列出，数量大的在前。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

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

当有任何变更的任务正在进行时，会出现一行 `Task Progress` 摘要。

每个进行中的变更还会在其任务进度条下方显示 schema 和产物状态：

```text
    └─ [spec-driven] proposal✓ specs→ design→ tasks✓
```

| 标记 | 产物状态 |
|---|---|
| `✓` | 其输出已存在。已存在的 tasks 产物即便清单未完成也算完成。 |
| `→` | 已就绪、可以创建。 |
| 无标记 | 因缺少依赖而被阻塞。 |
| `(skipped)` | 该变更跳过它。 |

如果某个工作流无法加载，view 会打印警告并保留该变更的任务进度可见。用 `openspec status --change <name>` 单独检查该工作流。执行 `openspec view --store <id>` 之后，给 status 传同样的 `--store <id>`。

**退出码**

- `0`：仪表盘已打印。
- `1`：找不到 OpenSpec 根（在项目外、且没有 `--store`）。

<a id="h-cli-openspec-validate"></a>
#### openspec validate

检查变更和 spec 的结构性问题。

```bash
openspec validate add-rate-limit   # one change or spec, by name
openspec validate --all            # every change and spec
```

既不给名字也不给批量标志时，validate 会提示你挑选条目。在非交互式终端中以 1 退出，并打印批量标志。

**参数**

| 参数 | 说明 |
|---|---|
| `item-name` | 要校验的变更或 spec，按文件夹名（`add-rate-limit`、`api`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 校验每个变更和 spec，并在存在时一并校验 `openspec/config.yaml` 中的 `lifecycle:` 块。 |
| `--changes` | 校验每个变更。 |
| `--specs` | 校验每份 spec。 |
| `--archived` | 检查已归档变更中的任务完成情况，不校验其已应用的 spec delta。 |
| `--strict` | 把警告当作失败。 |
| `--type <change\|spec>` | 当变更与 spec 同名时指定类型。 |
| `--json` | 打印结构化报告而非文本。 |
| `--report <mode>` | 批量输出：`full`（默认）或 `findings`。需要显式的批量范围。 |
| `--concurrency <n>` | 批量运行时的最大并行校验数。默认取 `OPENSPEC_CONCURRENCY`，否则 6。 |
| `--no-interactive` | 绝不提示：名字缺失或有歧义变成错误。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

批量运行为每个条目打印一行状态，随后是任何发现，最后给出总计：

```
✓ change/add-rate-limit
✓ spec/api
Totals: 2 passed, 0 failed (2 items)
```

`--all` 且 config.yaml 中有 `lifecycle:` 块时，运行会加上一个 `config/lifecycle` 条目。在 `--json` 中它带 `"id": "lifecycle"` 和 `"type": "config"`，`summary.byType` 多一个 `config` 条目。块失效时逐条列出问题并指出解释它的命令：

```
✓ change/add-rate-limit
✗ config/lifecycle
  ✗ [ERROR] lifecycle: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Totals: 1 passed, 1 failed (2 items)
Details: openspec lifecycle actions
```

`--changes`、`--specs` 和单条目运行从不检查 `lifecycle:`。

**任务复选框发现项**

进度只统计复选框，别的一概不算，因此写成普通项目符号的任务文件会被读作零任务：`openspec list` 和 `openspec status` 报告没有工作，`openspec archive` 也没有什么可标记为未完成。Validate 会对每个"列了工作却没有复选框"的被跟踪任务文件报一条 `WARNING`：

```text
⚠ [WARNING] tasks.md: This change counts as 0 tasks: no line in its tracked task files is a checkbox, so "openspec list" and "openspec status" report no work and "openspec archive" has nothing to flag as incomplete. Write each task as "- [ ] 1.1 Description".
```

只有当该变更的整个被跟踪集合里一个复选框都没有时，警告才触发。一份散文旁边放着真正的清单不会被告，正在起草的变更只要出现一个复选框就保住了进度。`--strict` 会把该警告变成失败。行号在 `--json` 报告中给出。

代码围栏、HTML 注释、YAML front matter 和缩进代码都不扫描，因此粘贴进来的终端示例不会被误认作任务列表。

**归档合并发现项**

对变更，validate 会用归档的合并构建器对当前主 spec 做一次不写文件的演练。它把合并冲突（如 `MODIFIED` 目标缺失、或冲突的 `ADDED` 需求）报为 `INFO`：

```text
ℹ [INFO] api/spec.md: Archive would refuse this delta: api MODIFIED failed for header "### Requirement: Rate limiting" - not found
```

这些发现项即使校验通过也会出现，文本和 JSON 输出中都有。`INFO` 从不改变退出码，`--strict` 下也一样：缺失的目标可能属于某个还没归档的同级变更。已经同步进主 spec 的 delta 沿用归档既有的合并规则。

这项检查不运行归档后续的合并后 spec 校验或废弃检查，报告干净并不能保证 archive 一定成功。

若合并预检无法启动，会有一条 `INFO` 发现项说明原因，既有校验发现项和退出码不变。

失败的条目逐条列出问题和修复办法：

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

`issues` 条目的 `level` 为 `ERROR`、`WARNING` 或 `INFO`。

**退出码**

- `0`：所有被校验条目通过，包括空的批量范围。
- `1`：某条目失败、报告请求无效、`openspec/config.yaml` 读不了或不是合法 YAML，或运行失败（例如名字未知、没有 OpenSpec 根）。配置读不了或解析不了会在检查任何条目之前终止运行；带 `--json` 时报告为单个 `status` 条目，code 为 `unreadable_config` 或 `unparseable_config`。

<a id="h-cli---report-fullfindings"></a>
##### --report full|findings

为显式的批量校验范围选择输出形式：

- **`full`**：每个条目，这是默认。显式的 `--report full` 保持现有输出结构，不加报告元数据。
- **`findings`**：只输出有发现项的条目，包括带警告或信息的通过条目。每个条目仍会被校验，总计、严格模式行为和退出码不变。

```bash
openspec validate --all --report findings
openspec validate --archived --report findings --json
```

**范围**

| 标志 | Findings 的 `report.scope` |
|---|---|
| `--all` | `all` |
| `--changes` | `changes` |
| `--specs` | `specs` |
| `--changes --specs`，或 `--all` 加其中任一标志 | `all` |
| `--archived` | `archived` |

两种显式 report 模式都拒绝位置参数形式的条目名、缺失的批量范围，以及归档与进行中范围混用。

<a id="h-cli-findings-text-output"></a>
###### Findings 文本输出

**人类可读输出**：stdout 打印 `Scope: <scope> (<count> items)`，然后是总计。没有带发现项的条目时：

```text
Scope: all (2 items)
No item findings.
Totals: 2 passed, 0 failed (2 items)
```

带发现项的条目标签、级别标签、路径和消息打印到 stderr。进行中范围的失败在总计之后保留 `Details:` 重跑提示。既有的根提示条和进度输出可能出现在报告之前。

<a id="h-cli-findings-json-output"></a>
###### Findings JSON 输出

`--report findings --json` 打印一份文档。下面这个例子有两个干净条目：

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

- **`report.kind` 与 `report.version`**：标识 `validation-findings` 结构，版本 `1.0`。没有顶层 `version` 或 `items`。
- **`report.returnedItems` 与 `report.totalItems`**：分别是返回的记录数和全部被校验条目数。
- **`itemFindings`**：`issues` 数组非空的完整条目记录，包含 `ERROR`、`WARNING`、`INFO`。每条记录保留 `id`、`type`、`valid`、`issues`、`durationMs`。归档条目用 `type: "change"`。
- **`summary`**：整次运行的总计和按类型计数，不是返回子集的计数。空范围的总计为零并退出 0。
- **`root`**：与 full 报告相同的所选根元数据。

**记录保真**：返回的条目保持 full 报告中的顺序，以及条目或发现项上的任何附加字段。过滤不会改写消息或位置，包括可选的 `line` 和 `column` 字段。

**命令失败**：根选择或条目发现失败时，保留既有的 `status` 诊断并退出 1，不会返回一份完成的 findings 报告或成功的空报告。

<a id="h-cli-invalid-report-requests"></a>
###### 无效的 report 请求

两种显式 report 模式都会在根选择或条目发现之前拒绝这些请求：

- 不支持的 report 值，包括空字符串。
- 位置参数形式的条目名，即使带批量标志。
- 没有显式批量范围。
- `--archived` 与 `--all`、`--changes` 或 `--specs` 合用。

JSON 模式下，被拒绝的请求以 1 退出，只带一个单元素 `status` 数组，没有 `root` 或报告载荷：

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

人类模式把错误打印到 stderr。不带值的裸 `--report` 是 Commander 的语法错误，打印到 stderr（带 `--json` 时也一样），不使用这个诊断封装。

<a id="h-cli-filter-a-full-report-externally"></a>
###### 在外部过滤 full 报告

想要自定义 JSON 视图，可用 `jq` 或 PowerShell 过滤 full 报告。下面这些脚本示例保留校验退出码，且不动命令错误文档。

Bash 配 `jq`：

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

PowerShell：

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

这些自定义视图保留 full 报告的键，但省略干净条目；它们既不是完整的 full-v1 报告，也不是带版本的 `--report findings` 结构。

<a id="h-cli-openspec-archive"></a>
#### openspec archive

把已完成的变更移入归档并更新主 spec。

与 AI 智能体协作时请改用 [archive 技能](#h-skills-openspec-archive-change)：CLI 应用固定的合并规则，可能拒绝技能能在上下文中协调的 spec 变更。

**维护模式：** 我们会修确定性合并实现的 bug，但不打算新增合并特性。既有 CLI 工作流继续受支持。我们打算替换合并实现，并在做破坏性改动前为脚本和 CI 提供迁移路径。见 [#2033](https://github.com/Fission-AI/OpenSpec/issues/2033)。

```bash
openspec archive add-rate-limit -y                # archive one change, merge its deltas
openspec archive add-rate-limit -y --skip-specs   # archive without touching the specs
```

不带名字时，archive 会提示你挑一个变更。在非交互式终端中以 1 退出，并打印重跑命令。

**参数**

| 参数 | 说明 |
|---|---|
| `change-name` | 要归档的变更，按文件夹名（`add-rate-limit`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `-y, --yes` | 对所有确认回答 yes：spec 更新、任务未完成、跳过校验。 |
| `--skip-specs` | 归档但不动主 spec（基础设施、工具、纯文档类变更）。 |
| `--no-validate` | 跳过校验。Archive 会先请你确认，`-y` 替你回答。 |
| `--json` | 打印结构化结果而非文本。需要 `--yes` 确认 spec 更新。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

成功运行会报告任务状态、预览 spec 更新、应用它们，并给出归档文件夹名：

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

变更文件夹整体移到 `openspec/changes/archive/2026-08-11-add-rate-limit/`，名字前加上当天日期。每个 delta 合并进其主 spec：上面那条 ADDED 需求被追加到 `openspec/specs/api/spec.md`。不带 `-y` 时，archive 展示预览并在更新前询问；拒绝仍会归档变更，但 spec 不动。

带 `--json --yes`：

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

Archive 会先校验变更，失败则拒绝：

```
Validation errors in change delta specs:
  ✗ ADDED "Rate limiting" must include at least one scenario

Validation failed. Please fix the errors before archiving.
To skip validation (not recommended), use --no-validate flag.
```

任务未完成只警告、不阻塞。交互式 archive 会询问是否继续，`-y` 自行继续：

```
Task status: 1/2 tasks
Warning: 1 incomplete task(s) found. Continuing due to --yes flag.
```

**退出码**

- `0`：变更已归档，无论是否更新 spec。
- `1`：校验失败、变更名未知，或需要确认但读不到回答。

<a id="h-cli-openspec-new"></a>
#### openspec new

创建新的变更目录。

```bash
openspec new change add-caching                                # metadata only
openspec new change add-search --goal "Users can search docs"  # record a goal
```

`new` 只有一个子命令 `new change <name>`。它创建 `openspec/changes/<name>/`，其中仅含一个 [`.openspec.yaml` 元数据文件](#p-configuration-change-metadata)：

```yaml
schema: spec-driven
created: 2026-08-11
```

在链接了[预设](#p-presets)的项目里，该文件中是 `preset` 而不是 `schema`。

此处不搭建产物（proposal、specs、design、tasks），你之后再写，`openspec status` 会告诉你下一个是哪个。

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 变更的文件夹名（`add-caching`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--description <text>` | 同时在变更目录里用这段文本创建 `README.md`。 |
| `--goal <text>` | 在 `.openspec.yaml` 中存一行 `goal:`。 |
| `--preset <name>` | 该变更使用的[预设](#p-presets)。默认取 `openspec/config.yaml` 中链接的第一个。 |
| `--schema <name>` | 该变更的工作流 schema，不用预设。默认 `spec-driven`，也是唯一随包提供的 schema。不能与 `--preset` 合用。 |
| `--json` | 把创建的变更打印为 JSON 而非文本。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching
```

若变更使用预设，`Schema:` 之后会多一行 `Preset:`，下面这份 JSON 的 `change` 里也会有 `preset` 字段。

没找到 `openspec/` 目录时，`new change` 会在当前位置创建一个并说明：

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching

Note: no OpenSpec root was found here, so one was created at openspec/.
Run `openspec init` to finish setting this project up, or delete that directory if you meant a different project.
```

这段提示与其余人类可读输出一起走 stdout，带 `--json` 时绝不出现。

带 `--json`、且项目已有 `openspec/` 时：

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

没找到 `openspec/` 目录、`new change` 自己创建了一个时，JSON 结构相同，但 `root.path` 是你运行命令的目录，`root.source` 为 `implicit`：

```json
"root": {
  "path": "/Users/you/projects/my-app",
  "source": "implicit"
}
```

**退出码**

- `0`：变更已创建。
- `1`：变更已存在、schema 未知、预设未链接，或 `--preset` 与 `--schema` 合用。

<a id="h-cli-openspec-status"></a>
#### openspec status

报告某个变更或所有进行中变更的产物完成状态。

```bash
openspec status --change add-rate-limit          # checklist view
openspec status --change add-rate-limit --json   # structured report
openspec status --all                            # every active change
openspec status --all --json                     # one batch report
```

存在进行中变更时，必须且只能用 `--change` 或 `--all` 之一。两者都不给时，status 以 1 退出并列出可用的变更，即便只有一个：

```text
✖ Error: Missing required option --change (or --all for every active change). Available changes:
  add-rate-limit
```

项目没有进行中变更时，status 打印 `No active changes. Create one with: openspec new change <name>`，即使不带任何标志也以 0 退出。带 `--all --json` 时，同样的空状态是 `{ "changes": [], "message": "No active changes.", "root": ... }`。

**选项**

| 标志 | 作用 |
|---|---|
| `--change <id>` | 要报告的变更，按文件夹名。 |
| `--all` | 报告所有进行中变更，按名字排序。不能与 `--change` 合用。 |
| `--schema <name>` | 覆盖该变更的 schema。名字未知会报错。 |
| `--json` | 打印结构化报告而非文本。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

一份 schema 产物的清单：`[x]` 完成、`[ ]` 可以开始写、`[-]` 被所依赖产物缺失而阻塞。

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

若变更使用[预设](#p-presets)，`Schema:` 之后多一行 `Preset:`，JSON 里也有 `preset` 字段。

`Next:` 行点名唯一能让变更往前走的命令，因此在全新会话里靠 `openspec status` 就足以接手一个变更：规划未完成时给出下一个就绪产物，所有规划产物齐备后给出 `openspec instructions apply`：

```
[x] proposal
[x] specs
[x] design
[x] tasks

All planning artifacts complete!
Next: openspec instructions apply --change "add-rate-limit" --json
```

当解析出的根是 store 时，它会带上 `--store <id>`，且所点名的命令与 JSON 的 `nextSteps` 句子一致。

`--json` 增加各产物的依赖、解析后的文件路径和一条建议的下一步。已裁剪：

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

带 `--all --json` 时，`changes` 中每个变更都是同样的状态对象，但不再各带 `root`；所选根在信封上出现一次。下面例子裁剪了上面展示过的逐变更状态字段：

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

如果某个变更加载不了，批处理仍继续：该条目含 `changeName` 和一条 `status` 诊断，其他条目照常可用。命令以 1 退出（JSON 模式也一样），好让 CI 不把不完整的报告当成功，JSON 输出仍是一份可解析文档。

**退出码**

- `0`：所请求的每个状态都已打印；空的 `--all` 报告也退出 0。
- `1`：某个请求的变更加载失败、缺少 `--change` 或 `--all`、两个标志合用、变更不存在，或 schema 覆盖值未知。

<a id="h-cli-openspec-instructions"></a>
#### openspec instructions

打印创建产物或变更、实现、归档的指令。你的智能体在工作流中运行它，取回下一步的指令文本。

```bash
openspec instructions create                             # inputs for creating a new change
openspec instructions proposal --change add-rate-limit   # how to write one artifact
openspec instructions apply --change add-rate-limit      # how to implement the change
openspec instructions archive --change add-rate-limit    # inputs for archiving
```

**参数**

| 参数 | 说明 |
|---|---|
| `artifact` | schema 中的产物 id（`spec-driven` 里是 `proposal`、`specs`、`design`、`tasks`），或保留字 `create`、`apply`、`archive`。带 `--change` 时，`create` 改为读取名为 `create` 的 schema 产物。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--change <id>` | 要生成指令的变更。除 `create` 外必填。 |
| `--schema <name>` | 覆盖该变更的 schema。与 `create` 一起用时不用预设。 |
| `--preset <name>` | 仅用于 `create`：该变更将使用的[预设](#p-presets)。默认取 `openspec/config.yaml` 中链接的第一个。不能与 `--schema` 合用。 |
| `--json` | 打印结构化对象而非文本。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

产物形式打印一个指令块：任务、要写的文件、怎么写、该产物的模板，以及完成它解锁什么。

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

`apply` 打印上下文文件、任务进度和工作指令：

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

若变更使用[预设](#p-presets)，每种形式都会包含预设的设置，也会打印一行 `Preset:`，JSON 里有 `preset` 字段。

必需产物缺失时，`apply` 改为报告 `### ⚠️ Blocked` 并点名它们。`archive` 打印变更名，加上配置里的项目 context 和操作指引；都没配置时它会说明这一点，且不多说别的。

带 `--json` 时每种形式返回一个对象。产物形式的开头：

```json
{
  "changeName": "add-rate-limit",
  "artifactId": "proposal",
  "schemaName": "spec-driven",
  "changeDir": "/Users/you/projects/my-app/openspec/changes/add-rate-limit",
  ...
```

随后是 `outputPath`、`existingOutputPaths`、完整的 `instruction` 和 `template` 字符串、`dependencies`、`unlocks` 以及 `root`。`apply` 形式带 `contextFiles`、`progress`、`trackingFiles`、`tasks`（已废弃）、`taskTrackingConfigured`、`state`（`blocked`、`ready`、`all_done`）和 `instruction`。

`create` 不需要变更。它打印项目 context，带 `--json` 时返回 `context`（若有）、`root` 和下面的生命周期字段。没有 OpenSpec 根时以 1 退出，JSON 带 `"root": null` 和一条 `status` 诊断。

`trackingFiles` 列出存放该变更任务的每个文件的绝对路径。请在那里读取并勾选任务，从 `progress`（`total`、`complete`、`remaining`）取计数。schema 不跟踪任务、或尚无被跟踪文件时，列表为空。

```json
"progress": { "total": 3, "complete": 1, "remaining": 2 },
"trackingFiles": [
  "/Users/you/projects/my-app/openspec/changes/add-rate-limit/tasks.md"
]
```

`tasks` 已废弃，会保留到下个大版本（[#2487](https://github.com/Fission-AI/OpenSpec/issues/2487)），请改用 `trackingFiles` 和 `progress`。

每个 `tasks` 条目带 `id`、`description`、`done`、`sourcePath` 和 `line`。`sourcePath` 是提供该任务的被跟踪文件的绝对路径，`line` 是该任务复选框在文件中从 1 开始的行号，`description` 是任务全文：折行到多行的任务会作为一行返回，并去掉末尾的 `\` 换行。

`taskTrackingConfigured` 恒为布尔值：schema 设置了非 null 的 [`apply.tracks`](#h-schemas-schema-yaml-tracks) 时为 `true`（即使没有文件匹配），否则为 `false`。若某个匹配到的被跟踪文件读不了，`unavailableTrackingFiles` 会含其绝对 `path` 和错误 `reason`，且该文件仍列在 `trackingFiles` 中；所有匹配文件都可读时省略该字段。可读文件仍贡献 `tasks` 和 `progress`，但在每个匹配文件都读到之前，`state` 不会是 `all_done`。

**生命周期字段**

当该步骤的 hook 上配置了[生命周期动作](#p-lifecycle-actions)时，`create`、`apply`、`archive` 会加上一个可选的 `lifecycle` 字段：

| 字段 | 内容 |
|---|---|
| `before` | `change.<step>.before` 上的动作，按 trigger 顺序。 |
| `completed` | `change.<step>.completed` 上的动作，按 trigger 顺序。 |
| `handling` | 给智能体的指令：何时运行每个动作、如何尊重其模式。措辞可能随发行版变化。 |

每个动作带 `id`、`mode`、`title`、`instructions`，设置了的话还有 `description`。没有动作的检查点会省略，没有 trigger 匹配时整个 `lifecycle` 省略。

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

当 `lifecycle:` 块无效时，输出改为带 `lifecycleError`，其中有 `message`、`issues`（每个问题一个字符串）和 `fix`。其余输出不变，命令仍以 0 退出。文本输出把同样信息打印在 `### Lifecycle Actions` 或 `### Lifecycle Config Error` 下。

**内置工作流如何使用这些字段**

- Create hook 覆盖全部五个创建类工作流：New、Propose、Fast-forward、经确认的 Explore 记录、Onboard。创建失败跳过 completion，恢复已有变更不会重放 Create 动作。
- 被阻塞的 Apply 跳过两个检查点；暂停的 Apply 跳过 completion；已完成的 Apply 只再跑一次 completion。
- 归档取消或预检冲突会跳过两个检查点；Bulk Archive 逐个变更处理；即便没有同步 spec，成功移动后也会执行 completion。
- 初次 Archive 或 Bulk Archive 的指令读取失败可以不带动作继续，但返回的 `lifecycleError` 会阻止相关写入。
- 内置工作流使用初始操作时的动作列表。

**退出码**

- `0`：指令已打印。
- `1`：产物未知、变更未知、schema 未知、预设未链接，或缺少 `--change`。每个错误都会列出合法值。没有 OpenSpec 根时 `create` 以 1 退出。

<a id="h-cli-openspec-lifecycle"></a>
#### openspec lifecycle

检查 `openspec/config.yaml` 中 `lifecycle:` 下配置的[生命周期动作](#p-lifecycle-actions)。它只有一个子命令。

<a id="h-cli-openspec-lifecycle-actions"></a>
##### openspec lifecycle actions

按 hook 列出已配置的动作。它不执行任何东西，也不启动智能体。

```bash
openspec lifecycle actions                                    # every hook with a trigger
openspec lifecycle actions --at change.apply.before           # one hook, with instructions
openspec lifecycle actions --at change.apply.before --json    # one hook, for skills and scripts
```

**选项**

| 标志 | 作用 |
|---|---|
| `--at <hook>` | 显示某一个 hook 的动作，按 trigger 顺序，并带其指令。接受内置 hook 或 `custom.` hook。 |
| `--json` | 打印结构化对象而非文本。 |
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |

**输出**

不带 `--at` 时，按第一条 trigger 出现的顺序列出每个有 trigger 的 hook，其动作按 trigger 顺序编号：

```text
Lifecycle actions (/Users/you/projects/my-app)

change.apply.before
  1. check-requirements (suggest): Check linked requirements before implementation
     Flag missing or conflicting requirements from the linked issue.

Show one hook with its instructions: openspec lifecycle actions --at <hook>
```

什么都没配置时打印 `No lifecycle actions are configured.` 并以 0 退出。带 `--json` 时返回 `root` 和 `hooks`（`{ hook, actions }` 的列表）。

带 `--at` 时，文本形式把每个动作的指令作为 `|` 行加上。合法但没有 trigger 的 hook 打印 `No lifecycle actions are configured for <hook>.`。JSON 形式返回 `hook`、`root` 和 `actions`：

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

在链接了[预设](#p-presets)的项目中，每个预设的动作跟在项目的动作之后，置于一行 `Preset:` 下：

```text
Preset: strict-tdd

change.apply.completed
  1. verify-tests (auto): Run the whole test suite
```

带 `--json` 时，`presets` 列表保存每个预设的 `name` 及其 `hooks`（用 `--at` 时则是 `actions`）。某个预设的动作不可用时改为带 `error`，命令仍以 0 退出。

合法但没有 trigger 的 hook，其 `actions` 为 `[]`。没有 `title` 的动作把 id 作为标题返回。

hook 名无效或 `lifecycle:` 块无效时，会逐条打印问题和修复办法：

```text
Error: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Fix: Fix lifecycle: in /Users/you/projects/my-app/openspec/config.yaml, then check it with openspec lifecycle actions.
```

带 `--json` 时，失败返回 `status` 列表而不是 `actions`，每条带 `code`。hook 错误用 `invalid_lifecycle_hook`，配置错误用 `invalid_lifecycle_config`。根选择错误使用自己的 code，例如没有本地根但存在已注册 store 时用 `no_root_with_registered_stores`。

**退出码**

- `0`：动作已列出，包括空列表。
- `1`：hook 名无效、`lifecycle:` 块无效，或根选择出错。

<a id="h-cli-openspec-templates"></a>
#### openspec templates

打印某个 schema 各产物解析后的模板路径。

```bash
openspec templates          # default schema: spec-driven
openspec templates --json   # map of artifact ids to paths
```

**选项**

| 标志 | 作用 |
|---|---|
| `--schema <name>` | 要解析的 schema。默认 `spec-driven`。 |
| `--json` | 打印产物 id 到模板路径的 JSON 映射。 |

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

`Source` 说明 schema 从哪里解析而来：`project`（项目中的 `openspec/schemas/`）、`user`（全局覆盖）、`package`（CLI 内置）。project 优先于 user，user 优先于 package。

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

- `0`：路径已打印。
- `1`：schema 未知，错误会列出可用 schema。

<a id="h-cli-openspec-schemas"></a>
#### openspec schemas

列出可用的工作流 schema。

```bash
openspec schemas          # names, descriptions, artifact order
openspec schemas --json   # machine-readable, for agent use
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 输出（供智能体使用）。 |

**输出**

```
Available schemas:

  spec-driven
    Default OpenSpec workflow - proposal → specs → design → tasks
    Artifacts: proposal → specs → design → tasks
```

来自项目的 schema 标注 `(project)`，全局覆盖标注 `(user override)`。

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

- `0`：schema 已列出。
- `1`：schema 列表读不了。

<a id="h-cli-openspec-schema"></a>
#### openspec schema

检查、分叉或创建 schema（实验性）。每个子命令都会先在 stderr 打印 `Note: Schema commands are experimental and may change.`。

```bash
openspec schema which spec-driven          # where a schema resolves from
openspec schema fork spec-driven my-flow   # copy a schema into the project
openspec schema init my-schema             # create a schema from scratch
```

| 子命令 | 作用 |
|---|---|
| `which` | 显示 schema 从哪解析而来。 |
| `validate` | 检查 schema 的结构和模板。 |
| `fork` | 把现有 schema 复制进项目以便自定义。 |
| `init` | 新建项目本地 schema。 |

Schema 从三个位置解析，先命中者胜出：

| 来源 | 位置 |
|---|---|
| `project` | 当前项目的 `openspec/schemas/`。 |
| `user` | `~/.local/share/openspec/schemas/`（尊重 `XDG_DATA_HOME` 和 Windows `%LOCALAPPDATA%`）。 |
| `package` | 随 CLI 发布的 schema，`spec-driven` 就在这里。 |

<a id="h-cli-openspec-schema-which"></a>
##### openspec schema which

显示 CLI 将使用 schema 的哪一份副本。

```bash
openspec schema which spec-driven
openspec schema which --all        # every schema, grouped by source
```

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 要查找的 schema。除非设置了 `--all` 否则必填，两者都没有时 which 以 1 退出。 |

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

当更高优先级的副本遮蔽了另一份时，会有 `Shadows:` 一节列出被遮蔽的副本。带 `--json`：

```json
{
  "name": "my-flow",
  "source": "project",
  "path": "/Users/you/projects/my-app/openspec/schemas/my-flow",
  "shadows": []
}
```

名字未知时以 1 退出并列出可用 schema。

<a id="h-cli-openspec-schema-validate"></a>
##### openspec schema validate

检查 schema 的结构和模板。

```bash
openspec schema validate spec-driven   # one schema, from any source
openspec schema validate               # every project-local schema
```

它核验 `schema.yaml` 存在且可解析、结构符合 schema 格式、每个产物的模板文件存在于该 schema 的 `templates/` 目录内，以及依赖图没有成环或未知引用（包括 `apply.requires` 中）。`apply.tracks` 的值若与任何产物的 `generates` 值不完全相等，会打印一行 `warning:` 但不导致校验失败，因为此时 OpenSpec 无法判断该文件属于哪个产物的进度。

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印结构化报告而非文本。 |
| `--verbose` | 打印每个校验步骤。 |

**输出**

```
✓ Schema 'spec-driven' is valid
```

不带名字时，每个项目 schema 在 `Validation Results:` 标题下占一行。失败的 schema 列出其问题，运行以 1 退出：

```
✗ Schema 'my-schema' has errors:
  error: Template file 'tasks.md' not found for artifact 'tasks'
```

<a id="h-cli-openspec-schema-fork"></a>
##### openspec schema fork

把现有 schema 复制进项目，以便自定义。

```bash
openspec schema fork spec-driven my-flow
```

**参数**

| 参数 | 说明 |
|---|---|
| `source` | 要复制的 schema，可来自任意来源位置。 |
| `name` | 副本的名字，kebab-case（`my-workflow`）。默认 `<source>-custom`。 |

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

分叉落在 `openspec/schemas/`，其 `schema.yaml` 中的 `name:` 字段会被改写为新名字：

```
openspec/schemas/my-flow/
├── schema.yaml
└── templates/
    ├── design.md
    ├── proposal.md
    ├── spec.md
    └── tasks.md
```

目标已存在会报错，除非传 `--force`。保持源名字不变的分叉会遮蔽原版。

<a id="h-cli-openspec-schema-init"></a>
##### openspec schema init

用起始模板新建一个项目本地 schema。

```bash
openspec schema init my-schema --description "Lightweight flow" --artifacts proposal,tasks
```

在交互式终端里既不给 `--description` 也不给 `--artifacts` 时，init 会询问描述、产物复选框，以及是否把该 schema 设为项目默认值。非终端环境使用下面列出的默认值。

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 新 schema 的名字，kebab-case（`my-workflow`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--description <text>` | schema 描述。默认 `Custom workflow schema for <name>`。 |
| `--artifacts <list>` | 逗号分隔的产物 ID，取自 `proposal`、`specs`、`design`、`tasks`。默认全部四个。 |
| `--default` | 把 `schema: <name>` 写入已有的 `openspec/config.yaml` 或 `openspec/config.yml`；两者都不存在时创建 `openspec/config.yaml`。新变更使用该 schema。 |
| `--no-default` | 跳过关于默认值的提示。 |
| `--force` | 覆盖同名的已有 schema。 |
| `--json` | 以 JSON 打印结果。 |

创建 schema 与 `--default` 的配置更新是一次操作。如果 OpenSpec 无法校验或写入配置，它会让配置和任何已有 schema 都保持原样。

**输出**

```
✔ Created schema 'my-schema'

Schema created at: /Users/you/projects/my-app/openspec/schemas/my-schema

Artifacts: proposal, tasks
```

磁盘上的结构：

```
openspec/schemas/my-schema/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

`schema.yaml` 把所选产物连同依赖接好。包含 `tasks` 时还会得到一个跟踪 `tasks.md` 的 `apply` 阶段。用 `openspec new --schema my-schema` 使用这个 schema。

<a id="h-cli-openspec-preset"></a>
#### openspec preset

把[预设](#p-presets)链接到项目。

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets   # link a preset
openspec preset update                                                    # move to the latest version
openspec preset extract strict-tdd ../openspec-presets                    # make a preset from your project
```

| 子命令 | 作用 |
|---|---|
| `add <preset...> <repo-or-path>` | 从仓库或本地文件夹链接预设。 |
| `update [repo]` | 把已链接预设移到其仓库的最新提交。 |
| `extract <preset> <path>` | 把项目配置搬进一个新预设。 |

在带 `store:` 选择 store 的仓库里，这些命令改的是该 store 的配置。

<a id="h-cli-openspec-preset-add"></a>
##### openspec preset add

在 `openspec/config.yaml` 中链接预设。

```bash
openspec preset add strict-tdd lightweight-tdd https://github.com/acme/openspec-presets
```

**参数**

| 参数 | 说明 |
|---|---|
| `preset` | 预设名，可给一个或多个。 |
| `repo-or-path` | 预设集合：git 仓库的 URL，或本机文件夹的路径。 |

仓库按其默认分支上的最新提交链接。如果项目已经链接了该仓库，其提交保持不变；要链接比该提交更新的预设，先运行 [`openspec preset update`](#h-cli-openspec-preset-update)。

文件夹按你给的路径类型链接：相对路径保存为该文件夹相对 `config.yaml` 所在目录的路径，绝对路径原样保存。

如果某个预设已从本地文件夹链接，再从仓库添加会替换那条链接。否则，链接第二个同名预设会报错。

**输出**

```
Linked strict-tdd, lightweight-tdd from https://github.com/acme/openspec-presets at 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e.
New changes now use the preset strict-tdd instead of the schema spec-driven.
```

**退出码**

- `0`：预设已链接。
- `1`：预设无法下载或使用，或名字被占用。此时 `config.yaml` 不变。

<a id="h-cli-openspec-preset-update"></a>
##### openspec preset update

把已链接预设移到其仓库默认分支的最新提交。

```bash
openspec preset update                                          # every linked repo
openspec preset update https://github.com/acme/openspec-presets # one repo
```

从本地文件夹链接的预设保持原样。[`openspec update`](#h-cli-openspec-update) 不会更新预设。

**输出**

以 Markdown 打印已链接预设及其 schema 的改动，标题只点名发生变化的预设：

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
- `1`：仓库无法访问，或其最新版本的预设不可用。此时 `config.yaml` 不变。

<a id="h-cli-openspec-preset-extract"></a>
##### openspec preset extract

把项目配置搬进一个新预设，并链接该预设。

```bash
openspec preset extract strict-tdd ../openspec-presets
```

**参数**

| 参数 | 说明 |
|---|---|
| `preset` | 预设名，kebab-case。 |
| `path` | 预设集合的文件夹，不存在时 OpenSpec 会创建。 |

| 配置组成部分 | 发生什么 |
|---|---|
| `rules`、`operations`、`lifecycle` | 移进预设。 |
| 默认 schema | 若在 `openspec/schemas/` 中则移进预设集合，若在机器级文件夹中则复制。 |
| `context`、其他 schema | 留在项目中。 |
| 进行中的变更 | 使用默认 schema 的那些切换到预设。 |

**输出**

```
Created the preset strict-tdd: /Users/you/openspec-presets/presets/strict-tdd.yaml
Changes that now use it: add-login

The preset is linked by its path, which works only on this machine. Once you push /Users/you/openspec-presets to a git repo, link it from there:
  openspec preset add strict-tdd <repo>
```

没有切换的变更会失去被移走的那些设置，OpenSpec 会在一条警告中列出它们。

**退出码**

- `0`：预设已创建并链接。
- `1`：预设名或 schema 已被占用，或项目配置无效。不改动任何东西。

<a id="h-cli-openspec-store"></a>
#### openspec store

创建和管理 store：注册在本机上的独立 OpenSpec 仓库。

```bash
openspec store setup team-context --path ~/openspec/team-context   # create and register
openspec store register ~/stores/design-system                     # register an existing checkout
openspec store list                                                # see what's registered
```

注册信息存在每台机器各自的注册表里：`~/.local/share/openspec/stores/registry.yaml`，设置了 `XDG_DATA_HOME` 时为 `$XDG_DATA_HOME/openspec/stores/registry.yaml`。每个子命令都接受 `--json`，用于打印结构化报告而非文本。运行 `openspec store` 时缺少或给了未知子命令，会以 1 退出并列出子命令。

| 子命令 | 作用 |
|---|---|
| `setup [id]` | 创建 store 文件夹并注册。 |
| `register [path]` | 注册已有的 store 文件夹。 |
| `unregister <id>` | 忘掉注册，文件夹仍留在磁盘上。 |
| `bind <path>` | 把某个 store checkout 绑定到本项目。 |
| `unbind` | 解除 store checkout 绑定，不删除文件。 |
| `remove <id>` | 忘掉注册并删除文件夹。 |
| `list`（别名 `ls`） | 列出已注册的 store。 |
| `doctor [id]` | 检查已注册 store 的注册、元数据和 Git 状态。 |

<a id="h-cli-openspec-store-setup"></a>
##### openspec store setup

创建 store 文件夹并注册。

```bash
openspec store setup team-context --path ~/openspec/team-context
```

在交互式终端里，setup 会询问缺失的名字和位置，并在创建任何东西前确认。非终端环境下缺少名字或 `--path` 会以 1 退出，并说明该传哪个标志。对已注册的 store 重跑 setup 会报告 `Registry: already registered`。

当 `--path` 位于另一个 Git 仓库内部时，setup 以 1 退出并给出 `store_setup_inside_git_repo`，因为在那里初始化 store 会把一个仓库嵌进另一个仓库。`--no-init-git` 不创建仓库，因此跳过该检查。当你的主目录本身就是 Git 仓库（例如 dotfiles 仓库）时，可用它把 store 放在 `~/openspec/<id>`。

**参数**

| 参数 | 说明 |
|---|---|
| `id` | store 名，它成为你传给 `--store` 的 id。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--path <path>` | store 应放置的文件夹（`~` 会展开）。 |
| `--init-git` | 初始化 Git 仓库并做一次初始提交。默认。 |
| `--no-init-git` | 跳过所有 Git 动作：不 init、不做初始提交。 |
| `--remote <url>` | 记入 `store.yaml` 的规范克隆源。 |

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

`--json` 报告创建了什么、注册到哪里：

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

<a id="h-cli-openspec-store-register"></a>
##### openspec store register

注册已有的 store 文件夹，例如你克隆来的同事的 store。

```bash
openspec store register ~/stores/design-system
```

该文件夹必须含一个健康的 `openspec/` 根。存在 `.openspec-store/store.yaml` 时，register 复用其中记录的 id；没有时，register 会在创建该元数据前询问，非交互式终端下改用 `--yes`。一台机器对每个 store id 只能注册一个 checkout：同一 id 下的第二个路径，或同一路径配第二个 id，都会以 1 退出。

**参数**

| 参数 | 说明 |
|---|---|
| `path` | 要注册的 store 文件夹（`~` 会展开）。必填。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--id <id>` | store id。默认取元数据或文件夹名。 |
| `--yes` | 确认为健康的 OpenSpec 根创建 store 身份元数据。 |

**输出**

```
Store registered: design-system
Location: /Users/you/stores/design-system
OpenSpec root: ready
Registry: registered
```

`--json` 打印与 `store setup --json` 相同的文档结构。

<a id="h-cli-openspec-store-unregister"></a>
##### openspec store unregister

忘掉注册，文件夹仍留在磁盘上。

```bash
openspec store unregister design-system
```

```
Unregistered store: design-system
Files kept at: /Users/you/stores/design-system
```

<a id="h-cli-openspec-store-bind"></a>
##### openspec store bind

记录该项目目录使用哪个 store checkout。

```bash
openspec store bind openspec/.local/team-plans
```

项目的 `openspec/config.yaml` 必须用 [`checkout: dedicated`](#h-configuration-config-yaml-store) 声明该 store。可在项目根目录或任意子目录运行。

**参数**

| 参数 | 含义 |
|---|---|
| `path` | 所声明 store 的一个 checkout。相对路径从当前目录解析。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印结果。 |

绑定信息本地存放在 `openspec/.local/store-checkout.yaml`。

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

再次绑定同一路径时以 0 退出，且 `"changed": false`。

**失败**

每种失败都以 1 退出且不写绑定。

| Code | 原因 |
|---|---|
| `store_bind_no_project` | 当前目录之上没有 `openspec/` 项目。 |
| `store_bind_not_dedicated` | 项目没有用 `checkout: dedicated` 声明 store。 |
| `store_bind_not_a_pointer_project` | 项目有自己的 `specs/` 或 `changes/` 文件夹。 |
| `store_bind_not_a_checkout` | `path` 不存在，或不是其 `.openspec-store/store.yaml` 指向所声明 store 的健康 OpenSpec 根。 |
| `store_bind_registered_checkout` | `path` 是该 store 已注册的 checkout。 |
| `store_bind_already_bound` | 项目已绑定到另一路径，或绑定读不了。先运行 `openspec store unbind`。 |
| `store_checkout_project_mismatch` | 命令在项目内嵌的某个 Git checkout 里运行。 |

<a id="h-cli-openspec-store-unbind"></a>
##### openspec store unbind

解除本项目的 store checkout 绑定，不删除任何文件。

```bash
openspec store unbind
```

**选项**

| 标志 | 作用 |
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

没有绑定时以 0 退出并打印 `No store checkout binding for <project>.`。

<a id="h-cli-openspec-store-remove"></a>
##### openspec store remove

忘掉注册并删除文件夹。

```bash
openspec store remove design-system --yes
```

交互式下 remove 会在删除前询问。带 `--json` 或处于非交互式终端时，删除需要 `--yes`：

```
Error: Pass --yes to delete store files non-interactively.
Fix: openspec store remove design-system --yes
```

当文件夹缺少匹配的 store 元数据，或其中包含另一个已注册 store（例如作为 Git submodule 引入的 store）时，remove 以 1 退出且什么都不删。此时错误为 `store_remove_contains_registered_store`：先运行 `openspec store unregister <nested-id>`，或用 `openspec store unregister <id>` 只忘掉该 store 而不删除文件。

**选项**

| 标志 | 作用 |
|---|---|
| `--yes` | 确认删除本地 store 文件夹。 |

**输出**

```
Removed store: design-system
Deleted: /Users/you/stores/design-system
```

<a id="h-cli-openspec-store-list"></a>
##### openspec store list

列出已注册的 store，`ls` 是别名。

```bash
openspec store list
```

```
OpenSpec stores (2)

ID              Location
design-system   /Users/you/stores/design-system
team-context    /Users/you/stores/team-context
```

没有注册项时，list 打印 `No stores registered.` 以及接下来可运行的 setup 和 register 命令。

<a id="h-cli-openspec-store-doctor"></a>
##### openspec store doctor

检查已注册 store 的注册、元数据和 Git 状态。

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

- `0`：报告已打印，即使某个 store 报了问题。
- `1`：报告无法运行（例如 store id 未知）。

<a id="h-cli-openspec-doctor"></a>
#### openspec doctor

报告已解析 OpenSpec 根的关系健康状况。

```bash
openspec doctor                       # nearest openspec/ root above your cwd
openspec doctor --store team-context  # a registered store as the root
```

Doctor 是只读的：绝不克隆、同步或修复。它报告根是否健康，以及 `openspec/config.yaml` 中声明的每个引用在这台机器上是否可解析。当前目录之上没有根、且没有 `--store` 时，以 1 退出并点名你已注册的 store。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |
| `--json` | 以 JSON 打印健康报告。 |

**输出**

```
Doctor

Root
  Location: /Users/you/projects/my-app
  OpenSpec root: ok

References
  - team-context: ok (/Users/you/stores/team-context)
```

带 `--store` 时，根就是该 store，报告会多一行 store 信息：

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

在带[专属 store checkout](#h-stores-using-stores-with-git-worktrees)的项目中，`doctor` 会显示 checkout 和绑定文件，JSON 的 `root` 里带 `binding`：

```
Root
  Location: /Users/you/work/web-app/openspec/.local/team-plans
  OpenSpec root: ok
  Store: team-plans (metadata ok)
  Bound checkout: /Users/you/work/web-app/openspec/.local/team-plans
  Binding file: /Users/you/work/web-app/openspec/.local/store-checkout.yaml
```

**退出码**

- `0`：报告已打印，包括报告问题时。
- `1`：未解析出根（cwd 之上没有 `openspec/`、且没有 `--store`）、`--store` id 未知，或专属项目没有可用绑定。

<a id="h-cli-openspec-context"></a>
#### openspec context

打印已解析 OpenSpec 根的工作上下文：该根，加上 `openspec/config.yaml` 中声明的每个被引 store，各带一条获取命令。

```bash
openspec context                       # nearest openspec/ root above your cwd
openspec context --store team-context  # a registered store as the root
openspec context --json                # agent brief
```

在这台机器上无法解析的引用会进入 `Not available on this machine` 一节，各带一个修复办法。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 用已注册的 store 作为 OpenSpec 根，而非当前项目。 |
| `--json` | 以 JSON 打印智能体简报。 |
| `--code-workspace <path>` | 同时为该集合写一个 VS Code workspace 文件。 |
| `--force` | 覆盖已有的 `--code-workspace` 文件。 |

**输出**

```
Working context for my-app (/Users/you/projects/my-app)

OpenSpec root
  my-app  /Users/you/projects/my-app

Referenced stores
  team-context  /Users/you/stores/team-context
    Fetch: openspec show <spec-id> --type spec --store team-context
```

带 `--store` 时，整个集合就是该 store：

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

**写 workspace 文件**

`--code-workspace` 在你给的路径写一个 VS Code workspace 文件：根占一个文件夹，每个可用的被引 store 占一个 `ref:<id>` 文件夹。不可用的引用被跳过，并在摘要行中点名，如 `Wrote /Users/you/projects/my-app/openspec.code-workspace (2 folders)`。摘要打印到 stderr，因此 `--json` 的 stdout 仍是一份 JSON 文档。文件已存在时以 1 退出，除非传 `--force`。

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

- `0`：报告已打印。
- `1`：未解析出根（cwd 之上没有 `openspec/`、且没有 `--store`），或 `--code-workspace` 写入被拒绝。

<a id="h-cli-openspec-workset"></a>
#### openspec workset

编排、保存并打开个人工作视图。workset 是一份保存下来的、具名的文件夹清单，供你跨文件夹一起工作。

```bash
openspec workset create checkout --member ~/projects/checkout-api --member web=~/projects/checkout-web
openspec workset list
openspec workset remove checkout --yes
```

| 子命令 | 作用 |
|---|---|
| `create [name]` | 编排并保存一份由你选定文件夹组成的具名工作视图。 |
| `list`、`ls` | 显示已保存的 workset 及其成员。 |
| `open <name>` | 在你的工具中打开已保存的 workset（编辑器窗口或智能体会话）。 |
| `remove <name>` | 删除已保存的 workset（成员文件夹绝不会被碰）。 |

workset 纯属本地：

- 其状态只在一个文件夹里：`~/.local/share/openspec/worksets/`（设置了 `$XDG_DATA_HOME` 时为 `$XDG_DATA_HOME/openspec/worksets/`；Windows 为 `%LOCALAPPDATA%\openspec\worksets\`）。
- 不向成员文件夹写任何东西，也不提交或共享任何内容。
- 删掉那一个文件夹就抹去全部痕迹。

<a id="h-cli-openspec-workset-create"></a>
##### openspec workset create

保存一份具名的文件夹工作视图。

```bash
openspec workset create checkout \
  --member ~/projects/checkout-api \
  --member web=~/projects/checkout-web
```

在交互式终端里，create 会询问标志没提供的部分：名字、逐个文件夹、工具，然后提出是否现在打开该 workset。非终端环境下缺少名字或成员会报错。名字已存在永远算错误，请先移除。

**参数**

| 参数 | 说明 |
|---|---|
| `name` | workset 名。kebab-case：小写字母、数字、单个连字符。非交互式终端中必填。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--member <member>` | 成员文件夹，形如 `<path>` 或 `<name>=<path>`，可重复。第一个是主成员。路径必须是已存在的文件夹，标签默认取文件夹自己的名字。 |
| `--tool <id>` | 打开此 workset 的首选工具。内置 id：`code`（VS Code）、`cursor`（Cursor）。`claude` 和 `codex` 暂时禁用。 |
| `--json` | 以 JSON 打印保存的 workset。 |

**输出**

```
Saved workset 'checkout' (2 members) to your machine.
Open it any time with: openspec workset open checkout
```

<a id="h-cli-openspec-workset-list"></a>
##### openspec workset list

显示已保存的 workset 及其成员，按名字排序。

```bash
openspec workset list   # alias: ls
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印 workset。 |

**输出**

每个 workset 一块：名字、其工具（若有），然后每个成员一行 `name  path`。没有保存项时打印 `No worksets saved. Create one with: openspec workset create`。

```
checkout
  checkout-api  /Users/you/projects/checkout-api
  web           /Users/you/projects/checkout-web
checkout-tool  (opens in VS Code)
  checkout-api  /Users/you/projects/checkout-api
```

带 `--json`：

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

<a id="h-cli-openspec-workset-open"></a>
##### openspec workset open

在你的工具中打开已保存的 workset。编辑器类工具（`code`、`cursor`）拿到生成的 `.code-workspace` 文件，打开一个窗口后命令返回。CLI 智能体类工具（`claude`、`codex`）本会接管这个终端并附上每个成员，相关流程正在重做，因此暂时禁用，目前 workset 在 IDE 中打开。

```bash
openspec workset open checkout                # saved tool, or a prompt
openspec workset open checkout --tool cursor  # this tool just this once
```

**参数**

| 参数 | 说明 |
|---|---|
| `name` | 要打开的 workset。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--tool <id>` | 仅本次用这个工具打开。 |

既没有 `--tool`、也没有已保存的工具时，open 会让你挑一个已安装的工具；非交互式终端下改为以 1 退出。

- 已不存在的成员文件夹会被跳过并警告。主成员缺失时，下一个仍存在的成员成为本次打开的主成员。一个成员文件夹都不存在时，打开失败。
- `--json` 被拒绝：open 会把终端交给工具，没有 JSON 模式。
- 启动失败时，错误以手工路径收尾：workspace 文件路径和成员列表。

**退出码**

- 与工具一致：命令以工具自己的退出码退出，信号则为 `128+n`（Ctrl-C 后是 `130`）。
- `1`：workset 未知、没有可用成员文件夹，或没有可用工具。

<a id="h-cli-openspec-workset-remove"></a>
##### openspec workset remove

删除已保存的 workset 及其生成的 `.code-workspace` 文件。成员文件夹绝不会被碰。

```bash
openspec workset remove checkout --yes
```

在交互式终端里，remove 会展示该 workset 并请你确认。带 `--json` 或处于非终端环境时，需要 `--yes`，否则以 1 退出。

**选项**

| 标志 | 作用 |
|---|---|
| `--yes` | 非交互式地确认移除。 |
| `--json` | 以 JSON 打印移除结果。 |

**输出**

```
Removed workset 'checkout'. Member folders were not touched.
```

<a id="h-cli-openspec-version"></a>
#### openspec version

报告正在运行的 OpenSpec 版本以及这一份是怎么装的。

```bash
openspec version                 # local version and install details
openspec version --json          # structured local report
openspec version --check         # also check for an update
openspec version --check --json  # structured local and update report
```

不带 `--check` 时，这条命令纯本地、不发网络请求，在 OpenSpec 项目之外也能用。既有的 `openspec --version` 标志仍是最简形式，只打印裸版本号。

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印一份带版本号的 JSON 文档而非文本。 |
| `--check` | 检查是否有新发行版。npm、project 和 source 安装询问配置好的 npm registry；独立安装版改问 GitHub releases（见下）。 |

**输出**

全局 npm 安装：

```text
OpenSpec 1.13.2 (npm, global)
```

安装范围取值为 `global`、`project`、`temporary`（npx 这类临时运行器）、`source`（某个 checkout）或 `standalone`（[独立安装版](#h-installation-install)）。识别不出的细节，OpenSpec 会省略而不是猜。

`--json` 把未知细节保留为显式的 `null`：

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

带 `--check` 时，若有可用更新，且 OpenSpec 能为该安装识别出安全的命令，就会加上最新版本和该命令：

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

更新状态取值：

| 状态 | 含义 |
|---|---|
| `available` | 有比当前版本更新的、可安全安装的版本。 |
| `current` | 检查完成，未发现更新版本。 |
| `disabled` | 设置了 `OPENSPEC_NO_UPDATE_CHECK`，或（仅 npm 安装）registry 覆盖被拒绝。`latest` 为 `null`。 |
| `offline` | registry 或 GitHub 不可用、拒绝请求（例如限流），或返回了无法使用的响应。`latest` 为 `null`。 |

对独立安装版，更新命令是 `openspec install`，检查内容与那条命令能拿到的保持一致：GitHub 上附带了 `SHA256SUMS` 的最新稳定发行版。几分钟前刚发布、文件还没附上的发行版不会被提供。npm registry 设置不适用于这项检查。

因为 `--check` 是显式请求，即使遥测关闭（`DO_NOT_TRACK`、`OPENSPEC_TELEMETRY=0`、`telemetry.enabled: false`）或在 CI 中也会执行。只有 `OPENSPEC_NO_UPDATE_CHECK`、或（对 npm 安装）被拒绝的非 HTTPS registry 覆盖才会关掉它；`openspec update` 中的后台检查在上述所有情况下仍保持关闭。被禁用和离线的检查仍以 0 退出，因为"是否有更新"只是参考信息。这条命令从不升级 OpenSpec；`canSelfUpgrade` 只报告既有的 `openspec update` 路径能否安全升级这一份。

**退出码**

- `0`：本地报告已打印，包括被禁用或离线的更新检查。
- `1`：命令语法无效，例如不支持的 `--upgrade` 选项。

<a id="h-cli-openspec-install"></a>
#### openspec install

安装独立版 `openspec`。从 npm 或 Homebrew 安装版运行它以切换，从独立安装版运行则就地升级。

```bash
openspec install          # newest release
openspec install 1.15.0   # a specific release
```

它会运行[安装脚本](#h-installation-install)：挑选文件全部就绪的最新发行版和你机器对应的文件，并用该发行版的 `SHA256SUMS` 校验：

- **从包管理器发起**：装到 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`），并打印移除旧副本的命令，例如 `npm uninstall -g @fission-ai/openspec`。它自己绝不会移除那个副本。
- **从独立安装版发起**：在原位置、以原文件名替换正在运行的文件。

之后它会说明现在 `openspec` 运行的是哪一份，因为 PATH 上排在前面的包管理器副本不删掉就会一直被优先执行。

**参数**

| 参数 | 说明 |
|---|---|
| `version` | 要安装的发行版，如 `1.15.0`。可选，默认最新。 |

`OPENSPEC_INSTALL_DIR` 和 `OPENSPEC_INSTALL_NAME` 可另选文件夹或文件名。

**退出码**

- `0`：已安装。
- `1`：该版本不是发行版版本，或下载/安装失败。你当前的副本保持原样。

<a id="h-cli-openspec-feedback"></a>
#### openspec feedback

提交关于 OpenSpec 的反馈。

```bash
openspec feedback "Validate output is hard to scan"
openspec feedback "Archive fails on Windows" --body "Steps: init, propose, archive. Error: EPERM."
```

CLI 通过你的 `gh` CLI 把消息作为 GitHub issue 提交到 `Fission-AI/OpenSpec` 仓库。标题变成 `Feedback: <message>`。正文采用 bug 表单的标题结构：`What happened` 下放你的消息，`Details` 下放 `--body` 文本，还有一个请你补上步骤的 `Minimal steps to reproduce` 一节（CLI 填不了这些）。页脚加上 CLI 版本、平台和时间戳，issue 带 `feedback` 标签。如果仓库没定义该标签，CLI 会去掉标签重试并说明。

**参数**

| 参数 | 说明 |
|---|---|
| `message` | 一行摘要，成为 issue 标题。必填。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--body <text>` | 加到 issue 正文里的较长描述。 |

**输出**

成功时：

```
✓ Feedback submitted successfully!
Issue URL: https://github.com/Fission-AI/OpenSpec/issues/1234
```

没装 `gh`、或 `gh` 未登录时，什么都不会提交。CLI 会在 `--- FORMATTED FEEDBACK ---` 标记之间打印格式化好的反馈，再给一个链接，打开已填好标题、what happened（你的消息和 `--body` 文本）、CLI 版本、环境（平台和 Node 版本）的 bug 报告表单，其余部分由你在浏览器里补全。未登录的路径还会加一句 `To auto-submit in the future: gh auth login`。

**退出码**

- `0`：issue 已创建，或走了手工提交兜底（无 `gh`，或 `gh` 未登录）。
- `1`：没给 message。
- `gh` 自己的退出码：`gh` 在认证之后失败（网络、限流、issues 被禁用）。CLI 会先重印你的反馈和手工提交 URL。

<a id="h-cli-openspec-completion"></a>
#### openspec completion

安装或生成 shell 补全。

```bash
openspec completion install        # detect your shell, install, wire up config
openspec completion generate zsh   # print the script to stdout
```

支持的 shell：`zsh`、`bash`、`fish`、`powershell`。每个子命令都接受一个可选的 shell 参数；省略时 CLI 从环境检测你的 shell。

| 子命令 | 作用 |
|---|---|
| `generate [shell]` | 把补全脚本打印到 stdout。 |
| `install [shell]` | 写入脚本并配置 shell 启动文件。 |
| `uninstall [shell]` | 移除脚本和配置块。 |

用 Nix 安装时补全已经就位：flake 包在标准位置附带 Bash、Fish、Zsh 脚本，无需 `install`（见[安装](#h-installation-nix)）。

<a id="h-cli-openspec-completion-generate"></a>
##### openspec completion generate

打印脚本，不写任何东西。

```
#compdef openspec

# Zsh completion script for OpenSpec CLI
# Auto-generated - do not edit manually

_openspec() {
  local context state line
  typeset -A opt_args
...
```

<a id="h-cli-openspec-completion-install"></a>
##### openspec completion install

写入脚本并编辑 shell 配置。配置改动放在 `# OPENSPEC:START` 与 `# OPENSPEC:END` 标记之间。已有脚本会先备份（`.backup-<timestamp>` 副本）。

| Shell | 脚本位置 | 编辑的配置 |
|---|---|---|
| zsh | `~/.zsh/completions/_openspec` | `ZDOTDIR` 为绝对路径时用 `$ZDOTDIR/.zshrc`，否则 `~/.zshrc` |
| bash | `~/.local/share/bash-completion/completions/openspec` | `~/.bashrc` |
| fish | `~/.config/fish/completions/openspec.fish` | 无：fish 会自动加载。 |
| powershell | profile 旁边的 `OpenSpecCompletion.ps1` | `$PROFILE` |

装了 Oh My Zsh 时，脚本改为落在 `$ZSH_CUSTOM/completions/_openspec`（默认 `~/.oh-my-zsh/custom/completions/_openspec`）。

相对路径或以 `~` 开头的 `ZDOTDIR` 会被忽略，改为编辑 `~/.zshrc`。脚本已是最新时再次运行 install，仍会把配置块加进 zsh 实际读取的 `.zshrc`。

**选项**

| 标志 | 作用 |
|---|---|
| `--verbose` | 同时打印安装路径、备份路径以及被编辑的配置文件。 |

**输出**

```
✓ Completion script installed and .zshrc configured successfully

Restart your shell or run: exec zsh
```

<a id="h-cli-openspec-completion-uninstall"></a>
##### openspec completion uninstall

移除脚本和带标记的配置块。动配置之前会先询问（默认 No）。

对 zsh，它清理 install 所编辑的 `.zshrc`；若旧版曾在 `ZDOTDIR` 下于 `~/.zshrc` 留下配置块，也会一并清理。某个块删不掉时，uninstall 会点名该文件并以 1 退出。

**选项**

| 标志 | 作用 |
|---|---|
| `-y, --yes` | 跳过确认提示。 |

**输出**

```
✓ Completion script removed from /Users/you/.zsh/completions/_openspec. Removed OpenSpec configuration from ~/.zshrc
```

**退出码**

- `0`：脚本已生成、安装或移除；取消 uninstall 也退出 0。
- `1`：shell 不支持或未检测到，或 install / uninstall 某一步失败。

<a id="h-cli-openspec-change"></a>
#### openspec change

`show`、`list`、`validate` 的已废弃名词形式。每次运行都先警告并指向动词优先的命令，然后照常执行：

```
Warning: The "openspec change ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec list", "openspec validate --changes").
Warning: "openspec change list" is deprecated. Use "openspec list".
add-rate-limit
```

| 已废弃 | 改用 |
|---|---|
| `openspec change show <name>` | `openspec show <name>` |
| `openspec change list` | `openspec list` |
| `openspec change validate <name>` | `openspec validate <name>`（全部变更：`openspec validate --changes`） |

各标志由动词优先的小节说明。

<a id="h-cli-openspec-spec"></a>
#### openspec spec

`show`、`list`、`validate` 的已废弃名词形式。每次运行都先警告并指向动词优先的命令，然后照常执行：

```
Warning: The "openspec spec ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec show", "openspec validate --specs").
api
```

| 已废弃 | 改用 |
|---|---|
| `openspec spec show <id>` | `openspec show <id>` |
| `openspec spec list` | `openspec list --specs` |
| `openspec spec validate <id>` | `openspec validate <id>`（全部 spec：`openspec validate --specs`） |

各标志由动词优先的小节说明。

## Schema 参考

<a id="p-schemas"></a>

### Schema 概览

<!-- This group states the formats. How schemas shape artifacts and how to
change or write one is customize/schemas.md's job. -->

Schema 定义变更提案产出哪些产物、以什么顺序。在磁盘上它是一个内含 schema.yaml 的文件夹。该文件的每个字段都在 [schema.yaml](#p-schemas-schema-yaml) 页上讲。

<a id="h-schemas-available-schemas"></a>
#### 可用的 schema

CLI 自带一个 schema：

| Schema | 产物 |
|---|---|
| [spec-driven](#p-schemas-spec-driven)（默认） | `proposal`、`specs`、`design`、`tasks` |

项目可以添加自己的 schema，机器也可以全局覆盖。这些文件夹放在哪里、哪一份优先，见 schema.yaml 的[位置](#h-schemas-schema-yaml-location)一节。

在终端中，[`openspec schemas`](#h-cli-openspec-schemas) 会打印项目能看到的所有 schema。

<a id="p-schemas-schema-yaml"></a>

### schema.yaml 字段参考

`schema.yaml` 列出一个工作流会创建的规划文件，同时定义它们的顺序以及向实现的交接。

<a id="h-schemas-schema-yaml-location"></a>
#### 位置

项目级 schema 位于 `openspec/schemas/<name>/` 下：

```text
openspec/schemas/review-first/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

OpenSpec 会检查三个位置来找到该目录，先命中者胜出。

| 副本 | 目录 |
|---|---|
| **1. 项目** | `<project>/openspec/schemas/<name>/` |
| **2. 用户，macOS 与 Linux** | `~/.local/share/openspec/schemas/<name>/` |
| **2. 用户，Windows** | `%LOCALAPPDATA%\openspec\schemas\<name>\` |
| **3. 软件包** | 随 CLI 安装的 schema |

若设置了 `XDG_DATA_HOME`，各平台的用户目录都改为 `$XDG_DATA_HOME/openspec/schemas/<name>/`。

目录名就是 `--schema`、`config.yaml` 和 [`.openspec.yaml`](#h-configuration-change-metadata-schema) 使用的查找键。即使 `name` 字段与目录名不同，OpenSpec 查找时仍用目录名。

[`openspec schema which <name>`](#h-cli-openspec-schema-which) 会打印当前生效目录，以及被它遮蔽的低优先级副本。

<a id="h-schemas-schema-yaml-top-level-fields"></a>
#### 顶层字段

| 字段 | 契约 |
|---|---|
| `name` | **必填。** 作为 schema 名保存的非空字符串。查找仍用目录名。 |
| `version` | **必填。** 作为 schema 修订号保存的正整数。该值不改变 OpenSpec 的行为。 |
| `description` | 可选字符串，由 `openspec schemas` 打印。没有值时该 schema 无描述。 |
| `artifacts` | **必填。** 非空的[产物条目](#h-schemas-schema-yaml-artifact-fields)列表。 |
| `apply` | 可选的 [apply 设置](#h-schemas-schema-yaml-apply-fields)。没有该块时，OpenSpec 使用 [apply 默认值](#h-schemas-schema-yaml-apply-defaults)。 |

<a id="h-schemas-schema-yaml-artifact-fields"></a>
#### 产物字段

`artifacts` 下每个条目定义一个规划文件或一组文件。

| 字段 | 契约 |
|---|---|
| `id` | **必填。** 唯一且非空的字符串，用于依赖、项目规则、命令和 apply 设置。 |
| `generates` | **必填。** 相对路径或 glob，告诉智能体在变更文件夹内把产物写到哪里。 |
| `description` | **必填。** 在发给智能体的指令中标注该产物的字符串。 |
| `template` | **必填。** 指向该产物格式模板的相对路径，位于 schema 的 `templates/` 文件夹内。 |
| `instruction` | 可选指引，告诉智能体该产出什么内容。 |
| `requires` | 必须先完成的产物 ID 列表。默认 `[]`。 |

<a id="h-schemas-schema-yaml-generates"></a>
##### `generates`

路径从变更文件夹起算。对名为 `add-auth` 的变更：

```yaml
generates: proposal.md
```

产物会落在这里：

```text
openspec/changes/add-auth/proposal.md
```

glob 可以匹配多个文件：

```yaml
generates: specs/**/*.md
```

这匹配 `openspec/changes/add-auth/specs/` 下的 Markdown 文件。

OpenSpec 在 `generates` 中识别这些 glob 形式：

- **通配符与字符类**：含 `*`、`?` 或 `[` 的值，如 `specs/**/*.md`、`review-[ab].md`。
- **花括号展开**：可选项如 `review-{api,ui}.md`，以及范围如 `file-{1..3}.md`。
- **扩展 glob**：如 `@(proposal|design).md`、`+(proposal|design).md`、`!(proposal|design).md` 这样的模式。

**字面文件名**：单独一个前导 `!` 并不构成 glob。用 `generates: '!review.md'` 来命名该文件。普通括号如 `(proposal|design).md`、单元素花括号如 `review-{api}.md` 也仍是字面量。

OpenSpec 拒绝绝对路径、含 `..` 段的路径，以及花括号或括号嵌套超过 16 层的 glob（如 `{a,{b,{c,...}}}`）；真实模式只需一两层。它还会拒绝展开后超过 1,024 个模式的 glob，例如重复十一次的 `{a,b}` 或 `file-{1..5000}.md` 这样的范围。报错为 `Artifact output pattern expands to more than 1024 patterns`，真实模式通常只展开出寥寥几个。

<a id="h-schemas-schema-yaml-completion"></a>
###### 完成判定

OpenSpec 只检查输出是否存在，不读取文件来判断产物是否完成。

| `generates` 值 | 何时算完成 |
| --- | --- |
| `proposal.md` | 该文件存在。 |
| `specs/**/*.md` | glob 至少匹配到一个文件。 |

<a id="h-schemas-schema-yaml-template"></a>
##### `template`

路径从 schema 的 `templates/` 文件夹起算。在 `review-first` schema 中：

```yaml
template: proposal.md
```

OpenSpec 读取这个文件：

```text
openspec/schemas/review-first/templates/proposal.md
```

OpenSpec 把模板内容作为输出格式交给智能体，不会把模板复制进变更文件夹。

OpenSpec 拒绝绝对路径和含 `..` 段的路径。

<a id="h-schemas-schema-yaml-requires"></a>
##### `requires`

- **依赖**：`requires` 中每个 ID 必须指向同一 schema 中的另一个产物。
- **就绪状态**：某产物的所有依赖都完成后，它才变为 ready。
- **无效图**：缺失 ID、重复 ID 和依赖成环都会导致校验失败。
- **并列**：多个产物同时就绪时，由它们在 `artifacts` 中的顺序决定 OpenSpec 先返回哪个。

<a id="h-schemas-schema-yaml-apply-fields"></a>
#### Apply 字段

`apply` 定义实现开始前必须存在什么。

| 字段 | 契约 |
|---|---|
| `requires` | **必填。** 在 apply 指令变为就绪前必须存在的产物非空列表。 |
| `tracks` | 可选的、指向变更文件夹内 Markdown 任务文件的相对路径或 glob。默认 `null`。 |
| `instruction` | apply 就绪时发给智能体的可选指引。默认使用内置指引。 |

产物级的 `requires` 控制规划顺序，`apply.requires` 控制 apply 指令何时就绪。

<a id="h-schemas-schema-yaml-tracks"></a>
##### `tracks`

路径从变更文件夹起算。对名为 `add-auth` 的变更，`tracks: tasks.md` 读取：

```text
openspec/changes/add-auth/tasks.md
```

`tracks: "**/tasks.md"` 这样的 glob 会读取每个匹配文件，例如 `backend/tasks.md` 和 `frontend/tasks.md`。OpenSpec 会合并它们的任务与进度。给某个产物的 `generates` 字段设同样的值，让 status 和 list 跟踪同一批文件。`generates` 的花括号限制（16 层深、展开 1,024 个模式）在此同样适用。

如果没有文件匹配，或匹配到的文件里没有带任务文字的复选框，apply 会一直处于 blocked。OpenSpec 识别这些复选框形式：

```markdown
- [ ] Pending task
- [x] Completed task
* [X] Completed task
+ [ ] Pending task
1. [ ] Pending task
2) [x] Completed task
```

任何 Markdown 列表标记都可以：`-`、`*`、`+`，或最多九位数字后跟 `.` 或 `)`。允许前导空格。任务文字可以折行到下面几行，OpenSpec 会把折行内容读作任务的一部分，直到遇到空行、标题、代码围栏或另一个列表项。默认 schema 产出的更严格格式见 [spec-driven 页的 tasks.md 一节](#h-schemas-spec-driven-tasksmd)。

被跟踪文件决定 apply 状态：

- **`blocked`**：没有文件匹配，或没有可读文件含带任务文字的复选框。
- **`ready`**：至少有一个任务待办，或某个匹配文件读不了但另一个提供了任务。
- **`all_done`**：所有被跟踪任务都已勾选，且每个匹配文件都读取成功。

如果某个匹配文件读不了，apply 会保留可读文件中的任务和进度，但不会把变更标为 `all_done`。[Apply JSON 输出](#h-cli-openspec-instructions)会指出每个不可用文件及原因。

OpenSpec 拒绝绝对路径和含 `..` 段的路径。

<a id="h-schemas-schema-yaml-apply-defaults"></a>
##### Apply 默认值

| 行为 | 默认值 |
|---|---|
| 必需产物 | schema 中的每一个产物 |
| 进度跟踪 | 无被跟踪文件 |
| 智能体指引 | 内置 apply 指引 |

<a id="h-schemas-schema-yaml-complete-example"></a>
#### 完整示例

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

<a id="h-schemas-schema-yaml-validation"></a>
#### 校验

[`openspec schema validate <name>`](#h-cli-openspec-schema-validate) 检查：

- 字段类型与必填字段
- 相对路径
- 产物 ID、依赖与成环
- `apply.requires` 的 ID：每个都必须是该 schema 中的产物
- 模板文件

带有未知 `apply.requires` ID 的 schema 无法加载，因此使用它的每条命令都会报错。

当 `apply.tracks` 与任何产物的 `generates` 值不完全相等时，校验只是警告、不失败。OpenSpec 靠比较这两个字符串来找到被跟踪产物，所以任何其他写法都会让它无法判断该文件属于哪个产物的进度。这既包括 `task.md` 这类笔误，也包括 `tracks: tasks/main.md` 对上 `generates: tasks/*.md`——glob 确实产出了该文件，但字符串仍不同。apply 照样会读取该文件，但 `openspec list` 和 `openspec status` 统计的是 `tasks.md`。

校验抓不到这些错误：

| 错误 | 会发生什么 |
|---|---|
| 字段拼错，例如 `instrution` | OpenSpec 忽略它，校验不会报告这个笔误。 |
| `name` 与 schema 目录名不同 | 校验通过。OpenSpec 查找时仍使用目录名。 |

<a id="p-schemas-spec-driven"></a>

### spec-driven schema

`spec-driven` 是 OpenSpec 内置的默认 schema。它设置了哪些字段，由 [schema.yaml](#p-schemas-schema-yaml) 定义。

<a id="h-schemas-spec-driven-artifacts"></a>
#### 产物

工作流起草四个产物：

| 产物 | 文件 | 用途 |
|---|---|---|
| [`proposal`](#h-schemas-spec-driven-proposalmd) | `proposal.md` | 为什么需要这个变更 |
| [`specs`](#h-schemas-spec-driven-delta-specs-specmd) | `specs/<capability-path>/spec.md`，每个能力一份 | 行为发生什么变化 |
| [`design`](#h-schemas-spec-driven-designmd) | `design.md` | 怎么实现 |
| [`tasks`](#h-schemas-spec-driven-tasksmd) | `tasks.md` | 实现清单 |

<a id="h-schemas-spec-driven-drafting-order"></a>
#### 起草顺序

```text
             ┌─ specs ──┐
proposal ────┤          ├── tasks ── apply
             └─ design ─┘
```

Proposal 最先。Specs 和 design 随后，二者顺序不限，而 tasks 需要两者齐备。`tasks.md` 就位后开始实现（[apply](#h-schemas-spec-driven-apply)）。

有两个产物可以跳过：

- **`design`**：当[其触发条件](#h-schemas-spec-driven-designmd)一条都不满足时，智能体会略过它，照样起草 `tasks`。
- **`specs`**：在该变更的 `.openspec.yaml` 中设置 [`skip_specs: true`](#h-configuration-change-metadata-skip_specs)。

<a id="h-schemas-spec-driven-example-change-folder"></a>
#### 变更文件夹示例

名为 `add-user-auth`、所有产物都已起草的变更：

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

<a id="h-schemas-spec-driven-proposalmd"></a>
#### proposal.md

确立为什么需要这个变更。

<a id="h-schemas-spec-driven-structure"></a>
##### 结构

智能体作为输出格式收到的模板（[templates/proposal.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/proposal.md)）：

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

<a id="h-schemas-spec-driven-instructions"></a>
##### 指令

起草该产物时发给智能体的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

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

<a id="h-schemas-spec-driven-delta-specs-specmd"></a>
#### Delta specs（spec.md）

定义行为发生什么变化，proposal 列出的每个能力对应一份 delta spec。

每个 delta spec 就是其能力文件夹内的 `spec.md`。`openspec validate` 和 `openspec archive` 会拒绝写在 `specs/` 下其他文件里的 delta 段落，例如 `specs/user-auth.md`，因为归档永远不会合并它们。

<a id="h-schemas-spec-driven-structure-1"></a>
##### 结构

智能体作为输出格式收到的模板（[templates/spec.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/spec.md)）：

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

<a id="h-schemas-spec-driven-instructions-1"></a>
##### 指令

起草该产物时发给智能体的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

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

<a id="h-schemas-spec-driven-designmd"></a>
#### design.md

解释如何实现该变更。仅在变更需要时才起草。

<a id="h-schemas-spec-driven-structure-2"></a>
##### 结构

智能体作为输出格式收到的模板（[templates/design.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/design.md)）：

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

<a id="h-schemas-spec-driven-instructions-2"></a>
##### 指令

起草该产物时发给智能体的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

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

<a id="h-schemas-spec-driven-tasksmd"></a>
#### tasks.md

把实现拆成可勾选的任务。[apply](#h-schemas-spec-driven-apply) 在这里跟踪进度。

<a id="h-schemas-spec-driven-structure-3"></a>
##### 结构

智能体作为输出格式收到的模板（[templates/tasks.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/tasks.md)）：

```md
# Tasks

## 1. <!-- Task Group Name -->

- [ ] 1.1 <!-- Task description -->
- [ ] 1.2 <!-- Task description -->

## 2. <!-- Task Group Name -->

- [ ] 2.1 <!-- Task description -->
- [ ] 2.2 <!-- Task description -->
```

<a id="h-schemas-spec-driven-instructions-3"></a>
##### 指令

起草该产物时发给智能体的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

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

<a id="h-schemas-spec-driven-apply"></a>
#### Apply

从规划到实现的交接。Apply 是逐条推进 `tasks.md` 的阶段，不是产物。

- **开始**：`tasks.md` 存在且至少列出一个任务时。
- **跟踪**：`tasks.md` 中的复选框，勾选它们就是进度记录。
- **结束**：所有复选框都已勾选。随后 OpenSpec 建议归档该变更。

<a id="h-schemas-spec-driven-settings"></a>
##### 设置

apply 设置（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

```yaml
apply:
  requires: [tasks]
  tracks: tasks.md
  # instruction: shown below
```

<a id="h-schemas-spec-driven-instructions-4"></a>
##### 指令

实现开始时发给智能体的指令（来自 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)）：

```md
Read context files, work through pending tasks, mark complete as you go.
Pause if you hit blockers or need clarification.
```

<a id="h-schemas-spec-driven-schemayaml"></a>
#### schema.yaml

完整的 [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)，指令正文已省略，各自在上面对应小节完整展示。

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

## 配置参考

<a id="p-configuration"></a>

### 配置概览

| 文件 | 位置 | 控制什么 |
| --- | --- | --- |
| [项目配置（config.yaml）](#p-configuration-config-yaml) | `openspec/config.yaml` | 本项目规划所用的 schema、context 和 rules |
| [变更元数据（.openspec.yaml）](#p-configuration-change-metadata) | `openspec/changes/<name>/.openspec.yaml` | 单个变更的工作流 schema、目标、范围和 spec 例外 |
| [CLI 设置（config.json）](#p-configuration-config-json) | `~/.config/openspec/config.json`（Windows 略有不同） | openspec CLI 在这台机器上的行为 |
| 环境变量 | 你的 shell 或 CI 环境 | 遥测退出，以及配置目录和数据目录的位置 |
| Stores | `~/.local/share/openspec/stores/`（Windows 略有不同） | 多仓库 store 背后的注册表和元数据 |
| [已下载的预设集合](#h-configuration-config-yaml-downloads) | `~/.local/share/openspec/presets/`（Windows 略有不同） | 项目从 git 仓库链接的预设 |

<a id="p-configuration-config-yaml"></a>

### 项目配置（config.yaml）

<a id="h-configuration-config-yaml-location"></a>
#### 位置

每个 OpenSpec 项目把配置文件放在项目根目录的 `openspec/config.yaml`。

<a id="h-configuration-config-yaml-fields"></a>
#### 字段

| 键 | 类型 | 必填 | 作用 |
| --- | --- | --- | --- |
| `schema` | 字符串 | 是 | 本项目变更遵循的工作流 schema |
| `context` | 字符串 | 否 | 注入每个产物、apply 和 archive |
| `rules` | 映射：产物 ID → 字符串列表 | 否 | 追加到某个产物内置指引上的额外规则 |
| `operations` | 映射：操作 → 指引列表 | 否 | 对 apply 和 archive 工作的建议性指引 |
| `store` | 字符串或映射 | 否 | 当这个 `openspec/` 只含配置时的兜底 OpenSpec 根 |
| `references` | 列表 | 否 | 其 spec 会被索引进指令的 store |
| `skillsScope` | 字符串：`project` | 否 | 团队把 OpenSpec 技能留在此仓库中 |
| `lifecycle` | 映射：`actions`、`triggers` | 否 | 挂到工作流 hook 上的智能体动作 |
| `presets` | 列表 | 否 | 本项目变更可以使用的预设 |

无效字段绝不会让命令失败。每个字段各自校验，坏值会被带警告丢弃。文件无法读取或不是合法 YAML 时，会带警告被忽略；但 `openspec validate` 例外，它会以 1 退出，好让 CI 发现问题。

有两个字段改为严格校验：[`lifecycle`](#h-configuration-config-yaml-validation) 和 [`presets`](#h-configuration-config-yaml-presets)。

这些字段该写什么，见[项目配置](#p-project-config)。

<a id="h-configuration-config-yaml-schema"></a>
##### schema

本项目中每个变更遵循的工作流 schema。合法值为 `spec-driven` 或项目自定义 schema 的名称。运行 [`openspec schemas`](#h-cli-openspec-schemas) 可列出可用的 schema 名称。

<a id="h-configuration-config-yaml-context"></a>
##### context

自由文本，注入每个产物的指令，并提供给 apply 和 archive。上限 50KB，超出的值会被带警告忽略。

<a id="h-configuration-config-yaml-rules"></a>
##### rules

针对某一个产物的额外规则，追加到 schema 的内置指引上：

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
```

产物 ID 不限于内置名称，因此自定义 schema 的产物也能作为键。

<a id="h-configuration-config-yaml-operations"></a>
##### operations

关于 apply 和 archive 工作如何开展的建议性指引，与产物规则分开：

```yaml
operations:
  apply:
    guidance:
      - Keep test summaries concise
```

只读取 `apply` 和 `archive`。

<a id="h-configuration-config-yaml-store"></a>
##### store

用作 OpenSpec 根的 store id，仅当此 `openspec/` 目录只含配置（没有 `specs/` 或 `changes/`）时才会查询。它是兜底，不是覆盖。完整顺序见[根解析](#h-stores-where-artifacts-get-created-when-using-stores)。

值可以是一个 store id，也可以是一个映射：

```yaml
store:
  id: team-plans
  checkout: dedicated
```

| 键 | 类型 | 必填 | 含义 |
| --- | --- | --- | --- |
| `id` | 字符串 | 是 | store id。 |
| `checkout` | `shared` 或 `dedicated` | 否 | 本项目使用该 store 的哪个 checkout。默认 `shared`。 |

- **`shared`**：使用已注册的 checkout（默认）。直接写 `store: team-plans` 与之等价。
- **`dedicated`**：使用通过 [`openspec store bind`](#h-cli-openspec-store-bind) 绑定到本项目的 checkout。

未知键或 checkout 值均属无效。更早的 CLI 版本不支持映射形式。

搭建与排错见[配合 Git worktree 使用 store](#h-stores-using-stores-with-git-worktrees)。

<a id="h-configuration-config-yaml-references"></a>
##### references

本项目工作所参考的 store id。每个 store 的 spec 索引（id、摘要、获取命令）会加入指令输出。spec 内容绝不会内联，根解析也绝不受影响。条目可以是一个 store id，也可以是带 `id` 和可选 `remote` 克隆源的映射：

```yaml
references:
  - platform-specs
  - id: billing-specs
    remote: git@github.com:acme/billing-specs.git
```

<a id="h-configuration-config-yaml-skillsscope"></a>
##### skillsScope

`skillsScope: project` 记录团队把 OpenSpec 技能留在此仓库中。你选择 **Keep in this project** 时 `openspec update` 会写入它；该文件提交并被拉取后，update 不再询问。以后要把仓库迁到[全局技能](#h-setup-move-an-existing-project-to-the-global-skills)，运行 `openspec init --scope global`，它也会移除这一行。手工删掉这一行不会迁移任何东西：update 会再问一次。

<a id="h-configuration-config-yaml-lifecycle"></a>
##### lifecycle

具名的智能体动作（`actions`）及其挂载的 hook（`triggers`）。OpenSpec 把匹配的动作返回给请求某个 hook 的技能和命令，自身不执行任何动作。这些动作的用途见[生命周期动作](#p-lifecycle-actions)。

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

`lifecycle` 只接受 `actions` 和 `triggers` 两个键，且两者都可选。

<a id="h-configuration-config-yaml-actions"></a>
###### actions

从 action id 到动作的映射。action id 用 kebab-case（如 `check-requirements`）。

| 键 | 契约 |
| --- | --- |
| `instructions` | 必填。智能体遵循的非空字符串。 |
| `title` | 可选。智能体提出该动作时显示的非空字符串。默认取 action id。 |
| `description` | 可选。与标题一起显示的非空字符串。 |

<a id="h-configuration-config-yaml-triggers"></a>
###### triggers

一个列表。每条 trigger 把一个动作挂到一个 hook 上。

| 键 | 契约 |
| --- | --- |
| `on` | 必填。hook 名：内置 hook 或自定义 hook。 |
| `action` | 必填。来自 `lifecycle.actions` 的 action id。 |
| `mode` | 必填。`suggest`（提出并等待用户回答，仅在其接受时执行）或 `auto`（不询问直接执行）。 |

内置 hook 为 `change.create.before`、`change.create.completed`、`change.apply.before`、`change.apply.completed`、`change.archive.before`、`change.archive.completed`。自定义 hook 是 `custom.` 后跟以点分隔的 kebab-case 段，例如 `custom.security-review.completed`。

同一 hook 上的动作保持其 trigger 的顺序。一个动作可以在多个 hook 上有 trigger。

<a id="h-configuration-config-yaml-validation"></a>
###### 校验

以下任意一项都会让整个 `lifecycle:` 块失效：

- 文件顶层写了不止一次 `lifecycle:`
- `lifecycle:` 内存在无法加载的 YAML 别名，例如 `*missing`
- 任何层级的未知键，包括 `command:` 这类未来字段
- trigger 上的 `policy`（尚不支持）
- 重复的 action id，包括重复的 YAML 键
- 两条 trigger 的 `on` 和 `action` 完全相同
- trigger 缺少 `on`、`action` 或 `mode`
- trigger 的 `action` 在 `lifecycle.actions` 中不存在
- `mode` 不是 `suggest` 或 `auto`
- `instructions` 缺失或为空，或 `title`、`description` 为空
- action id 不是 kebab-case
- hook 名既非内置又不以 `custom.` 开头，或自定义 hook 格式错误（`custom.`、`custom..foo`、`custom.Foo`）

无效块不会加载任何动作：

- `openspec lifecycle actions` 以 1 退出并逐条列出问题。
- `openspec validate --all` 在失败的 `config/lifecycle` 项上报告问题并以 1 退出。
- `openspec instructions create`、`openspec instructions apply --change <id>` 和 `openspec instructions archive --change <id>` 报告无效块但仍以 0 退出。带 `--json` 时，它们返回 `lifecycleError` 代替 `lifecycle`，其余输出不变；文本模式下在 `### Lifecycle Config Error` 下打印问题。

不使用 lifecycle 配置的命令（如 `openspec list`、`openspec status`、`openspec archive`，以及针对具体产物的 `openspec instructions <artifact> --change <id>`）会忽略 `lifecycle:` 块，无论其是否有效。

<a id="h-configuration-config-yaml-stores"></a>
###### Stores

对根是某个 [store](#p-stores) 的项目，`lifecycle:` 只从该 store 的 `openspec/config.yaml` 读取。仓库配置与 store 配置绝不合并。

带 `store:` 选择 store 的仓库 `config.yaml` 不能带 `lifecycle:`，其中若有该块会被报作无效，并提示把它移进 store 的配置。

<a id="h-configuration-config-yaml-presets"></a>
##### presets

本项目变更可以使用的预设。预设的用途见[预设](#p-presets)。

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd, lightweight-tdd]
  - path: ../../my-presets
    use: [experimental]
```

每个条目是一个预设集合，来自 git 仓库或本地文件夹：

| 键 | 契约 |
| --- | --- |
| `repo` | git 仓库必填。不带用户名或密码的 HTTPS URL，或不带密码的 SSH URL。 |
| `sha` | git 仓库必填。要使用的提交的完整哈希。 |
| `path` | 本地文件夹必填。该文件夹的绝对路径，或相对于 `config.yaml` 所在目录的路径。 |
| `use` | 必填。要链接的预设名称，至少一个。 |

列表中的第一个预设是新变更的默认预设。

名称必须与预设集合 `presets/` 文件夹中的文件完全匹配，包括大写字母。不能链接两个同名的预设。

<a id="h-configuration-config-yaml-preset-files"></a>
###### 预设文件

预设是预设集合中的 `presets/<name>.yaml`。它可以设置这些字段：

| 键 | 契约 |
| --- | --- |
| `schema` | 必填。预设集合 `schemas/` 文件夹中的 schema 名，或内置 schema 名。若两者同名，用预设集合的。 |
| `context`、`rules`、`operations`、`lifecycle` | 可选。与 `config.yaml` 中相同。 |

任何其他字段都是错误。

<a id="h-configuration-config-yaml-downloads"></a>
###### 下载

OpenSpec 用 Git 把每个提交下载一次，放进其数据目录下的 `presets` 文件夹：

| 平台 | 文件夹 |
| --- | --- |
| macOS、Linux | `~/.local/share/openspec/presets/` |
| Windows | `%LOCALAPPDATA%\openspec\presets\` |

若设置了 `XDG_DATA_HOME`，各平台都改为 `$XDG_DATA_HOME/openspec/presets/`。你可以随时删除该文件夹。

<a id="h-configuration-config-yaml-errors"></a>
###### 错误

任何已链接预设出问题，都会让使用该项目的命令停摆，直到你修复或移除链接。这也包括那些在 `config.yaml` 里本会被带警告忽略的值，例如不是列表的 `rules`。带 `--json` 时，错误的 `code` 以 `preset_` 开头。`openspec init`、`openspec update` 和 `openspec doctor` 仍可运行。

<a id="h-configuration-config-yaml-stores-1"></a>
###### Stores

对根是某个 [store](#p-stores) 的项目，`presets` 从该 store 的 `openspec/config.yaml` 读取。带 `store:` 选择 store 的仓库 `config.yaml` 不能设置 `presets`。

<a id="h-configuration-config-yaml-example"></a>
#### 示例

一份填好的 config.yaml：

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

<a id="h-configuration-config-yaml-legacy-names"></a>
#### 旧名称

当 `config.yaml` 不存在时，`openspec/config.yml` 会被当作别名读取。两者都存在时，`config.yaml` 优先，`config.yml` 被忽略。`openspec init` 创建的是 `config.yaml`。

<a id="p-configuration-change-metadata"></a>

### 变更元数据（.openspec.yaml）

<a id="h-configuration-change-metadata-location"></a>
#### 位置

每个变更把元数据保存在 `openspec/changes/<change-name>/.openspec.yaml`，与它的产物放在一起。创建变更时会写入该文件，填好 `created` 以及 `schema` 或 `preset` 之一。

<a id="h-configuration-change-metadata-fields"></a>
#### 字段

| 键 | 类型 | 必填 | 作用 |
| --- | --- | --- | --- |
| `schema` | 字符串 | 未设置 `preset` 时必填 | 该变更遵循的工作流 schema |
| `preset` | 字符串 | 否 | 该变更使用的预设，替代 schema |
| `created` | 字符串，YYYY-MM-DD | 否 | 记录变更创建日期 |
| `goal` | 字符串 | 否 | 记录变更想达成什么 |
| `affected_areas` | 字符串列表 | 否 | 记录变更预期触及的领域 |
| `initiative` | 映射：`store` 和 `id` | 否 | 记录该变更所属的 initiative |
| `skip_specs` | 布尔 | 否 | 声明该变更不产生 spec delta，因此零 delta 也能通过校验 |
| `retire_capabilities` | 布尔 | 否 | 允许归档时删除被该变更清空的能力 |

<a id="h-configuration-change-metadata-schema"></a>
##### schema

该变更遵循的工作流 schema。它在变更创建时设定，并优先于项目配置，因此即使之后 `openspec/config.yaml` 变了，变更也保留自己的 schema。运行 [`openspec schemas`](#h-cli-openspec-schemas) 可列出可用的 schema 名称。

<a id="h-configuration-change-metadata-preset"></a>
##### preset

该变更使用的[预设](#p-presets)名称。变更从预设获得 schema，因此不需要 `schema`。两者都设置时，`schema` 被忽略。

该预设必须在 `openspec/config.yaml` 中链接过，否则作用于该变更的命令会报错停止。

<a id="h-configuration-change-metadata-initiative"></a>
##### initiative

该变更所属的 initiative，由一个 store id 和一个 initiative id 组成，都用 kebab-case：

```yaml
initiative:
  store: platform-specs
  id: unify-billing
```

`store` 和 `id` 之外的键会被拒绝。目前没有任何命令读取这个关联。

<a id="h-configuration-change-metadata-skip_specs"></a>
##### skip_specs

声明该变更有意不产生 spec delta：纯重构、工具或文档类变更。设置后，校验接受零 delta，且本会生成 spec 文件的产物也算完成。如果 `specs/` 下已存在 spec 文件又设置它，属于校验错误。

<a id="h-configuration-change-metadata-retire_capabilities"></a>
##### retire_capabilities

允许归档时废弃某个能力。当该变更的 REMOVED delta 拿走某能力最后一条需求时，归档会删除该能力的主 spec，而不是停下来。之所以要有这个标志，是因为该删除只能从 git 恢复，因此决定权留给作者。

<a id="h-configuration-change-metadata-extension-keys"></a>
##### 扩展键

以小写 `x-` 开头的顶层键归你所有，用于其他工具或团队随变更保存的数据，例如跟踪系统 ID 或负责人：

```yaml
schema: spec-driven
x-tracker: SB-5497
x-jiraKey: ABC-1
x-owner:
  team: payments
```

- **命名**：小写 `x-` 前缀后至少跟一个字符，且任何位置都不能有空白。前缀之后的大小写和拼写不限，因此 `x-jiraKey` 和 `x-trackerID` 都合格。`X-Tracker`、光秃秃的 `x-`、`x- tracker` 不合格，会被报作未知键。
- **值**：任意 YAML 值。OpenSpec 不读取也不校验它，它不改变任何行为。
- **范围**：仅限顶层。`initiative` 内的 `x-` 键和其中任何其他键一样仍会被拒绝。
- **校验**：扩展键绝不会被报作未知，因此带扩展键的变更能通过 `openspec validate --strict`。
- **归档**：文件随变更原样移动，扩展键一并保留。

<a id="h-configuration-change-metadata-example"></a>
#### 示例

一份填好的 .openspec.yaml：

```yaml
schema: spec-driven
created: 2026-08-14
goal: Add magic-link login to the API
affected_areas:
  - auth
  - api
```

<a id="h-configuration-change-metadata-validation"></a>
#### 校验

只要命令写入或读取该文件就会校验。写入若校验失败会抛错且不写任何内容。读取已有文件时，遇到无效 YAML、违反契约的字段、或不可用的 schema 名都会失败。文件缺失不算错误，该变更被视为没有元数据。

与 [config.yaml](#p-configuration-config-yaml) 不同，坏值绝不会被带警告丢弃；元数据错误会让命令停止。

- **未知顶层键**：OpenSpec 忽略它们。`status`、`instructions`、`validate` 和 `archive` 会报告它们不起作用，JSON 输出把警告放进结构化结果里。[扩展键](#h-configuration-change-metadata-extension-keys)不算未知，绝不会被报告。
- **严格校验**：`openspec validate --strict` 把未知键警告当作失败。只带扩展键作为额外键的变更能通过。

<a id="p-configuration-config-json"></a>

### CLI 设置（config.json）

<a id="h-configuration-config-json-location"></a>
#### 位置

CLI 把机器级设置保存在 macOS 和 Linux 的 `~/.config/openspec/config.json`、Windows 的 `%APPDATA%\openspec\config.json`。设置了 `$XDG_CONFIG_HOME` 时，各平台都以它为准。`openspec config` 命令负责读写它。

<a id="h-configuration-config-json-fields"></a>
#### 字段

| 键 | 类型 | 必填 | 作用 |
| --- | --- | --- | --- |
| `profile` | 字符串：`core` 或 `custom` | 否 | 选择 `openspec init` 安装的工作流集合 |
| `delivery` | 字符串：`both`、`skills` 或 `commands` | 否 | 2.0 中已废弃：仍读取，但不再改变任何行为 |
| `workflows` | 字符串列表 | 否 | `custom` profile 安装的工作流列表 |
| `featureFlags` | 映射：flag → 布尔 | 否 | 布尔型功能开关 |
| `defaultStore` | 字符串 | 否 | 根解析时的机器级兜底 store |
| `skillsScope` | 字符串：`global` 或 `project` | 否 | 对尚无技能的项目，`openspec init` 把技能放在哪里 |
| `openers` | 映射：工具 id → 设置 | 否 | workset 可以在哪些工具中打开，以及各自的启动方式 |
| `telemetry` | 映射 | 否 | 遥测退出、匿名 ID、以及"提示已看过"状态 |

<a id="h-configuration-config-json-profile"></a>
##### profile

`openspec init` 安装哪套工作流。默认 `core`：propose、explore、apply、update、sync、archive。设为 `custom` 时改为严格按 `workflows` 列表安装。

<a id="h-configuration-config-json-delivery"></a>
##### delivery

在 OpenSpec 2.0 中已废弃（只安装技能）。该值仍被接受和读取，因此旧配置依旧有效，但不再改变 `init` 和 `update` 安装的内容。默认 `skills`。在 1.x 中它用于在技能、斜杠命令或两者之间选择（见[升级到 2.0](#p-upgrade-to-2)）。

<a id="h-configuration-config-json-workflows"></a>
##### workflows

`custom` profile 安装的工作流；profile 为 `core` 时忽略。合法 id：`propose`、`explore`、`new`、`continue`、`apply`、`update`、`ff`、`sync`、`archive`、`bulk-archive`、`verify`、`onboard`。

<a id="h-configuration-config-json-featureflags"></a>
##### featureFlags

按 flag 名索引的布尔开关，用 `openspec config set featureFlags.<flag> true` 设置。目前 CLI 不读取任何 flag。

<a id="h-configuration-config-json-defaultstore"></a>
##### defaultStore

根解析时的机器级兜底 store id，仅在没有 `--store` 标志、本地 `openspec/`、或项目 `store:` 指针可解析时才被查询。完整顺序见[根解析](#h-stores-where-artifacts-get-created-when-using-stores)。

<a id="h-configuration-config-json-skillsscope"></a>
##### skillsScope

设置 `openspec config set skillsScope project`，让这台机器上的新仓库把技能留在项目内。默认 `global`。已有技能的项目保持不变。切换某个仓库见[设置](#h-setup-install-the-skills-once-for-every-project)。

<a id="h-configuration-config-json-openers"></a>
##### openers

workset 可以在哪些工具中打开，按工具 id 索引。在终端用 `openspec config edit` 编辑全局 `config.json` 中的 `openers`。

| 字段 | 契约 |
| --- | --- |
| `style` | `workspace-file` 或 `attach-dirs`。新工具必填，内置工具可选。 |
| `label` | 非空字符串，显示在工具选择器中。新工具默认取 id。 |
| `command` | 非空的可执行文件名或路径。新工具默认取 id。参数放进 `args`，不要写在这个字符串里。 |
| `args` | 字符串数组，在 workspace 文件或 attach 标志之前传入。新工具默认为 `[]`。 |
| `attach_flag` | 非空字符串，与 `attach-dirs` 下每个成员路径配对。新工具默认 `--add-dir`。`workspace-file` 下忽略。 |

**内置项覆盖**：`code`、`cursor`、`claude`、`codex` 会保留你省略的任何字段。设置 `args` 会替换整个参数列表；`[]` 表示清空。

**启动风格**：`workspace-file` 把生成的 `.code-workspace` 路径传给可执行文件；`attach-dirs` 为每个成员传一对标志/路径，包括主成员。

**可用性**：`attach-dirs` 类 openers（包括 Claude Code 和 Codex）默认禁用。你不能用 `--tool` 选择或保存它们，OpenSpec 也会拒绝打开已经指向其中一个的 workset。配置覆盖不会启用 `attach-dirs` 启动风格。

**校验**：未知字段、无效类型、以及新工具缺少 `style`，都会在 workset 命令读取 opener 表时报错。

下面这个例子添加了 VS Code Insiders，并让内置 VS Code opener 启动时总带 `--new-window`：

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

对应的 `code-insiders` 或 `code` 可执行文件必须已安装并在 `PATH` 上可用。

<a id="h-configuration-config-json-telemetry"></a>
##### telemetry

CLI 保存你的匿名 ID 以及首次运行提示是否已显示。把 `telemetry.enabled` 设为 `false` 可关闭遥测。也可以在环境中用 `OPENSPEC_TELEMETRY=0` 或 `DO_NOT_TRACK=1` 退出。

<a id="h-configuration-config-json-example"></a>
#### 示例

一份填好的 config.json：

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

## 独立页面

<a id="p-supported-tools"></a>

### 支持的工具

矩阵中的每个工具都运行同一套 OpenSpec 工作流，以技能形式安装。早期版本还会写命令文件，[升级到 2.0](#p-upgrade-to-2)讲了那些文件会怎样。

<a id="h-supported-tools-where-skills-go"></a>
#### 技能放在哪里

新项目默认使用整机范围的技能。使用 `--scope project` 时，安装器写入 `.agents/skills/`，并为需要自有目录的工具给每个技能建立链接或副本。

一个为 Claude Code、Cursor 和 Codex 配好的项目：

```
my-project/
├── .agents/skills/
│   ├── .openspec-target           the tools set up here, one per line
│   └── openspec-propose/SKILL.md  the one copy every tool reads
└── .claude/
    └── skills/openspec-propose    link to ../../.agents/skills/openspec-propose
```

Cursor 和 Codex 自己就会读 `.agents/skills/`，因此无需其他东西。

项目内安装不会动 `skills-lock.json`。

`.openspec-target` 让 `openspec update` 知道配了哪些工具、以及哪些属于 OpenSpec。每一行是下列之一：

| 行 | 含义 |
|---|---|
| `<tool>` | 在该项目中配置过的工具，如 `cursor`。 |
| `<tool> own-files` | OpenSpec 在它自己的文件夹里给了该工具链接，如 `claude own-files`。删掉那个文件夹，update 就会移除该工具。 |

Vercel 的 `skills` 包会把技能放进各智能体读取的文件夹。Windows 上的项目内安装使用副本。运行 `openspec init --help` 查看完整清单，其中包括 AiderDesk（`aider-desk`）之类的工具。已有的 OpenSpec ID 依然有效：Claude Code 用 `claude`，Devin Desktop 用 `windsurf`。

全局 scope 下，工具共享 `~/.agents/skills/`，或读取各自的全局技能文件夹。Eve 和 PromptScript 需要项目 scope。

对于不在安装器清单里的工具，用 `--tools agents` 或该工具已有的 OpenSpec ID。Veai 在两种 scope 下都读通用文件夹，GigaCode 以项目文件夹为准。EasyCode 请继续按技能建链接，或把技能[链接进它自己的文件夹](#h-supported-tools-link-another-tool)。

<a id="h-supported-tools-support-matrix"></a>
#### 支持矩阵

调用形式以 apply 工作流为例，每个工作流都是同样的形式。id 用于 `openspec init --tools <id>` 以跳过选择器（见 [CLI](#p-cli)）。

| 工具 | `--tools` id | 技能 | 技能调用 |
|---|---|---|---|
| Amp | `amp` | `.agents/skills/` | `/openspec-apply-change` |
| Antigravity | `antigravity` | `.agents/skills/` | `/openspec-apply-change` |
| AtomCode | `atomcode` | `.agents/skills/` | `/openspec-apply-change` |
| Auggie（Augment CLI） | `auggie` | `.agents/skills/`（也在 `.augment/skills/`） | `/openspec-apply-change` |
| IBM Bob | `bob` | `.agents/skills/`（也在 `.bob/skills/`） | `/openspec-apply-change` |
| Claude Code | `claude` | `.agents/skills/`（也在 `.claude/skills/`） | `/openspec-apply-change` |
| Cline | `cline` | `.agents/skills/` | `/openspec-apply-change` |
| CodeArts | `codeartsagent` | `.agents/skills/`（也在 `.codeartsdoer/skills/`） | `/openspec-apply-change` |
| CodeBuddy Code（CLI） | `codebuddy` | `.agents/skills/`（也在 `.codebuddy/skills/`） | `/openspec-apply-change` |
| Code Studio | `codestudio` | `.agents/skills/`（也在 `.codestudio/skills/`） | `/openspec-apply-change` |
| Codex | `codex` | `.agents/skills/` | `$openspec-apply-change` |
| Continue | `continue` | `.agents/skills/`（也在 `.continue/skills/`） | `/openspec-apply-change` |
| CoStrict | `costrict` | `.agents/skills/` | `/openspec-apply-change` |
| Crush | `crush` | `.agents/skills/`（也在 `.crush/skills/`） | `/openspec-apply-change` |
| Cursor | `cursor` | `.agents/skills/` | `/openspec-apply-change` |
| DeepSeek Harness | `dsh` | `.agents/skills/` | `/openspec-apply-change` |
| Devin Desktop（原 Windsurf） | `devin` | `.agents/skills/`（也在 `.devin/skills/`） | `/openspec-apply-change` |
| EasyCode | `easycode` | `.agents/skills/` | `/openspec-apply-change` |
| Factory Droid | `factory` | `.agents/skills/` | `/openspec-apply-change` |
| ForgeCode | `forgecode` | `.agents/skills/`（也在 `.forge/skills/`） | `/openspec-apply-change` |
| Gemini CLI | `gemini` | `.agents/skills/` | `/openspec-apply-change` |
| GigaCode | `gigacode` | `.agents/skills/` | `/openspec-apply-change` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `/openspec-apply-change` |
| Grok Build | `grok` | `.agents/skills/`（也在 `.grok/skills/`） | `/openspec-apply-change` |
| GSD | `gsd` | `.agents/skills/` | 说出 `openspec-apply-change` |
| Hermes Agent | `hermes` | `.agents/skills/`（也在 `.hermes/skills/`） | `/openspec-apply-change` |
| iFlow | `iflow` | `.agents/skills/`（也在 `.iflow/skills/`） | `/openspec-apply-change` |
| Junie | `junie` | `.agents/skills/`（也在 `.junie/skills/`） | `/openspec-apply-change` |
| Kilo Code | `kilocode` | `.agents/skills/` | `/openspec-apply-change` |
| Kimi Code | `kimi` | `.agents/skills/` | `/skill:openspec-apply-change` |
| Kiro | `kiro` | `.agents/skills/`（也在 `.kiro/skills/`） | `/openspec-apply-change` |
| Lingma | `lingma` | `.agents/skills/`（也在 `.lingma/skills/`） | `/openspec-apply-change` |
| MiniMax Code | `minimax-code` | `.agents/skills/`（也在 `.minimax/skills/`） | `/openspec-apply-change` |
| Mistral Vibe | `vibe` | `.agents/skills/`（也在 `.vibe/skills/`） | `/openspec-apply-change` |
| Oh My Pi | `oh-my-pi` | `.agents/skills/` | `/openspec-apply-change` |
| OpenCode | `opencode` | `.agents/skills/` | `/openspec-apply-change` |
| Pi | `pi` | `.agents/skills/` | `/openspec-apply-change` |
| Qoder | `qoder` | `.agents/skills/`（也在 `.qoder/skills/`） | `/openspec-apply-change` |
| Qwen Code | `qwen` | `.agents/skills/`（也在 `.qwen/skills/`） | `/openspec-apply-change` |
| Rovo Dev CLI | `rovodev` | `.agents/skills/`（也在 `.rovodev/skills/`） | 说出 `openspec-apply-change` |
| Trae | `trae` | `.agents/skills/`（也在 `.trae/skills/`） | `/openspec-apply-change` |
| [Veai](https://veai.ru/docs/veai/download) | `veai` | `.agents/skills/` | `/openspec-apply-change` |
| Warp | `warp` | `.agents/skills/` | `/openspec-apply-change` |
| ZCode | `zcode` | `.agents/skills/`（也在 `.zcode/skills/`） | `/openspec-apply-change` |
| Zoo Code | `roocode` | `.agents/skills/`（也在 `.roo/skills/`） | `/openspec-apply-change` |
| Other / Universal | `agents` | `.agents/skills/` | `/openspec-apply-change` |

- **技能调用**：工具是否把技能注册成可键入的条目，取决于工具自身行为。本列显示的是 OpenSpec 在生成文件和 init 打印的提示里采用的拼写。如果输入后毫无反应，请查该工具的文档。

<a id="h-supported-tools-link-another-tool"></a>
#### 链接另一个工具

读取 `.agents/skills/` 的工具什么都不用做：init 时选 `agents`（见 [Other / Universal](#h-supported-tools-other--universal-shared-agents-skills)）。只读自有文件夹的工具，可以用一条链接指向共享副本。在项目根目录的终端中：

```bash
mkdir -p .mytool
ln -s ../.agents/skills .mytool/skills
```

在 Windows 的命令提示符中：

```
mkdir .mytool
mklink /J .mytool\skills .agents\skills
```

使用全局技能时，改在主目录里建链接：`ln -s ~/.agents/skills ~/.mytool/skills`。

把 `.mytool` 换成你工具的文件夹。如果该工具已经有自己的 `skills/` 文件夹，就逐技能建链接：`ln -s ../../.agents/skills/openspec-propose .mytool/skills/openspec-propose`。

**提交链接**：Git 会把链接存为链接。Windows 上的同事应运行 `git config --global core.symlinks true`（或用 `git clone -c core.symlinks=true <url>` 克隆）并开启开发人员模式，以便创建链接。否则每条链接会 checkout 成一个小文本文件，`openspec update` 会把它替换成技能的普通副本。用 `mklink /J` 建的 junction 不会作为链接提交，需在每台机器上重建。

<a id="h-supported-tools-per-tool-notes"></a>
#### 各工具说明

此处没列出的工具，行为与其表格行完全一致。

<a id="h-supported-tools-amazon-q-developer-retired"></a>
##### Amazon Q Developer（已废弃）

OpenSpec 2.0 不再支持 Amazon Q Developer：它无法加载技能，且 AWS 正以 Kiro 取代它。`openspec init --tools amazon-q` 会带着这条消息停止。在已为它配置的项目中，`openspec update` 会移除 OpenSpec 写在 `.amazonq/` 里的提示词和技能，并保留、列出你编辑过的部分。请改用 Kiro：`openspec init --tools kiro`。

<a id="h-supported-tools-antigravity"></a>
##### Antigravity

- **当前文件夹**：Antigravity v1.20.5 及以后从 `.agents/` 读取工作区技能和工作流。
- **旧文件夹**：OpenSpec 写入替代文件后，会从 `.agent/` 移除对应的生成文件。自定义文件和被改动过的生成文件会留在 `.agent/` 供你复查。
- **共享技能**：Antigravity 与其他所有工具读取同一份 `.agents/skills/` 副本。2.0 之前 OpenSpec 写进 `.agents/workflows/` 的工作流会在 update 时移除。
- **全局技能**：对于[整机范围的安装](#h-setup-install-the-skills-once-for-every-project)，`skills` 包把 Antigravity 的技能放在 `~/.gemini/config/skills/`，形式为指向共享副本的链接或副本。`openspec update` 会让它们保持最新。

<a id="h-supported-tools-cline"></a>
##### Cline

技能就是 `.agents/skills/` 中的共享副本。2.0 之前 OpenSpec 写进 `.clinerules/workflows/` 的工作流会在 update 时移除，你在那里自己的规则不受影响。

<a id="h-supported-tools-codex"></a>
##### Codex

- **CLI 与 IDE 扩展**：带上你的想法提及 `$openspec-propose`，或运行 `/skills` 选择技能。Codex 不认识 `/openspec-propose`（[上游 issue](https://github.com/openai/codex/issues/11817)）。
- **桌面应用**：在侧栏打开 Skills 并选择 `openspec-propose`。[OpenAI 的技能文档](https://learn.chatgpt.com/docs/build-skills)描述了这两种界面。
- **共享文件夹**：Codex 与其他所有工具读取同一份 `.agents/skills/` 副本。技能按技能名互相引用（`openspec-apply-change`），Codex 以 `$openspec-apply-change` 调用。
- **旧路径**：早期版本装在 `.codex/skills/` 下的技能会在下次 `openspec update` 时迁移。

<a id="h-supported-tools-deepseek-harness"></a>
##### DeepSeek Harness

- **项目根**：DSH 使用最近的 `.git` 祖先，在 Git 之外则用当前目录。在那里运行 `openspec init --tools dsh`。对于嵌套的 OpenSpec 项目，把其 `.agents/skills/` 目录的绝对路径加入 DSH 的 `customSkillDirs`。名称冲突时 Git 根下的技能仍优先（[上游发现规则](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/skill/skill-filesystem)）。
- **旧副本**：2.0 之前的 `.dsh/skills/` 副本会优先于 `.agents/skills/`。`openspec update` 会移除未改动的那些，并报告你改动过的。

<a id="h-supported-tools-devin-desktop-formerly-windsurf"></a>
##### Devin Desktop（原 Windsurf）

- **两个智能体**：Devin Desktop 和 Devin Local 都运行共享技能。2.0 之前 OpenSpec 写进 `.devin/workflows/` 的工作流会在 update 时移除。
- **改名**：`--tools windsurf` 仍解析为 `devin`。若项目把 OpenSpec 文件放在旧 `.windsurf/` 文件夹里，下次 `openspec update` 会提出迁移。

<a id="h-supported-tools-github-copilot"></a>
##### GitHub Copilot

- **技能**：Copilot 加载 `.agents/skills/openspec-*/SKILL.md`。按 `/openspec-<skill>` 调用技能。在 CLI 里，如果文件还在但技能消失了，运行 `/skills reload`，再用 `/skills info openspec-propose` 确认已被发现。在 IDE 里则重启它。
- **旧提示文件**：2.0 之前 OpenSpec 写的 `.github/prompts/opsx-*.prompt.md` 会在 update 时移除。

<a id="h-supported-tools-gsd"></a>
##### GSD

- **项目技能**：GSD 从 [`.agents/skills/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/skills.md) 读取 OpenSpec 工作流。
- **调用**：让 GSD 使用 `openspec-<workflow>` 技能。GSD 也可以通过其技能发现设置选中匹配的技能。
- **不写 subagent 文件**：[`.gsd/agents/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/subagents.md) 存放 GSD 的 subagent 定义，OpenSpec 不往那里写工作流技能。

<a id="h-supported-tools-hermes-agent"></a>
##### Hermes Agent

OpenSpec 把每个技能链接进项目的 `.hermes/skills/` 文件夹。Hermes v2026.6.5 及以后在你信任该仓库后会加载该文件夹：在项目内运行 `hermes skills trust`。在此之前，Hermes 会提示发现了项目技能但未加载。更旧的版本请改为把项目的 `.hermes/skills/` 文件夹加到 `~/.hermes/config.yaml` 的 `skills.external_dirs`。init 在安装后会打印这条提醒。

<a id="h-supported-tools-minimax-code"></a>
##### MiniMax Code

项目内安装使用 `.minimax/skills/`，全局安装使用 `~/.minimax/skills/`。

<a id="h-supported-tools-warp"></a>
##### Warp

- **OpenSpec 声明了什么**：`.warp/` 里什么都没有。不会创建或修改 Warp 设置和 `WARP.md`。

<a id="h-supported-tools-other--universal-shared-agents-skills"></a>
##### Other / Universal（共享 `.agents` 技能）

- **适用场景**：任何读取共享 `.agents/skills/` 文件夹的工具，包括矩阵里没有对应行的工具。当你的助手不在清单里时，就选这一项。init 选择器的搜索框可用 `universal`、`other`、`generic`、`custom`、`proprietary`、`unlisted`、`unsupported`、`vendor-neutral` 或 `agents.md` 找到它。
- **与其他工具并存**：每个工具都读这一棵技能树。`.openspec-target` 列出项目中配置过的工具。要移除某个工具，删掉它的文件夹（对没有自有文件夹的工具，删掉它在 `.openspec-target` 里的行）。
- **自定义技能**：起一个与 OpenSpec 内置技能不同的名字。Update 会用当前 CLI 版本的指令替换内置技能，而不动另行命名的技能。
- **`AGENTS.md`**：不会创建或修改。目标是 `.agents/` 文件夹，不是那个文件。

<a id="p-glossary"></a>

### 术语表

OpenSpec 借用了一些在 git、CI 和智能体工具里另有所指的词。每一行给出它在 OpenSpec 中的含义，最后一列在有更详细内容时给出链接。

| 术语 | 定义 | 更多 |
|---|---|---|
| **Apply（实现）** | 实现变更提案中的任务。技能：`openspec-apply-change`。 | [实现一个变更](#h-skills-openspec-apply-change) |
| **Archive（归档）** | 完成变更提案：把它的 delta 合并进主 spec，并把文件夹移到 `openspec/changes/archive/`。 | [快速开始](#p-quickstart) |
| **Artifact（产物）** | 变更提案内的规划文档：`proposal.md`、delta spec、`design.md`、`tasks.md`。不是构建输出。 | [产物](#h-schemas-spec-driven-artifacts) |
| **Capability（能力）** | 系统的一个行为领域。每个能力在 `openspec/specs/<capability>/spec.md` 有一份 spec。 | [能力](#h-schemas-spec-driven-proposalmd) |
| **Change proposal（变更提案）** | 一个工作单元：`openspec/changes/<name>/` 下存放其规划产物的文件夹。常简称"change"。不是 git commit。 | [提出提案](#h-quickstart-step-2-propose) |
| **Command（命令）** | 在 OpenSpec 1.x 中，工作流的键入式入口（`/opsx:propose`、`/opsx-propose`）。OpenSpec 2.0 只安装技能。 | [支持的工具](#p-supported-tools) |
| **Continue** | 为已有变更提案创建下一个规划产物。技能：`openspec-continue-change`。 | [技能](#p-skills) |
| **Delivery** | 在 1.x 中指工作流如何安装：技能、命令或两者。2.0 中已废弃。 | [升级到 2.0](#p-upgrade-to-2) |
| **Delta spec** | 变更提案内的一份 spec，只列出变化部分，使用 `ADDED`、`MODIFIED`、`REMOVED`、`RENAMED` 标题。 | [Delta specs](#h-schemas-spec-driven-delta-specs-specmd) |
| **Explore（探索）** | 在提提案之前和智能体把想法想透。不写代码。技能：`openspec-explore`。 | [探索一个想法](#h-skills-openspec-explore) |
| **Fast-forward** | 一次创建变更提案及其全部规划产物，可直接实现。技能：`openspec-ff-change`。不是 git 的 fast-forward。 | [技能](#p-skills) |
| **Legacy workflow** | OPSX 之前的 `/openspec:*` 命令。 |  |
| **Loop（闭环）** | 变更提案经历的循环：探索、提案、评审、实现、归档。 | [快速开始](#p-quickstart) |
| **Main specs（主 spec）** | `openspec/specs/` 这棵树：系统当前被认可的行为。归档会把 delta 合并进来；尚无 spec 的能力由其 `ADDED` 需求生成一份。 | [归档](#h-quickstart-step-5-archive) |
| **OpenSpec root** | 命令解析并操作的那棵 `openspec/` 树：可以是你仓库的，也可以是某个 store 的。 | [Stores](#h-stores-where-artifacts-get-created-when-using-stores) |
| **OPSX** | 当前的 OpenSpec 工作流系统。其 1.x 命令使用 `/opsx:` 前缀。 |  |
| **Preset（预设）** | 项目链接的一套共享 OpenSpec 配置：一个 schema，加上任意 context、rules、指引和生命周期动作。 | [预设](#p-presets) |
| **Preset collection（预设集合）** | 存放预设及其所用 schema 的 git 仓库或文件夹。 | [预设](#p-presets) |
| **Profile** | init 安装哪些工作流：`core` 或 `custom`。 | [Profiles](#p-profiles) |
| **Propose（提出提案）** | 一步创建变更提案并生成其全部规划产物。技能：`openspec-propose`。 | [快速开始](#p-quickstart) |
| **Registry（注册表）** | 机器级的已注册 store 列表，放在 `registry.yaml` 中。不是包注册表。 | [CLI](#h-cli-openspec-store) |
| **Requirement（需求）** | 系统必须具备的一项行为，用 SHALL 书写：spec 中的 `### Requirement:`。 | [Delta specs](#h-schemas-spec-driven-delta-specs-specmd) |
| **Scenario（场景）** | 需求下的一条可测试示例，采用 WHEN/THEN 形式。 | [Delta specs](#h-schemas-spec-driven-delta-specs-specmd) |
| **Schema** | 定义变更提案产出哪些产物、以什么顺序。不是 JSON Schema。 | [Schemas](#p-schemas) |
| **Skill（技能）** | 某个工作流的指令，安装在 AI 工具会读取的位置（`.agents/skills/` 等）。 | [技能](#p-skills) |
| **Spec** | 描述某个能力当下行为的文件，位于 `openspec/specs/<capability>/spec.md`。 | [归档](#h-quickstart-step-5-archive) |
| **spec-driven** | 默认 schema：proposal，然后 delta specs，然后 design，然后 tasks。 | [spec-driven](#p-schemas-spec-driven) |
| **Store** | 注册在你机器上的独立 OpenSpec 仓库，用于跨仓库的规划。不是数据存储。 | [Stores（beta）](#p-stores) |
| **Sync（同步）** | 把已实现的 delta 合并进主 spec 而不归档。技能：`openspec-sync-specs`。 | [技能](#p-skills) |
| **Template（模板）** | schema 给每个产物的起始内容。 | [Schemas](#p-customize-schemas) |
| **Update** | 作为技能（`openspec-update-change`）：修订变更提案的规划产物。作为 CLI 命令（`openspec update`）：刷新 OpenSpec 已安装的文件。 | [修订变更](#h-skills-openspec-update-change)、[CLI](#p-cli) |
| **Verify（校验）** | 归档前检查实现是否与变更提案的产物一致。技能：`openspec-verify-change`。 | [技能](#p-skills) |
| **Workflow（工作流）** | 一个具名的 OpenSpec 动作（propose、apply、archive 等），以技能形式装进你的 AI 工具。 | [设置项目](#p-setup) |
| **Workset（工作集）** | 个人的本地文件夹组，在一个工具里一起打开。不是 store，也不共享任何东西。 | [Worksets（beta）](#p-worksets) |

## 升级

<a id="p-upgrade-2-1"></a>

### 升级到 2.1

**一句话：** OpenSpec 现在可以全局安装技能，因此你机器上的每个项目都用同一套。升级方式是：更新 CLI，并在每个仓库里运行 `openspec update`。它只问一个问题，在你回答之前什么都不会变。

<a id="h-upgrade-2-1-whats-changing"></a>
#### 变化是什么

随着越来越多团队采用 Vercel 的 `skills` 安装器，它正成为跨编码工具安装技能的常见方式。OpenSpec 也在采用它，这样我们可以少花时间维护安装器代码，多花时间改进技能本身。

改用 Vercel 的安装器，让 OpenSpec 原生支持**全局技能安装**。你的编码智能体可以跨项目使用同一套 OpenSpec 技能。

<a id="h-upgrade-2-1-what-youll-see"></a>
#### 你会看到什么

下次在拥有自有 OpenSpec 技能的仓库里运行 `openspec update` 时，会看到这个选择：

```text
Where should OpenSpec keep this project’s skills?

❯ Keep in this project   Keep the skills in this repo.
  Switch to global       Install the skills globally, for every project on this machine.
```

在你选择之前什么都不会变。CI 里或由智能体发起时不会提问：update 就在技能原位置刷新它们。

<a id="h-upgrade-2-1-keep-in-this-project"></a>
#### 保留在项目中

按回车。技能留在你的仓库里。

1. 提交 `openspec/config.yaml`。它记录你的选择，同事就不会再被问到。

如果 GitHub 托管版 Copilot 智能体要从仓库读取技能，就选这个。以后也可以用 `openspec init --scope global` 切换。

<a id="h-upgrade-2-1-switch-to-global"></a>
#### 切换到全局

我们推荐大多数团队选这个。技能会全局装到你的机器上，仓库里的副本会被移除。

1. 提交被删除的文件。
2. 每位同事拉取后运行 `openspec update`，并在它提出要在他们机器上设置技能时回答 **Yes**。

在脚本里，用 `openspec init --tools <ids>` 代替第 2 步。切换某个仓库前先给所有人升级 CLI：更早的版本只知道项目内技能。

<a id="h-upgrade-2-1-if-a-script-sets-up-your-repos"></a>
#### 如果用脚本搭建仓库

在 2.0 中，新仓库里运行 `openspec init --tools claude` 会把技能写进该仓库；现在改为全局安装。要把它们留在项目仓库里，加上 `--scope project`：

```bash
openspec init --scope project --tools claude
```

<a id="h-upgrade-2-1-before-you-update"></a>
#### 更新之前

- **改过内置技能？** Update 会替换内置技能文件夹。先保存你的改动，以及你在其中添加的任何文件。`openspec update --dry-run` 会显示将要发生的改动。
- **已经跑过 `npx skills add`？** 保留那次安装，然后运行 `openspec update`。

从 1.x 过来？其余内容见[升级到 2.0](#p-upgrade-to-2)。

<a id="p-upgrade-to-2"></a>

### 升级到 2.0

已经在 2.0 了？[升级到 2.1](#p-upgrade-2-1)才是你需要的那篇短文。

从 1.x 升级：先更新 CLI，再在每个项目中运行 `openspec update`。OpenSpec 会刷新内置技能并移除旧的生成命令，但会保留你编辑过的命令文件。

> [!WARNING]
> `update` 会整体替换 `.agents/skills/` 中的每个内置技能文件夹，且不保留副本。你在其中做的编辑、以及添加到其中的任何文件，都会被无声删除。请先保存：[你定制过的技能](#h-upgrade-to-2-skills-you-customized)。`openspec update --dry-run` 会显示将要发生的改动。

<a id="h-upgrade-to-2-what-changes"></a>
#### 变化清单

| | 1.x | 2.0 |
|---|---|---|
| 技能放在哪 | 每个工具自己的文件夹里各一份副本 | `.agents/skills/` 中一份，需要的工具获得链接 |
| 命令文件（`/opsx:propose`） | 与技能并排安装 | 取消。改用技能，功能相同 |
| `delivery` 设置 | 技能、命令或两者 | 已废弃：一切都是技能 |
| Amazon Q Developer | 提示文件与技能 | 已废弃：它无法加载技能。`update` 会移除其 OpenSpec 文件，请改用 Kiro |

[支持的工具](#h-supported-tools-where-skills-go)展示了新的目录结构以及哪些工具会获得链接。

<a id="h-upgrade-to-2-upgrade-a-project"></a>
#### 升级一个项目

先提交你的工作，以便能退回去。这次提交也是你在 `.agents/skills/` 某个技能内所做编辑的唯一副本。`git stash` 装不下升级本身，因为 git 无法 stash 一个变成了链接的文件夹。

**1. 按当初的安装方式[更新 CLI](#h-installation-updating)。**

**2. 在每个项目中运行 update。** 在终端中：

```bash
openspec update
```

在终端里它会询问技能放在哪里，两种答案见[升级到 2.1](#p-upgrade-2-1)。

**3. 提交结果。**

再次运行 `update` 不会有任何变化。

<a id="h-upgrade-to-2-what-update-does"></a>
#### Update 做了什么

- **项目技能**：安装器写入 `.agents/skills/`，并把每个技能放到所选工具能读到的位置。Windows 上使用副本。
- **旧技能副本**：早期版本写进各工具文件夹的副本会被移除。
- **命令文件**：早期版本生成的命令文件会被移除。
- **你编辑过的旧命令**：update 会保留并列出供你复查。
- **OpenSpec 安装的技能**：就地刷新，与每次 1.x 更新一样；技能内的编辑会被替换。
- **链接**：绝不会被引出项目之外。
- **全局技能**：仅当项目使用全局技能时才更新。
- **项目之外的其他改动**：`update` 可能改动你的全局配置和已知项目列表。只有在 `--force` 或你确认后，才会移除 `~/.codex/prompts/` 中的旧 OpenSpec 提示词。

<a id="h-upgrade-to-2-old-commands-and-their-skills"></a>
#### 旧命令与对应技能

每个 1.x 命令都有一个指令相同的技能：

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

你也可以直接说出要做的事（"propose a change to add dark mode"）。要按名字调用技能，在 Claude Code 和大多数其他工具中输入 `/openspec-propose`，在 Codex 中输入 `$openspec-propose`。[支持的工具](#h-supported-tools-support-matrix)列出了每个工具的拼写。

<a id="h-upgrade-to-2-command-files-you-edited"></a>
#### 你编辑过的命令文件

`update` 只移除与 OpenSpec 生成内容完全一致的命令文件。被你改过的会保留并列出来：

```
Kept 1 command file that does not match what OpenSpec generated (likely edited):
  .claude/commands/opsx/apply.md
Move anything worth keeping into the skill, then delete by hand.
```

你的工具可能仍把保留的文件当作命令显示。把需要的内容迁走后删掉它。

1.0 之前建立的项目还有更老的文件，例如 `.claude/commands/openspec/`。如果它们与早期发行版相比没有改动，`update` 会不经询问移除；否则会先询问，非交互式运行则原样留着。使用 `--force` 时无论是否编辑过都会不经询问移除，请先备份。

<a id="h-upgrade-to-2-skills-you-customized"></a>
#### 你定制过的技能

更新前保存对内置技能的编辑，以及你添加在内置技能文件夹内的任何文件。OpenSpec 会用你当前 CLI 版本对应的指令替换那些文件夹。

要让定制内容跨更新保留，把它放到 `update` 不会写的地方：

- **项目指令**：`openspec/config.yaml` 中的 `context` 和 `rules` 能把你的指令交给智能体，而无需改技能（见[项目配置](#p-project-config)）。
- **自己的技能**：起一个与任何内置技能都不同的名字，例如 `.agents/skills/team-propose/`。`update` 绝不会碰它。

<a id="h-upgrade-to-2-set-up-windows-for-committed-links"></a>
#### 在 Windows 上配置已提交的链接

链接和其他文件一样被提交。Windows 上的同事需要两项设置才能把它们 checkout 成链接：

**1. 在 git 中开启链接。** 在终端中：

```bash
git config --global core.symlinks true
```

或者用 `git clone -c core.symlinks=true <url>` 克隆。

**2. 在 Windows 设置中开启"开发人员模式"**，以便能创建链接。

没有这些，每条链接会 checkout 成一个小文本文件。`openspec update` 会把它替换成技能的普通副本。

<a id="h-upgrade-to-2-link-a-tool-that-openspec-doesnt"></a>
#### 给 OpenSpec 未覆盖的工具建链接

大多数工具直接读取 `.agents/skills/`。如果你的工具只读自己的文件夹，[链接另一个工具](#h-supported-tools-link-another-tool)给出了一条命令，把它指向共享副本。

<a id="h-upgrade-to-2-teams-on-mixed-versions"></a>
#### 版本混杂的团队

把某个仓库切到全局技能之前，先给全队升级 CLI：更早的 CLI 只理解项目内技能。如果同事用不同发行版对着同一套已安装技能运行，每次 update 都会恢复成该 CLI 自己版本的指令。

<a id="h-upgrade-to-2-skills-you-already-installed-globally"></a>
#### 已经全局装好技能的情况

**用 `npx skills add` 装过官方技能？** 保留那次安装并运行 `openspec update`，它会按你的 profile 刷新内置工作流。

**手工搭过全局技能？** 保存所有编辑，把自定义技能改成自己的名字。切换前移除你从仓库建到主目录的任何链接。用 `openspec init --scope global --tools <id>` 设置该工具支持的路径。

<a id="h-upgrade-to-2-stay-on-1x"></a>
#### 继续留在 1.x

你不必现在升级，1.x 照常可用。按当初的安装方式锁定版本。

用 npm 的话，在终端中：

**npm**

```bash
npm install -g @fission-ai/openspec@1
```

**pnpm**

```bash
pnpm add -g @fission-ai/openspec@1
```

**yarn**

```bash
yarn global add @fission-ai/openspec@1
```

**bun**

```bash
bun add --global @fission-ai/openspec@1
```

使用独立安装版时，指定发行版（见[安装选项](#h-installation-install-options)）：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.17.0 sh
```

在 Windows（PowerShell）上：

```powershell
$env:OPENSPEC_VERSION = 'v1.17.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

当 `openspec update` 提议升级 CLI 时，选择拒绝。要停止这个提议，设置 `OPENSPEC_NO_UPDATE_CHECK=1`。

## 社区

<a id="p-community"></a>

### 社区

以下 schema 和项目由各方独立维护，OpenSpec 不为其背书。安装与支持请看各自的仓库。

<a id="h-community-custom-schema-examples"></a>
#### 自定义 schema 示例

按各仓库的安装说明试用 schema。想了解如何创建并分享自己的 schema，见 [Schemas](#p-customize-schemas)。

| Schema | 增加了什么 |
|---|---|
| [intent-driven](https://github.com/intent-driven-dev/openspec-schemas/tree/main/openspec/schemas/intent-driven) | 记录变更意图，并把架构决策记成 ADR。 |
| [nanopm](https://github.com/nmrtn/nanopm/tree/main/openspec-schema) | 把产品审计、策略和 PRD 喂给 OpenSpec 的 proposal、design 和 tasks。 |
| [epic-driven](https://github.com/IvanFeric/openspec-epic-driven/tree/main/openspec/schemas/epic-driven) | 把 epic 拆成子故事，并跨子故事跟踪进度。 |
| [superpowers-bridge](https://github.com/JiangWay/openspec-schemas/tree/main/superpowers-bridge) | 把 OpenSpec 规划产物接到 Superpowers 的执行技能上。 |
| [anvil](https://github.com/jikkujoyce/openspec-schemas/tree/main/schemas/anvil) | 加入对抗式评审，把 spec 场景映射到测试并跟踪是否通过。 |
| [egm](https://github.com/lutfi-zain/openspec-schema-egm) | 实现前进行多轮对抗式评审。 |
| [e2e-runbooks](https://github.com/Lukk17/openspec-schemas/tree/master/openspec/schemas/e2e-runbooks) | 定义可重复的端到端测试 runbook，并记录每次运行。 |
| [ml-research](https://github.com/idealo/openspec-schemas/tree/main/openspec/schemas/ml-research) | 围绕评估标准和已记录发现来组织机器学习实验。 |
| [secure-by-design](https://github.com/imsatinath/openspec-secure-by-design/tree/main/secure-by-design) | 按每个变更的风险，给默认工作流扩展威胁建模、安全规划和漏洞检查。 |
| [code-migration](https://github.com/ryukirin/openspec-code-migration/tree/main/skills/migration-setup/schema/code-migration) | 在保留既有行为的前提下，把遗留系统迁移到新语言或新技术栈。 |
| [specwright](https://github.com/sh1ny/specwright/tree/main/schemas/specwright) | 按变更复杂度调整设计与评审的深度，并把测试映射到需求。 |
| [ks-gated](https://github.com/MiLoe255/ks-kompass/tree/main/schemas/ks-gated) | 要求在写任务前按关键程度和 AI 委托级别给每个变更分类，并让智能体在实现前请人确认。 |
| [spec-driven-with-beads](https://github.com/mehmood-baryalai/openspec-schemas/tree/main/openspec/schemas/spec-driven-with-beads) | 用 Beads（`bd`）跟踪任务并按依赖顺序推进，在变更关闭前检查 spec 场景，并为后续会话保存经验。 |

<a id="h-community-community-projects"></a>
#### 社区项目

| 项目 | 增加了什么 |
|---|---|
| [OpenSpec Workbench](https://github.com/VeryComplexAndLongName/OpenSpec-UI) | 桌面与 Web UI，用于在 OpenSpec 变更上运行和监督智能体。 |
| [openspec-guard](https://github.com/guillaume-flambard/spec-guard) | CLI 和 GitHub Action，报告哪些 OpenSpec 场景已被 Vitest 或 Jest 测试覆盖。 |
| [rightcommit](https://github.com/rightcommit/rightcommit/blob/main/ADD-OPENSPEC.md) | 在自托管工具里用 Claude Code、Codex 或 Pi 跑 OpenSpec 工作流，可选提案评审。 |
| [opsx-board](https://github.com/uzi0espil/opsx-board) | Claude Code 仪表盘，跟踪变更进度、token 用量、PR 和下一步。 |
| [SpecTater](https://github.com/morhaf-ko/spectater) | 在浏览器里评审 OpenSpec 产物，并把反馈直接发给编码智能体。 |
| [herdr-openspec](https://github.com/optioni/herdr-openspec) | 终端仪表盘，与智能体并排浏览 OpenSpec 变更、产物和任务进度。 |
| [openspec-steward](https://github.com/codecicada/openspec-steward) | Claude Code 插件，自动化变更工作流，并用 CI 检测场景缺失和 spec 漂移。 |
| [living-architecture](https://github.com/MotleyAI/living-architecture) | Claude Code 插件和 CLI，用 OpenSpec 规划变更，并对照 LikeC4 架构模型检查代码。 |
| [spec-ctx](https://github.com/sonqh/spec-ctx) | CLI，给需求和场景分配稳定 ID，并为每个任务把相关 spec 交给智能体。 |
| [harness-sample](https://github.com/ccalabro/harness-sample) | Python 示例项目，演示智能体如何协作，同时把 spec 审批留给人。 |

<a id="h-community-add-a-schema-or-project"></a>
#### 添加 schema 或项目

用 OpenSpec 做了点什么？我们很想看看。

要被收录，你的 schema 或项目必须有公开仓库、开源许可证，以及有文档说明的 OpenSpec 用法；还必须能在不依赖专有托管服务的情况下工作（可选的托管增值服务没问题）。

[提一个 issue](https://github.com/Fission-AI/OpenSpec/issues/new/choose)，附上名称、仓库链接、许可证，以及一句话说明用户能用它做什么。请保持客观，避免宣传性表述、返利链接和跟踪链接。

更新或移除条目也走同样的流程。
