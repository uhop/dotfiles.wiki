# Platform Notes

Per-OS post-install details (fonts, video codecs, clipboard tools, and a Mac's sleep and FileVault settings for remote access). For bootstrap-time support tiers, per-distro quirks, and troubleshooting the initial install, see [Distro Compatibility](Distro-Compatibility).

## Ubuntu (Debian)

### Fonts

On a machine with a GUI, the dotfiles install Hack Nerd Font and FiraCode Nerd Font from Homebrew, on Linux and macOS alike, and `upd` keeps them current. On Linux, Homebrew puts them in `~/.local/share/fonts/`, over any copies that you placed there by hand. An open terminal keeps the old font until you quit and reopen it.

If your user can't write to Homebrew, install the fonts by hand:

1. Download Hack Nerd Font and FiraCode Nerd Font from [Nerd Fonts downloads](https://www.nerdfonts.com/font-downloads).
2. Unpack each archive to `~/.local/share/fonts/`.
3. Rebuild the font cache:

   ```bash
   fc-cache -fv
   ```

To see which font Ghostty uses for a character, run `ghostty +show-face --cp=0x41`.

FiraCode Nerd Font is used for `code` (Visual Studio Code). It supports common programming ligatures.
Hack Nerd Font is used as a monospaced font for terminals (e.g., `gnome-terminal`) and similar programs (`git-gui`, `gitk`, &hellip;).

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
- Fonts: same as Ubuntu.

### Non-privileged users

A privileged user installs system packages and brew first. Then any user can run `chezmoi init --apply` to get their personal shell environment (aliases, functions, completions, local scripts). The install-packages script detects when brew is read-only and skips `brew bundle`.

## macOS

### A Mac that other machines connect to must not sleep

A Mac with system sleep on answers `ssh`, `playbash`, and other network services only during its short maintenance wakes, so connections from other machines time out at random. "Wake for network access" does not help without a Bonjour Sleep Proxy (an Apple TV) on the LAN: a new connection does not wake the Mac.

Measured on a desktop Mac on Ethernet in October 2026: with `sleep 1` it slept about 23 hours a day, waking for under a minute every 15 minutes or so. Four 60-second `ssh` attempts from another machine while it slept all timed out, and none of them woke it.

Check the setting (`sleep` is minutes of idle time before the system sleeps; `0` means never):

```bash
pmset -g
```

Turn system sleep off (display sleep is not affected):

```bash
sudo pmset -a sleep 0
```

This is a manual step: the dotfiles don't change power settings. Run the command once on every Mac that other machines connect to, and again after you reinstall macOS on it. It's listed under [Setting up a new machine &sect; Manual steps](Setting-Up-a-New-Machine#manual-steps).

To restore it, run `sudo pmset -a sleep 1`. The cost is a few watts on average: Apple's environmental reports put a small desktop Mac at about 0.5 W asleep and 4 W idle, so roughly 30 kWh a year.

To see when a Mac slept and what woke it:

```bash
pmset -g log | grep -E 'Entering Sleep|DarkWake|Wake from'
```

A related symptom on the client: with `ControlMaster auto` in `~/.ssh/config`, a shared connection to a Mac that has gone to sleep dies, and the next `ssh` prints `muxclient: master hello exchange failed` before it opens a new connection.

### Unlock FileVault over `ssh` after a restart

With FileVault on, a restarted Mac answers nothing over the network until someone unlocks its disk. The restart of a macOS update can be an exception: the update from macOS 27.2.1 to 27.3, installed with [`macos-update`](Utilities#macos-update)'s command, came back by itself. The `ssh` unlock below is the option for a restart nobody is there for.

On Apple silicon with macOS 26 or later and Remote Login on, you can unlock it from another machine with your macOS account password (`box` stands for the Mac's host name):

```bash
ssh box
```

Until the unlock, `/etc/ssh` and `~/.ssh` sit on the locked data volume, so the server accepts only a password: keys don't work, and `PasswordAuthentication no` doesn't apply. After the password, the connection closes while macOS mounts the data volume and starts its services; then `ssh` works as usual, with keys. `playbash` and anything else that runs `ssh` with `BatchMode=yes` can't unlock. For more information, see `man apple_ssh_and_filevault`.

Not yet tried in practice (October 2026). The host key that the server shows before the unlock is unverified. A third-party unlock tool, [fv-ssh-unlock](https://github.com/shoon/fv-ssh-unlock), checks it against the booted Mac's key, which suggests they're the same. If `ssh` reports a changed host key at this step, compare it with the fingerprint recorded on the booted Mac before you type the password:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

For a restart you start yourself, `sudo fdesetup authrestart` restarts and skips the unlock once. Until then, the unlock key stays in memory, which weakens FileVault's protection (see `man fdesetup`).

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
