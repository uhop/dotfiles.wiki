# Platform Notes

Per-OS post-install details (fonts, video codecs, clipboard tools, macOS shell setup). For bootstrap-time support tiers, per-distro quirks, and troubleshooting the initial install, see [Distro Compatibility](Distro-Compatibility).

## Ubuntu (Debian)

### Fonts

Fonts on Linux (Ubuntu): see https://askubuntu.com/questions/3697/how-do-i-install-fonts

- Download font, e.g., Hack Nerd Font and/or FiraCode Nerd Font from https://www.nerdfonts.com/font-downloads
- Unzip its archive to `~/.local/share/fonts/`.
- Run:
  ```bash
  fc-cache -fv
  ```

FiraCode Nerd Font is used for `code` (Visual Studio Code). It supports common programming ligatures.
Hack Nerd Font is used as a monospaced font for terminals (e.g., `gnome-terminal`) and similar programs (`git-gui`, `gitk`, &hellip;).

These dotfiles assume that these fonts are preinstalled and use them as appropriate.

### Video

Restricted soft on Ubuntu to play videos:

```bash
sudo apt install ubuntu-restricted-extras vlc libdvd-pkg
```

```bash
sudo dpkg-reconfigure libdvd-pkg
```

More on videos: https://www.omgubuntu.co.uk/2022/08/watch-bluray-discs-in-vlc-on-ubuntu-with-makemkv

### Cut-and-paste

To support cut-and-paste in the micro editor:

- Use the default (`"external"`) for the clipboard option.
- Install a proper command-line clipboard tool:
  - For Wayland:
    ```bash
    sudo apt install wl-clipboard
    ```
  - For X11 (realistically only one could be installed):
    ```bash
    sudo apt install xclip xsel
    ```
  - You may install all of them for a good measure:
    ```bash
    sudo apt install wl-clipboard xclip xsel
    ```

### Keyboard shortcuts

<kbd>F10</kbd> doesn't work in a terminal: https://superuser.com/questions/1543538/f10-key-not-working-in-terminal-mc-ubuntu-19-10

### Titan security key

See: https://support.google.com/titansecuritykey/answer/9148044?hl=en

A key should be registered only once. When I attempted to do so, I was misleadingly informed that
"this device cannot be used to create passkeys". When it happened, press "Use other device",
which will switch from the current computer to the key and now everything will go smoothly.

### Windows on Ubuntu (LXD)

See the following articles:

- https://ubuntu.com/tutorials/how-to-install-a-windows-11-vm-using-lxd#1-overview
- https://discussion.scottibyte.com/t/windows-11-lxd-virtual-machine-updated-november-2023/88

Useful commands:

- Start the `win11` instance:
  ```bash
  lxc start win11
  ```
  - Start and connect:
    ```bash
    lxc start win11 --console=vga
    ```
- Connect to the running instance:
  ```bash
  lxc console win11 --type=vga
  ```

If RDP is enabled in Windows, you can use `Remmina` to connect. Usually it is a faster option.
OTOH, connecting console allows to see the boot process and updates before Windows is loaded.

### Docker

- Docker: https://docs.docker.com/engine/install/ubuntu/
- `lazydocker`: https://github.com/jesseduffield/lazydocker
- `dive`: https://github.com/wagoodman/dive

Periodically Docker system needs to be cleaned up. Use:

```bash
docker system prune -a
```

This will remove all unused containers, networks, images, and build cache.

To remove all and volumes **not used by currently running containers**:

```bash
docker system prune -a --volumes
```

To remove everything (see above) without asking confirmation use "force":

```bash
docker system prune -af --volumes
```

Time to time `AppArmor` interferes with `Docker` operations, which result in failures with
"permission denied" errors. Frequently it can be helped with:

```bash
sudo aa-remove-unknown
```

### Ubuntu on Mac

Enabling <kbd>Fn</kbd> keys:

- https://help.ubuntu.com/community/AppleKeyboard
- https://askubuntu.com/questions/33514/use-function-keys-without-pressing-the-fn-button-in-the-mac-keyboard

Video driver:

- https://askubuntu.com/questions/1295423/ubuntu-20-04-on-imac-mid-2011-cant-adjust-brightness
  - This answer worked for my MacBook Air: https://askubuntu.com/a/1478635

## Red Hat-like distros (Fedora, RHEL, CentOS, Rocky, Alma)

Supported since the `osFamily`/`pkgManager` refactor. The install-packages script uses `dnf` and enables EPEL (on non-Fedora distros) automatically.

### Differences from Ubuntu

- `micro` is not in default repos &mdash; installed via brew instead.
- `doas`/`opendoas` is not packaged &mdash; passwordless sudo for maintenance commands is granted via `/etc/sudoers.d/chezmoi` (the `%wheel` group), written by `run_onchange_after_install-sudoers.sh.tmpl`. See [Application Notes](Application-Notes#passwordless-privilege-escalation-sudoersd-default-and-doas-opt-in) for details.
- `snap` is not pre-installed &mdash; the update script checks at runtime.
- Fonts: same as Ubuntu (download Nerd Fonts to `~/.local/share/fonts/`, run `fc-cache -fv`).

### Non-privileged users

A privileged user installs system packages and brew first. Then any user can run `chezmoi init --apply` to get their personal shell environment (aliases, functions, completions, local scripts). The install-packages script detects when brew is read-only and skips `brew bundle`.

## GUI

### Package managers

I use `apt`, `snap`, `flatpak`, `brew` and `AppImageLauncher`. Most GUI apps are installed with `flatpak`.
They are installed manually using Win-A (Cmd-A) from Gnome.

- `flatpak`
  - `flatseal` &mdash; `flatpak` permission editor.
  - `calibre` &mdash; an e-book manager.
  - `gear lever` &mdash; an AppImage manager.
  - `telegram` &mdash; a social network.
  - Web browsers (used for testing):
    - Brave
    - Chromium
    - Google Chrome
    - Microsoft Edge
  - Communications:
    - Slack
    - Zoom
  - `steam` &mdash; the game launcher from Valve.
  - `wezterm` &mdash; a modern terminal.
- `snap`
  - `code` &mdash; Visual Studio Code.
  - `firefox` &mdash; a web browser (it comes preinstalled).
  - `postman` &mdash; a tool for debugging network services.
    - It is available as a flatpak, but apparently it is completely unusable.
  - `skype` &mdash; communications
    - It is available as a flatpak, but apparently it is completely unusable.
  - _Note:_ if `snap-store` cannot be updated (because it is running) use:
    `snap-store --quit && snap refresh snap-store`
- AppImages
  - `gear lever` is used via `flatpak`. See above.
  - `AppImageLauncher` can be used. It is installed using the official `.deb` file or the PPA: https://github.com/TheAssassin/AppImageLauncher/wiki/Install-on-Ubuntu-or-Debian
