# dotfiles

Setup instructions for an AI agent. Target: Debian with Xfce4.

AI agents are tools: never add your own signature or attribution (no `Co-Authored-By` trailers, no "Generated with ..." lines) to commits, PRs or files.

Apps installed by hand (not apt or Flatpak) go in `~/.local/opt/<name>`, with their launcher symlinked into `~/.local/bin`. No root.

## Files

- `muttrc`: mutt config for Gmail. Copy to `~/.muttrc`. `imap_pass` is a placeholder; ask the user for a Gmail app password, do not invent one.
- There is no `vimrc` on purpose. Do not create one. The editor is Neovim with LazyVim.

## Apps (Flatpak)

Install desktop apps with Flatpak in user mode only. Never use `sudo flatpak` or system-wide installs.

```sh
sudo apt install flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub <app-id>
```

Apps to install:

```sh
flatpak install --user -y flathub com.brave.Browser
```

ArtCraft Launcher is not on Flathub. Use the official ArtCraft remote (see https://getartcraft.com/linux):

```sh
flatpak remote-add --user --if-not-exists artcraft-oci https://getartcraft.com/artcraft-oci.flatpakrepo
flatpak install --user -y artcraft-oci ai.storyteller.artcraft-launcher
```

## Korean input and fonts

Input method is fcitx5 with the Hangul engine. Fonts are Noto CJK.

```sh
sudo apt install fcitx5 fcitx5-hangul fcitx5-config-qt fonts-noto-cjk
im-config -n fcitx5
```

Log out and back in, then add Hangul in fcitx5's configuration if it is not listed.

## Neovim

Do not install Neovim with apt: Debian's version is older than LazyVim's minimum (0.11.2). Install the official release into `~/.local`:

```sh
curl -fLO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
mkdir -p ~/.local/opt ~/.local/bin
rm -rf ~/.local/opt/nvim-linux-x86_64
tar -C ~/.local/opt -xzf nvim-linux-x86_64.tar.gz
ln -sf ~/.local/opt/nvim-linux-x86_64/bin/nvim ~/.local/bin/nvim
rm nvim-linux-x86_64.tar.gz
```

Ensure `~/.local/bin` is on `PATH` (add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` if missing). Verify with `nvim --version`.

## LazyVim

Dependencies: `sudo apt install git curl ripgrep fd-find build-essential`

Install the official starter. Back up `~/.config/nvim` first if it exists.

```sh
git clone https://github.com/LazyVim/starter ~/.config/nvim
rm -rf ~/.config/nvim/.git
```

## Android Studio

Download the Linux `.tar.gz` from https://developer.android.com/studio (file name changes per version), then:

```sh
mkdir -p ~/.local/opt ~/.local/bin
rm -rf ~/.local/opt/android-studio
tar -C ~/.local/opt -xzf android-studio-*-linux.tar.gz
ln -sf ~/.local/opt/android-studio/bin/studio.sh ~/.local/bin/android-studio
```

Do not install the Android SDK, NDK or platform tools separately (no apt). The user downloads them from inside Android Studio (SDK Manager).

## Node.js

Use nvm (per-user, no root). Do not install Node with apt. Take the install command from https://github.com/nvm-sh/nvm (latest version; v0.40.8 shown below may be outdated):

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash
. ~/.nvm/nvm.sh
nvm install --lts
```

## Rust

Install rustup with apt (not the curl script), then the toolchain per-user:

```sh
sudo apt install rustup
rustup default stable
```

## Git

Only set the editor. Nothing else.

```sh
git config --global core.editor vim
```
