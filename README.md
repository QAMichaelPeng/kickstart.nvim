# kickstart.nvim (fengp)

## Introduction

My personal Neovim configuration, built on
[kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim). The config lives
on the `fengp` branch. `master` tracks upstream.

This branch differs from upstream in two ways:

* It is split into modules instead of one `init.lua`.
* It uses [lazy.nvim](https://lazy.folke.io) as the plugin manager and runs on
  Neovim 0.11. Upstream moved to the built-in `vim.pack`, which needs Neovim 0.12.

### Layout

| Path | Contents |
| :--- | :------- |
| `init.lua` | Leader keys, global flags, autocommands, then loads the modules below |
| `lua/options.lua` | Editor options |
| `lua/keymaps.lua` | General keymaps |
| `lua/lazy-bootstrap.lua` | Installs lazy.nvim on first start |
| `lua/lazy-plugins.lua` | The plugin list. Each entry requires a spec from `lua/kickstart/plugins/` |
| `lua/kickstart/plugins/*.lua` | One lazy.nvim spec per plugin or feature |
| `lua/user-methods.lua` | Helpers such as `CopyRelPath()` and the `:FilterImportant` command |
| `snippets/` | LuaSnip snippets for C++, git commits, JSON and TypeScript |

The leader is `,` and the local leader is `<Space>`.

### Plugins

Beyond the kickstart defaults (telescope, LSP, completion, conform,
treesitter, which-key, mini, gitsigns, tokyonight), this branch adds:

* Git: vim-fugitive
* Editing: Comment.nvim, oil.nvim
* Languages: rustaceanvim, nvim-jdtls (Java)
* Tasks and tests: overseer.nvim, neotest
* Diagnostics: trouble.nvim
* Navigation and sessions: spelunk.nvim, auto-session
* AI: GitHub Copilot (copilot.lua), enabled by `vim.g.have_github_copilot` in `init.lua`

To add a plugin, create a spec in `lua/kickstart/plugins/` and add a
`require` line for it in `lua/lazy-plugins.lua`.

### Syncing with upstream

```sh
git fetch upstream
git switch master && git merge --ff-only upstream/master
git switch fengp && git merge master
```

Upstream changes to `init.lua` and `lua/` target `vim.pack` and Neovim 0.12,
so the December 2026 merge kept this branch's versions of those files. Git now
counts those upstream commits as merged. Port any of them by hand after
upgrading to Neovim 0.12.

### Deploying

`~/.config/nvim` is a clone of this repo on `fengp`. To deploy, push `fengp`
to `origin`, then pull there:

```sh
git -C ~/.config/nvim pull --ff-only
```

## Installation

### Install Neovim

This branch needs Neovim 0.11 or later. `:checkhealth kickstart` reports the
version it finds. Most likely, you want to install neovim via a [package
manager](https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package).
If your chosen install method only gives you an older version, find
alternative [installation methods below](#alternative-neovim-installation-methods).

### Install External Dependencies

External Requirements:
- Basic utils: `git`, `make`, `unzip`, C Compiler (`gcc`)
- [ripgrep](https://github.com/BurntSushi/ripgrep#installation),
  [fd-find](https://github.com/sharkdp/fd#installation)
- [tree-sitter CLI](https://github.com/tree-sitter/tree-sitter/blob/master/crates/cli/README.md#installation)
- Clipboard tool (xclip/xsel/win32yank or other depending on the platform)
- A [Nerd Font](https://www.nerdfonts.com/): optional, provides various icons
  - if you have it set `vim.g.have_nerd_font` in `init.lua` to true
- Emoji fonts (Ubuntu only, and only if you want emoji!) `sudo apt install fonts-noto-color-emoji`
- Language Setup:
  - If you want to write Typescript, you need `npm`
  - If you want to write Golang, you will need `go`
  - etc.

> [!NOTE]
> See [Install Recipes](#Install-Recipes) for additional Windows and Linux specific notes
> and quick install snippets

### Install Kickstart

> [!NOTE]
> [Backup](#FAQ) your previous configuration (if any exists)

Neovim's configurations are located under the following paths, depending on your OS:

| OS | PATH |
| :- | :--- |
| Linux, MacOS | `$XDG_CONFIG_HOME/nvim`, `~/.config/nvim` |
| Windows (cmd)| `%localappdata%\nvim\` |
| Windows (powershell)| `$env:LOCALAPPDATA\nvim\` |

`lazy-lock.json` is listed in `.gitignore`. Remove it from there if you want
plugin versions pinned in git (see the
[lazy.nvim lockfile docs](https://lazy.folke.io/usage/lockfile)).

#### Clone the config

<details><summary> Linux and Mac </summary>

```sh
git clone -b fengp https://github.com/QAMichaelPeng/kickstart.nvim.git "${XDG_CONFIG_HOME:-$HOME/.config}"/nvim
```

</details>

<details><summary> Windows </summary>

If you're using `cmd.exe`:

```
git clone -b fengp https://github.com/QAMichaelPeng/kickstart.nvim.git "%localappdata%\nvim"
```

If you're using `powershell.exe`

```
git clone -b fengp https://github.com/QAMichaelPeng/kickstart.nvim.git "${env:LOCALAPPDATA}\nvim"
```

</details>

### Post Installation

Start Neovim

```sh
nvim
```

That's it! lazy.nvim installs itself and every plugin on first start. Use
`:Lazy` to view plugin status and `:Lazy update` to update plugins. Hit `q` to
close the window.

#### Read The Friendly Documentation

Start with `init.lua` and `lua/lazy-plugins.lua`, then the specs in
`lua/kickstart/plugins/`. Their comments explain each option and plugin.

> [!NOTE]
> For more information about a particular plugin check its repository's documentation.


### Getting Started

[The Only Video You Need to Get Started with Neovim](https://youtu.be/m8C0Cq9Uv9o)

### FAQ

* What should I do if I already have a pre-existing Neovim configuration?
  * You should back it up and then delete all associated files.
  * This includes your existing init.lua and the Neovim files in `~/.local`
    which can be deleted with `rm -rf ~/.local/share/nvim/`
* Can I keep my existing configuration in parallel to kickstart?
  * Yes! You can use [NVIM_APPNAME](https://neovim.io/doc/user/starting.html#%24NVIM_APPNAME)`=nvim-NAME`
    to maintain multiple configurations. For example, you can install the kickstart
    configuration in `~/.config/nvim-kickstart` and create an alias:
    ```
    alias nvim-kickstart='NVIM_APPNAME="nvim-kickstart" nvim'
    ```
    When you run Neovim using `nvim-kickstart` alias it will use the alternative
    config directory and the matching local directory
    `~/.local/share/nvim-kickstart`. You can apply this approach to any Neovim
    distribution that you would like to try out.
* What if I want to "uninstall" this configuration:
  * Remove your config directory and local data directory (for example,
    `~/.config/nvim` and `~/.local/share/nvim`). lazy.nvim keeps its plugins
    in `~/.local/share/nvim/lazy`.
* Why is this config split into many files when upstream kickstart is one file?
  * Upstream keeps `init.lua` in one file as a teaching tool. This branch
    splits it into modules, in the style of
    [kickstart-modular.nvim](https://github.com/dam9000/kickstart-modular.nvim),
    so each plugin's config is easy to find.

### Install Recipes

Below you can find OS specific install instructions for Neovim and dependencies.

After installing all the dependencies continue with the [Install Kickstart](#install-kickstart) step.

#### Windows Installation

<details><summary>Windows</summary>
<details><summary>Chocolatey Install</summary>

Install [chocolatey](https://chocolatey.org/install)
Either follow the instructions on the page or use `winget`,
Run in cmd as **admin**:
```
winget install --accept-source-agreements chocolatey.chocolatey
```
</details>

With _Chocolatey_ already installed, use the below. See additional detail for minimal installs or non standard installs.
```
choco install -y neovim git ripgrep wget fd unzip gzip tree-sitter visualstudio2026buildtools visualstudio2026-workload-vctools mingw make
```
<details><summary>Windows Detail</summary>
<details><summary>General Dependencies</summary>

```
choco install -y neovim git ripgrep wget fd unzip gzip tree-sitter
```
</details>
<details><summary>Windows Microsoft C++ Build Tools</summary>

The tools are required by the `tree-sitter` command line tool which is used by the `nvim-treesitter` plugin. This is the recommended way for a typical Windows install outside of _MSYS2_ , _Git Bash_, etc.

The below installs the base build tools and the [_Microsoft_](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-build-tools?view=visualstudio) recommended _Visual C_ workload and components. Installing it this way is recommended by the _Chocolatey_ package maintainer and allows for easier upgrades, etc. The dependency requires the compiler ( e.g. `cl.exe` ) and header files like `stdlib.h` in the _Windows_ SDK.
```
choco install -y visualstudio2026buildtools visualstudio2026-workload-vctools
```
<details><summary>Check Previous Install</summary>

If you already are a _Visual Studio_ user with _C_ workloads, you may not require the build tools. You can check your installation with the below to make sure the applicable workload and components are available. It should output something like _Visual Studio Community_ or _Microsoft Visual Studio Build Tools_. If you don't receive any output and you aren't using preview builds, etc, you may need to install the tools.
```
powershell -NoExit -Command "& 'C:\Program Files (x86)\Microsoft Visual Studio\Installer\vswhere.exe' -latest -sort -products * -requires Microsoft.VisualStudio.Workload.VCTools Microsoft.VisualStudio.Component.VC.Tools.x86.x64 Microsoft.VisualStudio.Component.Windows11SDK.26100 -property displayName -format value"
```

If you do not have the `vswhere.exe` binary in that location you can download the [`release`](https://github.com/microsoft/vswhere) directly. It is available too with `choco install vswhere -y`.
</details>

<details><summary>Minimal Install</summary>

The below will install the minimum required for a successful config. If one wants to upgrade or add additional components, it may be necessary to install the `visualstudio2026-workload-vctools` later or use the _Visual Studio Installer_.
```
choco install visualstudio2026buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.26100"
```
</details>
</details>
<details><summary>telescope-fzf-native.nvim with Microsoft C++ Build Tools and CMake</summary>
Kickstart's default config is make-only for `telescope-fzf-native.nvim`.
If `make` is unavailable, the plugin is skipped.

Recommended: install `make` (see the chocolatey section below).

If you want a CMake-only setup, change the `telescope-fzf-native.nvim` spec in
`lua/kickstart/plugins/telescope.lua`:

```lua
{
  'nvim-telescope/telescope-fzf-native.nvim',
  build = 'cmake -S. -Bbuild -DCMAKE_BUILD_TYPE=Release && cmake --build build --config Release --target install',
  cond = function()
    return vim.fn.executable 'cmake' == 1
  end,
},
```

See `telescope-fzf-native` documentation for [build details](https://github.com/nvim-telescope/telescope-fzf-native.nvim#installation).
</details>
<details><summary>telescope-fzf-native.nvim with gcc/make using chocolatey</summary>
Alternatively, one can install gcc and make which don't require changing the config,
the easiest way is to use choco:

Install all requirements ( i.e. `gcc` and `make` ) using choco, exit the previous cmd and
open a new one so that choco path is set, and run in cmd as **admin**:

```
choco install -y mingw make
```
</details>
</details>
</details>
<details><summary>WSL (Windows Subsystem for Linux)</summary>

```
wsl --install
wsl
sudo add-apt-repository ppa:neovim-ppa/unstable -y
sudo apt update
sudo apt install make gcc ripgrep fd-find tree-sitter-cli unzip git xclip neovim
```
</details>

#### Linux Install
<details><summary>Ubuntu Install Steps</summary>

```
sudo add-apt-repository ppa:neovim-ppa/unstable -y
sudo apt update
sudo apt install make gcc ripgrep fd-find tree-sitter-cli unzip git xclip neovim
```
</details>
<details><summary>Debian Install Steps</summary>

```
sudo apt update
sudo apt install make gcc ripgrep fd-find tree-sitter-cli unzip git xclip curl

# Now we install nvim
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo rm -rf /opt/nvim-linux-x86_64
sudo mkdir -p /opt/nvim-linux-x86_64
sudo chmod a+rX /opt/nvim-linux-x86_64
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz

# make it available in /usr/local/bin, distro installs to /usr/bin
sudo ln -sf /opt/nvim-linux-x86_64/bin/nvim /usr/local/bin/
```
</details>
<details><summary>Fedora Install Steps</summary>

```
sudo dnf install -y gcc make git ripgrep fd-find tree-sitter-cli unzip neovim
```
</details>

<details><summary>Arch Install Steps</summary>

```
sudo pacman -S --noconfirm --needed gcc make git ripgrep fd tree-sitter-cli unzip neovim
```
</details>

<details><summary>Alpine Install Steps</summary>

> [!CAUTION]
> Neovim works fine on Alpine, but some tooling appears incompatible with musl
> (lua-language-server, etc., check `:Mason` or `:MasonLog`).
> Quickfix Lua-LSP-Support: `:%s/lua_ls/emmylua_ls`

```shell
sudo apk add gcc make git fd ripgrep tree-sitter-cli unzip bash gzip curl musl-dev neovim-doc neovim
```

</details>

### Alternative neovim installation methods

For some systems it is not unexpected that the [package manager installation
method](https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package)
recommended by neovim is significantly behind. If that is the case for you,
pick one of the following methods that are known to deliver fresh neovim versions very quickly.
They have been picked for their popularity and because they make installing and updating
neovim to the latest versions easy. You can also find more detail about the
available methods being discussed
[here](https://github.com/nvim-lua/kickstart.nvim/issues/1583).


<details><summary>Bob</summary>

[Bob](https://github.com/MordechaiHadad/bob) is a Neovim version manager for
all platforms. Simply install
[rustup](https://rust-lang.github.io/rustup/installation/other.html),
and run the following commands:

```bash
rustup default stable
rustup update stable
cargo install bob-nvim
bob use stable
```

</details>

<details><summary>Homebrew</summary>

[Homebrew](https://brew.sh) is a package manager popular on Mac and Linux.
Simply install using [`brew install`](https://formulae.brew.sh/formula/neovim).

</details>

<details><summary>Flatpak</summary>

Flatpak is a package manager for applications that allows developers to package their applications
just once to make it available on all Linux systems. Simply [install flatpak](https://flatpak.org/setup/)
and setup [flathub](https://flathub.org/setup) to [install neovim](https://flathub.org/apps/io.neovim.nvim).

</details>

<details><summary>asdf and mise-en-place</summary>

[asdf](https://asdf-vm.com/) and [mise](https://mise.jdx.dev/) are tool version managers,
mostly aimed towards project-specific tool versioning. However both support managing tools
globally in the user-space as well:

<details><summary>mise</summary>

[Install mise](https://mise.jdx.dev/getting-started.html), then run:

```bash
mise plugins install neovim
mise use neovim@stable
```

</details>

<details><summary>asdf</summary>

[Install asdf](https://asdf-vm.com/guide/getting-started.html), then run:

```bash
asdf plugin add neovim
asdf install neovim stable
asdf set neovim stable --home
asdf reshim neovim
```

</details>

</details>
