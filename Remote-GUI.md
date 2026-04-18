# Remote GUI

Running GUI programs on a remote host and showing them locally, when `ssh -X` isn't enough. Covers three shapes: individual GUI apps, full remote desktops, and game-quality streaming.

## The decision tree (memory-frugal-first)

Pick in this order. Stop at the first match.

1. **Is the task dev / shell / code?** → Use the already-set-up stack: Zed (SSH-remote), Windsurf (fallback), Claude Code over SSH, tmux. Thin local footprint, all the cost on the remote. Don't reach for anything else.
2. **Need a full remote desktop?** → `xfreerdp3` (client) + `gnome-remote-desktop` (server on GNOME hosts). ~50 MB local for any remote app. This is the workhorse for browsing, image / video work, and anything else that would pin a 4 GB MBA locally.
3. **Need one small native app (file manager, text editor) with real local-window integration?** → `waypipe` over SSH. ~100–200 MB local. Skip for Firefox / GIMP / video — the local Wayland surface memory isn't worth it.
4. **Latency-critical (video scrubbing, high-refresh scrolling) and RDP isn't cutting it?** → Sunshine (server) + Moonlight (client). ~80 MB client with hardware H.264/H.265 decode. Heavier server setup; use only if #2 falls short.
5. **Session needs to survive SSH drops / attach-detach across devices?** → `xpra`. Niche; GRD + RDP covers most of this via headless GNOME sessions.

Skip: `xrdp` (GRD does the job on every GNOME host we have), `VNC` (RDP is strictly better), Guacamole in a browser (browser is the fat part on a low-RAM client).

## Installed today by chezmoi

Both installed on GUI hosts only (`.hasGui = true`):

| Tool | Linux package | macOS | Purpose |
|---|---|---|---|
| `xfreerdp3` | `freerdp3-x11` (Ubuntu 24+/Debian 13+), `freerdp2-x11` (older), `freerdp` (Fedora) | brew `freerdp` | Full remote desktop client |
| `waypipe` | `waypipe` (apt + dnf, in the general list) | — (Wayland-only, not applicable) | Per-app Wayland forwarding |

On macOS, Windows, and iPad, use a native RDP client (Microsoft Remote Desktop) instead of xfreerdp if it's already installed.

## Canonical invocations

### RDP into a GNOME host

```sh
xfreerdp3 /u:"$USER" /v:remote-host +clipboard +dynamic-resolution /cert:ignore
```

Key flags:
- `/u:<user>` — **GRD username on the remote host**, not a Unix login. By default GRD picks your remote Unix username, which usually matches `$USER` on the client — that's why `"$USER"` is a safe default. If you run the client as a different account than the one GRD is advertising on the remote, pass the GRD username explicitly (`/u:eugene`).
- `/v:<host>` — host or IP. `xfreerdp3` does NOT read `~/.ssh/config`, so SSH aliases don't resolve here; pass the hostname or IP directly.
- `+clipboard` — shared clipboard in both directions (needs GRD 46+; earlier versions only do remote→local).
- `+dynamic-resolution` — resize the session window and it resizes the remote desktop in real time.
- `/cert:ignore` — don't fail on the self-signed cert GRD generates. Fine for LAN; on WAN, pin the fingerprint with `/cert:tofu` (trust-on-first-use) or provision a real cert.

Authentication: GRD uses **a username + password pair**, stored in the remote's GNOME keyring. This is NOT your Unix password and NOT SSH keys — it's a separate credential GRD manages. Set both from **Settings → System → Remote Desktop** on the remote. Any local Unix account that knows the GRD credentials can connect (including non-sudo users); the sudo group has nothing to do with it.

### Per-app Wayland forwarding

```sh
waypipe ssh remote-host nautilus
```

Any app the remote can run, shown as a native local window. Works only when both ends are Wayland. Needs `waypipe` on the remote too (installed by chezmoi on `hasGui` Linux hosts; present on GNOME/KDE Wayland distros by default).

### xpra (attach/detach sessions)

Not installed by chezmoi. Install on-demand if you need session persistence across SSH drops:

```sh
# Server (remote):
xpra start ssh://<host>/100 --start=<app>

# Client (local):
xpra attach ssh://<host>/100
```

## Server setup (GNOME hosts that accept RDP)

Set the `remoteDesktop` role during `chezmoi init --apply` (defaults to `client` on GUI hosts):

```sh
# First-time setup: answer "server" or "both" at the Remote-desktop role prompt.
# Override later by editing ~/.config/chezmoi/chezmoi.toml:
#   remoteDesktop = "server"
chezmoi init --promptString remoteDesktop=server uhop/dotfiles
```

With `remoteDesktop` set to `server` or `both` on a GNOME host, chezmoi automatically:

- **Enables GRD via `grdctl`** on `chezmoi apply`: `rdp enable`, `disable-view-only`, `set-port 3389`, restarts the user service. Runs only when a user D-Bus session is available (logs in once or `loginctl enable-linger $USER` on headless hosts).
- **Opens UFW port 3389** where UFW is installed and active. Prints hints for `firewalld` / `iptables` / `nftables` otherwise. Rule is unrestricted; restrict with `sudo ufw delete allow 3389/tcp && sudo ufw allow from <cidr> to any port 3389 proto tcp` for untrusted networks.

**Credentials are not automated** — chezmoi doesn't touch them to avoid baking secrets into source. Set after the first apply:

```sh
grdctl rdp set-credentials <grd-user> <grd-password>
```

Or via **Settings → System → Remote Desktop**. The username defaults to your Unix username; the password is a separate GRD-managed credential stored in the GNOME keyring.

**Headless hosts** (no logged-in GUI session): on GNOME 46+ (Ubuntu 24.10+, Fedora 40+) the **Headless** toggle in Settings enables connections without a live desktop. Or enable user-service lingering so the session manager runs without a login: `sudo loginctl enable-linger $USER`.

Non-GNOME hosts (KDE, XFCE, ...) fall through — the automation gates on `.detect.desktop == "gnome"`. KDE's equivalent is `krdp` (Plasma 6.1+); xrdp covers non-GNOME Linux. Not automated today; manual setup, or file a follow-up.

## Troubleshooting

### `xfreerdp3: command not found`

Older distro (Ubuntu 22.04, Debian 12): you have `freerdp2-x11` and the binary is `xfreerdp` (no `3` suffix). Use `xfreerdp` instead.

### Connection hangs on first attempt, then works

IPv6 stall — same as [other bootstrap hangs](Distro-Compatibility#symptom-install-hangs-silently-on-brew-update-or-git-clone). If the remote resolves an AAAA record but doesn't route public IPv6, RDP stalls. Fix either end's `/etc/gai.conf` to prefer IPv4 (`precedence ::ffff:0:0/96 100`).

### Clipboard doesn't work across directions

Clipboard relay requires GRD 46+ (GNOME 46+). Earlier versions only support remote → local direction. Upgrade GNOME or use a drag-and-drop workaround.

### `waypipe` fails with an AppArmor denial

Some distros ship an AppArmor profile for `waypipe` that blocks its socket. Check `journalctl -xe | grep -i apparmor`. Fix: `sudo aa-disable /etc/apparmor.d/usr.bin.waypipe` if you're sure about the security tradeoff, or write a custom profile.

### `xrdp` session-type mismatch

`xrdp` (the non-GNOME-native alternative to GRD) creates a SEPARATE Xorg session, not attaching to your existing Wayland session. If you need to see what's on the physical console, use GRD, not xrdp.

### RDP reports "no such user" or refuses auth

GRD's user+password is NOT your Unix credentials. Set via Settings → System → Remote Desktop. The GRD username defaults to your Unix username; the password is a fresh one GRD manages in the GNOME keyring.

## Not yet automated by dotfiles

- **KDE / xrdp server automation** — current automation gates on `.detect.desktop == "gnome"`. If a KDE host enters the fleet, add a KDE branch (Plasma 6.1+ ships `krdp`); xrdp for non-GNOME, non-KDE.
- **Moonlight client / Sunshine server** — server-side install deferred. Known target workflow: streaming games from a GPU workstation to Moonlight on Android TV / iPad (clients already installed outside dotfiles; App Store / sideload, not chezmoi-managed). When the first workstation needs streaming, extend the `remoteDesktop` role to cover Sunshine + add a `run_onchange_after_install-sunshine.sh.tmpl` (systemd user unit + ports 47984/47989/48010 TCP + 47998-48000 UDP + `loginctl enable-linger` for headless). Today: `detect::has_sunshine` probes for Sunshine presence (a hint on hosts where someone's installed it manually); nothing is wired through the resolver.
- **`pet` snippets** — per the [CLI Help Terseness](https://github.com/uhop/dotfiles/wiki/cli-help-terseness) convention, promote the one-liners above to `pet` only after observing them in daily use. Today: wiki-only.
