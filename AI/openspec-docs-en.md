# OpenSpec Documentation

> Source: https://github.com/Fission-AI/OpenSpec (`docs-lab/`, commit a3a5b04). MIT License, see the end of this file.

## Table of Contents


**Start**

- [Installation](#p-installation)
  - [Install](#p-installation--install)
  - [Install with your AI assistant](#p-installation--install-with-your-ai-assistant)
  - [Package managers](#p-installation--package-managers)
  - [Check it worked](#p-installation--check-it-worked)
  - [Install options](#p-installation--install-options)
  - [Switch from npm to the standalone install](#p-installation--switch-from-npm-to-the-standalone-install)
  - [Updating](#p-installation--updating)
  - [Uninstalling](#p-installation--uninstalling)
- [Set up your project](#p-setup)
  - [Pick where OpenSpec lives](#p-setup--pick-where-openspec-lives)
  - [Initialize your project](#p-setup--initialize-your-project)
  - [What init installs](#p-setup--what-init-installs)
- [Quickstart](#p-quickstart)
  - [Start from an empty project](#p-quickstart--start-from-an-empty-project)
  - [The loop at a glance](#p-quickstart--the-loop-at-a-glance)
  - [Not sure what to ask? Start with `openspec`](#p-quickstart--not-sure-what-to-ask-start-with-openspec)
  - [Step 1: Explore](#p-quickstart--step-1-explore)
  - [Step 2: Propose](#p-quickstart--step-2-propose)
  - [Step 3: Review and correct the plan](#p-quickstart--step-3-review-and-correct-the-plan)
  - [Step 4: Apply](#p-quickstart--step-4-apply)
  - [Step 5: Archive](#p-quickstart--step-5-archive)
  - [Going further](#p-quickstart--going-further)
  - [Advanced guides](#p-quickstart--advanced-guides)

**Customize**

- [Overview](#p-customize)
  - [What you can customize](#p-customize--what-you-can-customize)
  - [Not sure which to use?](#p-customize--not-sure-which-to-use)
- [Profiles](#p-profiles)
  - [The core set](#p-profiles--the-core-set)
  - [Expanding the set: optional workflows](#p-profiles--expanding-the-set-optional-workflows)
  - [Delivery (retired in 2.0)](#p-profiles--delivery-retired-in-20)
  - [Switching profiles](#p-profiles--switching-profiles)
- [Project configuration](#p-project-config)
  - [How it works](#p-project-config--how-it-works)
  - [The fields](#p-project-config--the-fields)
  - [When config.yaml isn't enough](#p-project-config--when-configyaml-isnt-enough)
- [Lifecycle actions](#p-lifecycle-actions)
  - [When to use lifecycle actions](#p-lifecycle-actions--when-to-use-lifecycle-actions)
  - [How it works](#p-lifecycle-actions--how-it-works)
  - [Set up your first action](#p-lifecycle-actions--set-up-your-first-action)
  - [What your agent receives](#p-lifecycle-actions--what-your-agent-receives)
  - [When actions run](#p-lifecycle-actions--when-actions-run)
  - [What's possible](#p-lifecycle-actions--whats-possible)
  - [Writing effective actions](#p-lifecycle-actions--writing-effective-actions)
  - [Good to know](#p-lifecycle-actions--good-to-know)
- [Schemas](#p-customize-schemas)
  - [Where schemas live](#p-customize-schemas--where-schemas-live)
  - [What's in a schema](#p-customize-schemas--whats-in-a-schema)
  - [Creating your own custom schema](#p-customize-schemas--creating-your-own-custom-schema)
  - [Editing your fork](#p-customize-schemas--editing-your-fork)
  - [A fork is a snapshot](#p-customize-schemas--a-fork-is-a-snapshot)
  - [Sharing schemas](#p-customize-schemas--sharing-schemas)
- [Presets](#p-presets)
  - [Create a preset](#p-presets--create-a-preset)
  - [Link a preset](#p-presets--link-a-preset)
  - [Update presets](#p-presets--update-presets)
  - [Get presets on another machine](#p-presets--get-presets-on-another-machine)
  - [Choose a preset for a change](#p-presets--choose-a-preset-for-a-change)
  - [Combine a preset with your project's settings](#p-presets--combine-a-preset-with-your-projects-settings)
  - [Stop using presets](#p-presets--stop-using-presets)

**Multi-repo (beta)**

- [Stores (beta)](#p-stores)
  - [When you need one](#p-stores--when-you-need-one)
  - [Set up a store](#p-stores--set-up-a-store)
  - [Types of setups](#p-stores--types-of-setups)
  - [Where artifacts get created when using stores](#p-stores--where-artifacts-get-created-when-using-stores)
  - [Move a repo's specs and changes into the store](#p-stores--move-a-repos-specs-and-changes-into-the-store)
  - [Work in the store](#p-stores--work-in-the-store)
  - [Read specs from another store](#p-stores--read-specs-from-another-store)
  - [Beta limits](#p-stores--beta-limits)
- [Worksets (beta)](#p-worksets)
  - [How it works](#p-worksets--how-it-works)
  - [Set it up](#p-worksets--set-it-up)
  - [Use it: one change, two folders](#p-worksets--use-it-one-change-two-folders)
  - [Tools out of the box](#p-worksets--tools-out-of-the-box)

**Reference**

- [Skills](#p-skills)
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
  - [Commands](#p-cli--commands)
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

**Reference / Schemas**

- [Overview](#p-schemas-index)
  - [Available schemas](#p-schemas-index--available-schemas)
- [schema.yaml](#p-schemas-schema-yaml)
  - [Location](#p-schemas-schema-yaml--location)
  - [Top-level fields](#p-schemas-schema-yaml--top-level-fields)
  - [Artifact fields](#p-schemas-schema-yaml--artifact-fields)
  - [Apply fields](#p-schemas-schema-yaml--apply-fields)
  - [Complete example](#p-schemas-schema-yaml--complete-example)
  - [Validation](#p-schemas-schema-yaml--validation)
- [spec-driven](#p-schemas-spec-driven)
  - [Artifacts](#p-schemas-spec-driven--artifacts)
  - [Drafting order](#p-schemas-spec-driven--drafting-order)
  - [Example change folder](#p-schemas-spec-driven--example-change-folder)
  - [proposal.md](#p-schemas-spec-driven--proposalmd)
  - [Delta specs (spec.md)](#p-schemas-spec-driven--delta-specs-specmd)
  - [design.md](#p-schemas-spec-driven--designmd)
  - [tasks.md](#p-schemas-spec-driven--tasksmd)
  - [Apply](#p-schemas-spec-driven--apply)
  - [schema.yaml](#p-schemas-spec-driven--schemayaml)

**Reference / Configuration**

- [Overview](#p-configuration-index)
- [Project configuration (config.yaml)](#p-configuration-config-yaml)
  - [Location](#p-configuration-config-yaml--location)
  - [Fields](#p-configuration-config-yaml--fields)
  - [Example](#p-configuration-config-yaml--example)
  - [Legacy names](#p-configuration-config-yaml--legacy-names)
- [Change metadata (.openspec.yaml)](#p-configuration-change-metadata)
  - [Location](#p-configuration-change-metadata--location)
  - [Fields](#p-configuration-change-metadata--fields)
  - [Example](#p-configuration-change-metadata--example)
  - [Validation](#p-configuration-change-metadata--validation)
- [CLI settings (config.json)](#p-configuration-config-json)
  - [Location](#p-configuration-config-json--location)
  - [Fields](#p-configuration-config-json--fields)
  - [Example](#p-configuration-config-json--example)

**Reference**

- [Supported tools](#p-supported-tools)
  - [Where skills go](#p-supported-tools--where-skills-go)
  - [Support matrix](#p-supported-tools--support-matrix)
  - [Link another tool](#p-supported-tools--link-another-tool)
  - [Per-tool notes](#p-supported-tools--per-tool-notes)
- [Glossary](#p-glossary)

**Upgrading**

- [Upgrade to 2.1](#p-upgrade-2-1)
  - [What’s changing](#p-upgrade-2-1--whats-changing)
  - [What you’ll see](#p-upgrade-2-1--what-youll-see)
  - [Keep in this project](#p-upgrade-2-1--keep-in-this-project)
  - [Switch to global](#p-upgrade-2-1--switch-to-global)
  - [If a script sets up your repos](#p-upgrade-2-1--if-a-script-sets-up-your-repos)
  - [Before you update](#p-upgrade-2-1--before-you-update)
- [Upgrade to 2.0](#p-upgrade-to-2)
  - [What changes](#p-upgrade-to-2--what-changes)
  - [Upgrade a project](#p-upgrade-to-2--upgrade-a-project)
  - [What update does](#p-upgrade-to-2--what-update-does)
  - [Old commands and their skills](#p-upgrade-to-2--old-commands-and-their-skills)
  - [Command files you edited](#p-upgrade-to-2--command-files-you-edited)
  - [Skills you customized](#p-upgrade-to-2--skills-you-customized)
  - [Set up Windows for committed links](#p-upgrade-to-2--set-up-windows-for-committed-links)
  - [Link a tool that OpenSpec doesn't](#p-upgrade-to-2--link-a-tool-that-openspec-doesnt)
  - [Teams on mixed versions](#p-upgrade-to-2--teams-on-mixed-versions)
  - [Skills you already installed globally](#p-upgrade-to-2--skills-you-already-installed-globally)
  - [Stay on 1.x](#p-upgrade-to-2--stay-on-1x)

**Community**

- [Community](#p-community)
  - [Custom schema examples](#p-community--custom-schema-examples)
  - [Community projects](#p-community--community-projects)
  - [Add a schema or project](#p-community--add-a-schema-or-project)

---

<a id="p-installation"></a>

## Installation

> Install the `openspec` CLI on your machine, update it, and uninstall it.


<a id="p-installation--install"></a>

### Install

On macOS or Linux, in your terminal:

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://openspec.dev/cli/install.ps1 | iex
```

If the installer prints an `export PATH=...` line, run it. Then [check it worked](#p-installation--check-it-worked).

<a id="p-installation--install-with-your-ai-assistant"></a>

### Install with your AI assistant

Paste this into your AI chat:

```text
Fetch https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md and follow it.
```

Or, in your terminal, pipe it into a CLI agent (Claude Code shown):

```bash
curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md | claude
```

That fetches [install.md at the repo root](https://github.com/Fission-AI/OpenSpec/blob/main/install.md), a prompt written for any agent that can run shell commands (a few IDE integrations can't). Expect your assistant to:

1. Skip the install if the CLI is already on your machine, and offer to update it the way it was installed. If that was npm or Homebrew, mention once that `openspec install` switches to the standalone install, without pushing it. Otherwise, show you the install command above and wait for your confirmation before running it.
2. Use npm instead only if you ask for it or the installer fails, and stop if your Node is older than 22.20.0.
3. Verify `openspec` is on your PATH.
4. Name the folder it thinks you mean, suggest the AI tool you're already talking to, and ask which others you use, then run `openspec init` there (the [project setup](#p-setup) step).
5. Report what init created and the exact spelling to invoke OpenSpec in your tool.

It stops before anything privileged and never edits your shell startup files. The [install command above](#p-installation--install) and the [package managers below](#p-installation--package-managers) are the source of truth, and the prompt runs them for you.

This install method is new and can have varying results depending on model used. Only use if you're comfortable correcting AI mistakes. Otherwise we recommend following the standard method below.

<a id="p-installation--package-managers"></a>

### Package managers

These install OpenSpec as a Node.js package, so they need Node.js 22.20.0 or newer (Homebrew and Nix bring their own). In your terminal:

```bash
node --version
```

If that prints `v22.20.0` or higher, install with npm:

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

If not, install a newer Node from [nodejs.org](https://nodejs.org) or through your version manager (nvm, fnm, asdf, volta), or use the [standalone install](#p-installation--install) instead.

<a id="p-installation--homebrew"></a>

#### Homebrew

Homebrew installs OpenSpec and its Node.js dependency on macOS or Linux. In your terminal:

```bash
brew install openspec
```

The formula is published in [homebrew-core](https://formulae.brew.sh/formula/openspec), so you don't need to add a tap.

<a id="p-installation--yarn"></a>

#### Yarn

`yarn global add` is Yarn Classic (1.x) only. Modern Yarn removed global installs, so use npm, pnpm, or bun instead. A global CLI doesn't have to share your project's package manager.

<a id="p-installation--bun"></a>

#### Bun

Bun installs OpenSpec but doesn't run it, so you still need Node on your machine (see [Package managers](#p-installation--package-managers)). Without it, every command fails with `env: node: No such file or directory`. Bun treats [every Node CLI](https://bun.com/docs/pm/bunx#shebangs) this way.

<a id="p-installation--deno"></a>

#### Deno

Deno installs the CLI from npm and needs explicit permission flags. In your terminal:

```bash
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@latest
```

Some commands launch another program: [`openspec config edit`](#p-cli) opens your editor. Deno interrupts those with a permission prompt on every run. To stop it asking, add a scoped `--allow-run=<program>` to the install command.

> [!NOTE]
> If Deno can't resolve `@latest`, pin a version range instead: `npm:@fission-ai/openspec@^1.7.0`.

<a id="p-installation--nix"></a>

#### Nix

The OpenSpec repo ships a Nix flake. Add it to your profile. In your terminal:

```bash
nix profile add github:Fission-AI/OpenSpec
```

If `add` is unavailable, use `nix profile install github:Fission-AI/OpenSpec` instead.

Or run a one-off command first, without installing:

```bash
nix run github:Fission-AI/OpenSpec -- --version
```

That leaves nothing on your PATH, so there's no install to check afterward.

To put OpenSpec in a project dev shell instead, add the flake as an input and use its default package; [flake.nix](https://github.com/Fission-AI/OpenSpec/blob/main/flake.nix) lists the outputs.

The Nix package ships the Bash, Fish, and Zsh completion scripts at the standard
locations (`share/bash-completion/completions`, `share/fish/vendor_completions.d`,
`share/zsh/site-functions`), so they load with the package and there is no need to run
`openspec completion install`.

<a id="p-installation--check-it-worked"></a>

### Check it worked

Whichever method you used, in your terminal:

```bash
openspec --version
```

If that prints a version number, the CLI is on your PATH. It installs once per machine.

Next, [set up your project](#p-setup). If your assistant already ran init, that page shows what it wrote and how to adjust it.

<a id="p-installation--install-options"></a>

### Install options

To pick a version or a folder, set a variable before `sh`:

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.15.0 sh
```

- **`OPENSPEC_VERSION`**: the release to install, such as `v1.15.0`. The default is the newest release.
- **`OPENSPEC_INSTALL_DIR`**: the folder to install to. The default is `~/.local/bin` (Windows: `%LOCALAPPDATA%\Programs\openspec`).

On Windows, set the variable first:

```powershell
$env:OPENSPEC_VERSION = 'v1.15.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

On Alpine Linux, run `apk add libstdc++ libgcc` before installing.

<a id="p-installation--download-by-hand"></a>

#### Download by hand

Each release has one file per computer:

| Computer | File |
|---|---|
| Mac, Apple silicon | `openspec-darwin-arm64.tar.gz` |
| Mac, Intel | `openspec-darwin-x64.tar.gz` |
| Linux, arm64 | `openspec-linux-arm64.tar.gz` |
| Linux, x64 | `openspec-linux-x64.tar.gz` |
| Alpine, arm64 | `openspec-linux-arm64-musl.tar.gz` |
| Alpine, x64 | `openspec-linux-x64-musl.tar.gz` |
| Windows, arm64 | `openspec-windows-arm64.zip` |
| Windows, x64 | `openspec-windows-x64.zip` |

1. **Download** your file from the [latest release](https://github.com/Fission-AI/OpenSpec/releases/latest). Files are attached a few minutes after a release is published. If yours isn't listed yet, wait and reload, or take it from the previous release.
2. **Unpack** it. In your terminal: `tar -xzf openspec-darwin-arm64.tar.gz`. On Windows, right-click the `.zip` and choose Extract All.
3. **On macOS**, run `xattr -d com.apple.quarantine openspec` in the folder you unpacked to. macOS blocks files downloaded in a browser until you do.
4. **Move** `openspec` into a folder on your PATH, such as `~/.local/bin`. On Windows, move `openspec.exe` into a folder on your user PATH, such as `%LOCALAPPDATA%\Programs\openspec`.

<a id="p-installation--verify-a-download"></a>

#### Verify a download

To check that a file was built by the OpenSpec release workflow, run this with the [GitHub CLI](https://cli.github.com):

```bash
gh attestation verify openspec-darwin-arm64.tar.gz --repo Fission-AI/OpenSpec
```

It fails if the workflow didn't build the file. The install command already checks each download against the release's `SHA256SUMS`, so this step is optional.

<a id="p-installation--switch-from-npm-to-the-standalone-install"></a>

### Switch from npm to the standalone install

Switching is optional; npm keeps working. Your settings and your projects carry over; only the program changes.

**1. Install the standalone copy.** In your terminal:

```bash
openspec install
```

It installs the standalone `openspec` and prints the command that removes your npm or Homebrew copy.

**2. Remove the old copy.** It usually comes first on your PATH, so until it's gone it keeps running instead. Run the command step 1 printed, for example:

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

**3. Check which copy runs.** Open a new terminal:

```bash
openspec version
```

It should print `OpenSpec <version> (standalone)`. If it names a package manager instead, another copy is still on your PATH: `which -a openspec` (Windows: `where.exe openspec`) lists every copy, so remove the others.

No project needs re-initializing. To switch back, delete the file and run the npm install again.

<a id="p-installation--updating"></a>

### Updating

In your terminal:

```bash
openspec update
```

[`openspec update`](#p-cli--openspec-update) checks for a newer CLI version and can install it for you. It also refreshes your skills, which do not update automatically.

- **Global skills:** run `openspec update` once outside your projects.
- **Project-local skills:** run `openspec update` in each project that keeps its own skills.


> [!WARNING]
> With the standalone install, run `openspec install` to replace your copy in place; `openspec update` tells you when a newer one is out. On Homebrew, run `brew upgrade openspec`. On Deno, re-run the [Deno install](#p-installation--deno) with `-f`; it won't overwrite the installed command without it. On Nix, use `nix profile upgrade OpenSpec`.

> [!NOTE]
> A global npm install belongs to one Node installation. Switch Node versions with nvm and the `openspec` command doesn't come along, so install it again under the new version.

<a id="p-installation--uninstalling"></a>

### Uninstalling

To uninstall OpenSpec, run through the steps below; none of them touch your source code. You can also point your agent at this section and let it handle the removal.

**1. Remove [shell completions](#p-cli--openspec-completion)**, if you set them up, while the CLI can still do it. In your terminal:

```bash
openspec completion uninstall
```

**2. Remove the CLI.** For the standalone install, delete `~/.local/bin/openspec` (Windows: `%LOCALAPPDATA%\Programs\openspec`, and that folder from your user PATH). For npm, in your terminal:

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

On Homebrew: `brew uninstall openspec`. On Deno: `deno uninstall --global openspec`. On Nix: `nix profile remove OpenSpec`. Your shell should no longer find `openspec`.

**3. Delete what's left, or keep it.**

- Skills installed for this machine: remove them with `npx skills remove --global`, picking the `openspec-` ones, or delete the `openspec-*` folders in `~/.agents/skills/` and the `openspec-*` links in tool folders like `~/.claude/skills/`.
- Generated agent files, per project: the `openspec-*` skills and `.openspec-target` in `.agents/skills/`, and the `openspec-*` links in tool folders like `.claude/skills/`. [Supported tools](#p-supported-tools) lists which tools get links.
- Leftovers from older versions: marker blocks in `CLAUDE.md` or `AGENTS.md` (delete the block, keep the file) and `opsx-*.md` prompts in `~/.codex/prompts`.
- The `openspec/` folder: pause first. `specs/` and `changes/archive/` are your record of the system, plain Markdown that reads fine without OpenSpec.
- Per-machine state: settings and the telemetry id in `~/.config/openspec/`; schema overrides, store registrations, downloaded preset collections, and the standalone install's built-in schemas (`binary-schemas/`) in `~/.local/share/openspec/` (Windows: `%APPDATA%\openspec`, `%LOCALAPPDATA%\openspec`). Registrations are pointers; the store repos they point to are untouched.

---

<a id="p-setup"></a>

## Set up your project

> Add OpenSpec to a project: run init, see what it wrote, and adjust it.

<a id="p-setup--pick-where-openspec-lives"></a>

### Pick where OpenSpec lives

- **In your repo (the default)**: specs and changes sit next to the code they describe and are versioned with it. The rest of this page follows this path.
- **In a store**: a separate planning repo shared by the repos that use it, for multi-repo setups or keeping planning out of the repo entirely. [Stores (beta)](#p-stores) covers when that's worth it and how to set one up.

<a id="p-setup--initialize-your-project"></a>

### Initialize your project

With the CLI installed ([Installation](#p-installation)), run init at the root of your project. In your terminal:

```bash
cd <your-project>
openspec init
```

If prompted, select the coding tools you use. OpenSpec installs the skills they need.

**Breaking change for setup scripts.** In 2.0, `openspec init --tools claude` wrote skill files into a new repo. It now installs them on the machine by default. If your script commits skills for teammates or CI, use `openspec init --scope project --tools claude`.

With the skills on this machine, which is the default:

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)
```

To keep skills in the repo, run `openspec init --scope project` instead. Here’s an example with Claude Code.

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in .agents/skills/ (also in .claude/skills/)
Config: openspec/config.yaml (schema: spec-driven)
```

If your tool runs in an IDE, restart it so it picks up the new skills.

Re-running init is safe:

- With skills in the project, tools you already set up print `Refreshed` instead of `Created`.
- Running init again with a new tool selected adds that tool.
- The `--tools` flag skips the picker ([CLI reference](#p-cli)).

<a id="p-setup--migrate-an-existing-projectmd"></a>

#### Migrate an existing `project.md`

Init does not copy legacy `openspec/project.md` into `config.yaml`. It keeps the file and prints an AI-assisted migration request.

In your AI chat:

```
Review openspec/project.md and migrate its useful content to openspec/config.yaml.
Keep context concise: include only project-wide facts needed during artifact creation, apply, and archive.
Move artifact-specific guidance into rules for the matching artifacts.
Move guidance for apply or archive into the matching operations entry.
Leave out generic, outdated, or verbose material. Do not delete project.md.
```

Review `config.yaml`, then delete `project.md` when ready.

<a id="p-setup--what-init-installs"></a>

### What init installs

Every project gets an `openspec/` folder at the repo root. Where the skills go depends on the choice you made:

| | On this machine | In this project |
|---|---|---|
| Skills | `~/.agents/skills/` in your home folder | `.agents/skills/` in the project |
| Links for tools that read their own folder | `~/.claude/skills/`, for example | `.claude/skills/`, for example |
| What you commit | `openspec/` | `openspec/`, the skills and tool entries |

The rest of this section describes a project install. [Install the skills once for every project](#p-setup--install-the-skills-once-for-every-project) covers the machine-wide one.

Init also removes the command files earlier versions generated, and keeps any you edited. A project set up before 1.0 also has older leftovers: folders like `.claude/commands/openspec/`, and OpenSpec marker blocks in files like `CLAUDE.md` and `AGENTS.md`. An interactive init asks before removing them. With `--force`, with `--tools`, or in a non-interactive run, init removes them without asking, including any edits inside those blocks, so back them up first.

<a id="p-setup--the-openspec-folder"></a>

#### The `openspec/` folder

Every OpenSpec artifact lives here, at the root of your project. Here's what that looks like:

```
openspec/
├── config.yaml     project settings and context for the AI
├── specs/          your specs (empty for now)
└── changes/        in-motion changes (empty for now)
    └── archive/    completed changes move here
```

[Project config](#p-project-config) covers `config.yaml`.

<a id="p-setup--the-workflow-files-skills"></a>

#### The workflow files (skills)

These are the OpenSpec workflows, the actions you'll use as you work. Here they are as installed skills, in the shared `.agents/skills/` folder:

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

This is the default set and two optional workflows, plus the `openspec` router, which comes with every profile. [Profiles](#p-profiles) lists all twelve workflows.

Each skill is written once, here, no matter how many tools you set up. A tool that doesn't read `.agents/skills/` (Claude Code, Kiro, and others) gets a link to each skill in its own folder, such as `.claude/skills/openspec-propose`. Windows project installs use copies that Git can carry to another checkout. [Supported tools](#p-supported-tools--where-skills-go) shows the layout and which tools get links.

Each workflow is a **skill**: instructions your agent picks up when you ask for the work, or that you invoke by name (`/openspec-apply-change` in Claude Code, `$openspec-apply-change` in Codex). [Supported tools](#p-supported-tools--support-matrix) shows the spelling for each tool.

OpenSpec 1.x also wrote a command file per workflow (`/opsx:apply`). OpenSpec 2.0 installs skills only. [Upgrade to 2.0](#p-upgrade-to-2) covers what changes.

<a id="p-setup--change-what-gets-installed"></a>

##### Change what gets installed

The interactive picker changes the workflow set ([Profiles](#p-profiles)). In your terminal:

```bash
openspec config profile
```

Answering yes to "Apply changes to this project now?" applies it on the spot. Other projects pick it up on their next `openspec update`. The setting is global, per machine.

<a id="p-setup--claude-code-doesnt-show-the-workflows"></a>

##### Claude Code doesn't show the workflows

Claude Code loads OpenSpec skills from `.claude/skills/openspec-*`, which link to `.agents/skills/openspec-*`. If they are missing, refresh the project. In your terminal:

```bash
openspec update
```

Restart Claude Code, then run `/openspec-propose` in its chat. If only some workflows are missing, [change your profile](#p-profiles--expanding-the-set-optional-workflows).

<a id="p-setup--install-the-skills-once-for-every-project"></a>

#### Install the skills once for every project

New projects use the skills on your machine. To add a tool later, run:

```bash
openspec init --scope global --tools claude
```

Run `openspec update` to refresh the skills for your [workflow profile](#p-profiles). If you downgrade the CLI, update installs that version’s instructions.

<a id="p-setup--move-an-existing-project-to-the-global-skills"></a>

##### Move an existing project to the global skills

1. Save any edits to built-in skills, and move out any file you added inside a built-in skill folder: update replaces those folders whole. Put team guidance under `rules` or `context` in `openspec/config.yaml`, or give a custom skill its own name.
2. Run `openspec init --scope global` to install the skills on your machine and remove the repo copies.
3. Commit the removals and any config changes. After pulling, teammates run `openspec update` and follow the prompts.

Keep project skills for GitHub’s hosted Copilot agent. It can read committed files, but it can’t read your home folder. CI jobs that only run `openspec validate` don’t need skills. For jobs that install them, see [OPENSPEC_SKILLS_SCOPE](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/configuration/environment-variables.md#openspec_skills_scope).

Setup is done. The [Quickstart](#p-quickstart) takes your first change from here.

---

<a id="p-quickstart"></a>

## Quickstart

> Your first change, from idea to archived, in a new or existing project.

Before you start, you need the CLI on your machine ([Installation](#p-installation)) and OpenSpec initialized in your project ([Set up your project](#p-setup)).

<a id="p-quickstart--start-from-an-empty-project"></a>

### Start from an empty project

You can start without a chosen stack or a complete architecture. Initialize OpenSpec in your project folder, then ask your agent to explore the options with you. In your AI chat:

```text
Help me explore a task tracker from scratch. I have not picked a stack. Compare the options and help me choose the first behavior to build.
```

Decide what the first change needs and leave later architecture choices open. Ask your agent to propose that one change, then follow the steps below. You can revisit the architecture as the project grows.

<a id="p-quickstart--the-loop-at-a-glance"></a>

### The loop at a glance

Every change moves through the same five steps: you think the idea through with your agent, it drafts a plan, you correct the plan before any code exists, the agent builds from it, and archiving updates your specs with what shipped.

```mermaid
flowchart LR
    explore["1 · Explore<br/>think it through together"] --> propose["2 · Propose<br/>agent drafts the plan"]
    propose --> review["3 · Review<br/>you correct the plan"]
    review --> apply["4 · Apply<br/>agent builds, task by task"]
    apply --> archive["5 · Archive<br/>specs absorb the change"]
    archive -. "next change" .-> explore
```

Every prompt below goes in your AI chat, the same place you ask for code. The examples use plain language so they work across tools. You can also invoke a skill directly; the syntax varies by tool ([supported tools](#p-supported-tools)).

<a id="p-quickstart--not-sure-what-to-ask-start-with-openspec"></a>

### Not sure what to ask? Start with `openspec`

`openspec` is the router skill, one entry point for anything OpenSpec. You don't need to learn the skill list. Invoke it and say what you want. It checks your project's real state, then answers you or hands the work to the skill built for it. Ask for several things at once and it does them in order, stopping wherever a step needs your OK.

Use it when you're not sure how to do something, want to know where a change stands, or want a few steps done together. When you already know the skill you want, invoke that skill directly.

| Tool | Invoke it |
|---|---|
| Claude Code, Cursor, Gemini CLI, GitHub Copilot, and most others | `/openspec` |
| Codex | `$openspec` |
| Kimi Code | `/skill:openspec` |

```text
/openspec what should I do next on add-rate-limiting?
/openspec how do I make proposals always list what's out of scope?
/openspec finish the tasks on add-rate-limiting, then archive it
```

It's installed with every [profile](#p-profiles). If a request needs a skill you haven't installed, it tells you which skill to add.

<a id="p-quickstart--step-1-explore"></a>

### Step 1: Explore

Think the idea through with your agent before you ask for a plan. In your AI chat:

```text
Help me explore how rate limiting should work in this app.
```

Explore is a thinking mode. The agent investigates your codebase, asks the questions that matter, sketches options, and challenges assumptions. It never writes code. It writes nothing else unless you ask it to capture what you decided, or say yes when it offers. The output is a sharper idea.

Stay here as long as the problem needs. When the shape feels right, hand it off:

```text
Propose the change we just discussed.
```

That line starts propose for you, carrying everything you settled. Skip the first prompt in step 2.

<a id="p-quickstart--step-2-propose"></a>

### Step 2: Propose

Propose turns the idea into a reviewable plan. Coming from explore, it's already running. Starting cold, when the change is clear in your head, ask directly. In your AI chat:

```text
Propose a change to add rate limiting.
```

The agent asks what it needs to, then writes a change folder:

```
openspec/changes/add-rate-limiting/
├── proposal.md    why, and what changes
├── specs/         what "done" means, as testable requirements
├── design.md      technical decisions (only when the change needs one)
└── tasks.md       the implementation checklist
```

No code yet. Propose stops at the plan.

<a id="p-quickstart--step-3-review-and-correct-the-plan"></a>

### Step 3: Review and correct the plan

Fix the plan while it's still words and nothing is built yet. Read in this order:

- **`proposal.md`**: is this the right problem, at the right size?
- **`specs/`**: the highest-value read. Would you accept these requirements as done?
- **`tasks.md`**: do the tasks cover the specs, and nothing more?

To fix something, either works:

- Edit the file yourself. The artifacts are plain markdown, and the files are the plan.
- Tell your agent what's wrong ("the spec is missing the unauthenticated case"). It revises the artifacts.

<a id="p-quickstart--step-4-apply"></a>

### Step 4: Apply

Apply turns the plan into code. Start a fresh chat session, since implementation goes better on a clean context window. In your AI chat:

```text
Apply the add-rate-limiting change.
```

The agent reads the change folder, then works through `tasks.md`, checking off each task as it lands.

- **Interrupted, or out of context?** Open a new session and ask it to apply again. It resumes at the first unchecked task.
- **Plan turned out wrong?** Fix the artifacts (either way from step 3), then continue applying.
- **Progress** lives in the `tasks.md` checkboxes. There is no hidden state.

<a id="p-quickstart--step-5-archive"></a>

### Step 5: Archive

Archiving does two things: it updates your main specs with the change's requirements, and it moves the change folder into the archive folder (in `/openspec/changes/archive/*`).

When every box in `tasks.md` is checked, in your AI chat:

```text
Archive the add-rate-limiting change.
```

Step through what archiving does:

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

Git is a separate concern. Commit the change folder with the code, and nothing else about your workflow changes.

<a id="p-quickstart--keep-or-prune-archived-changes"></a>

#### Keep or prune archived changes

`openspec/changes/archive/` keeps the proposal, design, tasks, and delta for each finished change. In the archive flow above, the delta has already updated `openspec/specs/`.

- **Keep the whole change folder** when you want a self-contained record in the current checkout.
- **Remove an archived change's `specs/` folder** when Git is your spec history. Commit the archive first, then delete `openspec/changes/archive/<change>/specs/`. The proposal, design, and tasks remain in the checkout. `openspec validate --archived` still works because it checks task completion, not applied deltas.
- **Remove the whole change folder** only when you no longer need its proposal, design, or task history in the checkout. The current specs do not change, but `openspec validate --archived` and searches of the checkout no longer include that change.

> [!WARNING]
> Keep the archive commit in your repository history if you want Git to retain the deleted files. Squashing the archive and cleanup commits together removes that intermediate snapshot.

OpenSpec does not prune archived changes automatically or provide a retention setting.

<a id="p-quickstart--going-further"></a>

### Going further

- [Delta specs](#p-schemas-spec-driven--delta-specs-specmd): how to write the behavior changes in a delta spec.
- [Profiles](#p-profiles): optional workflows beyond the core set (verify before archive, incremental planning).

<a id="p-quickstart--advanced-guides"></a>

### Advanced guides

<!-- Planned pages, not yet written or in the README page map. Listed here so the quickstart routes to them once they exist. -->

Not written yet; guides we plan to add:

- **Prototype first**: spike the code before any spec, then backfill the proposal from what the prototype taught you.
- **Building iteratively**: a sequence of small changes instead of one big proposal.
- **Revising an implemented change**: the plan needs to move again after apply, but the change hasn't merged or archived yet.

---

<a id="p-customize"></a>

## Overview

> Your options for customizing OpenSpec.

OpenSpec supports multiple customization options. This page shows what each one changes and when to use it.

<a id="p-customize--what-you-can-customize"></a>

### What you can customize

| Option | What it changes | Use it when |
|---|---|---|
| [Profiles](#p-profiles) | Which workflows are installed | You want additional workflows and working patterns, or to remove workflows you don't need |
| [Project configuration](#p-project-config) | The instructions injected into every workflow run: context, rules, and operation guidance (`config.yaml`) | You want changes planned your way, like tasks always including Playwright tests |
| [Lifecycle actions](#p-lifecycle-actions) | Reusable actions at specific workflow checkpoints (`lifecycle:` in `config.yaml`) | You want a discrete step to happen at a particular point, like moving a linked issue to In Progress before implementation |
| [Schemas](#p-customize-schemas) | What OpenSpec produces: the artifacts, their order, and their templates | Changes should produce different planning files, sections, or formats |
| [Presets](#p-presets) | Where a setup comes from: one shared file that many projects link | Several projects should work the same way |

<a id="p-customize--not-sure-which-to-use"></a>

### Not sure which to use?

Config and schemas are two levels of customization. Pick by how hands-on you want to get:

- **Start with [project configuration](#p-project-config)**: it's lighter, and for most projects it's enough. You keep the standard artifacts and shape how normal work runs with context, rules, and operation guidance.
- **Add [lifecycle actions](#p-lifecycle-actions) in `config.yaml` when checkpoint timing matters**: attach a named, reusable action to a specific point in the workflow, with its own `auto` or `suggest` mode.
- **Fork a [schema](#p-customize-schemas) when adding isn't enough**: config only adds on top of the core workflow. It can add a rule like "tasks always include tests," but it can't drop the design doc or rename a file. That's schema territory. Forking gives you your own copy to edit.

*"Fork" here means the `openspec schema fork` command, not forking a git repo. [Schemas](#p-customize-schemas) has the details.*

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

## Profiles

> Choose which workflows are installed.

A profile is your preference for which OpenSpec workflows (the [skills](#p-setup--the-workflow-files-skills) in your AI tool) are installed across your machine. The default profile is `core`. Include or exclude workflows and your selection is saved as the `custom` profile.

<a id="p-profiles--the-core-set"></a>

### The core set

The `core` profile installs six workflows, covering the whole loop from idea to archive:

| Workflow | What it's for |
|---|---|
| [`explore`](#p-skills--openspec-explore) | Think through an idea before it becomes a change proposal |
| [`propose`](#p-skills--openspec-propose) | Create a change proposal and generate all its planning artifacts in one step |
| [`apply`](#p-skills--openspec-apply-change) | Implement a change proposal's tasks |
| [`update`](#p-skills--openspec-update-change) | Revise a change proposal's existing planning artifacts |
| [`sync`](#p-skills--openspec-sync-specs) | Merge a change proposal's spec updates into `specs/` without archiving it |
| [`archive`](#p-skills--openspec-archive-change) | Move a finished change proposal to the archive |

Each links to its full contract: arguments, what it creates, and what it responds with.

Every profile also gets the [`openspec`](#p-skills--openspec) skill, the router you can ask for anything. It isn't a workflow you pick, so it isn't in the list or the picker. It's installed as long as the profile has at least one workflow.

<a id="p-profiles--expanding-the-set-optional-workflows"></a>

### Expanding the set: optional workflows

Six more workflows are available beyond the core set. Three of them (`new`, `continue`, `ff`) create a change proposal artifact by artifact, instead of all at once like `propose`.

| Workflow | What it's for |
|---|---|
| [`new`](#p-skills--openspec-new-change) | Start a change proposal as an empty scaffold |
| [`continue`](#p-skills--openspec-continue-change) | Create the next planning artifact in a change proposal, one at a time |
| [`ff`](#p-skills--openspec-ff-change) | Create a change proposal and every planning artifact implementation needs, in one pass |
| [`verify`](#p-skills--openspec-verify-change) | Check that the implementation matches the change proposal's artifacts |
| [`bulk-archive`](#p-skills--openspec-bulk-archive-change) | Archive several change proposals at once |
| [`onboard`](#p-skills--openspec-onboard) | Learn the workflow by doing one real change proposal end to end |

To change the set, run the interactive picker:

```bash
openspec config profile
```

The picker lists all twelve workflows as checkboxes, with the installed ones checked. Any selection that isn't exactly the core six is saved as the `custom` profile, so you can also uncheck core workflows you don't use.

<a id="p-profiles--delivery-retired-in-20"></a>

### Delivery (retired in 2.0)

OpenSpec 2.0 installs skills only, so the `delivery` setting no longer changes anything. An existing value is kept. `openspec config set delivery <value>` still saves the value, and prints a note that it has no effect.

In 1.x, delivery chose between skills, commands, or both. [Upgrade to 2.0](#p-upgrade-to-2) covers what happens to command files.

<a id="p-profiles--switching-profiles"></a>

### Switching profiles

Switching is two steps: change the profile on your machine, then update each project to apply it.

1. Change the profile:

   ```bash
   openspec config profile        # interactive
   openspec config profile core   # reset to the core six
   ```

2. Run the update in each project you work in:

   ```bash
   openspec update
   ```

When your current directory is an existing OpenSpec project, the interactive flow offers to run step 2 there for you.

---

<a id="p-project-config"></a>

## Project configuration

> Make the workflows plan changes the way you want with a few lines in config.yaml.

`openspec/config.yaml` tells the workflows how you want changes planned.

For example, the following configuration updates the creation rules for the [tasks.md](#p-schemas-spec-driven) artifact:

```yaml
rules:
  tasks:
    - End every task with a commit
```

When the agent runs, it pulls from these rules and ensures every task ends with a commit step.

Keep rules short. Everything here lands in the agent's context, and verbose rules can make the output worse.

<a id="p-project-config--how-it-works"></a>

### How it works

config.yaml holds instructions the agent receives when it creates artifacts or works through the workflow.

Here's what happens on every run:

1. You run a workflow (e.g. `/openspec-propose`).
2. The agent calls the [`openspec instructions`](#p-cli) command.
3. The command reads your context and rules from config.yaml.
4. OpenSpec's built-in instructions and your customizations are combined into a single prompt for the agent.
5. The agent follows that prompt to write the artifact.

For example, with a `context` field and the rule from the top of this page, here's what [`openspec instructions`](#p-cli) returns for tasks.md (trimmed and annotated):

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

Your config arrives first, then OpenSpec's built-in instruction and template. Rules add to the built-ins and never replace them. Edits to config.yaml reach the agent on the next run.

<a id="p-project-config--the-fields"></a>

### The fields

Four fields shape what the agent receives. Each field's exact contract (types, limits, validation) is in [Project configuration (config.yaml)](#p-configuration-config-yaml).

| Field | What it does | Injected into |
|---|---|---|
| `context` | Instructions the agent always receives | Everything: every artifact, `apply`, `archive` |
| `rules` | Extra instructions for one artifact | Only that artifact's creation |
| `operations` | Guidance for how a workflow step is carried out | Only `apply` and `archive` |
| `lifecycle` | Add reusable, discrete actions at specific checkpoints. See [Lifecycle actions](#p-lifecycle-actions). | Initial instructions for `create`, `apply`, and `archive` when actions match their hooks; custom hooks your own workflow retrieves |

config.yaml's other fields (`schema`, `store`, `references`) select which schema and which OpenSpec root a project uses. The contract page covers them.

The last column is exact, so a field reaches only the steps listed there. In particular, `verify` never receives `rules`. It checks the implementation against the artifacts as written.

<a id="p-project-config--context"></a>

#### context

`context` is background the agent receives when it creates an artifact, applies tasks, or archives a change.

```yaml
context: |
  We ship cross-platform. Designs and tasks must cover Windows, macOS, and Linux
  Write all artifacts in Spanish
```

Use `context` for facts and constraints that should shape workflow output. Keep durable project documentation in the project's documentation files, and leave out anything the agent can learn by reading the code.

**Another language**: because context reaches every artifact, you can add `Write all artifacts in Spanish.` to instruct the agent to write proposal, spec, design, and tasks artifacts in Spanish.

<a id="p-project-config--rules"></a>

#### rules

`rules` attach to one artifact, keyed by artifact id. Each line is added to that artifact's built-in guidance:

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
  tasks:
    - Every UI task includes a Playwright test
```

Proposals now stay short and tasks.md always plans browser tests. Every other artifact is untouched.

<a id="p-project-config--operations"></a>

#### operations

`operations` guides how the agent carries out `apply` and `archive`, rather than what artifacts say:

```yaml
operations:
  apply:
    guidance:
      - Run the linter before marking a task complete
  archive:
    guidance:
      - Summarize what shipped before archiving
```

During apply, the agent lints as it completes tasks. During archive, it closes with a summary.

<a id="p-project-config--when-configyaml-isnt-enough"></a>

### When config.yaml isn't enough

Config adds instructions on top of the standard workflow, but it can't change which artifacts exist or how they're structured. When you want that level of control, or rules aren't steering behavior consistently, [fork a schema](#p-customize-schemas).

---

<a id="p-lifecycle-actions"></a>

## Lifecycle actions

> Add reusable actions at key checkpoints in your OpenSpec workflow.

Lifecycle actions let you add steps to your agent's workflow at specific checkpoints. For example, link a newly created change to an issue, check its plan against current external requirements before implementation, or update an issue when work begins. Use them when the timing of an action matters, rather than to describe how the agent should do its normal work.

<a id="p-lifecycle-actions--when-to-use-lifecycle-actions"></a>

### When to use lifecycle actions

Start with the simplest mechanism that fits the job. Keep work needed for a particular change in its tasks, and recurring project conventions in [project configuration](#p-project-config).

| Use | When | Example |
| --- | --- | --- |
| `tasks.md` | Work needed to deliver this change | Implement the endpoint and add regression tests. |
| `context` | Project facts and constraints | We use PostgreSQL and track work in Linear. |
| `rules` | How planning artifacts should be written | Include the originating issue URL in the proposal when provided. |
| `operations` | How the agent should carry out its normal work | Run relevant tests before marking tasks complete. |
| `lifecycle` | A reusable, discrete action at a meaningful checkpoint | Move the linked issue to In Progress before implementation edits. |

An instruction in `operations.apply` can also ask the agent to update an issue. Use a lifecycle action when explicit timing, a named reusable action, its own confirmation mode, or ordering with other actions matters. Avoid duplicating the same work in tasks and actions.

Use Verify for a broader assessment of implementation against the plan, preferably in a fresh agent session when you want a more independent review. Use CI or external automation for checks and updates that must run reliably regardless of the agent.

<a id="p-lifecycle-actions--how-it-works"></a>

### How it works

Define an action once, then choose when and how your agent runs it.

![Configuration model showing a Trigger with mode: auto connecting the change.apply.before Hook (via on) to the start-issue Action (via action, with instruction Mark issue as In Progress)](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs-lab/diagrams/lifecycle-action-model.svg)

| Concept | Meaning |
| --- | --- |
| **Action** | What the agent should do. |
| **Hook** | A named checkpoint in the workflow. |
| **Trigger** | Specifies which action to run at a hook and in which mode. |
| **Mode** | Whether the agent runs the action automatically or asks first. |

<a id="p-lifecycle-actions--set-up-your-first-action"></a>

### Set up your first action

For example, keep your issue tracker up to date when implementation begins. This example uses Linear and assumes your agent has access to a Linear integration with permission to update issues. Adapt the status names to your team's workflow.

<a id="p-lifecycle-actions--ask-your-agent"></a>

#### Ask your agent

```text
/openspec Help me set up a lifecycle action that automatically moves a change's linked Linear issue from Todo to In Progress when implementation begins. Skip changes without a linked issue and don't move issues backward.
```

Your agent should propose the action and its trigger, then ask before editing your configuration.

<a id="p-lifecycle-actions--configure-it-yourself"></a>

#### Configure it yourself

Add the following to `openspec/config.yaml` (or your [store's config](#p-stores)):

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

Include the issue URL in a change's proposal, then ask your agent to implement the change as usual. Before implementation edits begin, the agent is instructed to update the issue. You don't need to invoke the action separately.

If you already have a `lifecycle:` block, add the action and trigger to it rather than creating a second block. Run `openspec lifecycle actions` to inspect your configuration; add `--store <id>` when targeting a specific store. The command lists actions without executing them.

<a id="p-lifecycle-actions--what-your-agent-receives"></a>

### What your agent receives

When your agent starts an OpenSpec operation, it reads the instructions for that operation. For Apply, that means a command such as:

```bash
openspec instructions apply --change add-rate-limit --json
```

OpenSpec resolves the configured actions and includes them in the initial response alongside the normal workflow instructions.

![Instruction delivery flow: when the agent starts Apply, it runs openspec instructions apply; the CLI returns workflow and lifecycle instructions without executing the actions, and the agent handles change.apply.before before implementing the change](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs-lab/diagrams/lifecycle-instruction-delivery.svg)

The lifecycle portion of the response for the example above looks like this:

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

The response is shown in part, with the handling instructions abbreviated. OpenSpec resolves the actions. Your agent handles them at the specified checkpoints, using its existing tools, permissions, and context.

Both `before` and `completed` actions are loaded when the operation starts. They share the agent's context window with its normal work; they do not automatically start separate sessions. Keep actions focused. For substantial reviews that benefit from fresh context, use a separate workflow.

Create and Archive follow the same delivery pattern through their own instruction commands. See the [CLI reference](#p-cli--openspec-instructions) for the full contract.

<a id="p-lifecycle-actions--when-actions-run"></a>

### When actions run

OpenSpec has six built-in hooks: before and after creating, applying, and archiving a change. They fit into the workflows you already use; they do not add new phases.

| Hook | When it runs |
| --- | --- |
| `change.create.before` | Before creating a change. |
| `change.create.completed` | After the change is created, before writing any planning artifacts. |
| `change.apply.before` | Before starting or resuming implementation when work is ready. |
| `change.apply.completed` | When tracked tasks are complete, or implementation finishes without task tracking. |
| `change.archive.before` | Before syncing specs or moving the change to the archive, after the user has confirmed archiving where required. |
| `change.archive.completed` | After the change moves to the archive, even if specs were not synced. |

Creating a change is not the same as completing its plan. To check the plan before implementation, use `change.apply.before`.

<a id="p-lifecycle-actions--modes"></a>

#### Modes

| Mode | What happens | Use it for |
| --- | --- | --- |
| `auto` | Run without asking first. | Routine actions, such as moving a linked issue to In Progress. |
| `suggest` | Offer the action and wait for your answer. | Optional steps, such as drafting a release-note entry. |

With `suggest`, your agent might ask, "Draft release notes for this change?" If you accept, it runs the action. If you decline, it skips the action and continues. The title and optional description help you decide.

With `auto`, the agent can still ask questions when the action needs your input. Both modes respect the agent's normal tool permissions.

Use `mode` to decide whether the agent asks before running an action. Use the action's `instructions` to decide what happens when it finds a problem.

You can attach an action to several hooks or run several actions at the same hook. Actions at a hook run in trigger order.

<a id="p-lifecycle-actions--whats-possible"></a>

### What's possible

Lifecycle actions are useful for keeping work connected as it moves through the workflow.

| Example | Hook |
| --- | --- |
| Flag overlapping active changes before creating a duplicate. | `change.create.before` |
| Record the new change ID on its originating issue, if one was supplied. | `change.create.completed` |
| Compare the plan with the linked issue's current requirements, or mark the issue In Progress. | `change.apply.before` |
| Move a linked issue to In Review when implementation finishes, if that matches your team's workflow. | `change.apply.completed` |
| Check whether the associated pull request has merged if your team archives after merging. | `change.archive.before` |
| Add the archived change's location to the linked issue. | `change.archive.completed` |

These are examples you can adapt to your tools, not integrations built into OpenSpec. Use explicit issue or pull request links. Apply completion does not mean the work is verified or merged, and archiving does not necessarily mean it has shipped.

You don't need an integration to use lifecycle actions. For example, configure an optional handoff after archiving:

```text
/openspec Help me set up a lifecycle action that offers to draft a release-note entry after archiving a change. If I accept, draft it from the archived artifacts for my review without publishing anything.
```

<a id="p-lifecycle-actions--writing-effective-actions"></a>

### Writing effective actions

- **Keep actions focused:** Specify the intended result, the tools or evidence to use, and when to skip. Avoid large reviews or instructions that duplicate the normal workflow.
- **Handle missing inputs and failures:** Say what to do when an issue is not linked, a tool is unavailable, or a check fails. Specify whether to continue or ask the user.
- **Make actions safe to repeat:** Check the current state before writing, avoid duplicate comments or links, and never move an issue backward unintentionally.

For example, instead of "Update the issue," use "Find the linked issue. If it is in Todo, move it to In Progress. Leave other statuses unchanged. Report any failed update."

If an action needs to run an existing script, put the command and instructions for handling its output in `instructions`. The agent runs it using its available tools; there is no separate `command:` field.

<a id="p-lifecycle-actions--good-to-know"></a>

### Good to know

- **Execution:** Actions are agent instructions, not background jobs or guaranteed event delivery. Direct CLI commands such as `openspec new change` and `openspec archive` do not run actions.
- **Enforcement:** An action can ask the agent to pause or report a failure, but OpenSpec does not enforce action results as policy gates. Use CI for checks that must run independently of the agent or block merging.
- **Repeated and interrupted runs:** Actions may run again when you resume Apply or revisit completed work. OpenSpec does not track action execution or automatically retry failed updates. Resuming an existing change does not replay Create actions, and failed creation skips `change.create.completed`.
- **Configuration:** Workflows use the action list from their initial instruction read. Config edits apply on the next operation. Run `openspec lifecycle actions` to diagnose invalid configuration; a returned lifecycle error stops the relevant edits.
- **Presets:** If a change uses a [preset](#p-presets), the preset's actions run before the project's. An action can't have the same name in both.

After upgrading OpenSpec, run `openspec update` to refresh your skills.

See the [configuration reference](#p-configuration-config-yaml--lifecycle) for exact syntax and validation rules, and the [CLI reference](#p-cli--openspec-instructions) for operation-specific behavior.

Building your own workflow? Define a `custom.` hook and use [`openspec lifecycle actions --at <hook>`](#p-cli--openspec-lifecycle-actions) to retrieve its actions from your own skill or orchestrator.

---

<a id="p-customize-schemas"></a>

## Schemas

> Change what OpenSpec produces: the artifacts, their order, and their templates.

A schema defines what a change proposal produces: which artifacts, in what order, from which templates. For example, [spec-driven](#p-schemas-spec-driven), the default bundled schema, produces these four in roughly this order, each building on what came before:

```
proposal → specs → design → tasks
```

Fork a schema when you want these to be different documents, whether that means fewer of them, different names, or a different structure.

<a id="p-customize-schemas--where-schemas-live"></a>

### Where schemas live

OpenSpec looks for a schema in three places, in order, and uses the first one it finds:

1. **Your project**: `openspec/schemas/`, committed with the repo so your whole team gets it.
2. **Your machine**: `~/.local/share/openspec/schemas` on macOS and Linux (or under `$XDG_DATA_HOME` if you set it), or `%LOCALAPPDATA%\openspec\schemas` on Windows. Schemas here are available in every project you work in.
3. **The package**: the built-ins, like `spec-driven`, ship inside openspec itself.

The same name can exist in more than one place, and the more specific location wins. `openspec schema which` shows which copy is in use:

```
$ openspec schema which spec-driven
Schema: spec-driven
Source: project
Path: /your-project/openspec/schemas/spec-driven

Shadows:
  package: .../openspec/schemas/spec-driven
```

<a id="p-customize-schemas--whats-in-a-schema"></a>

### What's in a schema

A schema is defined by a folder of plain files: one schema.yaml that declares the artifacts, and a template for each of them. Here's the built-in `spec-driven`:

```
spec-driven/
├── schema.yaml
└── templates/
    ├── proposal.md
    ├── spec.md
    ├── design.md
    └── tasks.md
```

- **schema.yaml**: declares each artifact, the file it generates, the template it starts from, what it requires first, and the instruction the agent receives when creating it. Every field's contract is in [schema.yaml](#p-schemas-schema-yaml).
- **templates/**: one markdown skeleton per artifact, which the agent fills in.

Here's the tasks artifact's entry in schema.yaml, trimmed:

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

The built-in schemas ship inside the openspec package, so you never edit them in place. You get your own copy by forking.

<a id="p-customize-schemas--creating-your-own-custom-schema"></a>

### Creating your own custom schema

There are two ways to get your own schema:

1. **Fork an existing schema** and edit your copy. Start here when an existing schema is close to what you want, because everything in it already works.
2. **Start from scratch** when none of them fit, scaffolding an empty schema with `openspec schema init`.

<a id="p-customize-schemas--fork-an-existing-schema"></a>

#### Fork an existing schema

1. Fork the schema you want to start from, running from your project root:

   ```console
   $ openspec schema fork spec-driven

   Note: Schema commands are experimental and may change.
   ✔ Forked 'spec-driven' to 'spec-driven-custom'

   Source: .../openspec/schemas/spec-driven (package)
   Destination: /your-project/openspec/schemas/spec-driven-custom
   ```

   Pass a second argument to pick the name (`openspec schema fork spec-driven team-flow`). Names are kebab-case.

2. Edit the copy: schema.yaml and the templates. [Editing your fork](#p-customize-schemas--editing-your-fork) covers what to change.

3. Validate it:

   ```bash
   openspec schema validate spec-driven-custom
   ```

   This is the one command that catches a broken schema (missing templates, bad YAML, dependency cycles) before you're in the middle of a change.

4. Point your project at it in openspec/config.yaml. This step is yours to do because fork leaves config.yaml untouched:

   ```yaml
   schema: spec-driven-custom
   ```

5. New change proposals now follow your schema. Changes created earlier keep the schema they started with.

To replace the default everywhere without touching config.yaml, fork to the same name: `openspec schema fork spec-driven spec-driven`. Your project's copy then shadows the built-in, as [Where schemas live](#p-customize-schemas--where-schemas-live) explains.

<a id="p-customize-schemas--start-from-scratch"></a>

#### Start from scratch

`openspec schema init` scaffolds a new schema instead of copying one:

```console
$ openspec schema init lite --description "Lite flow" --artifacts proposal,tasks

✔ Created schema 'lite'
Schema created at: /your-project/openspec/schemas/lite
Artifacts: proposal, tasks
```

The scaffold is bare. Artifacts come from the built-in four ids only, and the generated templates carry no instructions, so the agent gets less guidance until you write your own. From there the fork steps apply unchanged: validate it, then point config.yaml at it.

<a id="p-customize-schemas--editing-your-fork"></a>

### Editing your fork

A fork has two kinds of files to edit:

- **templates/** change the skeleton of each document. Add a section to the tasks template and every new tasks.md starts with it. Keep the `#` title on the first line: the artifact inherits it, so every generated file opens as a titled document.
- **schema.yaml** changes the workflow itself: which artifacts exist, what each one requires first, and the instruction the agent gets when creating it.

For example, to drop the design document for a leaner flow:

1. Delete the `design` entry from schema.yaml.
2. Remove `design` from the `requires` list of `tasks`.
3. Validate:

   ```console
   $ openspec schema validate spec-driven-custom

   ✓ Schema 'spec-driven-custom' is valid
   ```

Skip step 2 and validate catches it:

```console
✗ Schema 'spec-driven-custom' has errors:
  error: Invalid dependency reference in artifact 'tasks': 'design' does not exist
```

Validate after every hand-edit. A broken schema otherwise surfaces in the middle of a change, when a workflow asks for a file that isn't there. Like config.yaml, schema edits reach the agent on the next run.

<a id="p-customize-schemas--a-fork-is-a-snapshot"></a>

### A fork is a snapshot

`openspec update` refreshes the installed skills, and it never touches `openspec/schemas/`. Your fork keeps working exactly as you left it, which also means it stops receiving improvements when the built-in schema evolves. To pick those up later, fork the built-in again under a new name and port the differences across.

<a id="p-customize-schemas--sharing-schemas"></a>

### Sharing schemas

Sharing a schema means copying its folder.

- **With your team**: commit `openspec/schemas/` and everyone on the repo uses it.
- **Across your projects**: put the folder in the user-level directory from [Where schemas live](#p-customize-schemas--where-schemas-live).
- **From the community**: browse [custom schema examples](#p-community--custom-schema-examples). Copy one into `openspec/schemas/<name>` and it works like your own.

We're working on a schema registry, public and private, so schemas can be installed by name instead of copied by hand.

---

<a id="p-presets"></a>

## Presets

> Use the same OpenSpec setup in many projects.

A preset is a YAML file that holds an OpenSpec setup: a schema, plus any context, rules, operation guidance, and lifecycle actions. You keep presets in one place, called a preset collection, and link them from each project that uses them.

> [!IMPORTANT]
> Everyone who works in a project must [update OpenSpec](#p-installation) before you link a preset, and so must its CI. Older versions ignore the link without a warning.

<a id="p-presets--create-a-preset"></a>

### Create a preset

If your project already has the setup you want, turn it into a preset. Otherwise, write one.

<a id="p-presets--use-your-projects-setup"></a>

#### Use your project's setup

Run this in your project, with a name for the preset and a folder for the preset collection:

```bash
openspec preset extract strict-tdd ../openspec-presets
```

OpenSpec does three things:

- Moves your `rules`, `operations`, `lifecycle`, and default schema into the preset.
- Links the preset to your project.
- Switches changes in progress to the preset, if they use that schema.

Your `context` stays in your project.

<a id="p-presets--write-one-yourself"></a>

#### Write one yourself

**1. Create a preset collection.** It's a folder with your presets in `presets/`:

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

You need `schemas/` only if a preset uses a [schema of your own](#p-customize-schemas).

**2. Write the preset.** Use the same format as `config.yaml`:

```yaml
schema: spec-driven

rules:
  tasks:
    - Write a failing test before each implementation task
```

The file name is the preset's name, in kebab-case. Every preset must set `schema`.

<a id="p-presets--link-a-preset"></a>

### Link a preset

> [!WARNING]
> Read a preset before you link it. Your agent follows its instructions, and runs its `auto` lifecycle actions without asking you.

Run this in your project, with the preset's name and the preset collection's repo:

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets
```

This adds the preset to `openspec/config.yaml`, at the repo's latest commit:

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd]
```

Commit that file. Everyone who works in the project gets the same version of the preset.

The [configuration reference](#p-configuration-config-yaml--presets) explains each field.

<a id="p-presets--try-a-preset-before-you-share-it"></a>

#### Try a preset before you share it

Link it from a folder on your machine:

```bash
openspec preset add strict-tdd ../openspec-presets
```

Edits to the preset take effect on your next command.

`config.yaml` gets the folder's path from its own folder, such as `../../openspec-presets`. If you give an absolute path, it gets that instead.

When the preset is ready, push the preset collection to a git repo. Then run `openspec preset add` again with the repo's URL, so that the link works for your teammates.

<a id="p-presets--update-presets"></a>

### Update presets

Move your project to the latest version of its presets:

```bash
openspec preset update
```

This updates `openspec/config.yaml`, and prints what changed so you can put it in your pull request. Changes in progress use the new version too.

Update before you link a preset that was added to the preset collection after you linked it. `openspec preset add` looks for presets at the commit your project already links.

<a id="p-presets--get-presets-on-another-machine"></a>

### Get presets on another machine

OpenSpec downloads presets for you. After a teammate pulls your project, their next OpenSpec command downloads the preset collections it links.

- **Private repos**: OpenSpec uses your existing Git credentials.
- **CI**: if a preset collection is private, give the job read access to it, for example with a deploy key.
- **Agents in a sandbox**: if your agent can't go online, run `openspec list` in your own terminal to download the presets.
- **No internet access**: link a clone of the repo as a local folder instead.

<a id="p-presets--choose-a-preset-for-a-change"></a>

### Choose a preset for a change

A new change uses the first preset you linked:

```bash
openspec new change add-login
```

To use another one, name it:

```bash
openspec new change add-login --preset lightweight-tdd
```

To use no preset, name a schema instead:

```bash
openspec new change add-login --schema spec-driven
```

A change keeps its preset until it's archived. To see which one it uses, run `openspec status --change add-login`:

```
Change: add-login
Schema: spec-driven
Preset: strict-tdd
```

Don't unlink a preset while a change is using it. Commands that work on that change stop until you link the preset again.

<a id="p-presets--combine-a-preset-with-your-projects-settings"></a>

### Combine a preset with your project's settings

A change uses its preset's settings and your project's:

| Setting | What a change gets |
| --- | --- |
| `schema` | The preset's |
| `context` | The preset's, then the project's |
| `rules` | The preset's, then the project's |
| `operations` | The preset's, then the project's |
| `lifecycle` | The preset's actions, then the project's |

A change without a preset uses only your project's settings.

Give every lifecycle action its own name. If a preset and your project use the same one, your agent stops and tells you. To see all of them, run `openspec lifecycle actions`.

<a id="p-presets--stop-using-presets"></a>

### Stop using presets

**1. Keep the schema.** If a change in progress uses a schema from your preset collection, copy that schema's folder to `openspec/schemas/` in your project.

**2. Switch your changes.** In the `.openspec.yaml` of each change in progress, replace `preset` with `schema`:

```yaml
schema: spec-driven
```

**3. Unlink the presets.** Remove `presets` from `openspec/config.yaml`. To keep any of a preset's other settings, copy them into that file.

---

<a id="p-stores"></a>

## Stores (beta)

> Plan changes that span repositories: one store, many repos.

OpenSpec normally lives inside one repo: an `openspec/` folder next to the code it plans. A store moves that folder into a repository of its own, and several code repos can share it.

After a one-time setup on each machine, commands like `status`, `new change`, and `archive` can work in the store from any directory.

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

You share a store with git, the same way you share code: commit, push, pull, and review it yourself. Specs and changes get branches and pull requests the same way code does.

<a id="p-stores--when-you-need-one"></a>

### When you need one

Two common reasons to use a store:

- **Frontend and backend in separate repos**: one feature touches both, and the plan needs a single home instead of two halves.

  ```
        shop-plans  (store)
        └── openspec/changes/add-discounts/    one plan for the feature
                  ▲
        ┌─────────┴─────────┐
        │                   │
    storefront             api
  (frontend repo)     (backend repo)
  ```

- **One product, several client repos**: Android, iOS, and web ship from their own repos but share one expected behavior. A spec describes behavior, not implementation, so one spec serves all three.

  ```
          product-specs  (store)
          └── openspec/specs/checkout/spec.md    the expected behavior
                    ▲
      ┌─────────────┼─────────────┐
      │             │             │
  android-app    ios-app       web-app
  (code repo)   (code repo)   (code repo)
  ```

You can have more than one store, though we recommend keeping the count low.

<a id="p-stores--set-up-a-store"></a>

### Set up a store

One person creates the store, then everyone else joins it.

1. **Create the store** (one person, once per team). Run `openspec store setup` and answer the prompts:

   ```bash
   # run from anywhere; it asks what to create and where
   openspec store setup
   ```
   
   It asks three questions:
   
   - **Store name**: `team-plans`
   - **Where should this store live?**: pre-filled with `~/openspec/<name>`, press Enter to accept it or type another path
   - **Create this store?**: shows what it's about to make, answer `Yes`
   
   Then it reports what it created:
   
   ```yaml
   Store ready: team-plans
   Location: ~/openspec/team-plans
   OpenSpec root: ready
   Registry: registered
   
   Next: run normal OpenSpec commands against this store, for example:
     openspec new change <change-id> --store team-plans
   Share this store by committing and pushing it like any Git repo.
   ```

2. **Push it to your git host.** Create an empty `team-plans` repo on your host first. Setup doesn't add a git remote, so connect the store to that repo, then push:

   ```bash
   # connect the store to the empty repo on your git host
   cd ~/openspec/team-plans
   git remote add origin git@github.com:acme/team-plans.git

   # publish it
   git push -u origin main
   ```
   
3. **Join the store** (every teammate, once per machine):
   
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
   
   Registering tells your machine where this store lives. The store's name is already committed inside it, in `.openspec-store/store.yaml`. Setup registered the creator's copy, so only cloned copies need this step.
   
4. **Confirm it worked**, from any directory:
   
   ```bash
   # any OpenSpec command reaches the store by name
   openspec status --store team-plans
   ```

   ```yaml
   Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
   No active changes. Create one with: openspec new change <name> --store team-plans
   ```
   
<a id="p-stores--types-of-setups"></a>

### Types of setups

OpenSpec has three setups. The rest of this page uses these names:

- **repo-local**: OpenSpec inside your repo, no store. The default.
- **store-only**: your repo keeps no specs or changes of its own. Everything lives in the store.
- **store-optional**: your project has its own `openspec/` folder and also reaches a store when you ask.

<a id="p-stores--the-default-openspec-inside-your-repo-repo-local"></a>

#### The default: OpenSpec inside your repo (`repo-local`)

`openspec init` puts an `openspec/` folder next to your code, and that repo's specs and changes live there. No store is involved. This is the setup [Set up your project](#p-setup) teaches, and most projects never need another.

```
web-app  (code repo)
└── openspec/
    ├── specs/
    └── changes/
```

<a id="p-stores--openspec-outside-your-repo-in-a-store-store-only"></a>

#### OpenSpec outside your repo, in a store (`store-only`)

The repo keeps no specs or changes of its own. Everything it plans lives in the store, and one line in the repo's config connects the two.

Common when one team builds all the repos and plans in one place. The [examples above](#p-stores--when-you-need-one) all have this shape.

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

#### OpenSpec in your repo and in a store (`store-optional`)

The repo stays repo-local for its own work, while the store holds the shared specs and changes. Inside the repo, OpenSpec uses your project's `openspec/` folder, and reaches the store only when you pass `--store`.

Common when a repo used OpenSpec before the store existed, or when a mostly independent repo only occasionally touches shared work.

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

A repo can start repo-local and move its specs and changes into the store later. [Move a repo's specs and changes into the store](#p-stores--move-a-repos-specs-and-changes-into-the-store) shows how.

<a id="p-stores--where-artifacts-get-created-when-using-stores"></a>

### Where artifacts get created when using stores

When you use a store, OpenSpec also has to decide where the artifacts get created. It depends on your setup:

- **store-only** (your project only writes to the store): every artifact is created in the store. The `store:` line below records that.
- **store-optional** (your project has its own `openspec/` folder and also uses a store): artifacts are created in your project, unless you name the store in your request or pass `--store` for that change. Your agent then carries the flag through the rest of the workflow.

OpenSpec writes artifacts to one of two places: your project's `openspec/` folder, or the store's. It picks in this order, and the first option that applies wins:

1. **`--store <id>` on a command.** Selects the named store. OpenSpec uses the current checkout of that store, then the project's [dedicated checkout](#p-stores--using-stores-with-git-worktrees) if required, otherwise the registered checkout. If a required dedicated checkout is unavailable, the command fails.
2. **Your project's `openspec/` folder.** If your project has its own `specs/` or `changes/` folders, OpenSpec uses them.
3. **The `store:` line in your project.** How a store-only project records its store.
4. **`defaultStore` on your machine.** The fallback when none of the above applies.

If none of these applies and you have registered stores, the command fails and lists them. When one store's id matches your repo's name in its `origin` remote, the error names that store and the `store:` line that selects it. OpenSpec never picks a store by name on its own, because repos in different organizations can share a name.

When OpenSpec selects a store, it prints `Using OpenSpec root: ...` before the command output.

<a id="p-stores--the-store-line-store-only-projects"></a>

#### The `store:` line (store-only projects)

Declare the store in your project's `openspec/config.yaml`:

```yaml
# web-app/openspec/config.yaml
store: team-plans
```

Everything you or your agent run inside your project now uses the store, with no flag to type:

```bash
# inside web-app, connected
openspec status
```

```yaml
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
No active changes. Create one with: openspec new change <name> --store team-plans
```

- **Without the line**: run a plain command in a store-only project and OpenSpec stops with an error listing your registered stores.
- **Commit it**: teammates who clone your project get the store setting too. With the default shared checkout, they need the store registered on their machine ([step 3 of Set up a store](#p-stores--set-up-a-store)). For separate checkouts, see [Using stores with Git worktrees](#p-stores--using-stores-with-git-worktrees).
- **Next to real folders**: if your project also has `specs/` or `changes/` folders, OpenSpec uses those and ignores the line, with a warning.

<a id="p-stores--install-integrations-in-a-store-only-repo"></a>

#### Install integrations in a store-only repo

Run init from the code repo's root to install AI tool integration files without moving planning back into that repo:

```bash
# inside web-app, at the repository root
openspec init --scope project --tools claude
```

- **Integration files**: written in the code repo. Without `--scope project`, a new setup puts the skills on your machine instead and the repo gets none.
- **`openspec/config.yaml`**: preserved byte-for-byte, including the `store:` line.
- **`openspec/specs/` and `openspec/changes/`**: not created in the code repo.

OpenSpec refuses this command from a subdirectory of the code repo. Run it from the repository root.

OpenSpec also refuses `--language` here because the language belongs in the external store's config. Run init in the store root or edit that config directly.

<a id="p-stores--using-stores-with-git-worktrees"></a>

#### Using stores with Git worktrees

By default, Git worktrees of a store-only project use the same checkout of the store. Two agents working on `feat/auth` and `feat/billing` in `web-app` could both be editing specs and changes on `main` in `team-plans`.

**Shared store checkout (default)**

```
web-app worktrees                Store checkout

Session A (feat/auth)    ──┐
                           ├── team-plans (main)
Session B (feat/billing) ──┘
```

With dedicated checkouts, each worktree can use its own checkout of the store. Your agents can work on different branches in both repos.

**Dedicated store checkouts**

```
web-app worktrees                Store checkouts

Session A (feat/auth)    ───── team-plans (feat/auth)

Session B (feat/billing) ───── team-plans (feat/billing)
```

The store branches don't have to match the code branches. You or your agent choose which branches to use.

<a id="p-stores--enable-dedicated-checkouts"></a>

##### Enable dedicated checkouts

The `checkout` setting in your project's `openspec/config.yaml` has two possible values:

| Value | Which checkout of the store is used? |
| --- | --- |
| `shared` (default) | The checkout registered on your machine. |
| `dedicated` | The checkout set up for this worktree or clone. |

Leaving out `checkout` or using `store: team-plans` keeps the shared checkout.

To use dedicated checkouts, first [upgrade OpenSpec and refresh your agent skills](#p-installation--updating). Run `openspec update` to refresh the skills. Older CLI versions do not support the map form of `store:`.

Then set and commit the following in your code repo:

```yaml
# web-app/openspec/config.yaml
store:
  id: team-plans
  checkout: dedicated
```

Continue asking your agent to propose, apply, and archive changes as usual. The first time it uses OpenSpec in a worktree or clone, your agent sets up a store checkout. OpenSpec remembers that checkout for the project directory, so new sessions in the same directory reuse it.

If setup fails or a previously bound checkout goes missing, your agent reports the problem. OpenSpec does not fall back to the shared checkout.

<a id="p-stores--working-with-dedicated-checkouts"></a>

##### Working with dedicated checkouts

You and your agent still commit, pull, push, and merge changes in the store repo. OpenSpec does not synchronize the repos or clean up checkouts.

**Before removing a worktree:** ask your agent to check for uncommitted or unpushed changes in its store checkout and preserve them. If the store checkout is inside the worktree, removing the worktree can delete it too.

If you want to choose or change the checkout manually, see [`openspec store bind`](#p-cli--openspec-store-bind) and [`openspec store unbind`](#p-cli--openspec-store-unbind).

<a id="p-stores--defaultstore-on-your-machine"></a>

#### `defaultStore` on your machine

Set it once if every project you work in uses the same store. OpenSpec falls back to it when it finds no flag, no local `openspec/` folder, and no `store:` line:

```bash
# use team-plans whenever nothing else names a store
openspec config set defaultStore team-plans

# undo it
openspec config unset defaultStore
```

**Commands that stay local.** `init`, `update`, `templates`, `schemas`, and the `openspec schema` subcommands act on the current directory only and take no `--store`.

<a id="p-stores--move-a-repos-specs-and-changes-into-the-store"></a>

### Move a repo's specs and changes into the store

To take a repo from repo-local to store-only:

1. Move everything in the repo's `openspec/specs/` and `openspec/changes/` into the same folders in the store.
2. Delete the now-empty folders, so the repo's `openspec/` folder holds only `config.yaml`.
3. Add the `store:` line to that `config.yaml`.

`openspec status` inside the repo now starts with `Using OpenSpec root: team-plans`.

<a id="p-stores--work-in-the-store"></a>

### Work in the store

The workflows don't change, for you or for your agent. Propose, apply, and archive run the way they always do. The only difference is where the artifacts get created, and [the section above](#p-stores--where-artifacts-get-created-when-using-stores) covers that.

Create a change from inside a store-only repo and it lands in the store:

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

- **Where it went**: into the store repo, not next to your code.
- **Sharing it**: the change exists only in your checkout until you commit and push the store repo. Teammates see it when they pull. The same goes for every artifact the workflows write.
- **Paths in the docs**: wherever the docs show an `openspec/` path, in a store setup that folder is the store's.

When artifacts get created somewhere you didn't expect, `openspec doctor` checks your setup without changing anything and prints a fix for each finding:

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

`openspec context` lists the root and stores your current directory works with, when you want the same picture without the checks.

To open the store and a repo in one editor window, so your agent can read both, see [Worksets (beta)](#p-worksets).

<a id="p-stores--read-specs-from-another-store"></a>

### Read specs from another store

Your repo can keep its own `openspec/` folder and still let your agent read another store's specs. Declare that store under `references:` in the repo's `openspec/config.yaml`:

```yaml
# api-server/openspec/config.yaml
references:
  - team-plans
```

References are read-only. Your work stays in your repo, and the reference only changes what your agent is told. OpenSpec reads referenced stores from their registered checkouts, even when your project uses a dedicated checkout.

When a workflow creates an artifact, its instructions gain an index of the referenced store's specs, each with a one-line summary and the exact command to fetch it:

```xml
<referenced_stores>
<!-- Read-only upstream context. Fetch what you need; cite what you use. -->
Store team-plans (/Users/you/openspec/team-plans):
  - payments: Rules for charging and refunding customers.
  Fetch: openspec show <spec-id> --type spec --store team-plans
</referenced_stores>
```

A reference can also carry the store's clone URL, for machines that don't have that store yet:

```yaml
references:
  - team-plans
  - { id: design-system, remote: "git@github.com:acme/design-system.git" }
```

With the URL declared, `openspec doctor` turns a missing store into a pasteable fix:

```yaml
# output wrapped to fit
References
  - team-plans: ok (/Users/you/openspec/team-plans)
  - design-system: Referenced store 'design-system' is not registered on this machine.
    Fix: git clone -- git@github.com:acme/design-system.git '/Users/you/openspec/design-system' &&
         openspec store register '/Users/you/openspec/design-system' --id design-system
```

<a id="p-stores--beta-limits"></a>

### Beta limits

- **The shape may change**: command names, flags, and file formats can change between releases. Re-read this page after upgrading.
- **No sync, by design**: the OpenSpec CLI does not clone, pull, or push your store. A stale checkout shows stale specs until you pull, and references are read from whatever is on disk.
- **One registered checkout per store name**: registering a second folder under a name that's already registered fails, with a hint to run `openspec store unregister` first. Dedicated checkouts do not need to be registered.

---

<a id="p-worksets"></a>

## Worksets (beta)

> Open the store and the repos that use it in one editor window, so your agent sees both.

With a store, the context your agent needs is split across folders. The specs and changes live in the store, and the code lives in each repo. An agent started in one repo can read and grep that repo and nothing else, so it works from half the picture.

Worksets are the utility OpenSpec provides for this. A workset is a saved, named list of folders you open together. This page assumes the store is already set up and registered on your machine. [Stores (beta)](#p-stores) covers that.

<a id="p-worksets--how-it-works"></a>

### How it works

- **What it is**: a named list of folders, saved on your machine only. Nothing is written into the member folders, and nothing is committed.
- **What opening does**: OpenSpec generates a `.code-workspace` file from the list and launches your editor on it. Every member folder sits in one window.
- **What you get**: your editor's search, and any agent you run inside that window, can read every member folder. The agent can grep the store's specs and the repo's code in one session.
- **What it doesn't change**: which `openspec/` folder a command uses. That still follows [Where artifacts get created](#p-stores--where-artifacts-get-created-when-using-stores).

<a id="p-worksets--set-it-up"></a>

### Set it up

1. **Save the workset** (once per machine). List the repo and the store as members, and the tool to open them with:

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

2. **Open it** whenever you start work:

   ```bash
   # open every member in one VS Code window
   openspec workset open platform
   ```

`openspec workset list` shows what you saved, and `openspec workset remove <name>` deletes a workset without touching the member folders:

```yaml
platform  (opens in VS Code)
  web-app     /Users/you/src/web-app
  team-plans  /Users/you/openspec/team-plans
```

<a id="p-worksets--use-it-one-change-two-folders"></a>

### Use it: one change, two folders

Say the `add-login` change lives in the `team-plans` store, and the code for it lives in `web-app`. Open the `platform` workset and ask your agent to implement the change. In that one session it can:

- read `team-plans/openspec/changes/add-login/` and the specs next to it
- edit the code in `web-app/`
- run `openspec` commands from inside `web-app`

Without the workset, the agent only sees whichever folder it was started in.

<a id="p-worksets--tools-out-of-the-box"></a>

### Tools out of the box

- **VS Code** (`--tool code`) and **Cursor** (`--tool cursor`): built in. Each opens one window with every member folder.
- **Claude Code and Codex in the terminal**: temporarily disabled as workset openers while that flow is reworked. `--tool claude` or `--tool codex` stops with an error that says so and points you to VS Code or Cursor.
- **Other editors**: add them under the `openers` key in [CLI settings (config.json)](#p-configuration-config-json).

---

<a id="p-skills"></a>

## Skills

> Every OpenSpec skill: arguments, what it creates, and what it responds with.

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

Each skill is a folder. Your agent reads its `SKILL.md` first. Some skills also have a `references/` folder with extra detail. The agent opens a reference only when a task needs it, so a skill can say more without crowding your agent's context. `openspec update` keeps every file in the folder current.

The skills come in two sets:

- **Core**: installed by default, the main planning loop.
- **Optional**: installed only when you add them, via [Profiles](#p-profiles).

The `openspec` router is in neither set. It comes with every profile.

Every skill expects a project that already uses OpenSpec. Before its first step that writes anything, a skill checks for a resolved root. What happens when there is none depends on how the skill was reached:

- **Auto-selected**: your agent picked the skill on its own, without you naming OpenSpec. It drops OpenSpec and answers your request normally, the way it would with OpenSpec not installed.
- **Explicit OpenSpec request**: you named OpenSpec or invoked the skill by name. It stops before writing and asks how to proceed: run `openspec init` here, target a store with `--store <id>`, or continue without OpenSpec. It waits for your answer.

Invoking a skill by name is always the second case. A project whose `openspec/config.yaml` names a store this machine cannot resolve (not registered, or a malformed `store:` line) is not treated as uninitialized: the skill stops and shows the store error with its fix. No skill creates an `openspec/` directory on its own in either case. The entries below describe what each skill does once a root is in place.

| Skill | Job | Type |
|---|---|---|
| [openspec](#p-skills--openspec) | The router. Ask it anything, and it answers or hands the request to the right skill | Always installed |
| [openspec-explore](#p-skills--openspec-explore) | Think through an idea before it becomes a change proposal | Core |
| [openspec-propose](#p-skills--openspec-propose) | Create a change proposal with all its planning artifacts in one step | Core |
| [openspec-apply-change](#p-skills--openspec-apply-change) | Implement a change proposal's tasks | Core |
| [openspec-update-change](#p-skills--openspec-update-change) | Revise a change proposal's plan | Core |
| [openspec-sync-specs](#p-skills--openspec-sync-specs) | Merge a change proposal's spec updates into `specs/` | Core |
| [openspec-archive-change](#p-skills--openspec-archive-change) | Move a finished change proposal to the archive | Core |
| [openspec-new-change](#p-skills--openspec-new-change) | Start a change proposal as an empty scaffold | Optional |
| [openspec-continue-change](#p-skills--openspec-continue-change) | Create the next planning artifact, one at a time | Optional |
| [openspec-ff-change](#p-skills--openspec-ff-change) | Create a change proposal with every artifact implementation needs, in one pass | Optional |
| [openspec-verify-change](#p-skills--openspec-verify-change) | Check the implementation matches the plan | Optional |
| [openspec-bulk-archive-change](#p-skills--openspec-bulk-archive-change) | Archive several change proposals at once | Optional |
| [openspec-onboard](#p-skills--openspec-onboard) | Learn the workflow by doing one real change proposal end to end | Optional |

Each entry below names the skill that owns the next step. A skill reads the same whatever your profile, so it can't assume the next skill is there. Where a step belongs to another skill, it either checks when it runs ("if that skill is installed, otherwise…") or follows the recovery step the CLI prints. Which set you get is [Profiles](#p-profiles).

<a id="p-skills--openspec"></a>

### openspec

The router, one entry point for anything OpenSpec. Start here when you don't know which skill you need. Ask for anything. It checks your project's state, then answers or hands the request to the skill that does it. On its own, a model has to guess at OpenSpec's folders and commands. The router gives it that map.

| Contract | Description |
|---|---|
| **Arguments** | A question ("where does add-auth stand?"), one workflow, or several steps in order ("implement add-auth, then archive it"). |
| **Creates** | Nothing directly. It delegates work to the appropriate skill. |
| **Response** | Answers questions or runs the requested workflows in order. For status questions, it explains where things stand and offers the next step without starting it. Stops when a step needs your input or a skill you haven't installed, and explains how to continue. |

<a id="p-skills--openspec-explore"></a>

### openspec-explore

Think through an idea before it becomes a change proposal.

| Contract | Description |
|---|---|
| **Arguments** | A topic: an idea, a problem, a comparison, or the name of an existing change proposal to explore in context. With nothing given it enters explore mode. |
| **Creates** | Nothing by default. It reads and investigates only. On request it captures insights: a new change proposal under `openspec/changes/<name>/`, or updates to an existing one's proposal, design, specs, or tasks. Never code. |
| **Response** | An open conversation with no required output. When thinking crystallizes it summarizes the problem, approach, open questions, and next steps, and offers to capture them. You decide. Implementation never starts here. |

<a id="p-skills--openspec-propose"></a>

### openspec-propose

Create a change proposal and generate all its planning artifacts in one step.

| Contract | Description |
|---|---|
| **Arguments** | A kebab-case name (`add-dark-mode`) or a plain description. Asks if you give neither. |
| **Creates** | `openspec/changes/<name>/` with every artifact the schema defines, in dependency order (spec-driven: proposal, spec deltas, design, tasks). Never code. |
| **Response** | The created artifacts, ready for review, and the next step. Stops there; implementation waits for `openspec-apply-change`. |

<a id="p-skills--openspec-apply-change"></a>

### openspec-apply-change

Implement a change proposal's tasks, working through the list until done or blocked.

| Contract | Description |
|---|---|
| **Arguments** | A change proposal name (`add-auth`), optional. If the target is ambiguous it lists the active change proposals and asks you to pick. |
| **Creates** | Code: the minimal changes each task calls for, in your project files. In the change proposal it checks off each finished task (`- [ ]` to `- [x]`) in the task file that holds it, as soon as the task is done. A schema may track tasks across multiple files. |
| **Response** | Progress per task, then an overall count (N/M tasks complete). All done: suggests `openspec-archive-change`. Blocked by missing artifacts: shows them and the recovery step from the CLI's `instruction` field. Unclear tasks or errors: pauses and asks. |

<a id="p-skills--openspec-update-change"></a>

### openspec-update-change

Revise a change proposal's existing planning artifacts and keep them coherent with each
other.

| Contract | Description |
|---|---|
| **Arguments** | A change proposal name, optional, plus the revision you want. With no revision stated it runs a coherence review: artifacts checked against each other for contradictions, gaps, and duplication. |
| **Creates** | Edits artifact files that already exist. One exception: for an artifact written as a glob, such as `specs/**/*.md`, that already has at least one file, it can add a missing companion file once you confirm the path. For an artifact with no files yet, it shows how to create the next ready one with `openspec instructions`. Never code. |
| **Response** | Shows each proposed revision and writes it only after you confirm, one artifact at a time. Ends with what was revised and the next step; implementation waits for `openspec-apply-change`. |

<a id="p-skills--openspec-sync-specs"></a>

### openspec-sync-specs

Merge a change proposal's spec updates into `specs/` without archiving it.

| Contract | Description |
|---|---|
| **Arguments** | A change proposal name, optional. You can also name a subset of its delta specs, and only those sync. |
| **Creates** | Edits or creates `openspec/specs/<capability-path>/spec.md` for each delta spec, merging added, modified, removed, and renamed requirements into the main spec. Never code. |
| **Response** | A per-capability summary of requirements added, modified, removed, or renamed, after the updated specs validate. The change proposal stays active; archiving waits for `openspec-archive-change`. |

<a id="p-skills--openspec-archive-change"></a>

### openspec-archive-change

Move a finished change proposal to the archive.

| Contract | Description |
|---|---|
| **Arguments** | A change proposal name, optional. |
| **Creates** | Moves the change proposal folder to `openspec/changes/archive/YYYY-MM-DD-<name>/` (no date added if the name already starts with one). With your approval it first syncs outstanding delta specs. When `openspec-sync-specs` is installed, it runs that workflow. Otherwise, it merges the delta specs into the main specs itself. Never code. |
| **Response** | Warns and asks before archiving with incomplete artifacts or tasks, and asks whether to sync when delta specs exist. Ends with a summary: name, schema, archive location, spec sync status, and any warnings. |

<a id="p-skills--openspec-new-change"></a>

### openspec-new-change

Start a change proposal as an empty scaffold.

| Contract | Description |
|---|---|
| **Arguments** | A kebab-case name (`add-user-auth`) or a plain description, plus a schema name only for a non-default workflow. Asks what you want to build if you give neither. |
| **Creates** | `openspec/changes/<name>/` as an empty scaffold: no artifacts yet, never code. |
| **Response** | The scaffold's name and location, the workflow's artifact sequence, status (0/N complete), and the first artifact's template. Drafting artifacts waits for `openspec-continue-change`. |

<a id="p-skills--openspec-continue-change"></a>

### openspec-continue-change

Create the next planning artifact in a change proposal, one at a time.

| Contract | Description |
|---|---|
| **Arguments** | A change proposal name, optional. If still ambiguous it asks you to pick from the most recently modified. |
| **Creates** | The single next ready artifact in the schema's sequence, written into the change proposal folder. One artifact per run, never code. |
| **Response** | The created artifact, progress (N of M complete), and which artifacts that unlocked. When planning is complete it says so; implementation moves to `openspec-apply-change`. |

<a id="p-skills--openspec-ff-change"></a>

### openspec-ff-change

Create a change proposal and every planning artifact implementation needs, in one pass.

| Contract | Description |
|---|---|
| **Arguments** | A kebab-case name or a plain description. Asks if you give neither. If the named change proposal already exists it suggests continuing it instead. |
| **Creates** | `openspec/changes/<name>/` and every planning artifact implementation requires, in dependency order (spec-driven: proposal, specs, design, tasks), leaving out only artifacts marked skipped or conditional. Never code. |
| **Response** | The change proposal's name and location, each artifact created, and any conditional artifact skipped and why. Stops there; implementation waits for `openspec-apply-change`. |

<a id="p-skills--openspec-verify-change"></a>

### openspec-verify-change

Check that the implementation matches the change proposal's artifacts.

| Contract | Description |
|---|---|
| **Arguments** | A change proposal name, optional. When ambiguous it asks, listing change proposals that have a tasks artifact. |
| **Creates** | Nothing. It reads the change proposal's artifacts and the codebase. Verification is report-only. |
| **Response** | A report: a scorecard for Completeness, Correctness, and Coherence, then CRITICAL, WARNING, and SUGGESTION issues with recommendations, and a final archive-readiness assessment. It changes nothing and does not archive. |

<a id="p-skills--openspec-bulk-archive-change"></a>

### openspec-bulk-archive-change

Archive several change proposals at once.

| Contract | Description |
|---|---|
| **Arguments** | None. It lists the active change proposals and asks you to select any number, with an option for all. If none are active it says so and stops. |
| **Creates** | `openspec/changes/archive/YYYY-MM-DD-<name>/` per archived change proposal (already-dated names keep their prefix). Each one's spec deltas sync first via `openspec-sync-specs`. Never code. |
| **Response** | A status table per change proposal and one confirmation for the whole batch, then a summary of archived, skipped, and failed, plus spec sync results. When two change proposals touch the same spec it checks the codebase and syncs implemented deltas oldest first. |

<a id="p-skills--openspec-onboard"></a>

### openspec-onboard

Learn the workflow by doing one real change proposal end to end.

| Contract | Description |
|---|---|
| **Arguments** | None. It scans your codebase for small starter tasks and asks you to pick one or describe your own. |
| **Creates** | A real change proposal for the chosen task, one artifact at a time, then real code once you confirm implementation. Archives the change proposal at the end. |
| **Response** | A narrated walkthrough of the full cycle with pauses for your input: explore, create, build each artifact, implement, archive. Ends with a recap and a pointer to `openspec-propose`. Takes about 15 to 20 minutes. |

---

<a id="p-cli"></a>

## CLI

> The `openspec` terminal commands.

<!-- Installing, updating, and uninstalling the CLI itself live in installation.md. -->

<a id="p-cli--commands"></a>

### Commands

**Set up**

| Command | What it does |
|---|---|
| [`openspec init`](#p-cli--openspec-init) | Initialize OpenSpec in a project. |
| [`openspec update`](#p-cli--openspec-update) | Update OpenSpec's installed instruction files. |
| [`openspec config`](#p-cli--openspec-config) | View and change global configuration. |

**Changes and specs**

| Command | What it does |
|---|---|
| [`openspec list`](#p-cli--openspec-list) | List changes, or specs with `--specs`. |
| [`openspec show`](#p-cli--openspec-show) | Print a change or spec, as markdown or JSON. |
| [`openspec view`](#p-cli--openspec-view) | One-screen dashboard of specs and changes. |
| [`openspec validate`](#p-cli--openspec-validate) | Check changes and specs for structural issues. |
| [`openspec archive`](#p-cli--openspec-archive) | Move a completed change to the archive and update the main specs. |

**Workflows and schemas**

Your agent runs most of these during the workflow.

| Command | What it does |
|---|---|
| [`openspec new`](#p-cli--openspec-new) | Create a new change directory. |
| [`openspec status`](#p-cli--openspec-status) | Artifact completion status for one or every active change. |
| [`openspec instructions`](#p-cli--openspec-instructions) | Instructions for creating an artifact or a change, applying, or archiving. |
| [`openspec lifecycle`](#p-cli--openspec-lifecycle) | List the lifecycle actions configured for each hook. |
| [`openspec templates`](#p-cli--openspec-templates) | Resolved template paths for a schema's artifacts. |
| [`openspec schemas`](#p-cli--openspec-schemas) | List available workflow schemas. |
| [`openspec schema`](#p-cli--openspec-schema) | Inspect, fork, or create a schema (experimental). |
| [`openspec preset`](#p-cli--openspec-preset) | Link presets to a project. |

**Multi-repo (beta)**

| Command | What it does |
|---|---|
| [`openspec store`](#p-cli--openspec-store) | Create and manage stores: standalone OpenSpec repos registered on your machine. |
| [`openspec doctor`](#p-cli--openspec-doctor) | Report relationship health for the resolved OpenSpec root. |
| [`openspec context`](#p-cli--openspec-context) | Print the working context for the resolved OpenSpec root. |
| [`openspec workset`](#p-cli--openspec-workset) | Compose, keep, and open personal working views. |

**Utilities**

| Command | What it does |
|---|---|
| [`openspec version`](#p-cli--openspec-version) | Report the installed version and optionally check for an update. |
| [`openspec install`](#p-cli--openspec-install) | Install the standalone `openspec`, which runs without Node.js. |
| [`openspec feedback`](#p-cli--openspec-feedback) | Submit feedback about OpenSpec. |
| [`openspec completion`](#p-cli--openspec-completion) | Install or generate shell completions. |

**Deprecated**

| Command | What it does |
|---|---|
| [`openspec change`](#p-cli--openspec-change) | Noun form of show, list, and validate for changes. The CLI warns and points to the verb-first commands. |
| [`openspec spec`](#p-cli--openspec-spec) | Noun form of show, list, and validate for specs, with the same warning. |

Every command takes `-h, --help`. The bare `openspec` command also takes:

- `-V, --version`: print the CLI version.
- `--no-color`: disable colored output.

<a id="p-cli--openspec-init"></a>

### openspec init

Initializes OpenSpec in a project.

```bash
openspec init                        # current directory, interactive tool picker
openspec init --tools claude,cursor  # set up specific tools, no prompts
openspec init --tools none           # openspec/ structure only, no tool files
```

With no `--tools`, init prompts you to pick tools in an interactive terminal. Outside one, it sets up the tools it detects in the project. With none detected it exits 1 and lists the valid ids, unless the [global skills](#p-setup--install-the-skills-once-for-every-project) are installed: then the project uses those.

**Store-only repositories**

When `openspec/config.yaml` contains a `store:` line and the repo has no local specs or changes, run init from the repository root:

```bash
# install Claude Code integration files in the code repo
openspec init --scope project --tools claude
```

- **Integration files**: written in the code repo.
- **`openspec/config.yaml`**: preserved byte-for-byte.
- **`openspec/specs/` and `openspec/changes/`**: not created in the code repo.

Running init from a subdirectory exits 1 and tells you to run it from the repository root. `--language` also exits 1 because the language belongs in the external store's config. Run init in the store root or edit that config directly.

**Arguments**

| Argument | What it is |
|---|---|
| `path` | The project directory to initialize. Default: current directory. Created if missing. |

**Options**

| Flag | Effect |
|---|---|
| `--tools <tools>` | Comma-separated [tool ids](#p-supported-tools), `all`, or `none`. Skips prompts. Without `--force`, init exits 1 if it would discard global skill edits. |
| `--language <language>` | Add a language instruction to a new project config. Rejected when the repo's `store:` line points to an external store. |
| `--force` | Clean up legacy files and discard affected global skill edits without asking. |
| `--profile <profile>` | Override the global config profile for this run: `core` (the standard workflow set) or `custom` (the workflows saved in global config). |
| `--no-animation` | Show a static welcome screen instead of the animated one. |
| `--copilot-cloud`, `--no-copilot-cloud` | Write, or don't write, the files GitHub's hosted Copilot agent needs. They need the skills in the project. See [GitHub Copilot](#p-supported-tools--github-copilot). |
| `--scope <scope>` | Install skills for this machine (`global`) or commit them with the repo (`project`). |

Existing projects with their own skills keep them unless you specify `--scope global`.

When switching to global skills, OpenSpec installs them before removing the copies in your project.

For new projects, OpenSpec chooses where to install skills in this order.

1. `--scope`
2. `OPENSPEC_SKILLS_SCOPE`
3. The machine's `skillsScope` setting

By default, skills are installed globally unless your tool requires project skills or you enable hosted Copilot.

**Output**

With the skills in the project (`--scope project`), OpenSpec writes them once, to `.agents/skills/`. Tools that need them get links in their own folder. Windows uses copies.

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

With the skills on this machine, the summary line reads `7 skills in ~/.agents/skills/ for every project on this machine` and the project holds only `openspec/`.

`--tools none` creates only the `openspec/` folder and sets up no tool. On an already-initialized project, init rewrites the installed files in place and the summary reads `Refreshed: Claude Code` with `Config: openspec/config.yaml (exists)`.

**Exit codes**

- `0`: setup completed.
- `1`: invalid `--tools`, `--profile` or `--scope` value (or `OPENSPEC_SKILLS_SCOPE`), a non-interactive run with no tools detected and no `--tools`, a global install that failed or that none of the selected tools can use, or an invalid store-only invocation.

<a id="p-cli--openspec-update"></a>

### openspec update

Updates OpenSpec's installed instruction files.

```bash
openspec update             # refresh tools whose files are older than the CLI
openspec update --force     # rewrite files even when they're current
openspec update --dry-run   # list what an update would change, and change nothing
```

**Which skills get updated**

Update installs the skills that match your current CLI version.

| Where your skills are installed | Where to run `openspec update` |
|---|---|
| In your project | In that project |
| Globally | Outside a project or in a project that uses global skills |

Updating project skills leaves global skills unchanged unless you choose to switch.

**Switching to global skills**

Use this command to [move an existing project to global skills](#p-upgrade-2-1--switch-to-global), even after saving a project preference.

```bash
openspec init --scope global
```

If your project has its own skills and you haven't saved a preference, `openspec update` also offers this choice in a terminal. Press Enter to keep skills in the project. Automated updates keep skills where they are.

**Edited global skills**

OpenSpec asks before replacing or deleting global skill files you've edited or files it can't verify.

Declining keeps both your global and project skills unchanged. Use `--force` to discard those edits without asking, including in scripts.

**Arguments**

| Argument | What it is |
|---|---|
| `path` | The project directory to update. Default: current directory. |

**Options**

| Flag | Effect |
|---|---|
| `--force` | Rewrite skills even when they're up to date. Discards affected global edits without switching scope. |
| `--dry-run` | Show what would change without writing files or asking questions. Skips the CLI upgrade check. |
| `--json` | Print the dry-run result as JSON. Requires `--dry-run`. |

Set `OPENSPEC_NO_UPDATE_CHECK=1` to skip the CLI upgrade offer.

**Previewing an update**

See which files OpenSpec would add, update or delete.

```bash
openspec update --dry-run
```

```
2 file(s) would change:
  update  .agents/skills/openspec-propose/SKILL.md  (openspec)
  add     ~/.config/openspec/config.json  (openspec)
```

The preview also shows global skills that could change if you choose to switch. Use `--dry-run --force` to preview a forced update.

**JSON output**

`--dry-run --json` prints the plan as one JSON document.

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

| Field | What it holds |
|---|---|
| `changes[].path` | Project-relative path. Files outside the project, such as the global config, use `~/...` or an absolute path outside home. |
| `changes[].action` | `add`, `update`, or `delete`. A file whose new bytes match the old ones is not listed. |
| `changes[].tool` | The configured tool the file belongs to, such as `claude`. Files that belong to no one tool are `openspec`: the shared skills in `.agents/skills/`, the global config, and legacy-artifact cleanup. |
| `globalSkills` | Present only when global skills could change. See the example below. |
| `notes[]` | `{ code, message }` for prompts and warnings. Empty for an ordinary refresh. |
| `failures[]` | `{ tool, error }` for each problem OpenSpec can detect before writing. Other tools are still planned. |
| `asks` | Whether an interactive update would prompt the user. Always `false` with `--force`. Excludes the CLI upgrade prompt. |

Check the exit code and `failures` even when `asks` is `false`.

**Global skill changes**

This part of the plan shows an update that could replace an edited global skill.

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

| Field in `globalSkills` | What it holds |
|---|---|
| `write` | Whether the global changes happen automatically or require a choice. |
| `changes[]` | Each affected file's `path`, `action` and `edit` status. |
| `toolSelectionPending` | `true` when you haven't selected your tools yet. Only shared skill files are shown. |

| `write` | Meaning |
|---|---|
| `definite` | OpenSpec plans to make these changes automatically. |
| `possible` | The changes depend on your answer to a prompt. |

| `edit` | Meaning |
|---|---|
| `clean` | No edits detected, or the file is new. |
| `edited` | The file differs from the known installed version. |
| `unknown` | OpenSpec cannot verify whether the file has been edited. |

With `--force`, both `edited` and `unknown` files can appear in a `definite` update.

**Errors**

A failure before planning still prints one JSON document with the empty plan and a `status` array containing `severity`, `code` (`update_error`), and `message`. The exit code is 1.

**Output**

When every tool's files match the CLI version:

```
✓ All 1 tool(s) up to date (v1.7.0)
  Tools: claude

Use --force to refresh files anyway.
```

When a tool's files came from an older CLI (or with `--force`, which prints `Force updating 1 tool(s): claude` instead):

```
Updating 1 tool(s): claude (1.6.0 → 1.7.0)

✔ Updated Claude Code

✓ Updated: Claude Code (v1.7.0)
Tools: Claude Code
```

An update that touches an IDE-based tool, such as Cursor or Kiro, ends with `Restart your IDE to refresh skills.`

Without an `openspec/` directory or a global install, update fails.

```
✖ Error: No OpenSpec directory found. Run 'openspec init' first.
```

**Exit codes**

| Exit code | Meaning |
|---|---|
| `0` | Update completed, nothing needed updating, or a dry-run plan was produced. |
| `1` | Update failed or a dry-run plan could not be produced. |

If you decline a required replacement or OpenSpec can't prompt for approval, the update exits `1`.

A dry run can exit `0` and still report problems in `failures`.

<a id="p-cli--openspec-config"></a>

### openspec config

Views and changes global configuration.

```bash
openspec config list                  # see current settings
openspec config set profile core      # change one value
openspec config profile               # interactive workflow picker
```

| Subcommand | What it does |
|---|---|
| `path` | Print the config file location. |
| `list` | Show all current settings. |
| `get <key>` | Print one value, raw and scriptable. |
| `set <key> <value>` | Set a value, coercing its type. |
| `unset <key>` | Remove a key so its default applies. |
| `reset` | Reset all configuration to defaults. |
| `edit` | Open the config file in `$EDITOR`. |
| `profile [name]` | Configure which workflows are installed. |

Config is global to your machine, stored as JSON where `config path` points: `$XDG_CONFIG_HOME/openspec/config.json` if set, else `~/.config/openspec/config.json` (macOS, Linux) or `%APPDATA%\openspec\config.json` (Windows). Every subcommand accepts `--scope <scope>`, but only `global` works today. Any other scope exits 1 with `Error: Project-local config is not yet implemented`.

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

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print the config object as JSON. |

**Output**

Each setting, then a profile summary. It marks the profile as explicit or default and flags `delivery` as retired:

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

**Arguments**

| Argument | What it is |
|---|---|
| `key` | The key to read. Dots reach nested values (`featureFlags.workspaces`). |

**Output**

The bare value, ready for scripts. Objects print as compact JSON:

```
core
```

**Exit codes**

- `0`: value printed.
- `1`: key has no value, and nothing is printed.

<a id="p-cli--openspec-config-set"></a>

#### openspec config set

```bash
openspec config set profile core
openspec config set featureFlags.workspaces true
```

**Arguments**

| Argument | What it is |
|---|---|
| `key` | The key to write, dotted for nested values. |
| `value` | The new value. `true`/`false` become booleans, numeric strings become numbers. |

**Options**

| Flag | Effect |
|---|---|
| `--string` | Store the value as a string, skipping type coercion. |
| `--allow-unknown` | Permit keys the schema doesn't know. |

**Output**

```
Set featureFlags.workspaces = true
```

`delivery` is still accepted, so older scripts keep working, but it no longer changes anything ([Upgrade to 2.0](#p-upgrade-to-2)):

```
Set delivery = "skills"
Note: delivery no longer changes anything; OpenSpec 2.0 installs skills only.
```

Unknown keys and invalid values fail with exit 1 before anything is saved:

```
Error: Invalid configuration key "bogus.key". Unknown top-level key "bogus".
Use "openspec config list" to see available keys.
Pass --allow-unknown to bypass this check.
```

```
Error: Invalid configuration - profile: Invalid option: expected one of "core"|"custom"
```

If the config file exists but does not hold a JSON object, whether because it is not valid JSON at all or because its root is something else such as `null` or an array, `config set`, `config unset` and `config profile` exit 1 and leave the file unchanged. Fix it with `openspec config edit`, or replace it with `openspec config reset --all`:

```
Error: /home/you/.config/openspec/config.json could not be parsed, so it was left unchanged.
Fix it with "openspec config edit", or reset it with "openspec config reset --all".
```

Until it is fixed, telemetry and the background update check in `openspec update` stay off. An explicit `openspec version --check` still runs.

<a id="p-cli--openspec-config-unset"></a>

#### openspec config unset

```bash
openspec config unset profile
```

Removes the key so the default applies again. Keys with built-in defaults always count as set, so this reports success even if you never set them:

```
Unset profile (reverted to default)
```

A key with no value at all prints `Key "featureFlags.nothere" was not set`. Both cases exit 0. A config file that cannot be parsed exits 1 instead, as for `config set`.

<a id="p-cli--openspec-config-reset"></a>

#### openspec config reset

```bash
openspec config reset --all      # asks for confirmation
openspec config reset --all -y   # no prompt
```

**Options**

| Flag | Effect |
|---|---|
| `--all` | Required. Reset everything. |
| `-y, --yes` | Skip the confirmation prompt. |

**Output**

```
Configuration reset to defaults
```

Without `--all` it exits 1 and prints the usage line.

**Exit codes**

- `0`: reset done, or you answered no at the prompt.
- `1`: `--all` missing.
- `130`: prompt cancelled with Ctrl-C.

<a id="p-cli--openspec-config-edit"></a>

#### openspec config edit

```bash
openspec config edit
```

Opens the config file in `$EDITOR` (falling back to `$VISUAL`), creating it with defaults first if missing. When the editor closes, the file is validated. Invalid JSON or an invalid config exits 1.

The editor value may carry arguments and quoted paths, for example `code --wait` or `"/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" -w`. It is split into words without a shell, so `$VAR`, `~` and `;` are passed through literally. An editor that cannot start, or exits non-zero, prints a one-line error and exits 1.

With no editor configured it exits 1:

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

**Arguments**

| Argument | What it is |
|---|---|
| `name` | Optional profile name. Only `core` exists. It selects the core workflows. |

With no name, an interactive picker shows your current workflows, lets you change them (a checkbox list), prints the diff, and inside an OpenSpec project offers to run `openspec update` for you. Outside a terminal it exits 1:

```
Interactive mode required. Use `openspec config profile core` or set config via environment/flags.
```

**Output**

Changed config doesn't reach projects until they update:

```
Config updated. Run `openspec update` in your projects to apply.
```

**Exit codes**

- `0`: profile saved, or you kept current settings.
- `1`: unknown profile, no terminal, or the offered `openspec update` failed.
- `130`: picker cancelled with Ctrl-C.

<a id="p-cli--openspec-list"></a>

### openspec list

Lists changes, or specs with `--specs`.

```bash
openspec list                    # active changes, most recently modified first
openspec list --archived         # archived changes
openspec list --all              # active and archived changes
openspec list --specs            # specs with requirement counts
openspec list --json             # machine-readable, includes the resolved root
```

Rows come from `openspec/changes/` and `openspec/specs/` under the resolved root. The default change listing skips `openspec/changes/archive/`.

**Options**

| Flag | Effect |
|---|---|
| `--specs` | List specs instead of changes. |
| `--changes` | List changes. This is the default. |
| `--archived` | List only archived changes. Can't be combined with `--specs`. |
| `--all` | List active and archived changes. Can't be combined with `--specs`. Takes precedence over `--archived`. |
| `--sort <order>` | `recent` (last modified first) or `name`. Default: `recent`. Specs always sort by name. |
| `--json` | Print JSON instead of the table. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

One row per change: name, task status, last modified. The status column reads `No tasks`, `2/5 tasks`, or `✓ Complete`.

```
Changes:
  add-rate-limit     No tasks      just now
```

`--all` groups active and archived changes under separate headings. Each group uses the selected sort order:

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

`--json` adds task counts and a `status` of `no-tasks`, `in-progress`, or `complete`:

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

With `--archived` or `--all`, every change object includes an `archived` boolean. The combined array uses the selected sort order. An archived change can still have an `in-progress` status when its tracked task file has unchecked tasks. Without either flag, the JSON shape stays unchanged.

An empty listing prints `No active changes found.`, `No archived changes found.`, `No changes found.`, or `No specs found.` and still exits 0.

A change is a directory directly under `openspec/changes/`. Unlike specs, changes cannot be nested in a namespace folder. A folder like `changes/mobile/` that only wraps a change (`changes/mobile/refresh-token/`) is listed with the status `not a change`, followed by a warning that names the nested directories. `--json` marks that entry with a `nested` array and adds a top-level `warnings` array. `show`, `status`, `validate` and `archive` refuse the folder with the same message. To fix it, move the change up and fold the namespace into its name:

```bash
mv openspec/changes/mobile/refresh-token openspec/changes/mobile-refresh-token
rmdir openspec/changes/mobile
```

**Exit codes**

- `0`: listing printed, even when empty.
- `1`: no OpenSpec root found (outside a project, no `--store`).

<a id="p-cli--openspec-show"></a>

### openspec show

Prints a change or spec, as markdown or JSON.

```bash
openspec show add-rate-limit              # change: prints proposal.md
openspec show add-rate-limit --diff       # change: append requirement diffs
openspec show api                         # spec: prints spec.md
openspec show api --json --no-scenarios   # spec JSON without scenario text
```

With no name, show asks change or spec, then lists items to pick from. Outside an interactive terminal it exits 1 and prints the direct forms instead.

**Arguments**

| Argument | What it is |
|---|---|
| `item-name` | The change or spec to show, by folder name (`add-rate-limit`, `api`). |

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print structured JSON instead of raw markdown. |
| `--type <change\|spec>` | Pick the type when a change and a spec share a name. |
| `--no-interactive` | Never prompt: a missing name becomes an error. |
| `--deltas-only` | JSON, change: restrict output to deltas. Change JSON is already delta-only, so output matches plain `--json`. |
| `--requirements-only` | Deprecated alias for `--deltas-only`. Warns on stderr. |
| `--diff` | Change: append per-requirement delta diffs. Ignored with a warning for specs. |
| `--requirements` | JSON, spec: keep requirement text, empty the `scenarios` arrays. |
| `--no-scenarios` | JSON, spec: same output as `--requirements`. |
| `-r, --requirement <id>` | JSON, spec: output one requirement by 1-based position. Can't combine with `--requirements`. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

Flags that don't apply to the resolved type are ignored with a warning on stderr.

**Output**

Text mode is a raw passthrough: a change prints its `proposal.md`, a spec prints its `spec.md`.

```
# Add rate limiting

## Why
Unauthenticated clients can exhaust the API.

## What Changes
- Add per-client rate limiting to the public API.
```

For a change, `--diff` prints the proposal first, then a `Specifications Changed (diffs)` section. ADDED requirements include their full text. REMOVED requirements retain the authored Reason and Migration. RENAMED requirements show FROM and TO. MODIFIED requirements show a unified diff against the matching main requirement.

If a MODIFIED header matches only after folding case or whitespace, the output includes both the diff and a warning that archive matching is exact. If the main spec or requirement is missing, the output warns and prints the full delta block. A MODIFIED block with no textual difference prints `(no textual changes)`.

A change with `--json` is delta-shaped:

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

Each requirement carries its `name`, the header text after `Requirement:`. This is the name archive matches MODIFIED, REMOVED and RENAMED entries against. Each scenario carries its `name`, the header text after `Scenario:`. A closing `#` run on either header is not part of the name.

`--json --diff` keeps this top-level shape. A MODIFIED delta gains a `diff` string, a `warning` string, or both. Other operations are unchanged. An empty `diff` string means the main and delta blocks are textually identical.

A spec with `--json` lists its requirements with scenarios. Requirements and scenarios carry the same `name` fields as change JSON:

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

An unknown name suggests near matches: `Unknown item 'does-not-exist'. Did you mean: add-rate-limit, api?`. A name that matches both a change and a spec errors and asks for `--type`.

**Exit codes**

- `0`: item printed.
- `1`: unknown or ambiguous name, no name outside a terminal, an out-of-range `-r` index, `--requirements` combined with `-r`, or a delta or main spec cannot be read for `--diff`.

<a id="p-cli--openspec-view"></a>

### openspec view

Prints a one-screen dashboard of specs and changes.

```bash
openspec view   # project summary in one screen
```

view prints the dashboard once and exits. It reads no keystrokes. Changes group by task progress: Draft (no tasks yet), Active (tasks underway, with a progress bar and percent), Completed (every task checked). Specs list with requirement counts, largest first.

**Options**

| Flag | Effect |
|---|---|
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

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

A `Task Progress` summary line appears when any change has tasks underway.

Each active change also shows its schema and artifact states below its task progress bar:

```text
    └─ [spec-driven] proposal✓ specs→ design→ tasks✓
```

| Marker | Artifact state |
|---|---|
| `✓` | Its output exists. An existing tasks artifact is done even when its checklist is unfinished. |
| `→` | It is ready to create. |
| No marker | It is blocked by a missing dependency. |
| `(skipped)` | The change skips it. |

If a workflow cannot be loaded, view prints a warning and keeps that change's task progress visible. Run `openspec status --change <name>` to inspect the workflow separately. After `openspec view --store <id>`, pass the same `--store <id>` to status.

**Exit codes**

- `0`: dashboard printed.
- `1`: no OpenSpec root found (outside a project, no `--store`).

<a id="p-cli--openspec-validate"></a>

### openspec validate

Checks changes and specs for structural issues.

```bash
openspec validate add-rate-limit   # one change or spec, by name
openspec validate --all            # every change and spec
```

With no name and no bulk flag, validate prompts you to pick items. Outside an interactive terminal it exits 1 and prints the bulk flags instead.

**Arguments**

| Argument | What it is |
|---|---|
| `item-name` | The change or spec to validate, by folder name (`add-rate-limit`, `api`). |

**Options**

| Flag | Effect |
|---|---|
| `--all` | Validate every change and spec, plus the `lifecycle:` block in `openspec/config.yaml` when one exists. |
| `--changes` | Validate every change. |
| `--specs` | Validate every spec. |
| `--archived` | Check task completion in archived changes, without validating their applied spec deltas. |
| `--strict` | Treat warnings as failures. |
| `--type <change\|spec>` | Pick the type when a change and a spec share a name. |
| `--json` | Print a structured report instead of text. |
| `--report <mode>` | Bulk output: `full` (default) or `findings`. Requires an explicit bulk scope. |
| `--concurrency <n>` | Max parallel validations in bulk runs. Default: `OPENSPEC_CONCURRENCY`, else 6. |
| `--no-interactive` | Never prompt: a missing or ambiguous name becomes an error. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

Bulk runs print one status line per item, followed by any findings, and end with totals:

```
✓ change/add-rate-limit
✓ spec/api
Totals: 2 passed, 0 failed (2 items)
```

With `--all` and a `lifecycle:` block in config.yaml, the run adds a `config/lifecycle` item. In `--json` it has `"id": "lifecycle"` and `"type": "config"`, and `summary.byType` gains a `config` entry. A failing block lists each problem and points at the command that explains it:

```
✓ change/add-rate-limit
✗ config/lifecycle
  ✗ [ERROR] lifecycle: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Totals: 1 passed, 1 failed (2 items)
Details: openspec lifecycle actions
```

`--changes`, `--specs`, and single-item runs never check `lifecycle:`.

**Task checkbox findings**

Progress counts checkboxes and nothing else, so a task file written as plain bullets reads as zero tasks: `openspec list` and `openspec status` report no work, and `openspec archive` has nothing to flag as incomplete. Validate reports a `WARNING` on each tracked task file that lists work without a checkbox:

```text
⚠ [WARNING] tasks.md: This change counts as 0 tasks: no line in its tracked task files is a checkbox, so "openspec list" and "openspec status" report no work and "openspec archive" has nothing to flag as incomplete. Write each task as "- [ ] 1.1 Description".
```

The warning fires only when the change's whole tracked set holds no checkbox at all. One file of prose beside a real checklist is not reported, and a change mid-authoring keeps its progress the moment a single checkbox exists. `--strict` turns the warning into a failure. The line number is in the `--json` report.

Fenced blocks, HTML comments, YAML front matter and indented code are not scanned, so a pasted terminal sample is never mistaken for a task list.

**Archive merge findings**

For changes, validate runs archive's merge builder against the current main specs without writing files. It reports merge conflicts, such as a missing `MODIFIED` target or a conflicting `ADDED` requirement, as `INFO`:

```text
ℹ [INFO] api/spec.md: Archive would refuse this delta: api MODIFIED failed for header "### Requirement: Rate limiting" - not found
```

These findings appear even when validation passes, in both text and JSON output. `INFO` never changes the exit code, including under `--strict`: a missing target may belong to a sibling change that has not archived yet. Deltas already synced into the main specs follow archive's existing merge rules.

This check does not run archive's later merged-spec validation or retirement checks. A clean report does not guarantee that archive will succeed.

If the merge preflight cannot start, an `INFO` finding explains why. Existing validation findings and the exit code stay unchanged.

A failing item lists each issue and the fix:

```
Change 'add-rate-limit' has issues
✗ [ERROR] api/spec.md: ADDED "Rate limiting" must include at least one scenario
Next steps:
  - Ensure change has deltas in specs/: use headers ## ADDED/MODIFIED/REMOVED/RENAMED Requirements
  - Each requirement MUST include at least one #### Scenario: block
  - Debug parsed deltas: openspec show add-rate-limit --json --deltas-only
```

`--json` prints one report for the run:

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

`issues` entries carry a `level` of `ERROR`, `WARNING`, or `INFO`.

**Exit codes**

- `0`: every validated item passed, including an empty bulk scope.
- `1`: an item failed, the report request is invalid, `openspec/config.yaml` cannot be read or is not valid YAML, or the run failed (for example an unknown name or no OpenSpec root). A config that cannot be read or parsed stops the run before any item is checked; with `--json` it is reported as a single `status` entry with the code `unreadable_config` or `unparseable_config`.

<a id="p-cli----report-fullfindings"></a>

#### --report full|findings

Selects the output for an explicit bulk validation scope:

- **`full`**: every item. This is the default. Explicit `--report full` keeps the existing output shape without adding report metadata.
- **`findings`**: only items with issues, including passing items with warnings or information. Every item is still validated. Totals, strict-mode behavior, and exit codes are unchanged.

```bash
openspec validate --all --report findings
openspec validate --archived --report findings --json
```

**Scopes**

| Flags | Findings `report.scope` |
|---|---|
| `--all` | `all` |
| `--changes` | `changes` |
| `--specs` | `specs` |
| `--changes --specs`, or `--all` with either flag | `all` |
| `--archived` | `archived` |

Both explicit report modes reject a positional item name, a missing bulk scope, or archive and active scopes combined.

<a id="p-cli--findings-text-output"></a>

##### Findings text output

**Human output**: stdout prints `Scope: <scope> (<count> items)`, then totals. With no issue-bearing items:

```text
Scope: all (2 items)
No item findings.
Totals: 2 passed, 0 failed (2 items)
```

Issue-bearing item labels, severity labels, paths, and messages print to stderr. Active-scope failures keep the `Details:` rerun hint after totals. The existing root banner and progress output may precede the report.

<a id="p-cli--findings-json-output"></a>

##### Findings JSON output

`--report findings --json` prints one document. This example has two clean items:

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

- **`report.kind` and `report.version`**: identify the `validation-findings` shape, version `1.0`. There is no top-level `version` or `items`.
- **`report.returnedItems` and `report.totalItems`**: count the returned records and all validated items, respectively.
- **`itemFindings`**: complete item records whose `issues` array is nonempty. Includes `ERROR`, `WARNING`, and `INFO` issues. Each record retains `id`, `type`, `valid`, `issues`, and `durationMs`. Archived items use `type: "change"`.
- **`summary`**: full-run totals and per-type counts, not counts of the returned subset. An empty scope has zero totals and exits 0.
- **`root`**: the same selected-root metadata as the full report.

**Record preservation**: returned items keep their full-report order and any additive fields on items or issues. Filtering does not rewrite messages or locations, including optional `line` and `column` fields.

**Command failures**: root-selection or item-discovery failures retain the existing `status` diagnostic and exit 1. They do not return a completed findings report or a successful empty report.

<a id="p-cli--invalid-report-requests"></a>

##### Invalid report requests

Both explicit report modes reject these requests before root selection or item discovery:

- An unsupported report value, including an empty string.
- A positional item name, even with a bulk flag.
- No explicit bulk scope.
- `--archived` combined with `--all`, `--changes`, or `--specs`.

In JSON mode, a rejected request exits 1 with only a single-element `status` array. It has no `root` or report payload:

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

Human mode prints the error to stderr. A bare `--report` with no value is a Commander syntax error on stderr, including with `--json`; it does not use this diagnostic envelope.

<a id="p-cli--filter-a-full-report-externally"></a>

##### Filter a full report externally

For a custom JSON view, filter the full report with `jq` or PowerShell. These script examples preserve the validation exit code and leave command-error documents intact.

In Bash with `jq`:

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

In PowerShell:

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

These custom views keep the full report's keys but omit clean items. They are neither complete full-v1 reports nor the versioned `--report findings` shape.

<a id="p-cli--openspec-archive"></a>

### openspec archive

Moves a completed change to the archive and updates the main specs.

When working with an AI agent, use the [archive skill](#p-skills--openspec-archive-change). The CLI applies fixed merge rules and can reject spec changes that the skill can reconcile in context.

**Maintenance mode:** We'll fix bugs in the deterministic merge implementation but don't plan to add new merge features. Existing CLI workflows remain supported. We intend to replace the merge implementation and will provide a migration path for scripts and CI before making breaking changes. See [#2033](https://github.com/Fission-AI/OpenSpec/issues/2033).

```bash
openspec archive add-rate-limit -y                # archive one change, merge its deltas
openspec archive add-rate-limit -y --skip-specs   # archive without touching the specs
```

With no name, archive prompts you to pick a change. Outside an interactive terminal it exits 1 and prints the rerun command instead.

**Arguments**

| Argument | What it is |
|---|---|
| `change-name` | The change to archive, by folder name (`add-rate-limit`). |

**Options**

| Flag | Effect |
|---|---|
| `-y, --yes` | Answer yes to every confirmation: spec updates, incomplete tasks, skipped validation. |
| `--skip-specs` | Archive without touching the main specs (infrastructure, tooling, or doc-only changes). |
| `--no-validate` | Skip validation. Archive asks you to confirm first, and `-y` answers it. |
| `--json` | Print a structured result instead of text. Needs `--yes` to confirm spec updates. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

A successful run reports task status, previews the spec updates, applies them, and names the archive folder:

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

The change folder moves whole to `openspec/changes/archive/2026-08-11-add-rate-limit/`, today's date prefixed to its name. Each delta merges into its main spec: the ADDED requirement above was appended to `openspec/specs/api/spec.md`. Without `-y`, archive shows the preview and asks before updating. Declining still archives the change and leaves the specs alone.

With `--json --yes`:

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

Archive validates the change first and refuses one that fails:

```
Validation errors in change delta specs:
  ✗ ADDED "Rate limiting" must include at least one scenario

Validation failed. Please fix the errors before archiving.
To skip validation (not recommended), use --no-validate flag.
```

Incomplete tasks warn but don't block. Interactively archive asks whether to continue, and `-y` continues on its own:

```
Task status: 1/2 tasks
Warning: 1 incomplete task(s) found. Continuing due to --yes flag.
```

**Exit codes**

- `0`: the change was archived, with or without spec updates.
- `1`: validation failed, the change name is unknown, or a confirmation was needed and no answer could be read.

<a id="p-cli--openspec-new"></a>

### openspec new

Creates a new change directory.

```bash
openspec new change add-caching                                # metadata only
openspec new change add-search --goal "Users can search docs"  # record a goal
```

`new` has one subcommand, `new change <name>`. It creates `openspec/changes/<name>/` containing a single [`.openspec.yaml` metadata file](#p-configuration-change-metadata):

```yaml
schema: spec-driven
created: 2026-08-11
```

In a project that links [presets](#p-presets), the file has `preset` in place of `schema`.

Artifacts (proposal, specs, design, tasks) aren't scaffolded here. You write them later, and `openspec status` tells you which one is next.

**Arguments**

| Argument | What it is |
|---|---|
| `name` | Folder name for the change (`add-caching`). |

**Options**

| Flag | Effect |
|---|---|
| `--description <text>` | Also create a `README.md` in the change directory with this text. |
| `--goal <text>` | Store a `goal:` line in `.openspec.yaml`. |
| `--preset <name>` | [Preset](#p-presets) for the change. Default: the first one linked in `openspec/config.yaml`. |
| `--schema <name>` | Workflow schema for the change, with no preset. Default: `spec-driven`, the only schema that ships. Can't be combined with `--preset`. |
| `--json` | Print the created change as JSON instead of text. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching
```

If the change uses a preset, a `Preset:` line follows `Schema:`, and the JSON below has a `preset` field in `change`.

When no `openspec/` directory was found, `new change` creates one where you are and says so:

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching

Note: no OpenSpec root was found here, so one was created at openspec/.
Run `openspec init` to finish setting this project up, or delete that directory if you meant a different project.
```

The notice goes to stdout with the rest of the human output, and never appears with `--json`.

With `--json`, in a project that already has `openspec/`:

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

When no `openspec/` directory was found and `new change` created one, the JSON has the same shape. `root.path` is the directory you ran it from, and `root.source` reads `implicit`:

```json
"root": {
  "path": "/Users/you/projects/my-app",
  "source": "implicit"
}
```

**Exit codes**

- `0`: change created.
- `1`: the change already exists, the schema is unknown, the preset isn't linked, or `--preset` and `--schema` were combined.

<a id="p-cli--openspec-status"></a>

### openspec status

Reports artifact completion status for one change or every active change.

```bash
openspec status --change add-rate-limit          # checklist view
openspec status --change add-rate-limit --json   # structured report
openspec status --all                            # every active change
openspec status --all --json                     # one batch report
```

When active changes exist, use exactly one of `--change` or `--all`. Without either, status exits 1 and lists the available changes, even when only one exists:

```text
✖ Error: Missing required option --change (or --all for every active change). Available changes:
  add-rate-limit
```

When the project has no active changes, status prints `No active changes. Create one with: openspec new change <name>` and exits 0 even without either flag. With `--all --json`, the same empty state is `{ "changes": [], "message": "No active changes.", "root": ... }`.

**Options**

| Flag | Effect |
|---|---|
| `--change <id>` | The change to report on, by folder name. |
| `--all` | Report every active change, sorted by name. Can't be combined with `--change`. |
| `--schema <name>` | Override the change's schema. An unknown name is an error. |
| `--json` | Print a structured report instead of text. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

A checklist of the schema's artifacts: `[x]` done, `[ ]` ready to write, `[-]` blocked until the artifacts it depends on exist.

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

If the change uses a [preset](#p-presets), a `Preset:` line follows `Schema:`, and the JSON has a `preset` field.

The `Next:` line names the one command that moves the change forward, so `openspec status` is enough to pick a change back up in a fresh session. It names the next ready artifact while planning is unfinished, and `openspec instructions apply` once every planning artifact exists:

```
[x] proposal
[x] specs
[x] design
[x] tasks

All planning artifacts complete!
Next: openspec instructions apply --change "add-rate-limit" --json
```

It carries `--store <id>` whenever the resolved root is a store, and names the same command as the JSON `nextSteps` sentence.

`--json` adds per-artifact dependencies, resolved file paths, and a suggested next step. Trimmed:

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

With `--all --json`, `changes` contains the same status object for each change, without a per-change `root`. The selected root appears once on the envelope. This example trims the per-change status fields shown above:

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

If one change can't load, the batch continues. Its entry contains `changeName` and a `status` diagnostic while the other entries remain available. The command exits 1, including in JSON mode, so CI doesn't accept an incomplete report as successful. JSON output remains one parseable document.

**Exit codes**

- `0`: every requested status printed; an empty `--all` report also exits 0.
- `1`: a requested change failed to load, `--change` or `--all` is missing, the two flags were combined, the change doesn't exist, or the schema override is unknown.

<a id="p-cli--openspec-instructions"></a>

### openspec instructions

Prints instructions for creating an artifact or a change, applying, or archiving. Your agent runs this during the workflow to fetch the instruction text for its next step.

```bash
openspec instructions create                             # inputs for creating a new change
openspec instructions proposal --change add-rate-limit   # how to write one artifact
openspec instructions apply --change add-rate-limit      # how to implement the change
openspec instructions archive --change add-rate-limit    # inputs for archiving
```

**Arguments**

| Argument | What it is |
|---|---|
| `artifact` | An artifact id from the schema (`proposal`, `specs`, `design`, `tasks` in `spec-driven`), or the reserved words `create`, `apply`, and `archive`. With `--change`, `create` reads a schema artifact named `create` instead. |

**Options**

| Flag | Effect |
|---|---|
| `--change <id>` | The change to generate instructions for. Required, except for `create`. |
| `--schema <name>` | Override the change's schema. With `create`, use no preset. |
| `--preset <name>` | Only for `create`: the [preset](#p-presets) the change will use. Default: the first one linked in `openspec/config.yaml`. Can't be combined with `--schema`. |
| `--json` | Print a structured object instead of text. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

The artifact form prints one instruction block: the task, the file to write, how to write it, the artifact's template, and what completing it unlocks.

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

`apply` prints context files, task progress, and the working instruction:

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

If the change uses a [preset](#p-presets), each form includes the preset's settings. It also prints a `Preset:` line, and its JSON has a `preset` field.

When required artifacts are missing, `apply` reports `### ⚠️ Blocked` and names them instead. `archive` prints the change name plus any project context and operation guidance from config. With none configured it says so and nothing more.

With `--json`, each form returns one object. The artifact form starts:

```json
{
  "changeName": "add-rate-limit",
  "artifactId": "proposal",
  "schemaName": "spec-driven",
  "changeDir": "/Users/you/projects/my-app/openspec/changes/add-rate-limit",
  ...
```

and continues with `outputPath`, `existingOutputPaths`, the full `instruction` and `template` strings, `dependencies`, `unlocks`, and `root`. The `apply` form carries `contextFiles`, `progress`, `trackingFiles`, `tasks` (deprecated), `taskTrackingConfigured`, `state` (`blocked`, `ready`, `all_done`), and `instruction`.

`create` needs no change. It prints the project context, and with `--json` returns `context` (when there is any), `root`, and the lifecycle fields below. With no OpenSpec root it exits 1 and the JSON carries `"root": null` with a `status` diagnostic.

`trackingFiles` lists the absolute path of every file that holds the change's tasks. Read and tick the tasks there, and take the counts from `progress` (`total`, `complete`, `remaining`). The list is empty when the schema tracks no tasks or no tracked file exists yet.

```json
"progress": { "total": 3, "complete": 1, "remaining": 2 },
"trackingFiles": [
  "/Users/you/projects/my-app/openspec/changes/add-rate-limit/tasks.md"
]
```

`tasks` is deprecated. It stays available until the next major version ([#2487](https://github.com/Fission-AI/OpenSpec/issues/2487)); use `trackingFiles` and `progress` instead.

Each `tasks` entry carries `id`, `description`, `done`, `sourcePath`, and `line`. `sourcePath` is the absolute path to the tracked file that supplied the task. `line` is the task checkbox's one-based line number in that file. `description` is the task's full text: a task wrapped onto several lines comes back as one line, with a trailing `\` line break removed.

`taskTrackingConfigured` is always a boolean: `true` when the schema sets a non-null [`apply.tracks`](#p-schemas-schema-yaml--tracks), even if no file matches, and `false` otherwise. If a matched tracking file cannot be read, `unavailableTrackingFiles` contains its absolute `path` and error `reason`, and the file is still listed in `trackingFiles`. `unavailableTrackingFiles` is omitted when every matched file is readable. Readable files still contribute to `tasks` and `progress`, but `state` cannot be `all_done` until every matched file is read.

**Lifecycle fields**

`create`, `apply`, and `archive` add an optional `lifecycle` field when [lifecycle actions](#p-lifecycle-actions) are configured for that step's hooks:

| Field | What it holds |
|---|---|
| `before` | Actions for `change.<step>.before`, in trigger order. |
| `completed` | Actions for `change.<step>.completed`, in trigger order. |
| `handling` | Instructions for the agent: when to run each action and how to respect its mode. The wording can change between releases. |

Each action carries `id`, `mode`, `title`, `instructions`, and `description` when set. A checkpoint with no actions is omitted, and `lifecycle` is omitted when no trigger matches.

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

When the `lifecycle:` block is invalid, the output carries `lifecycleError` instead, with `message`, `issues` (one string per problem), and `fix`. The rest of the output is unchanged and the command still exits 0. Text output prints the same information under `### Lifecycle Actions` or `### Lifecycle Config Error`.

**How built-in workflows use these fields**

- Create hooks apply across all five creator workflows: New, Propose, Fast-forward, confirmed Explore capture, and Onboard. Failed creation skips completion, and resuming an existing change does not replay Create actions.
- Blocked Apply skips both checkpoints. Paused Apply skips completion. An already-completed Apply runs only completion again.
- Archive cancellation or a preflight collision skips both checkpoints. Bulk Archive handles each change separately. Completion follows a successful move, even without spec sync.
- An initial Archive or Bulk Archive instructions-read failure can continue without actions, but a returned `lifecycleError` stops relevant writes.
- Built-in workflows use the initial operation's action list.

**Exit codes**

- `0`: instructions printed.
- `1`: unknown artifact, unknown change, unknown schema, a preset that isn't linked, or missing `--change`. Each error lists the valid values. `create` exits 1 when no OpenSpec root is found.

<a id="p-cli--openspec-lifecycle"></a>

### openspec lifecycle

Inspects the [lifecycle actions](#p-lifecycle-actions) configured under `lifecycle:` in `openspec/config.yaml`. It has one subcommand.

<a id="p-cli--openspec-lifecycle-actions"></a>

#### openspec lifecycle actions

Lists the configured actions by hook. It runs nothing and launches no agent.

```bash
openspec lifecycle actions                                    # every hook with a trigger
openspec lifecycle actions --at change.apply.before           # one hook, with instructions
openspec lifecycle actions --at change.apply.before --json    # one hook, for skills and scripts
```

**Options**

| Flag | Effect |
|---|---|
| `--at <hook>` | Show the actions for one hook, in trigger order, with their instructions. Takes a built-in hook or a `custom.` hook. |
| `--json` | Print a structured object instead of text. |
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |

**Output**

Without `--at`, each hook that has a trigger, in the order its first trigger appears, with its actions numbered in trigger order:

```text
Lifecycle actions (/Users/you/projects/my-app)

change.apply.before
  1. check-requirements (suggest): Check linked requirements before implementation
     Flag missing or conflicting requirements from the linked issue.

Show one hook with its instructions: openspec lifecycle actions --at <hook>
```

With nothing configured it prints `No lifecycle actions are configured.` and exits 0. With `--json` it returns `root` and `hooks`, a list of `{ hook, actions }`.

With `--at`, the text form adds each action's instructions as `|` lines. A valid hook with no triggers prints `No lifecycle actions are configured for <hook>.` The JSON form returns `hook`, `root`, and `actions`:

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

In a project that links [presets](#p-presets), each preset's actions follow the project's, under a `Preset:` line:

```text
Preset: strict-tdd

change.apply.completed
  1. verify-tests (auto): Run the whole test suite
```

With `--json`, a `presets` list holds each preset's `name` and its `hooks`, or its `actions` with `--at`. A preset whose actions can't be used has an `error` instead, and the command still exits 0.

`actions` is `[]` for a valid hook with no triggers. An action with no `title` returns its id as the title.

An invalid hook name or an invalid `lifecycle:` block prints each problem and a fix:

```text
Error: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Fix: Fix lifecycle: in /Users/you/projects/my-app/openspec/config.yaml, then check it with openspec lifecycle actions.
```

With `--json`, failures return a `status` list instead of `actions`. Each entry has a `code`. Hook errors use `invalid_lifecycle_hook`, and config errors use `invalid_lifecycle_config`. Root-selection errors use their own codes, such as `no_root_with_registered_stores` when no local root exists and registered stores are present.

**Exit codes**

- `0`: actions listed, including an empty list.
- `1`: an invalid hook name, an invalid `lifecycle:` block, or a root-selection error.

<a id="p-cli--openspec-templates"></a>

### openspec templates

Prints the resolved template paths for a schema's artifacts.

```bash
openspec templates          # default schema: spec-driven
openspec templates --json   # map of artifact ids to paths
```

**Options**

| Flag | Effect |
|---|---|
| `--schema <name>` | Schema to resolve. Default: `spec-driven`. |
| `--json` | Print a JSON map of artifact ids to template paths. |

**Output**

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

`Source` names where the schema resolved from: `project` (`openspec/schemas/` in your project), `user` (a global override), or `package` (built into the CLI). Project wins over user, user over package.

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

**Exit codes**

- `0`: paths printed.
- `1`: unknown schema. The error lists available schemas.

<a id="p-cli--openspec-schemas"></a>

### openspec schemas

Lists available workflow schemas.

```bash
openspec schemas          # names, descriptions, artifact order
openspec schemas --json   # machine-readable, for agent use
```

**Options**

| Flag | Effect |
|---|---|
| `--json` | Output as JSON (for agent use). |

**Output**

```
Available schemas:

  spec-driven
    Default OpenSpec workflow - proposal → specs → design → tasks
    Artifacts: proposal → specs → design → tasks
```

Schemas from your project are labeled `(project)`, and global overrides are labeled `(user override)`.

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

**Exit codes**

- `0`: schemas listed.
- `1`: the schema list couldn't be read.

<a id="p-cli--openspec-schema"></a>

### openspec schema

Inspects, forks, or creates a schema (experimental). Every subcommand first prints `Note: Schema commands are experimental and may change.` on stderr.

```bash
openspec schema which spec-driven          # where a schema resolves from
openspec schema fork spec-driven my-flow   # copy a schema into the project
openspec schema init my-schema             # create a schema from scratch
```

| Subcommand | What it does |
|---|---|
| `which` | Show where a schema resolves from. |
| `validate` | Check a schema's structure and templates. |
| `fork` | Copy an existing schema into the project for customization. |
| `init` | Create a new project-local schema. |

Schemas resolve from three locations. The first match wins:

| Source | Location |
|---|---|
| `project` | `openspec/schemas/` in the current project. |
| `user` | `~/.local/share/openspec/schemas/` (`XDG_DATA_HOME` and Windows `%LOCALAPPDATA%` respected). |
| `package` | The schemas shipped with the CLI. `spec-driven` lives here. |

<a id="p-cli--openspec-schema-which"></a>

#### openspec schema which

Shows which copy of a schema the CLI will use.

```bash
openspec schema which spec-driven
openspec schema which --all        # every schema, grouped by source
```

**Arguments**

| Argument | What it is |
|---|---|
| `name` | The schema to look up. Required unless `--all` is set. Without either, which exits 1. |

**Options**

| Flag | Effect |
|---|---|
| `--all` | List every schema with its resolution source. |
| `--json` | Print the resolution as JSON. |

**Output**

```
Schema: spec-driven
Source: package
Path: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven
```

When a higher-priority copy hides another, a `Shadows:` section lists the hidden copies. With `--json`:

```json
{
  "name": "my-flow",
  "source": "project",
  "path": "/Users/you/projects/my-app/openspec/schemas/my-flow",
  "shadows": []
}
```

An unknown name exits 1 and lists the available schemas.

<a id="p-cli--openspec-schema-validate"></a>

#### openspec schema validate

Checks a schema's structure and templates.

```bash
openspec schema validate spec-driven   # one schema, from any source
openspec schema validate               # every project-local schema
```

It verifies that `schema.yaml` exists and parses, that the structure matches the schema format, that every artifact's template file exists inside the schema's `templates/` directory, and that the dependency graph has no cycles or unknown references, including in `apply.requires`. An `apply.tracks` value that isn't exactly equal to some artifact's `generates` value prints a `warning:` line but does not fail validation, because OpenSpec then can't tell which artifact's progress that file belongs to.

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print a structured report instead of text. |
| `--verbose` | Print each validation step. |

**Output**

```
✓ Schema 'spec-driven' is valid
```

With no name, each project schema gets one line under a `Validation Results:` header. A failing schema lists its issues and the run exits 1:

```
✗ Schema 'my-schema' has errors:
  error: Template file 'tasks.md' not found for artifact 'tasks'
```

<a id="p-cli--openspec-schema-fork"></a>

#### openspec schema fork

Copies an existing schema into the project so you can customize it.

```bash
openspec schema fork spec-driven my-flow
```

**Arguments**

| Argument | What it is |
|---|---|
| `source` | The schema to copy, from any source location. |
| `name` | Name for the copy. Kebab-case (`my-workflow`). Default: `<source>-custom`. |

**Options**

| Flag | Effect |
|---|---|
| `--force` | Overwrite an existing destination schema. |
| `--json` | Print the result as JSON. |

**Output**

```
✔ Forked 'spec-driven' to 'my-flow'

Source: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven (package)
Destination: /Users/you/projects/my-app/openspec/schemas/my-flow
```

The fork lands in `openspec/schemas/`, and the `name:` field in its `schema.yaml` is rewritten to the new name:

```
openspec/schemas/my-flow/
├── schema.yaml
└── templates/
    ├── design.md
    ├── proposal.md
    ├── spec.md
    └── tasks.md
```

An existing destination is an error unless you pass `--force`. A fork that keeps the source's name shadows the original.

<a id="p-cli--openspec-schema-init"></a>

#### openspec schema init

Creates a new project-local schema with starter templates.

```bash
openspec schema init my-schema --description "Lightweight flow" --artifacts proposal,tasks
```

With no `--description` and no `--artifacts` in an interactive terminal, init prompts for a description, an artifact checklist, and whether to make the schema the project default. Outside a terminal it uses the defaults below.

**Arguments**

| Argument | What it is |
|---|---|
| `name` | Name for the new schema. Kebab-case (`my-workflow`). |

**Options**

| Flag | Effect |
|---|---|
| `--description <text>` | Schema description. Default: `Custom workflow schema for <name>`. |
| `--artifacts <list>` | Comma-separated artifact IDs from `proposal`, `specs`, `design`, `tasks`. Default: all four. |
| `--default` | Writes `schema: <name>` to the existing `openspec/config.yaml` or `openspec/config.yml`. Creates `openspec/config.yaml` if neither exists. New changes use this schema. |
| `--no-default` | Skip the prompt about the default. |
| `--force` | Overwrite an existing schema with the same name. |
| `--json` | Print the result as JSON. |

Schema creation and the `--default` config update are one operation. If OpenSpec cannot validate or write the config, it leaves both the config and any existing schema unchanged.

**Output**

```
✔ Created schema 'my-schema'

Schema created at: /Users/you/projects/my-app/openspec/schemas/my-schema

Artifacts: proposal, tasks
```

The layout on disk:

```
openspec/schemas/my-schema/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

`schema.yaml` wires the selected artifacts with their dependencies. When `tasks` is included it also gets an `apply` phase that tracks `tasks.md`. Use the schema with `openspec new --schema my-schema`.

<a id="p-cli--openspec-preset"></a>

### openspec preset

Links [presets](#p-presets) to a project.

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets   # link a preset
openspec preset update                                                    # move to the latest version
openspec preset extract strict-tdd ../openspec-presets                    # make a preset from your project
```

| Subcommand | What it does |
|---|---|
| `add <preset...> <repo-or-path>` | Link presets from a repo or a local folder. |
| `update [repo]` | Move linked presets to the latest commit of their repos. |
| `extract <preset> <path>` | Move a project's setup into a new preset. |

In a repo that selects a store with `store:`, these commands change the store's config.

<a id="p-cli--openspec-preset-add"></a>

#### openspec preset add

Links presets in `openspec/config.yaml`.

```bash
openspec preset add strict-tdd lightweight-tdd https://github.com/acme/openspec-presets
```

**Arguments**

| Argument | What it is |
|---|---|
| `preset` | The name of a preset. Give one or more. |
| `repo-or-path` | The preset collection: the URL of a git repo, or the path of a folder on your machine. |

A repo is linked at the latest commit on its default branch. If the project already links that repo, its commit stays the same. To link a preset that's newer than that commit, run [`openspec preset update`](#p-cli--openspec-preset-update) first.

A folder is linked by the kind of path you give. A relative path is saved as the folder's path from the folder that holds `config.yaml`, and an absolute path is saved as it is.

If a preset is already linked from a local folder, adding it from a repo replaces that link. Otherwise, linking a second preset with the same name is an error.

**Output**

```
Linked strict-tdd, lightweight-tdd from https://github.com/acme/openspec-presets at 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e.
New changes now use the preset strict-tdd instead of the schema spec-driven.
```

**Exit codes**

- `0`: the presets are linked.
- `1`: a preset couldn't be downloaded or used, or its name is taken. `config.yaml` is unchanged.

<a id="p-cli--openspec-preset-update"></a>

#### openspec preset update

Moves linked presets to the latest commit on their repo's default branch.

```bash
openspec preset update                                          # every linked repo
openspec preset update https://github.com/acme/openspec-presets # one repo
```

Presets linked from a local folder stay as they are. [`openspec update`](#p-cli--openspec-update) doesn't update presets.

**Output**

What changed in the linked presets and their schemas, in Markdown. The heading names only the presets that changed:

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

**Exit codes**

- `0`: the presets are up to date.
- `1`: a repo couldn't be reached, or its latest version of a preset can't be used. `config.yaml` is unchanged.

<a id="p-cli--openspec-preset-extract"></a>

#### openspec preset extract

Moves a project's setup into a new preset, and links the preset.

```bash
openspec preset extract strict-tdd ../openspec-presets
```

**Arguments**

| Argument | What it is |
|---|---|
| `preset` | A name for the preset, in kebab-case. |
| `path` | The preset collection's folder. OpenSpec creates it if it doesn't exist. |

| Part of the setup | What happens |
|---|---|
| `rules`, `operations`, `lifecycle` | Moved to the preset. |
| The default schema | Moved to the preset collection if it's in `openspec/schemas/`, or copied if it's in your machine-wide folder. |
| `context`, other schemas | Stay in the project. |
| Changes in progress | Those that use the default schema switch to the preset. |

**Output**

```
Created the preset strict-tdd: /Users/you/openspec-presets/presets/strict-tdd.yaml
Changes that now use it: add-login

The preset is linked by its path, which works only on this machine. Once you push /Users/you/openspec-presets to a git repo, link it from there:
  openspec preset add strict-tdd <repo>
```

Changes that don't switch lose the moved settings. OpenSpec lists them in a warning.

**Exit codes**

- `0`: the preset is created and linked.
- `1`: the preset's name or schema is taken, or the project's config isn't valid. Nothing is changed.

<a id="p-cli--openspec-store"></a>

### openspec store

Creates and manages stores: standalone OpenSpec repos registered on your machine.

```bash
openspec store setup team-context --path ~/openspec/team-context   # create and register
openspec store register ~/stores/design-system                     # register an existing checkout
openspec store list                                                # see what's registered
```

Registrations live in a per-machine registry: `~/.local/share/openspec/stores/registry.yaml`, or `$XDG_DATA_HOME/openspec/stores/registry.yaml` when `XDG_DATA_HOME` is set. Every subcommand takes `--json` to print a structured report instead of text. Running `openspec store` with a missing or unknown subcommand exits 1 and lists the subcommands.

| Subcommand | What it does |
|---|---|
| `setup [id]` | Create a store folder and register it. |
| `register [path]` | Register an existing store folder. |
| `unregister <id>` | Forget the registration. The folder stays on disk. |
| `bind <path>` | Bind a store checkout to this project. |
| `unbind` | Unbind the store checkout without deleting files. |
| `remove <id>` | Forget the registration and delete the folder. |
| `list` (alias `ls`) | List registered stores. |
| `doctor [id]` | Check registration, metadata, and Git state for registered stores. |

<a id="p-cli--openspec-store-setup"></a>

#### openspec store setup

Creates a store folder and registers it.

```bash
openspec store setup team-context --path ~/openspec/team-context
```

In an interactive terminal, setup prompts for a missing name and location and confirms before creating anything. Outside one, a missing name or `--path` exits 1 with the flag to pass. Rerunning setup for a registered store reports `Registry: already registered`.

Setup exits 1 with `store_setup_inside_git_repo` when `--path` is inside another Git repository, because initializing the store there would nest one repository in another. `--no-init-git` creates no repository, so it skips that check. Use it to keep a store at `~/openspec/<id>` when your home directory is itself a Git repository, such as a dotfiles repo.

**Arguments**

| Argument | What it is |
|---|---|
| `id` | The store name. It becomes the id you pass to `--store`. |

**Options**

| Flag | Effect |
|---|---|
| `--path <path>` | Folder where the store should live (`~` expands). |
| `--init-git` | Initialize a Git repository with an initial commit. Default. |
| `--no-init-git` | Skip every Git action: no init, no initial commit. |
| `--remote <url>` | Canonical clone source recorded in `store.yaml`. |

**Output**

```
Store ready: team-context
Location: /Users/you/stores/team-context
OpenSpec root: ready
Registry: registered

Next: run normal OpenSpec commands against this store, for example:
  openspec new change <change-id> --store team-context
Share this store by committing and pushing it like any Git repo.
```

`--json` reports what was created and where it was registered:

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

Registers an existing store folder, for example a teammate's store you cloned.

```bash
openspec store register ~/stores/design-system
```

The folder must contain a healthy `openspec/` root. With `.openspec-store/store.yaml` present, register reuses the recorded id. Without it, register asks before creating that metadata. Outside an interactive terminal, pass `--yes` instead. A machine can register one checkout per store id. A second path under the same id, or the same path under a second id, exits 1.

**Arguments**

| Argument | What it is |
|---|---|
| `path` | The store folder to register (`~` expands). Required. |

**Options**

| Flag | Effect |
|---|---|
| `--id <id>` | Store id. Defaults to metadata or folder name. |
| `--yes` | Confirm creating store identity metadata for a healthy OpenSpec root. |

**Output**

```
Store registered: design-system
Location: /Users/you/stores/design-system
OpenSpec root: ready
Registry: registered
```

`--json` prints the same document shape as `store setup --json`.

<a id="p-cli--openspec-store-unregister"></a>

#### openspec store unregister

Forgets the registration. The folder stays on disk.

```bash
openspec store unregister design-system
```

```
Unregistered store: design-system
Files kept at: /Users/you/stores/design-system
```

<a id="p-cli--openspec-store-bind"></a>

#### openspec store bind

Records the store checkout this project directory uses.

```bash
openspec store bind openspec/.local/team-plans
```

The project's `openspec/config.yaml` must declare the store with [`checkout: dedicated`](#p-configuration-config-yaml--store). Run it from the project root or any subfolder.

**Arguments**

| Argument | Meaning |
|---|---|
| `path` | A checkout of the declared store. A relative path resolves from the current directory. |

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print the result as JSON. |

The binding is stored locally in `openspec/.local/store-checkout.yaml`.

**Output**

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

Binding the same path again exits 0 with `"changed": false`.

**Failures**

Each failure exits 1 and writes no binding.

| Code | Cause |
|---|---|
| `store_bind_no_project` | No `openspec/` project above the current directory. |
| `store_bind_not_dedicated` | The project doesn't declare a store with `checkout: dedicated`. |
| `store_bind_not_a_pointer_project` | The project has its own `specs/` or `changes/` folders. |
| `store_bind_not_a_checkout` | `path` doesn't exist, or isn't a healthy OpenSpec root whose `.openspec-store/store.yaml` names the declared store. |
| `store_bind_registered_checkout` | `path` is the registered checkout of the store. |
| `store_bind_already_bound` | The project already has a binding to another path, or one that can't be read. Run `openspec store unbind` first. |
| `store_checkout_project_mismatch` | The command ran in a Git checkout nested inside the project. |

<a id="p-cli--openspec-store-unbind"></a>

#### openspec store unbind

Unbinds the store checkout from this project without deleting any files.

```bash
openspec store unbind
```

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print the result as JSON. |

**Output**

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

With no binding, it exits 0 and prints `No store checkout binding for <project>.`

<a id="p-cli--openspec-store-remove"></a>

#### openspec store remove

Forgets the registration and deletes the folder.

```bash
openspec store remove design-system --yes
```

Interactively, remove asks before deleting. With `--json` or outside an interactive terminal, deletion requires `--yes`:

```
Error: Pass --yes to delete store files non-interactively.
Fix: openspec store remove design-system --yes
```

Remove exits 1 and deletes nothing when the folder lacks matching store metadata, or when it contains another registered store (for example a store vendored as a Git submodule). In that case the error is `store_remove_contains_registered_store`: run `openspec store unregister <nested-id>` first, or `openspec store unregister <id>` to forget the store without deleting files.

**Options**

| Flag | Effect |
|---|---|
| `--yes` | Confirm local store folder deletion. |

**Output**

```
Removed store: design-system
Deleted: /Users/you/stores/design-system
```

<a id="p-cli--openspec-store-list"></a>

#### openspec store list

Lists registered stores. `ls` is an alias.

```bash
openspec store list
```

```
OpenSpec stores (2)

ID              Location
design-system   /Users/you/stores/design-system
team-context    /Users/you/stores/team-context
```

With nothing registered, list prints `No stores registered.` and the setup and register commands to run next.

<a id="p-cli--openspec-store-doctor"></a>

#### openspec store doctor

Checks registration, metadata, and Git state for registered stores.

```bash
openspec store doctor                # every registered store
openspec store doctor team-context  # one store
```

**Output**

```
Store doctor

team-context
  Location: /Users/you/stores/team-context
  OpenSpec root: ok
  Metadata: ok
  Git: repository detected (commits: yes, uncommitted changes: no, remote: none)
  Issues: none
```

**Exit codes**

- `0`: the report printed, even when a store reports issues.
- `1`: the report couldn't run (for example an unknown store id).

<a id="p-cli--openspec-doctor"></a>

### openspec doctor

Reports relationship health for the resolved OpenSpec root.

```bash
openspec doctor                       # nearest openspec/ root above your cwd
openspec doctor --store team-context  # a registered store as the root
```

Doctor is read-only: it never clones, syncs, or repairs. It reports whether the root is healthy and whether each reference declared in `openspec/config.yaml` resolves on this machine. With no root above your cwd and no `--store`, it exits 1 and names your registered stores.

**Options**

| Flag | Effect |
|---|---|
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |
| `--json` | Print the health report as JSON. |

**Output**

```
Doctor

Root
  Location: /Users/you/projects/my-app
  OpenSpec root: ok

References
  - team-context: ok (/Users/you/stores/team-context)
```

With `--store`, the root is the store and the report adds a store line:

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

In a project with a [dedicated store checkout](#p-stores--using-stores-with-git-worktrees), `doctor` shows the checkout and binding file. The JSON `root` includes `binding`:

```
Root
  Location: /Users/you/work/web-app/openspec/.local/team-plans
  OpenSpec root: ok
  Store: team-plans (metadata ok)
  Bound checkout: /Users/you/work/web-app/openspec/.local/team-plans
  Binding file: /Users/you/work/web-app/openspec/.local/store-checkout.yaml
```

**Exit codes**

- `0`: the report printed, including when it lists issues.
- `1`: no root resolved (no `openspec/` above your cwd and no `--store`), an unknown `--store` id, or a dedicated project with no usable binding.

<a id="p-cli--openspec-context"></a>

### openspec context

Prints the working context for the resolved OpenSpec root: the root plus every referenced store declared in `openspec/config.yaml`, each with a fetch command.

```bash
openspec context                       # nearest openspec/ root above your cwd
openspec context --store team-context  # a registered store as the root
openspec context --json                # agent brief
```

References that don't resolve on this machine land in a `Not available on this machine` section, each with a fix.

**Options**

| Flag | Effect |
|---|---|
| `--store <id>` | Use a registered store as the OpenSpec root instead of the current project. |
| `--json` | Print the agent brief as JSON. |
| `--code-workspace <path>` | Also write a VS Code workspace file for the set. |
| `--force` | Overwrite an existing `--code-workspace` file. |

**Output**

```
Working context for my-app (/Users/you/projects/my-app)

OpenSpec root
  my-app  /Users/you/projects/my-app

Referenced stores
  team-context  /Users/you/stores/team-context
    Fetch: openspec show <spec-id> --type spec --store team-context
```

With `--store`, the store is the whole set:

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

**Writing a workspace file**

`--code-workspace` writes a VS Code workspace file at the path you give: one folder for the root, one `ref:<id>` folder per available referenced store. Unavailable references are skipped and named in the summary line, `Wrote /Users/you/projects/my-app/openspec.code-workspace (2 folders)`. The summary prints on stderr, so `--json` stdout stays one JSON document. An existing file exits 1 unless you pass `--force`.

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

**Exit codes**

- `0`: the report printed.
- `1`: no root resolved (no `openspec/` above your cwd and no `--store`), or the `--code-workspace` write was refused.

<a id="p-cli--openspec-workset"></a>

### openspec workset

Composes, keeps, and opens personal working views. A workset is a saved, named list of folders you work across together.

```bash
openspec workset create checkout --member ~/projects/checkout-api --member web=~/projects/checkout-web
openspec workset list
openspec workset remove checkout --yes
```

| Subcommand | What it does |
|---|---|
| `create [name]` | Compose and save a named working view of folders you choose. |
| `list`, `ls` | Show saved worksets with their members. |
| `open <name>` | Open a saved workset in your tool (editor window or agent session). |
| `remove <name>` | Delete a saved workset (member folders are never touched). |

A workset is purely local:

- Its state lives in one folder: `~/.local/share/openspec/worksets/` (`$XDG_DATA_HOME/openspec/worksets/` when set; `%LOCALAPPDATA%\openspec\worksets\` on Windows).
- Nothing is written into the member folders, and nothing is committed or shared.
- Deleting that one folder removes every trace.

<a id="p-cli--openspec-workset-create"></a>

#### openspec workset create

Saves a named working view of folders.

```bash
openspec workset create checkout \
  --member ~/projects/checkout-api \
  --member web=~/projects/checkout-web
```

In an interactive terminal, create prompts for whatever the flags didn't provide: the name, folders one at a time, a tool, then an offer to open the workset now. Outside one, a missing name or member is an error. A name that's already saved is always an error. Remove it first.

**Arguments**

| Argument | What it is |
|---|---|
| `name` | The workset name. Kebab-case: lowercase letters, numbers, single hyphens. Required outside an interactive terminal. |

**Options**

| Flag | Effect |
|---|---|
| `--member <member>` | Member folder as `<path>` or `<name>=<path>`, repeatable. The first is the primary. The path must be an existing folder, and the label defaults to the folder's own name. |
| `--tool <id>` | Preferred tool to open this workset with. Built-in ids: `code` (VS Code), `cursor` (Cursor). `claude` and `codex` are temporarily disabled. |
| `--json` | Print the saved workset as JSON. |

**Output**

```
Saved workset 'checkout' (2 members) to your machine.
Open it any time with: openspec workset open checkout
```

<a id="p-cli--openspec-workset-list"></a>

#### openspec workset list

Shows saved worksets with their members, sorted by name.

```bash
openspec workset list   # alias: ls
```

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print the worksets as JSON. |

**Output**

One block per workset: the name, its tool when it has one, then one `name  path` row per member. With nothing saved, list prints `No worksets saved. Create one with: openspec workset create`.

```
checkout
  checkout-api  /Users/you/projects/checkout-api
  web           /Users/you/projects/checkout-web
checkout-tool  (opens in VS Code)
  checkout-api  /Users/you/projects/checkout-api
```

With `--json`:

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

Opens a saved workset in your tool. Editor tools (`code`, `cursor`) get a generated `.code-workspace` file. A window opens and the command returns. CLI agent tools (`claude`, `codex`) would take over this terminal with every member attached. They are temporarily disabled while that flow is reworked, so worksets open in an IDE for now.

```bash
openspec workset open checkout                # saved tool, or a prompt
openspec workset open checkout --tool cursor  # this tool just this once
```

**Arguments**

| Argument | What it is |
|---|---|
| `name` | The workset to open. |

**Options**

| Flag | Effect |
|---|---|
| `--tool <id>` | Open with this tool just this once. |

With no `--tool` and no saved tool, open prompts you to pick an installed tool. Outside an interactive terminal it exits 1 instead.

- A member folder that no longer exists is skipped with a warning. When the primary is missing, the next surviving member becomes the primary for this open. When no member folder exists, the open fails.
- `--json` is rejected: open hands the terminal to the tool and has no JSON mode.
- When the launch fails, the error ends with the manual route: the workspace file's path and the member list.

**Exit codes**

- Mirrors the tool: the command exits with the tool's own exit code, and a signal becomes `128+n` (`130` after Ctrl-C).
- `1`: unknown workset, no member folder available, or no usable tool.

<a id="p-cli--openspec-workset-remove"></a>

#### openspec workset remove

Deletes a saved workset and its generated `.code-workspace` file. Member folders are never touched.

```bash
openspec workset remove checkout --yes
```

In an interactive terminal, remove shows the workset and asks you to confirm. With `--json`, or outside a terminal, it requires `--yes` and exits 1 without it.

**Options**

| Flag | Effect |
|---|---|
| `--yes` | Confirm removal non-interactively. |
| `--json` | Print the removal as JSON. |

**Output**

```
Removed workset 'checkout'. Member folders were not touched.
```

<a id="p-cli--openspec-version"></a>

### openspec version

Reports the running OpenSpec version and how this copy was installed.

```bash
openspec version                 # local version and install details
openspec version --json          # structured local report
openspec version --check         # also check for an update
openspec version --check --json  # structured local and update report
```

Without `--check`, this command is local and makes no network request. It works outside an OpenSpec project. The existing `openspec --version` flag remains the shortest form and prints only the bare version number.

**Options**

| Flag | Effect |
|---|---|
| `--json` | Print one versioned JSON document instead of text. |
| `--check` | Check for a newer release. npm, project and source installs ask the configured npm registry. The standalone install asks GitHub releases instead (see below). |

**Output**

For a global npm install:

```text
OpenSpec 1.13.2 (npm, global)
```

The install scope is `global`, `project`, `temporary` for an ephemeral runner such as npx, `source` for a checkout, or `standalone` for the [standalone install](#p-installation--install). OpenSpec omits details it cannot identify instead of guessing.

`--json` keeps unknown details as explicit `null` values:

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

With `--check`, an available update adds the latest version and a command when OpenSpec can identify a safe command for that install:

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

Update status values:

| Status | Meaning |
|---|---|
| `available` | A safe version newer than the running version can be installed. |
| `current` | The check completed and found no newer version. |
| `disabled` | `OPENSPEC_NO_UPDATE_CHECK` is set, or (npm installs only) a registry override was rejected. `latest` is `null`. |
| `offline` | The registry or GitHub was unavailable, refused the request (for example a rate limit), or returned an unusable response. `latest` is `null`. |

For the standalone install, the update command is `openspec install`, and the check matches what that command can get: the newest stable release on GitHub that has its `SHA256SUMS` attached. A release published minutes ago whose files are not attached yet is not offered. npm registry settings do not apply to this check.

Because `--check` is an explicit request, it runs even when telemetry is off (`DO_NOT_TRACK`, `OPENSPEC_TELEMETRY=0`, `telemetry.enabled: false`) and in CI. It is turned off only by `OPENSPEC_NO_UPDATE_CHECK`, or, for npm installs, by a rejected non-HTTPS registry override. The background check in `openspec update` still stays off for all of these. Disabled and offline checks still exit 0 because update availability is advisory. This command never upgrades OpenSpec; `canSelfUpgrade` only reports whether the existing `openspec update` path could safely upgrade this copy.

**Exit codes**

- `0`: the local report printed, including disabled or offline update checks.
- `1`: command syntax was invalid, such as the unsupported `--upgrade` option.

<a id="p-cli--openspec-install"></a>

### openspec install

Installs the standalone `openspec`. Run it from an npm or Homebrew install to switch, or from the standalone install to upgrade it in place.

```bash
openspec install          # newest release
openspec install 1.15.0   # a specific release
```

It runs the [install script](#p-installation--install), which picks the newest release whose files are all attached and the file for your machine, and checks it against that release's `SHA256SUMS`:

- **From a package manager**: installs to `~/.local/bin` (Windows: `%LOCALAPPDATA%\Programs\openspec`) and prints the command that removes the old copy, such as `npm uninstall -g @fission-ai/openspec`. It never removes that copy itself.
- **From the standalone install**: replaces the running file where it is, under its own name.

Afterwards it says which copy `openspec` now runs, since a package-manager copy earlier on your PATH keeps running until you remove it.

**Arguments**

| Argument | What it is |
|---|---|
| `version` | Release to install, like `1.15.0`. Optional; defaults to the latest. |

`OPENSPEC_INSTALL_DIR` and `OPENSPEC_INSTALL_NAME` choose another folder or file name.

**Exit codes**

- `0`: installed.
- `1`: the version isn't a release version, or the download or install failed. Your current copy is left as it was.

<a id="p-cli--openspec-feedback"></a>

### openspec feedback

Submits feedback about OpenSpec.

```bash
openspec feedback "Validate output is hard to scan"
openspec feedback "Archive fails on Windows" --body "Steps: init, propose, archive. Error: EPERM."
```

The CLI files your message as a GitHub issue on the `Fission-AI/OpenSpec` repo through your `gh` CLI. The title becomes `Feedback: <message>`. The body uses the bug form's headings: your message under `What happened`, your `--body` text under `Details`, and a `Minimal steps to reproduce` section asking you to add the steps, since the CLI can't fill those in. A footer adds CLI version, platform, and timestamp. The issue gets the `feedback` label. If the repo doesn't define that label, the CLI retries without it and says so.

**Arguments**

| Argument | What it is |
|---|---|
| `message` | One-line summary. Becomes the issue title. Required. |

**Options**

| Flag | Effect |
|---|---|
| `--body <text>` | Longer description added to the issue body. |

**Output**

On success:

```
✓ Feedback submitted successfully!
Issue URL: https://github.com/Fission-AI/OpenSpec/issues/1234
```

Without `gh` installed, or with `gh` not logged in, nothing is submitted. The CLI prints your formatted feedback between `--- FORMATTED FEEDBACK ---` markers, then a link that opens the bug report form with the title, what happened (your message and `--body` text), CLI version, and environment (platform and Node version) filled in. You complete the rest of the form in the browser. The not-logged-in path adds `To auto-submit in the future: gh auth login`.

**Exit codes**

- `0`: issue created, or the manual-submission fallback ran (no `gh`, or `gh` not logged in).
- `1`: no message given.
- `gh`'s own code: `gh` failed after authentication (network, rate limit, issues disabled). The CLI reprints your feedback and the manual-submission URL first.

<a id="p-cli--openspec-completion"></a>

### openspec completion

Installs or generates shell completions.

```bash
openspec completion install        # detect your shell, install, wire up config
openspec completion generate zsh   # print the script to stdout
```

Supported shells: `zsh`, `bash`, `fish`, `powershell`. Every subcommand takes an optional shell argument. Omit it and the CLI detects your shell from the environment.

| Subcommand | What it does |
|---|---|
| `generate [shell]` | Print the completion script to stdout. |
| `install [shell]` | Write the script and configure your shell startup file. |
| `uninstall [shell]` | Remove the script and the config block. |

Installed with Nix, completions are already in place: the flake package ships the Bash, Fish, and Zsh scripts at the standard locations, so `install` is not needed ([Installation](#p-installation--nix)).

<a id="p-cli--openspec-completion-generate"></a>

#### openspec completion generate

Prints the script and writes nothing.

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

Writes the script and edits your shell config. Config edits sit between `# OPENSPEC:START` and `# OPENSPEC:END` markers. An existing script is backed up first (`.backup-<timestamp>` copy).

| Shell | Script location | Config edited |
|---|---|---|
| zsh | `~/.zsh/completions/_openspec` | `$ZDOTDIR/.zshrc` when `ZDOTDIR` is an absolute path, otherwise `~/.zshrc` |
| bash | `~/.local/share/bash-completion/completions/openspec` | `~/.bashrc` |
| fish | `~/.config/fish/completions/openspec.fish` | None: fish auto-loads it. |
| powershell | `OpenSpecCompletion.ps1` beside your profile | `$PROFILE` |

With Oh My Zsh installed, the script lands in `$ZSH_CUSTOM/completions/_openspec` instead (default `~/.oh-my-zsh/custom/completions/_openspec`).

A relative or `~`-prefixed `ZDOTDIR` is ignored, and `~/.zshrc` is edited instead. Running install again when the script is already current still adds the block to the `.zshrc` zsh reads.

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

Removes the script and the marked config block. It asks before touching your config (default: No).

For zsh, it cleans the `.zshrc` that install edits, and also `~/.zshrc` when an older install left a block there under `ZDOTDIR`. If a block can't be removed, uninstall names the file and exits 1.

**Options**

| Flag | Effect |
|---|---|
| `-y, --yes` | Skip confirmation prompts. |

**Output**

```
✓ Completion script removed from /Users/you/.zsh/completions/_openspec. Removed OpenSpec configuration from ~/.zshrc
```

**Exit codes**

- `0`: script generated, installed, or removed. A cancelled uninstall also exits 0.
- `1`: shell not supported or not detected, or an install or uninstall step failed.

<a id="p-cli--openspec-change"></a>

### openspec change

Deprecated noun form of `show`, `list`, and `validate`. Every run warns and points to the verb-first commands, then runs anyway:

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

The verb-first sections document the flags.

<a id="p-cli--openspec-spec"></a>

### openspec spec

Deprecated noun form of `show`, `list`, and `validate`. Every run warns and points to the verb-first commands, then runs anyway:

```
Warning: The "openspec spec ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec show", "openspec validate --specs").
api
```

| Deprecated | Use instead |
|---|---|
| `openspec spec show <id>` | `openspec show <id>` |
| `openspec spec list` | `openspec list --specs` |
| `openspec spec validate <id>` | `openspec validate <id>` (all specs: `openspec validate --specs`) |

The verb-first sections document the flags.

---

<a id="p-schemas-index"></a>

## Overview

> Every available workflow schema and the artifacts it defines.

<!-- This group states the formats. How schemas shape artifacts and how to
change or write one is customize/schemas.md's job. -->

A schema defines which artifacts a change proposal produces, and in what order. On disk it's a folder with a schema.yaml in it. Every field of that file is on the [schema.yaml](#p-schemas-schema-yaml) page.

<a id="p-schemas-index--available-schemas"></a>

### Available schemas

One schema ships with the CLI:

| Schema | Artifacts |
|---|---|
| [spec-driven](#p-schemas-spec-driven) (default) | `proposal`, `specs`, `design`, `tasks` |

A project can add its own schemas, and a machine can override globally. Where those folders live and which copy wins is in schema.yaml's [Location](#p-schemas-schema-yaml--location) section.

In your terminal, [`openspec schemas`](#p-cli--openspec-schemas) prints every schema your project can see.

---

<a id="p-schemas-schema-yaml"></a>

## schema.yaml

> Every field of a schema definition, for reading or writing one.

`schema.yaml` lists the planning files a workflow creates. It also defines their order and the handoff to implementation.

<a id="p-schemas-schema-yaml--location"></a>

### Location

A project schema lives under `openspec/schemas/<name>/`:

```text
openspec/schemas/review-first/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

OpenSpec checks three places for that directory. The first match wins.

| Copy | Directory |
|---|---|
| **1. Project** | `<project>/openspec/schemas/<name>/` |
| **2. User, macOS and Linux** | `~/.local/share/openspec/schemas/<name>/` |
| **2. User, Windows** | `%LOCALAPPDATA%\openspec\schemas\<name>\` |
| **3. Package** | The schemas installed with the CLI |

If `XDG_DATA_HOME` is set, the user directory moves to `$XDG_DATA_HOME/openspec/schemas/<name>/` on every platform.

The directory name is the lookup key used by `--schema`, `config.yaml`, and [`.openspec.yaml`](#p-configuration-change-metadata--schema). If the `name` field differs from the directory name, OpenSpec still uses the directory name for lookup.

[`openspec schema which <name>`](#p-cli--openspec-schema-which) prints the active directory and any lower-priority copies it hides.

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

Each entry under `artifacts` defines one planning file or set of files.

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

The path starts from the change folder. For a change named `add-auth`:

```yaml
generates: proposal.md
```

The artifact goes here:

```text
openspec/changes/add-auth/proposal.md
```

A glob can match several files:

```yaml
generates: specs/**/*.md
```

This matches Markdown files below `openspec/changes/add-auth/specs/`.

OpenSpec recognizes these glob forms in `generates`:

- **Wildcards and character classes**: values containing `*`, `?`, or `[`, such as `specs/**/*.md` and `review-[ab].md`.
- **Brace expansions**: alternatives such as `review-{api,ui}.md` and ranges such as `file-{1..3}.md`.
- **Extglobs**: patterns such as `@(proposal|design).md`, `+(proposal|design).md`, and `!(proposal|design).md`.

**Literal filenames**: a leading `!` alone does not make a glob. Use `generates: '!review.md'` to name that file. Plain parentheses such as `(proposal|design).md` and single-element braces such as `review-{api}.md` also remain literal.

OpenSpec rejects absolute paths, paths containing a `..` segment, and globs that nest braces or parentheses more than 16 levels deep, such as `{a,{b,{c,...}}}`. Real patterns need one or two levels. It also rejects a glob whose braces expand to more than 1,024 patterns, such as `{a,b}` repeated eleven times or a range like `file-{1..5000}.md`. The error says `Artifact output pattern expands to more than 1024 patterns`. Real patterns expand to a handful.

<a id="p-schemas-schema-yaml--completion"></a>

##### Completion

OpenSpec checks whether the output exists. It doesn't read the file to decide whether the artifact is complete.

| `generates` value | Complete when |
|---|---|
| `proposal.md` | That file exists. |
| `specs/**/*.md` | The glob matches at least one file. |

<a id="p-schemas-schema-yaml--template"></a>

#### `template`

The path starts from the schema's `templates/` folder. In the `review-first` schema:

```yaml
template: proposal.md
```

OpenSpec reads this file:

```text
openspec/schemas/review-first/templates/proposal.md
```

OpenSpec gives the template's contents to the agent as the output format. It doesn't copy the template into the change folder.

OpenSpec rejects absolute paths and paths containing a `..` segment.

<a id="p-schemas-schema-yaml--requires"></a>

#### `requires`

- **Dependencies**: every ID in `requires` must name another artifact in the same schema.
- **Ready state**: an artifact becomes ready after all its dependencies are complete.
- **Invalid graphs**: missing IDs, duplicate IDs, and dependency cycles fail validation.
- **Ties**: when several artifacts are ready, their order in `artifacts` decides which one OpenSpec returns first.

<a id="p-schemas-schema-yaml--apply-fields"></a>

### Apply fields

`apply` defines what must exist before implementation starts.

| Field | Contract |
|---|---|
| `requires` | **Required.** A non-empty list of artifacts that must exist before apply instructions become ready. |
| `tracks` | An optional relative path or glob for Markdown task files in the change folder. Default: `null`. |
| `instruction` | Optional guidance sent to the agent when apply is ready. OpenSpec uses built-in guidance by default. |

Artifact `requires` controls planning order. `apply.requires` controls when apply instructions become ready.

<a id="p-schemas-schema-yaml--tracks"></a>

#### `tracks`

The path starts from the change folder. For a change named `add-auth`, `tracks: tasks.md` reads:

```text
openspec/changes/add-auth/tasks.md
```

A glob such as `tracks: "**/tasks.md"` reads every matching file, such as `backend/tasks.md` and `frontend/tasks.md`. OpenSpec combines their tasks and progress. Use the same value for an artifact's `generates` field so status and list track the same files. The brace limits from `generates` (16 levels deep, 1,024 expanded patterns) apply here too.

Apply stays blocked if no file matches or the matched files contain no checkbox with task text. OpenSpec counts these checkbox forms:

```markdown
- [ ] Pending task
- [x] Completed task
* [X] Completed task
+ [ ] Pending task
1. [ ] Pending task
2) [x] Completed task
```

Any Markdown list marker works: `-`, `*`, `+`, or a number of up to nine digits followed by `.` or `)`. Leading spaces are allowed. A task's text can wrap onto the lines below it. OpenSpec reads the wrapped lines as part of the task until a blank line, heading, code fence, or another list item. The [tasks.md section of the spec-driven page](#p-schemas-spec-driven--tasksmd) defines the stricter format produced by the default schema.

The tracked files drive the apply state:

- **`blocked`**: no file matches, or no readable file has a checkbox with task text.
- **`ready`**: at least one task is pending, or a matched file could not be read while another provides tasks.
- **`all_done`**: every tracked task is checked and every matched file was read.

If a matched file cannot be read, apply keeps the tasks and progress from readable files but does not mark the change `all_done`. [Apply JSON output](#p-cli--openspec-instructions) identifies each unavailable file and the reason.

OpenSpec rejects absolute paths and paths containing a `..` segment.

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

[`openspec schema validate <name>`](#p-cli--openspec-schema-validate) checks:

- Field types and required fields
- Relative paths
- Artifact IDs, dependencies, and cycles
- `apply.requires` IDs: each must be an artifact in the schema
- Template files

A schema with an unknown `apply.requires` ID doesn't load, so every command that uses it reports the error.

Validation warns, without failing, when `apply.tracks` isn't exactly equal to some artifact's `generates` value. OpenSpec finds the tracked artifact by comparing those two strings, so anything else leaves it unable to tell which artifact's progress the file belongs to. That includes a typo like `task.md`, and also `tracks: tasks/main.md` against `generates: tasks/*.md`, where the glob does produce the file but the strings still differ. Apply keeps reading the file either way, but `openspec list` and `openspec status` count `tasks.md` instead.

Validation doesn't catch these mistakes:

| Mistake | What happens |
|---|---|
| A field is misspelled, such as `instrution` | OpenSpec ignores it. Validation doesn't report the typo. |
| `name` differs from the schema directory | Validation passes. OpenSpec still uses the directory name for lookup. |

---

<a id="p-schemas-spec-driven"></a>

## spec-driven

> The default workflow's artifacts: their order, their formats, and the change folder they produce.

`spec-driven` is OpenSpec's built-in default schema. [schema.yaml](#p-schemas-schema-yaml) defines the fields it sets.

<a id="p-schemas-spec-driven--artifacts"></a>

### Artifacts

The workflow drafts four artifacts:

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

Proposal comes first. Specs and design follow in either order, and tasks needs both. Implementation ([apply](#p-schemas-spec-driven--apply)) starts once `tasks.md` is in place.

Two artifacts can be skipped:

- **`design`**: when none of [its conditions](#p-schemas-spec-driven--designmd) apply, the agent leaves it out and drafts `tasks` anyway.
- **`specs`**: set [`skip_specs: true`](#p-configuration-change-metadata--skip_specs) in the change's `.openspec.yaml`.

<a id="p-schemas-spec-driven--example-change-folder"></a>

### Example change folder

A change named `add-user-auth`, with every artifact drafted:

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

Establishes why the change is needed.

<a id="p-schemas-spec-driven--structure"></a>

#### Structure

The template the agent receives as the output format ([templates/proposal.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/proposal.md)):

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

The instruction sent to the agent when it drafts this artifact (from [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)):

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

Defines what behavior changes, with one delta spec per capability the proposal lists.

Each delta spec is the `spec.md` inside its capability folder. `openspec validate` and `openspec archive` reject delta sections written in any other file under `specs/`, such as `specs/user-auth.md`, because archive never merges them.

<a id="p-schemas-spec-driven--structure-1"></a>

#### Structure

The template the agent receives as the output format ([templates/spec.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/spec.md)):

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

The instruction sent to the agent when it drafts this artifact (from [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)):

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

Explains how to implement the change. Drafted only when the change needs one.

<a id="p-schemas-spec-driven--structure-2"></a>

#### Structure

The template the agent receives as the output format ([templates/design.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/design.md)):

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

The instruction sent to the agent when it drafts this artifact (from [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)):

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

Breaks the implementation into checkable tasks. [apply](#p-schemas-spec-driven--apply) tracks progress here.

<a id="p-schemas-spec-driven--structure-3"></a>

#### Structure

The template the agent receives as the output format ([templates/tasks.md](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/templates/tasks.md)):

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

The instruction sent to the agent when it drafts this artifact (from [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)):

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

The handoff from planning to implementation. Apply is the phase that works through `tasks.md`, not an artifact.

- **Starts**: once `tasks.md` exists and lists at least one task.
- **Tracks**: the checkboxes in `tasks.md`. Checking them off is the progress record.
- **Ends**: every checkbox checked. OpenSpec then suggests archiving the change.

<a id="p-schemas-spec-driven--settings"></a>

#### Settings

The apply settings (from [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)):

```yaml
apply:
  requires: [tasks]
  tracks: tasks.md
  # instruction: shown below
```

<a id="p-schemas-spec-driven--instructions-4"></a>

#### Instructions

The instruction sent to the agent when implementation starts (from [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml)):

```md
Read context files, work through pending tasks, mark complete as you go.
Pause if you hit blockers or need clarification.
```

<a id="p-schemas-spec-driven--schemayaml"></a>

### schema.yaml

The complete [schema.yaml](https://github.com/Fission-AI/OpenSpec/blob/main/schemas/spec-driven/schema.yaml), with instruction bodies elided. Each is shown in full in its section above.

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

## Overview

> Every file and setting that changes how OpenSpec behaves, and where each lives.

| File | Lives at | Controls |
| --- | --- | --- |
| [Project configuration (config.yaml)](#p-configuration-config-yaml) | `openspec/config.yaml` | The schema, context, and rules this project plans with |
| [Change metadata (.openspec.yaml)](#p-configuration-change-metadata) | `openspec/changes/<name>/.openspec.yaml` | The workflow schema, goal, scope, and spec exceptions for one change |
| [CLI settings (config.json)](#p-configuration-config-json) | `~/.config/openspec/config.json` (Windows varies) | How the openspec CLI behaves on your machine |
| Environment variables | Your shell or CI environment | Telemetry opt-out, and where the config and data directories live |
| Stores | `~/.local/share/openspec/stores/` (Windows varies) | The registry and metadata behind multi-repo stores |
| [Downloaded preset collections](#p-configuration-config-yaml--downloads) | `~/.local/share/openspec/presets/` (Windows varies) | The presets your projects link from git repos |

---

<a id="p-configuration-config-yaml"></a>

## Project configuration (config.yaml)

> Every field of openspec/config.yaml: the schema, context, and rules this project plans with.

<a id="p-configuration-config-yaml--location"></a>

### Location

Each OpenSpec project keeps its config file at `openspec/config.yaml`, in the project root.

<a id="p-configuration-config-yaml--fields"></a>

### Fields

| Key | Type | Required | Effect |
| --- | --- | --- | --- |
| `schema` | string | Yes | The workflow schema this project's changes follow |
| `context` | string | No | Injected into every artifact, apply, and archive |
| `rules` | map: artifact ID → list of strings | No | Extra rules added to one artifact's built-in guidance |
| `operations` | map: operation → guidance list | No | Advisory guidance for apply and archive work |
| `store` | string or map | No | Fallback OpenSpec root when this openspec/ is config-only |
| `references` | list | No | Stores whose specs are indexed into instructions |
| `skillsScope` | string: `project` | No | The team keeps OpenSpec's skills in this repo |
| `lifecycle` | map: `actions`, `triggers` | No | Agent actions attached to workflow hooks |
| `presets` | list | No | Presets this project's changes can use |

Invalid fields never fail a command. Each field is validated on its own, and a bad value is dropped with a warning. A file that cannot be read or is not valid YAML is ignored with a warning, except by `openspec validate`, which exits 1 so CI catches it.

Two fields are validated strictly instead: [`lifecycle`](#p-configuration-config-yaml--validation) and [`presets`](#p-configuration-config-yaml--presets).

What to write in these fields is covered in [Project configuration](#p-project-config).

<a id="p-configuration-config-yaml--schema"></a>

#### schema

The workflow schema every change in this project follows. Valid values are `spec-driven` or a schema name the project defines. Run [`openspec schemas`](#p-cli--openspec-schemas) to list the available schema names.

<a id="p-configuration-config-yaml--context"></a>

#### context

Free text injected into every artifact's instructions and supplied to apply and archive. The limit is 50KB, and a larger value is ignored with a warning.

<a id="p-configuration-config-yaml--rules"></a>

#### rules

Extra rules for one artifact, added to the schema's built-in guidance:

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
```

Artifact IDs are not restricted to the built-in names, so artifacts from custom schemas work as keys.

<a id="p-configuration-config-yaml--operations"></a>

#### operations

Advisory guidance for how apply and archive work is conducted, separate from artifact rules:

```yaml
operations:
  apply:
    guidance:
      - Keep test summaries concise
```

Only `apply` and `archive` are read.

<a id="p-configuration-config-yaml--store"></a>

#### store

A store id used as the OpenSpec root, consulted only when this openspec/ directory is config-only (no specs/ or changes/). It is a fallback, never an override. The full ladder is [Root resolution](#p-stores--where-artifacts-get-created-when-using-stores).

The value is a store id, or a map:

```yaml
store:
  id: team-plans
  checkout: dedicated
```

| Key | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | Yes | The store id. |
| `checkout` | `shared` or `dedicated` | No | Which checkout of the store this project uses. Default `shared`. |

- **`shared`**: use the registered checkout (default). A plain `store: team-plans` means the same.
- **`dedicated`**: use a checkout bound to this project with [`openspec store bind`](#p-cli--openspec-store-bind).

Unknown keys or checkout values are invalid. Older CLI versions do not support the map form.

See [Using stores with Git worktrees](#p-stores--using-stores-with-git-worktrees) for setup and troubleshooting.

<a id="p-configuration-config-yaml--references"></a>

#### references

Store ids whose specs this project's work draws on. An index of each store's specs (id, summary, fetch command) is added to instructions output. Spec content is never inlined, and root resolution is never affected. An entry is a store id or a map with `id` and an optional `remote` clone source:

```yaml
references:
  - platform-specs
  - id: billing-specs
    remote: git@github.com:acme/billing-specs.git
```

<a id="p-configuration-config-yaml--skillsscope"></a>

#### skillsScope

`skillsScope: project` records that your team keeps OpenSpec's skills in this repo. `openspec update` writes it when you choose **Keep in this project**, and it stops asking once the file is committed and pulled. To move the repo to the [global skills](#p-setup--move-an-existing-project-to-the-global-skills) later, run `openspec init --scope global`, which also removes this line. Removing the line by hand moves nothing: update asks the question again.

<a id="p-configuration-config-yaml--lifecycle"></a>

#### lifecycle

Named agent actions (`actions`) and the hooks they attach to (`triggers`). OpenSpec returns the matching actions to the skills and commands that ask for a hook, and runs nothing itself. What these actions are for is covered in [Lifecycle actions](#p-lifecycle-actions).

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

`lifecycle` accepts only the keys `actions` and `triggers`. Both are optional.

<a id="p-configuration-config-yaml--actions"></a>

##### actions

A map from action id to action. An action id is kebab-case (`check-requirements`).

| Key | Contract |
| --- | --- |
| `instructions` | Required. A non-empty string the agent follows. |
| `title` | Optional. A non-empty string the agent shows when it offers the action. Default: the action id. |
| `description` | Optional. A non-empty string shown with the title. |

<a id="p-configuration-config-yaml--triggers"></a>

##### triggers

A list. Each trigger attaches one action to one hook.

| Key | Contract |
| --- | --- |
| `on` | Required. A hook name: a built-in hook, or a custom hook. |
| `action` | Required. An action id from `lifecycle.actions`. |
| `mode` | Required. `suggest` (offer and wait for the user's answer, then follow only if they accept) or `auto` (follow without asking). |

The built-in hooks are `change.create.before`, `change.create.completed`, `change.apply.before`, `change.apply.completed`, `change.archive.before`, and `change.archive.completed`. A custom hook is `custom.` followed by dot-separated kebab-case segments, such as `custom.security-review.completed`.

Actions at one hook keep the order of their triggers. One action can have triggers on several hooks.

<a id="p-configuration-config-yaml--validation"></a>

##### Validation

Any of these makes the whole `lifecycle:` block invalid:

- `lifecycle:` written more than once at the top level of the file
- A YAML alias inside `lifecycle:` that can't be loaded, such as `*missing`
- An unknown key at any level, including future fields such as `command:`
- `policy` on a trigger, which is not supported yet
- A duplicate action id, including a duplicate YAML key
- Two triggers with the same `on` and `action`
- A trigger missing `on`, `action`, or `mode`
- A trigger whose `action` names no action in `lifecycle.actions`
- A `mode` other than `suggest` or `auto`
- Missing or empty `instructions`, or an empty `title` or `description`
- An action id that isn't kebab-case
- A hook name that isn't built in and doesn't start with `custom.`, or a malformed custom hook (`custom.`, `custom..foo`, `custom.Foo`)

An invalid block loads no actions:

- `openspec lifecycle actions` exits 1 and lists each problem.
- `openspec validate --all` reports the problems on a failing `config/lifecycle` item and exits 1.
- `openspec instructions create`, `openspec instructions apply --change <id>`, and `openspec instructions archive --change <id>` report the invalid block and still exit 0. With `--json`, they return `lifecycleError` in place of `lifecycle` and leave the rest of the output unchanged. In text mode, they print the problems under `### Lifecycle Config Error`.

Commands that do not use lifecycle configuration (such as `openspec list`, `openspec status`, `openspec archive`, and artifact-specific `openspec instructions <artifact> --change <id>`) ignore the `lifecycle:` block, valid or not.

<a id="p-configuration-config-yaml--stores"></a>

##### Stores

For a project whose root is a [store](#p-stores), `lifecycle:` is read from the store's `openspec/config.yaml` only. Repo and store configs are never merged.

A repo `config.yaml` that selects the store with `store:` can't carry `lifecycle:`. A block there is reported as invalid, with a message to move it into the store's config.

<a id="p-configuration-config-yaml--presets"></a>

#### presets

The presets this project's changes can use. What presets are for is covered in [Presets](#p-presets).

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd, lightweight-tdd]
  - path: ../../my-presets
    use: [experimental]
```

Each entry is one preset collection, from a git repo or a local folder:

| Key | Contract |
| --- | --- |
| `repo` | Required for a git repo. An HTTPS URL with no username or password, or an SSH URL with no password. |
| `sha` | Required for a git repo. The full hash of the commit to use. |
| `path` | Required for a local folder. The folder's absolute path, or its path from the folder that holds `config.yaml`. |
| `use` | Required. The names of the presets to link, at least one. |

The first preset in the list is the default for new changes.

A name must match its file in the preset collection's `presets/` folder exactly, including capital letters. Two presets with the same name can't be linked.

<a id="p-configuration-config-yaml--preset-files"></a>

##### Preset files

A preset is `presets/<name>.yaml` in a preset collection. It can set these fields:

| Key | Contract |
| --- | --- |
| `schema` | Required. The name of a schema in the preset collection's `schemas/` folder, or of a built-in schema. If both have that name, the preset collection's is used. |
| `context`, `rules`, `operations`, `lifecycle` | Optional. Same as in `config.yaml`. |

Any other field is an error.

<a id="p-configuration-config-yaml--downloads"></a>

##### Downloads

OpenSpec uses Git to download each commit once, into a `presets` folder in its data directory:

| Platform | Folder |
| --- | --- |
| macOS, Linux | `~/.local/share/openspec/presets/` |
| Windows | `%LOCALAPPDATA%\openspec\presets\` |

If `XDG_DATA_HOME` is set, the folder is `$XDG_DATA_HOME/openspec/presets/` on every platform. You can delete it at any time.

<a id="p-configuration-config-yaml--errors"></a>

##### Errors

A problem with any linked preset stops commands that use the project, until you fix it or remove the link. That includes a value in a preset that OpenSpec would ignore with a warning in `config.yaml`, such as `rules` that aren't a list. With `--json`, the error's `code` starts with `preset_`. `openspec init`, `openspec update`, and `openspec doctor` still run.

<a id="p-configuration-config-yaml--stores-1"></a>

##### Stores

For a project whose root is a [store](#p-stores), `presets` is read from the store's `openspec/config.yaml`. A repo `config.yaml` that selects the store with `store:` can't set `presets`.

<a id="p-configuration-config-yaml--example"></a>

### Example

A filled-in config.yaml:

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

### Legacy names

`openspec/config.yml` is read as an alias when `config.yaml` does not exist. When both files exist, `config.yaml` wins and `config.yml` is ignored. `openspec init` creates `config.yaml`.

---

<a id="p-configuration-change-metadata"></a>

## Change metadata (.openspec.yaml)

> The supported fields and validation rules for the metadata stored with each change.

<a id="p-configuration-change-metadata--location"></a>

### Location

Each change keeps its metadata at `openspec/changes/<change-name>/.openspec.yaml`, next to its artifacts. Creating a change writes the file with `created` and either `schema` or `preset` filled in.

<a id="p-configuration-change-metadata--fields"></a>

### Fields

| Key | Type | Required | Effect |
| --- | --- | --- | --- |
| `schema` | string | Unless `preset` is set | The workflow schema this change follows |
| `preset` | string | No | The preset this change uses, in place of a schema |
| `created` | string, YYYY-MM-DD | No | Records the date the change was created |
| `goal` | string | No | Records what the change sets out to do |
| `affected_areas` | list of strings | No | Records the areas the change expects to touch |
| `initiative` | map: `store` and `id` | No | Records the initiative this change belongs to |
| `skip_specs` | boolean | No | Declares the change makes no spec deltas, so zero deltas validate |
| `retire_capabilities` | boolean | No | Authorizes archive to delete a capability this change empties |

<a id="p-configuration-change-metadata--schema"></a>

#### schema

The workflow schema this change follows. It is set when the change is created and wins over the project config, so a change keeps its schema even if `openspec/config.yaml` changes afterwards. Run [`openspec schemas`](#p-cli--openspec-schemas) to list the available schema names.

<a id="p-configuration-change-metadata--preset"></a>

#### preset

The name of the [preset](#p-presets) this change uses. The change gets its schema from the preset, so `schema` isn't needed. If both are set, `schema` is ignored.

The preset must be linked in `openspec/config.yaml`. If it isn't, commands that work on the change stop with an error.

<a id="p-configuration-change-metadata--initiative"></a>

#### initiative

The initiative this change belongs to, as a store id and an initiative id, both kebab-case:

```yaml
initiative:
  store: platform-specs
  id: unify-billing
```

Keys other than `store` and `id` are rejected. No command reads the link today.

<a id="p-configuration-change-metadata--skip_specs"></a>

#### skip_specs

Declares the change intentionally makes no spec deltas: a pure refactor, tooling, or docs change. With it set, validation accepts zero deltas, and artifacts that would generate spec files count as complete. Setting it while spec files exist under specs/ is a validation error.

<a id="p-configuration-change-metadata--retire_capabilities"></a>

#### retire_capabilities

Authorizes archive to retire a capability. When this change's REMOVED deltas take away the last requirement a capability has, archive deletes that capability's main spec instead of stopping. The flag exists because the deletion is only recoverable from git, so it stays the author's call.

<a id="p-configuration-change-metadata--extension-keys"></a>

#### Extension keys

A top-level key that starts with a lowercase `x-` is yours, for data another tool or your team keeps beside the change, such as a tracker id or an owner:

```yaml
schema: spec-driven
x-tracker: SB-5497
x-jiraKey: ABC-1
x-owner:
  team: payments
```

- **Name**: the lowercase `x-` prefix followed by at least one character, with no whitespace anywhere. Any case or spelling works after the prefix, so `x-jiraKey` and `x-trackerID` qualify. `X-Tracker`, a bare `x-`, and `x- tracker` do not, and are reported as unknown keys.
- **Value**: any YAML value. OpenSpec does not read or validate it, and it changes no behavior.
- **Scope**: top-level only. An `x-` key inside `initiative` is still rejected, like any other key there.
- **Validation**: extension keys are never reported as unknown, so `openspec validate --strict` passes on a change that carries them.
- **Archive**: the file moves with the change unchanged, extension keys included.

<a id="p-configuration-change-metadata--example"></a>

### Example

A filled-in .openspec.yaml:

```yaml
schema: spec-driven
created: 2026-08-14
goal: Add magic-link login to the API
affected_areas:
  - auth
  - api
```

<a id="p-configuration-change-metadata--validation"></a>

### Validation

The file is validated whenever a command writes or reads it. A write that fails validation throws and writes nothing. Reading an existing file fails on invalid YAML, a field that breaks its contract, or a schema name that is not available. A missing file is not an error, and the change is treated as having no metadata.

Unlike [config.yaml](#p-configuration-config-yaml), bad values are never dropped with a warning. A metadata error stops the command.

- **Unknown top-level keys**: OpenSpec ignores them. `status`, `instructions`, `validate`, and `archive` report that they have no effect. JSON output carries the warning in its structured result. [Extension keys](#p-configuration-change-metadata--extension-keys) are not unknown and are never reported.
- **Strict validation**: `openspec validate --strict` treats an unknown-key warning as a failure. A change whose only extra keys are extension keys passes.

---

<a id="p-configuration-config-json"></a>

## CLI settings (config.json)

> Every field of config.json: how the openspec CLI behaves on your machine.

<a id="p-configuration-config-json--location"></a>

### Location

The CLI keeps its machine-level settings at `~/.config/openspec/config.json` on macOS and Linux, and `%APPDATA%\openspec\config.json` on Windows. `$XDG_CONFIG_HOME` wins on every platform when set. The `openspec config` command reads and edits it.

<a id="p-configuration-config-json--fields"></a>

### Fields

| Key | Type | Required | Effect |
| --- | --- | --- | --- |
| `profile` | string: `core` or `custom` | No | Picks the workflow set `openspec init` installs |
| `delivery` | string: `both`, `skills`, or `commands` | No | Retired in 2.0: read, but no longer changes anything |
| `workflows` | list of strings | No | The workflow list a `custom` profile installs |
| `featureFlags` | map: flag → boolean | No | Boolean feature toggles |
| `defaultStore` | string | No | Machine-level fallback store for root resolution |
| `skillsScope` | string: `global` or `project` | No | Where `openspec init` puts skills in a project that has none |
| `openers` | map: tool id → settings | No | The tools worksets open in, and how each is launched |
| `telemetry` | map | No | Telemetry opt-out, anonymous id, and notice-seen state |

<a id="p-configuration-config-json--profile"></a>

#### profile

Which workflow set `openspec init` installs. Defaults to `core`: propose, explore, apply, update, sync, and archive. Setting `custom` installs exactly the `workflows` list instead.

<a id="p-configuration-config-json--delivery"></a>

#### delivery

Retired in OpenSpec 2.0, which installs skills only. The value is still accepted and read, so older configs stay valid, but it no longer changes what `init` and `update` install. Defaults to `skills`. In 1.x it chose between skills, slash commands, or both ([Upgrade to 2.0](#p-upgrade-to-2)).

<a id="p-configuration-config-json--workflows"></a>

#### workflows

The workflows a `custom` profile installs; ignored when the profile is `core`. Valid ids: `propose`, `explore`, `new`, `continue`, `apply`, `update`, `ff`, `sync`, `archive`, `bulk-archive`, `verify`, `onboard`.

<a id="p-configuration-config-json--featureflags"></a>

#### featureFlags

Boolean toggles keyed by flag name, set with `openspec config set featureFlags.<flag> true`. No flag is read by the CLI today.

<a id="p-configuration-config-json--defaultstore"></a>

#### defaultStore

The machine-level fallback store id for root resolution, consulted only when no `--store` flag, local `openspec/`, or project `store:` pointer resolves. The full ladder is [Root resolution](#p-stores--where-artifacts-get-created-when-using-stores).

<a id="p-configuration-config-json--skillsscope"></a>

#### skillsScope

Set `openspec config set skillsScope project` to keep skills in new repos on this machine. The default is `global`. A project that already has skills keeps them. See [setup](#p-setup--install-the-skills-once-for-every-project) to switch a repo.

<a id="p-configuration-config-json--openers"></a>

#### openers

The tools a workset can open in, keyed by tool id. Edit `openers` in the global `config.json` with `openspec config edit` in your terminal.

| Field | Contract |
| --- | --- |
| `style` | `workspace-file` or `attach-dirs`. Required for a new tool; optional for a built-in. |
| `label` | Non-empty string shown in the tool picker. Defaults to the id for a new tool. |
| `command` | Non-empty executable name or path. Defaults to the id for a new tool. Put arguments in `args`, not in this string. |
| `args` | Array of strings passed before the workspace file or attach flags. Defaults to `[]` for a new tool. |
| `attach_flag` | Non-empty string paired with each member path for `attach-dirs`. Defaults to `--add-dir` for a new tool. Ignored for `workspace-file`. |

**Built-in overrides:** `code`, `cursor`, `claude`, and `codex` retain any fields you omit. Setting `args` replaces the entire argument list; `[]` clears it.

**Launch styles:** `workspace-file` passes the generated `.code-workspace` path to the executable. `attach-dirs` passes one flag/path pair per member, including the primary member.

**Availability:** `attach-dirs` openers, including Claude Code and Codex, are disabled by default. You cannot select or save them with `--tool`, and OpenSpec refuses to open a workset that already names one. Configuration overrides do not enable the `attach-dirs` launch style.

**Validation:** unknown fields, invalid types, and a new tool without `style` fail when a workset command reads the opener table.

This example adds VS Code Insiders and passes `--new-window` whenever the built-in VS Code opener launches:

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

The corresponding `code-insiders` or `code` executable must be installed and available on `PATH`.

<a id="p-configuration-config-json--telemetry"></a>

#### telemetry

The CLI stores your anonymous id and whether the first-run notice was shown. Set `telemetry.enabled` to `false` to disable telemetry. You can also opt out with `OPENSPEC_TELEMETRY=0` or `DO_NOT_TRACK=1` in your environment.

<a id="p-configuration-config-json--example"></a>

### Example

A filled-in config.json:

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

## Supported tools

> Which AI coding tools OpenSpec supports, and how to invoke each one's skills.

Every tool in the matrix runs the same OpenSpec workflows, installed as skills. Earlier
versions also wrote command files. [Upgrade to 2.0](#p-upgrade-to-2) covers what
happens to them.

<a id="p-supported-tools--where-skills-go"></a>

### Where skills go

New projects use machine-wide skills by default. With `--scope project`, the installer writes to `.agents/skills/` and gives tools that need their own folder a link or copy of each skill.

A project set up for Claude Code, Cursor, and Codex:

```
my-project/
├── .agents/skills/
│   ├── .openspec-target           the tools set up here, one per line
│   └── openspec-propose/SKILL.md  the one copy every tool reads
└── .claude/
    └── skills/openspec-propose    link to ../../.agents/skills/openspec-propose
```

Cursor and Codex read `.agents/skills/` themselves, so they need nothing else.

Project installs leave `skills-lock.json` alone.

`.openspec-target` is how `openspec update` knows which tools are set up and what is OpenSpec's. Each line is one of:

| Line | Meaning |
|---|---|
| `<tool>` | A tool set up in this project, such as `cursor`. |
| `<tool> own-files` | OpenSpec gave the tool links in its own folder, such as `claude own-files`. Delete that folder and `update` removes the tool. |

Vercel’s `skills` package places the skills in the folders each agent reads. Windows project installs use copies. Run `openspec init --help` for the full list, including tools such as AiderDesk (`aider-desk`). Existing OpenSpec IDs still work: use `claude` for Claude Code and `windsurf` for Devin Desktop.

With global scope, tools share `~/.agents/skills/` or read from their own global skills folder. Eve and PromptScript need project scope.

For a tool outside the installer’s list, use `--tools agents` or the tool’s existing OpenSpec ID. Veai reads the universal folder in either scope. GigaCode documents the project folder. For EasyCode, keep working per-skill links or [link the skills](#p-supported-tools--link-another-tool) into its own folder.

<a id="p-supported-tools--support-matrix"></a>

### Support matrix

Invocations are shown for the apply workflow. Every workflow follows the same shape.
The id goes to `openspec init --tools <id>` to skip the picker ([CLI](#p-cli)).

| Tool | `--tools` id | Skills | Skill invocation |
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

- **Skill invocation**: whether a tool registers skills as typed entries is the tool's
  own behavior. The column shows the spelling OpenSpec uses in generated files and in
  the hint init prints. Check your tool's docs if typing it does nothing.

<a id="p-supported-tools--link-another-tool"></a>

### Link another tool

A tool that reads `.agents/skills/` needs nothing: pick `agents` at init ([Other / Universal](#p-supported-tools--other--universal-shared-agents-skills)). A tool that reads only its own folder can be pointed at the shared copy with one link. In your terminal, from the project root:

```bash
mkdir -p .mytool
ln -s ../.agents/skills .mytool/skills
```

On Windows, in Command Prompt:

```
mkdir .mytool
mklink /J .mytool\skills .agents\skills
```

With global skills, make the link in your home folder instead: `ln -s ~/.agents/skills ~/.mytool/skills`.

Replace `.mytool` with your tool's folder. If the tool already has a `skills/` folder of its own, link each skill instead: `ln -s ../../.agents/skills/openspec-propose .mytool/skills/openspec-propose`.

**Committing links**: Git stores links as links. A teammate on Windows should run `git config --global core.symlinks true` (or clone with `git clone -c core.symlinks=true <url>`) and enable Developer Mode so links can be created. Otherwise each link checks out as a small text file, which `openspec update` replaces with a plain copy of the skill. A junction made with `mklink /J` is not committed as a link; recreate it on each machine.

<a id="p-supported-tools--per-tool-notes"></a>

### Per-tool notes

A tool not listed here behaves exactly as its row reads.

<a id="p-supported-tools--amazon-q-developer-retired"></a>

#### Amazon Q Developer (retired)

OpenSpec 2.0 no longer supports Amazon Q Developer: it can't load skills, and AWS is
retiring it in favor of Kiro. `openspec init --tools amazon-q` stops with that
message. In a project set up for it, `openspec update` removes the prompts and skills
OpenSpec wrote in `.amazonq/`, and keeps and lists any you edited. Set up Kiro
instead: `openspec init --tools kiro`.

<a id="p-supported-tools--antigravity"></a>

#### Antigravity

- **Current folder**: Antigravity v1.20.5 and later read workspace skills and
  workflows from `.agents/`.
- **Legacy folder**: after OpenSpec writes replacements, it removes equivalent
  generated files from `.agent/`. Custom files and changed generated files stay in
  `.agent/` for you to review.
- **Shared skills**: Antigravity reads the same `.agents/skills/` copy as every other
  tool. Workflows OpenSpec wrote to `.agents/workflows/` before 2.0 are removed on
  update.
- **Global skills**: for a [machine-wide install](#p-setup--install-the-skills-once-for-every-project),
  the `skills` package keeps Antigravity's skills in `~/.gemini/config/skills/`,
  as links to the shared copy or as copies. `openspec update` keeps them current.

<a id="p-supported-tools--cline"></a>

#### Cline

Skills are the shared copy in `.agents/skills/`. Workflows OpenSpec wrote to
`.clinerules/workflows/` before 2.0 are removed on update; your own rules there are
left alone.

<a id="p-supported-tools--codex"></a>

#### Codex

- **CLI and IDE extension**: mention `$openspec-propose` with your idea, or run
  `/skills` to select the skill. Codex does not recognize `/openspec-propose`
  ([upstream issue](https://github.com/openai/codex/issues/11817)).
- **Desktop app**: open Skills in the sidebar and select `openspec-propose`.
  [OpenAI's skills documentation](https://learn.chatgpt.com/docs/build-skills)
  describes both interfaces.
- **Shared folder**: Codex reads the same `.agents/skills/` copy as every other tool.
  Skills name each other by skill name (`openspec-apply-change`), which Codex
  invokes as `$openspec-apply-change`.
- **Legacy path**: skills installed under `.codex/skills/` by older versions are
  migrated on the next `openspec update`.

<a id="p-supported-tools--deepseek-harness"></a>

#### DeepSeek Harness

- **Project root**: DSH uses the nearest `.git` ancestor, or the current directory
  outside Git. Run `openspec init --tools dsh` there. For a nested OpenSpec project,
  add the absolute path to its `.agents/skills/` directory to DSH's `customSkillDirs`.
  Git-root skills still win if names overlap
  ([upstream discovery rules](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/skill/skill-filesystem)).
- **Old copies**: a `.dsh/skills/` copy from before 2.0 would take precedence over
  `.agents/skills/`. `openspec update` removes untouched ones and reports any you
  changed.

<a id="p-supported-tools--devin-desktop-formerly-windsurf"></a>

#### Devin Desktop (formerly Windsurf)

- **Both agents**: Devin Desktop and Devin Local both run the shared skills.
  Workflows OpenSpec wrote to `.devin/workflows/` before 2.0 are removed on update.
- **Rename**: `--tools windsurf` still resolves to `devin`. A project holding
  OpenSpec files in the legacy `.windsurf/` folder is offered the move on the next
  `openspec update`.

<a id="p-supported-tools--github-copilot"></a>

#### GitHub Copilot

- **Skills**: Copilot loads `.agents/skills/openspec-*/SKILL.md`. Invoke a skill as
  `/openspec-<skill>`. In the CLI, if a skill disappears while its file still exists,
  run `/skills reload`, then `/skills info openspec-propose` to confirm discovery. In
  an IDE, restart it.
- **Old prompt files**: the `.github/prompts/opsx-*.prompt.md` files OpenSpec wrote
  before 2.0 are removed on update.

<a id="p-supported-tools--gsd"></a>

#### GSD

- **Project skills**: GSD reads OpenSpec workflows from
  [`.agents/skills/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/skills.md).
- **Invocation**: ask GSD to use the `openspec-<workflow>` skill. GSD can also select
  a matching skill through its skill discovery setting.
- **No subagent files**: [`.gsd/agents/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/subagents.md)
  contains GSD subagent definitions. OpenSpec does not write workflow skills there.

<a id="p-supported-tools--hermes-agent"></a>

#### Hermes Agent

OpenSpec links each skill into the project's `.hermes/skills/` folder. Hermes
v2026.6.5 and later load that folder once you trust the repo: run
`hermes skills trust` inside the project. Until then, Hermes shows a notice that it
found project skills but did not load them. On older versions, add the project's
`.hermes/skills/` folder to `skills.external_dirs` in `~/.hermes/config.yaml`
instead. Init prints this reminder after install.

<a id="p-supported-tools--minimax-code"></a>

#### MiniMax Code

Project installs use `.minimax/skills/`. Global installs use `~/.minimax/skills/`.

<a id="p-supported-tools--warp"></a>

#### Warp

- **What OpenSpec claims**: nothing in `.warp/`. Warp settings and `WARP.md` are not
  created or edited.

<a id="p-supported-tools--other--universal-shared-agents-skills"></a>

#### Other / Universal (shared `.agents` skills)

- **When it fits**: any tool that reads the shared `.agents/skills/` folder,
  including tools with no row in the matrix. It is the entry to pick when your
  assistant is not listed. The init picker's search box finds it by `universal`,
  `other`, `generic`, `custom`, `proprietary`, `unlisted`, `unsupported`,
  `vendor-neutral`, or `agents.md`.
- **Alongside other tools**: every tool reads this one skill tree. `.openspec-target`
  lists the tools set up in the project. To remove a tool, delete its folder (or, for a tool
  with no folder of its own, its line in `.openspec-target`).
- **Custom skills**: choose a name distinct from OpenSpec's built-in skills. Update replaces built-ins with the instructions for the running CLI’s version and leaves separately named skills alone.
- **`AGENTS.md`**: not created or edited. The target is the `.agents/` folder, not
  the file.

---

<a id="p-glossary"></a>

## Glossary

> Every OpenSpec term, one line each.

OpenSpec reuses words that mean something else in git, CI, and agent tooling. Each row gives the OpenSpec meaning. The last column links to more detail where available.

| Term | Definition | More |
|---|---|---|
| **Apply** | Implement the tasks in a change proposal. Skill: `openspec-apply-change`. | [Apply a change](#p-skills--openspec-apply-change) |
| **Archive** | Complete a change proposal: merge its deltas into the main specs and move its folder to `openspec/changes/archive/`. | [Quickstart](#p-quickstart) |
| **Artifact** | A planning document inside a change proposal: `proposal.md`, delta specs, `design.md`, `tasks.md`. Not a build output. | [Artifacts](#p-schemas-spec-driven--artifacts) |
| **Capability** | One behavior area of your system. Each has one spec at `openspec/specs/<capability>/spec.md`. | [Capabilities](#p-schemas-spec-driven--proposalmd) |
| **Change proposal** | One unit of work: a folder under `openspec/changes/<name>/` holding its planning artifacts. Often shortened to "change". Not a git commit. | [Propose](#p-quickstart--step-2-propose) |
| **Command** | In OpenSpec 1.x, a typed entry point for a workflow (`/opsx:propose`, `/opsx-propose`). OpenSpec 2.0 installs skills only. | [Supported tools](#p-supported-tools) |
| **Continue** | Create the next planning artifact for an existing change proposal. Skill: `openspec-continue-change`. | [Skills](#p-skills) |
| **Delivery** | In 1.x, how workflows were installed: as skills, commands, or both. Retired in 2.0. | [Upgrade to 2.0](#p-upgrade-to-2) |
| **Delta spec** | A spec inside a change proposal listing only what changes, under `ADDED`, `MODIFIED`, `REMOVED`, and `RENAMED` headers. | [Delta specs](#p-schemas-spec-driven--delta-specs-specmd) |
| **Explore** | Think an idea through with the agent before proposing. Writes no code. Skill: `openspec-explore`. | [Explore an idea](#p-skills--openspec-explore) |
| **Fast-forward** | Create a change proposal with every planning artifact in one pass, ready to implement. Skill: `openspec-ff-change`. Not a git fast-forward. | [Skills](#p-skills) |
| **Legacy workflow** | The pre-OPSX `/openspec:*` commands. |  |
| **Loop** | The cycle a change proposal moves through: explore, propose, review, apply, archive. | [Quickstart](#p-quickstart) |
| **Main specs** | The `openspec/specs/` tree: the current, agreed behavior of your system. Archiving merges deltas into it. A capability with no spec yet gets one from its `ADDED` requirements. | [Archive](#p-quickstart--step-5-archive) |
| **OpenSpec root** | The `openspec/` tree a command resolves to and operates on: your repo's, or a store's. | [Stores](#p-stores--where-artifacts-get-created-when-using-stores) |
| **OPSX** | The current OpenSpec workflow system. Its 1.x commands used the `/opsx:` prefix. |  |
| **Preset** | A shared OpenSpec setup that a project links: a schema, plus any context, rules, guidance, and lifecycle actions. | [Presets](#p-presets) |
| **Preset collection** | A git repo or folder that holds presets and the schemas they use. | [Presets](#p-presets) |
| **Profile** | Which workflows init installs: `core` or `custom`. | [Profiles](#p-profiles) |
| **Propose** | Create a change proposal and generate all its planning artifacts in one step. Skill: `openspec-propose`. | [Quickstart](#p-quickstart) |
| **Registry** | The machine-level list of registered stores, in `registry.yaml`. Not a package registry. | [CLI](#p-cli--openspec-store) |
| **Requirement** | One behavior the system must have, written with SHALL: `### Requirement:` in a spec. | [Delta specs](#p-schemas-spec-driven--delta-specs-specmd) |
| **Scenario** | A testable example under a requirement, in WHEN/THEN form. | [Delta specs](#p-schemas-spec-driven--delta-specs-specmd) |
| **Schema** | The definition of which artifacts a change proposal produces, and in what order. Not JSON Schema. | [Schemas](#p-schemas-index) |
| **Skill** | A workflow's instructions, installed where your AI tool reads them (`.agents/skills/`, ...). | [Skills](#p-skills) |
| **Spec** | A file describing how one capability behaves today, at `openspec/specs/<capability>/spec.md`. | [Archive](#p-quickstart--step-5-archive) |
| **spec-driven** | The default schema: proposal, then delta specs, then design, then tasks. | [spec-driven](#p-schemas-spec-driven) |
| **Store** | A standalone OpenSpec repo registered on your machine, for planning that spans repositories. Not a data store. | [Stores (beta)](#p-stores) |
| **Sync** | Merge implemented deltas into the main specs without archiving. Skill: `openspec-sync-specs`. | [Skills](#p-skills) |
| **Template** | The starting content a schema gives each artifact. | [Schemas](#p-customize-schemas) |
| **Update** | As a skill (`openspec-update-change`): revise a change proposal's planning artifacts. As a CLI command (`openspec update`): refresh OpenSpec's installed files. | [Update a change](#p-skills--openspec-update-change), [CLI](#p-cli) |
| **Verify** | Check the implementation matches a change proposal's artifacts before archiving. Skill: `openspec-verify-change`. | [Skills](#p-skills) |
| **Workflow** | A named OpenSpec action (propose, apply, archive, ...), installed into your AI tool as a skill. | [Set up your project](#p-setup) |
| **Workset** | A personal, local group of folders opened together in one tool. Not a store, and nothing is shared. | [Worksets (beta)](#p-worksets) |

---

<a id="p-upgrade-2-1"></a>

## Upgrade to 2.1

> OpenSpec 2.1 supports global skills for coding agents. What changes, and what to do about it.

**In short:** OpenSpec can now install its skills globally, so every project on your machine uses the same ones. To upgrade, update the CLI and run `openspec update` in each repo. It asks one question, and nothing changes until you answer.

<a id="p-upgrade-2-1--whats-changing"></a>

### What’s changing

As more teams adopt Vercel’s `skills` installer, it’s becoming a common way to install skills across coding tools. OpenSpec is adopting it too, so we can spend less time maintaining installer code and more time improving the skills themselves.

Moving to Vercel’s installer gives OpenSpec native support for **global skill installation**. Your coding agent can use the same OpenSpec skills across projects.

<a id="p-upgrade-2-1--what-youll-see"></a>

### What you’ll see

The next time you run `openspec update` in a repo that has its own OpenSpec skills, you’ll see this choice:

```text
Where should OpenSpec keep this project’s skills?

❯ Keep in this project   Keep the skills in this repo.
  Switch to global       Install the skills globally, for every project on this machine.
```

Nothing changes until you choose. In CI or from an agent there is no question: update refreshes the skills where they are.

<a id="p-upgrade-2-1--keep-in-this-project"></a>

### Keep in this project

Press Enter. The skills stay in your repo.

1. Commit `openspec/config.yaml`. It records your choice, so your teammates aren’t asked.

Choose this if GitHub’s hosted Copilot agent reads the skills from the repo. You can switch later with `openspec init --scope global`.

<a id="p-upgrade-2-1--switch-to-global"></a>

### Switch to global

We recommend this for most teams. The skills are installed globally on your machine, and the copies in the repo are removed.

1. Commit the removed files.
2. Each teammate pulls, runs `openspec update`, and answers **Yes** when it offers to set up skills on their machine.

In a script, run `openspec init --tools <ids>` in place of step 2. Upgrade everyone’s CLI before you switch a repo: earlier versions only know project skills.

<a id="p-upgrade-2-1--if-a-script-sets-up-your-repos"></a>

### If a script sets up your repos

In 2.0, `openspec init --tools claude` in a new repo wrote the skills into that repo. It now installs them globally. To keep them in your project repo, add `--scope project`:

```bash
openspec init --scope project --tools claude
```

<a id="p-upgrade-2-1--before-you-update"></a>

### Before you update

- **Edited a built-in skill?** Update replaces the built-in skill folders. Save your edits first, along with any file you added inside one. `openspec update --dry-run` shows what will change.
- **Already ran `npx skills add`?** Keep that install and run `openspec update`.

Coming from 1.x? [Upgrade to 2.0](#p-upgrade-to-2) covers the rest.

---

<a id="p-upgrade-to-2"></a>

## Upgrade to 2.0

> What changes in OpenSpec 2.0, and how to move a project over.

Already on 2.0? [Upgrade to 2.1](#p-upgrade-2-1) is the short page you need.

To upgrade from 1.x, update the CLI, then run `openspec update` in each project. OpenSpec refreshes its built-in skills and removes old generated commands. It keeps command files you edited.

> [!WARNING]
> `update` replaces each built-in skill folder in `.agents/skills/` whole and keeps no copy. An edit you made inside one, and any file you added to it, is removed without a message. Save them first: [Skills you customized](#p-upgrade-to-2--skills-you-customized). `openspec update --dry-run` shows what will change.

<a id="p-upgrade-to-2--what-changes"></a>

### What changes

| | 1.x | 2.0 |
|---|---|---|
| Where skills live | A copy in each tool's own folder | One copy in `.agents/skills/`, with links for tools that need them |
| Command files (`/opsx:propose`) | Installed beside the skills | Gone. Use the skills, which do the same work |
| The `delivery` setting | Skills, commands, or both | Retired: everything is skills |
| Amazon Q Developer | Prompt files and skills | Retired: it can't load skills. `update` removes its OpenSpec files; use Kiro |

[Supported tools](#p-supported-tools--where-skills-go) shows the new layout and which tools get links.

<a id="p-upgrade-to-2--upgrade-a-project"></a>

### Upgrade a project

Commit your work first, so you can go back to it. That commit is also the only copy of any edit you made inside a skill in `.agents/skills/`. `git stash` can't hold the upgrade itself, because git can't stash a folder that became a link.

**1. Update the CLI** the way you installed it ([Updating](#p-installation--updating)).

**2. Run update in each project.** In your terminal:

```bash
openspec update
```

In a terminal it asks where to keep the skills. [Upgrade to 2.1](#p-upgrade-2-1) covers both answers.

**3. Commit the result.**

Running `update` again changes nothing.

<a id="p-upgrade-to-2--what-update-does"></a>

### What update does

- **Project skills**: the installer writes to `.agents/skills/` and places each skill where the chosen tools can read it. On Windows it uses copies.
- **Old skill copies**: the copies earlier versions wrote into each tool's folder are removed.
- **Command files**: the command files earlier versions generated are removed.
- **Old commands you edited**: update keeps them and lists them for review.
- **Skills OpenSpec installs**: refreshed in place, as every 1.x update did. An edit inside one is replaced.
- **Links**: never followed out of the project.
- **Global skills**: updated only if the project uses global skills.
- **Other changes outside the project**: `update` may change your global config and list of known projects. It removes old OpenSpec prompts in `~/.codex/prompts/` only with `--force` or your confirmation.

<a id="p-upgrade-to-2--old-commands-and-their-skills"></a>

### Old commands and their skills

Each 1.x command has a skill with the same instructions:

| 1.x command | 2.0 skill |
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

You can also ask for the work ("propose a change to add dark mode"). To invoke a skill by name, type `/openspec-propose` in Claude Code and most other tools, or `$openspec-propose` in Codex. [Supported tools](#p-supported-tools--support-matrix) lists the spelling for each tool.

<a id="p-upgrade-to-2--command-files-you-edited"></a>

### Command files you edited

`update` removes only command files that match what OpenSpec generated. It keeps one you changed and lists it:

```
Kept 1 command file that does not match what OpenSpec generated (likely edited):
  .claude/commands/opsx/apply.md
Move anything worth keeping into the skill, then delete by hand.
```

Your tool may still show a kept file as a command. Delete it once you've moved what you need.

A project set up before 1.0 has older files, such as `.claude/commands/openspec/`. When they're unchanged from an earlier release, `update` removes them without asking. Otherwise it asks first, and a non-interactive run leaves them alone. With `--force` it removes them without asking, edited or not, so back them up first.

<a id="p-upgrade-to-2--skills-you-customized"></a>

### Skills you customized

Save edits to built-in skills before updating, along with any file you added inside a built-in skill folder. OpenSpec replaces each of those folders with the instructions for your CLI’s version.

To keep a customization across updates, put it somewhere `update` doesn't write:

- **Project instructions**: `context` and `rules` in `openspec/config.yaml` give the agent your instructions without editing a skill ([Project config](#p-project-config)).
- **A skill of your own**: a skill with a different name from any built-in, such as `.agents/skills/team-propose/`. `update` never touches it.

<a id="p-upgrade-to-2--set-up-windows-for-committed-links"></a>

### Set up Windows for committed links

The links are committed like any other file. A teammate on Windows needs two settings to check them out as links:

**1. Turn on links in git.** In your terminal:

```bash
git config --global core.symlinks true
```

Or clone with `git clone -c core.symlinks=true <url>`.

**2. Turn on Developer Mode** in Windows settings, so links can be created.

Without these, each link checks out as a small text file. `openspec update` replaces it with a plain copy of the skill.

<a id="p-upgrade-to-2--link-a-tool-that-openspec-doesnt"></a>

### Link a tool that OpenSpec doesn't

Most tools read `.agents/skills/` directly. If yours reads only its own folder, [Link another tool](#p-supported-tools--link-another-tool) shows the one command to point it at the shared copy.

<a id="p-upgrade-to-2--teams-on-mixed-versions"></a>

### Teams on mixed versions

Upgrade the team’s CLIs before switching a repo to global skills. Earlier CLIs only understand project skills. If teammates run different releases against the same installed skills, each update restores the instructions from that CLI’s own version.

<a id="p-upgrade-to-2--skills-you-already-installed-globally"></a>

### Skills you already installed globally

**Installed the official skills with `npx skills add`?** Keep that install and run `openspec update`. It refreshes the built-in workflows for your profile.

**Set up global skills by hand?** Save any edits and move custom skills to their own names. Remove any links you made from the repo to your home folder before switching. Use `openspec init --scope global --tools <id>` to set up the tool’s supported paths.

<a id="p-upgrade-to-2--stay-on-1x"></a>

### Stay on 1.x

You don't have to upgrade yet. 1.x keeps working as it is. Pin it the way you installed it.

On npm, in your terminal:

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

With the standalone install, name the release ([Install options](#p-installation--install-options)):

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.17.0 sh
```

On Windows (PowerShell):

```powershell
$env:OPENSPEC_VERSION = 'v1.17.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

When `openspec update` offers to upgrade the CLI, decline. To stop the offer, set `OPENSPEC_NO_UPDATE_CHECK=1`.

---

<a id="p-community"></a>

## Community

> Discover workflows and tools built by the OpenSpec community.

These schemas and projects are independently maintained and are not endorsed by OpenSpec. See each repository for setup and support.

<a id="p-community--custom-schema-examples"></a>

### Custom schema examples

Try a schema by following its repository's installation instructions. See [Schemas](#p-customize-schemas) to learn how to create and share your own.

| Schema | What it adds |
|---|---|
| [intent-driven](https://github.com/intent-driven-dev/openspec-schemas/tree/main/openspec/schemas/intent-driven) | Captures change intent and records architectural decisions as ADRs. |
| [nanopm](https://github.com/nmrtn/nanopm/tree/main/openspec-schema) | Feeds product audits, strategy, and PRDs into OpenSpec proposals, designs, and tasks. |
| [epic-driven](https://github.com/IvanFeric/openspec-epic-driven/tree/main/openspec/schemas/epic-driven) | Splits epics into child stories and tracks progress across them. |
| [superpowers-bridge](https://github.com/JiangWay/openspec-schemas/tree/main/superpowers-bridge) | Connects OpenSpec planning artifacts to Superpowers execution skills. |
| [anvil](https://github.com/jikkujoyce/openspec-schemas/tree/main/schemas/anvil) | Adds adversarial review and maps spec scenarios to tests, tracking whether they pass. |
| [egm](https://github.com/lutfi-zain/openspec-schema-egm) | Uses multiple rounds of adversarial review before implementation. |
| [e2e-runbooks](https://github.com/Lukk17/openspec-schemas/tree/master/openspec/schemas/e2e-runbooks) | Defines repeatable end-to-end test runbooks and records each run. |
| [ml-research](https://github.com/idealo/openspec-schemas/tree/main/openspec/schemas/ml-research) | Structures machine learning experiments around evaluation criteria and recorded findings. |
| [secure-by-design](https://github.com/imsatinath/openspec-secure-by-design/tree/main/secure-by-design) | Extends the default workflow with threat modeling, security planning, and vulnerability checks based on the risk of each change. |
| [code-migration](https://github.com/ryukirin/openspec-code-migration/tree/main/skills/migration-setup/schema/code-migration) | Helps migrate legacy systems to a new language or stack while preserving existing behavior. |
| [specwright](https://github.com/sh1ny/specwright/tree/main/schemas/specwright) | Adapts the depth of design and review to the complexity of a change, with tests mapped to requirements. |
| [ks-gated](https://github.com/MiLoe255/ks-kompass/tree/main/schemas/ks-gated) | Requires each change to be classified by criticality and AI delegation level before tasks, and has the agent ask a person to confirm before implementing. |
| [spec-driven-with-beads](https://github.com/mehmood-baryalai/openspec-schemas/tree/main/openspec/schemas/spec-driven-with-beads) | Tracks tasks in Beads (`bd`) and works through them in dependency order, checks spec scenarios before the change is closed, and saves lessons for later sessions. |

<a id="p-community--community-projects"></a>

### Community projects

| Project | What it adds |
|---|---|
| [OpenSpec Workbench](https://github.com/VeryComplexAndLongName/OpenSpec-UI) | Desktop and web UI for running and supervising agents on OpenSpec changes. |
| [openspec-guard](https://github.com/guillaume-flambard/spec-guard) | CLI and GitHub Action that reports which OpenSpec scenarios are covered by Vitest or Jest tests. |
| [rightcommit](https://github.com/rightcommit/rightcommit/blob/main/ADD-OPENSPEC.md) | Run OpenSpec workflows with Claude Code, Codex, or Pi in a self-hosted tool, with optional proposal review. |
| [opsx-board](https://github.com/uzi0espil/opsx-board) | Claude Code dashboard for tracking change progress, token usage, pull requests, and next steps. |
| [SpecTater](https://github.com/morhaf-ko/spectater) | Review OpenSpec artifacts in your browser and send feedback directly to your coding agent. |
| [herdr-openspec](https://github.com/optioni/herdr-openspec) | Terminal dashboard for browsing OpenSpec changes, artifacts, and task progress alongside your agents. |
| [openspec-steward](https://github.com/codecicada/openspec-steward) | Claude Code plugin that automates change workflows and uses CI to detect missing scenarios and spec drift. |
| [living-architecture](https://github.com/MotleyAI/living-architecture) | Claude Code plugin and CLI for planning changes with OpenSpec and checking code against a LikeC4 architecture model. |
| [spec-ctx](https://github.com/sonqh/spec-ctx) | CLI that assigns stable IDs to requirements and scenarios and gives agents the relevant specs for each task. |
| [harness-sample](https://github.com/ccalabro/harness-sample) | Example Python project demonstrating how agents can collaborate while leaving spec approval to humans. |

<a id="p-community--add-a-schema-or-project"></a>

### Add a schema or project

Built something with OpenSpec? We'd love to see it.

To be listed, your schema or project must have a public repository, an open-source license, and documented OpenSpec usage. It must work without a proprietary hosted service; optional hosted offerings are fine.

[Open an issue](https://github.com/Fission-AI/OpenSpec/issues/new/choose) with the name, repository link, license, and one sentence describing what users can do with it. Keep it factual and avoid promotional claims, referral links, and tracking links.

Use the same process to update or remove a listing.

---

## License

MIT License

Copyright (c) 2025 FISSION AI INC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


