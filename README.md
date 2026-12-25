<div align="center">

# RBBs Hyprland Dotfiles

Dark monochrome Arch Linux desktop built on Hyprland.

[![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)](https://archlinux.org/)
[![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=for-the-badge&logo=hyprland&logoColor=black)](https://hyprland.org/)
[![Wayland](https://img.shields.io/badge/Wayland-FFBC00?style=for-the-badge&logo=wayland&logoColor=black)](https://wayland.freedesktop.org/)
[![Lua](https://img.shields.io/badge/Lua_config-2C2D72?style=for-the-badge&logo=lua&logoColor=white)](https://www.lua.org/)
[![Last commit](https://img.shields.io/github/last-commit/hidesname/dotfile?style=for-the-badge&color=555555)](https://github.com/hidesname/dotfile/commits/master)

[Repository](https://github.com/hidesname/dotfile) · [Install](#installation) · [Keybinds](#keybinds)

</div>

---

A personal Arch Linux + Hyprland setup with a black, grey, and white palette. Hyprland is configured in Lua (`home/.config/hypr/hyprland.lua`). The installer targets Arch Linux, installs packages from the official repos and the AUR, then symlinks the configs in this repo into your home directory.

## Features

| Component | Tool |
|-----------|------|
| Window manager | Hyprland (Lua config) |
| Status bar | Waybar, with switchable styles and layouts |
| App launcher | Rofi |
| Terminal | Kitty (Fish shell, JetBrainsMono Nerd Font) |
| Login | SDDM with the Pixie theme |
| Lock screen | hyprlock |
| Idle | hypridle (dim, lock, screen off, suspend) |
| Notifications | SwayNC |
| Logout menu | wlogout |
| Wallpapers | [awww](https://codeberg.org/LGFae/awww) |
| Colors | Dark monochrome (black / grey / white) |
| Prompt | Starship |
| Editors | Neovim, Micro |

**Desktop**

- Floating windows by default, with dwindle layout, 10px rounding, and animations turned off
- 3-finger horizontal swipe to change workspaces
- Rofi wallpaper picker (`Super + W`) that sets the wallpaper with `awww`, updates `~/.config/hypr/current_wallpaper` for hyprlock, and copies the image to the Pixie SDDM background when `sudo` is available
- Waybar style menu (`Super + Ctrl + B`) and layout menu (`Super + Alt + B`)
- hyprlock with a blurred wallpaper, large hour/minute clock, and a rounded password field
- Matugen templates for Waybar, Kitty, Hyprland, GTK, Rofi, Cava, Spicetify, and Vesktop. The wallpaper picker keeps the dark palette.

**Shell and tools**

- Fish config with Starship, direnv, zoxide, eza, and git abbreviations
- Bash config with Starship
- Neovim with lazy.nvim, Catppuccin Mocha, Telescope, Treesitter, Gitsigns, and Lualine
- Helper scripts under `~/.config/hypr/scripts/` for volume, brightness, screenshots, Waybar, lock, and logout

## Installation

**Requirements:** Arch Linux, a user with `sudo`, and a network connection.

### Clone and install

```bash
sudo pacman -S --noconfirm git
git clone https://github.com/hidesname/dotfile.git ~/dotfiles
cd ~/dotfiles && ./install.sh
```

One-liner:

```bash
sudo pacman -S --noconfirm git && git clone https://github.com/hidesname/dotfile.git ~/dotfiles && cd ~/dotfiles && ./install.sh
```

### What the installer does

1. Checks that the system is Arch Linux
2. Creates `~/.config`, `~/.local/bin`, and `~/Pictures/wallpapers`
3. Installs `paru` from the AUR if it is missing
4. Installs packages from [`pkglist.txt`](pkglist.txt) with `pacman` and [`pkglist-aur.txt`](pkglist-aur.txt) with `paru`
5. Backs up existing configs to `~/.config-backup-<timestamp>` when needed
6. Symlinks `home/.config/*`, home dotfiles such as `~/.bashrc`, and binaries in `home/.local/bin`
7. Copies [`etc/sddm.conf`](etc/sddm.conf) to `/etc/sddm.conf` and enables SDDM
8. Installs the [Pixie SDDM](https://github.com/xCaptaiN09/pixie-sddm) theme if it is not already present

Install output is appended to `~/dotfiles-install.log`.

### After install

1. Put wallpapers in `~/Pictures/wallpapers/` (`.jpg`, `.jpeg`, `.png`, or `.gif`)
2. Reboot: `sudo reboot`
3. Log in through SDDM, then pick a wallpaper with `Super + W`

Press `Super + /` in Hyprland to open the shortcut list in Kitty.

## Keybinds

`Super` is the Windows / Meta key. These binds come from `home/.config/hypr/hyprland.lua`.

### Core

| Key | Action |
|-----|--------|
| `Super + Return` | Terminal (Kitty) |
| `Super + Shift + Return` | Floating terminal |
| `Super + D` | App launcher (Rofi) |
| `Super + E` | File manager (Nautilus) |
| `Super + Shift + E` | Yazi in Kitty |
| `Super + B` | Open the default browser |
| `Super + W` | Wallpaper picker |
| `Super + L` | Lock screen |
| `Super + Q` | Close window |
| `Super + Shift + Q` | Kill the active process |
| `Super + C` | Color picker (`hyprpicker -a`) |
| `Super + /` | Shortcut list |
| `Alt + T` | Floating clock |
| `Alt + M` | HyprMod settings |
| `Ctrl + Alt + Delete` | Exit Hyprland |

### Windows and workspaces

| Key | Action |
|-----|--------|
| `Super + Space` | Toggle floating |
| `Super + P` | Pseudo-tile |
| `Super + Shift + F` | Toggle fullscreen |
| `Super + Shift + S` | Region screenshot |
| `Super + R` | Restart Waybar and SwayNC |
| `Super + H` | Toggle Waybar |
| `Super + Ctrl + B` | Waybar style menu |
| `Super + Alt + B` | Waybar layout menu |
| `Super + ←/→/↑/↓` | Move focus |
| `Super + Ctrl + ←/→/↑/↓` | Move window |
| `Super + Shift + ←/→/↑/↓` | Resize window |
| `Super + 1–0` | Switch to workspace 1–10 |
| `Super + Shift + 1–0` | Move window to workspace 1–10 |
| `Super + scroll` | Next / previous workspace |
| `Super + left drag` | Move window |
| `Super + right drag` | Resize window |

### Media

| Key | Action |
|-----|--------|
| Volume keys | Volume up / down / mute |
| Mic mute | Toggle microphone mute |
| Brightness keys | Brightness up / down |
| Media keys | Play / pause / next / previous |

## Repository layout

```text
.
├── install.sh              # Arch Linux installer
├── pkglist.txt             # Official packages
├── pkglist-aur.txt         # AUR packages
├── etc/sddm.conf           # SDDM theme selection (Pixie)
└── home/
    ├── .bashrc
    ├── .config/            # Hyprland, Waybar, Kitty, Rofi, and related configs
    └── .local/bin/         # hyprmod, tty-clock
```

## Credits

- [Hyprland](https://hyprland.org/)
- [Pixie SDDM](https://github.com/xCaptaiN09/pixie-sddm)
- [awww](https://codeberg.org/LGFae/awww) — Wayland wallpaper daemon
- [JaKooLit Hyprland Dots](https://github.com/JaKooLit) — Waybar modules and several helper scripts
- [Midnight Discord](https://github.com/refact0r/midnight-discord) — Vesktop theme base
