# Workflows: remote

Working with remote computers. See [Application Notes](Application-Notes) for tmux configuration details and Kitty terminal setup.

## SSH key setup

Passwordless SSH is a prerequisite for `playbash` and the `ssht` family of helpers. This project uses **key-based authentication** (public/private key pairs, not CA-signed SSH certificates).

### Generating a key pair

If you don't have one:

```bash
# Ed25519 (preferred — short, fast, modern)
ssh-keygen -t ed25519 -C "you@example.com"

# RSA 4096 (fallback for older systems that don't support Ed25519)
ssh-keygen -t rsa -b 4096 -C "you@example.com"
```

Accept the default location (`~/.ssh/id_ed25519` or `~/.ssh/id_rsa`). Use a passphrase for interactive machines; skip it for dedicated automation hosts where an agent can't prompt.

On **macOS**, add the key to the system keychain so it persists across reboots:

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

Then add to `~/.ssh/config` (inside `config.d/` &mdash; see below):

```
Host *
  AddKeysToAgent yes
  UseKeychain yes
```

On **Linux**, the SSH agent is typically started by the desktop session. If not:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### Distributing keys to remote hosts

Copy your public key to each host you want to access:

```bash
ssh-copy-id user@host
```

This appends your public key to `~/.ssh/authorized_keys` on the remote host. You need password access for this one-time step.

**This project also auto-populates `~/.ssh/authorized_keys`** on every chezmoi-managed machine by pulling your public keys from GitHub (via the `GITHUB_USERNAME` chezmoi variable). So once a machine has chezmoi, any key you've uploaded to GitHub grants access automatically.

### Distributing keys across your own computers

To use the same identity from multiple machines (e.g., laptop + desktop), copy the private key:

```bash
# From machine A to machine B
scp ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub user@machineB:~/.ssh/
```

Then set permissions on machine B:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Alternatively, generate a separate key pair on each machine and add all public keys to GitHub &mdash; chezmoi will distribute them to `authorized_keys` on every managed host.

## SSH client configuration

This project deploys `~/.ssh/config` with:

```
Include config.d/*

Host *
  ControlMaster auto
  ControlPath ~/.ssh/sockets/%r@%h-%p
  ControlPersist 5m
```

**Connection multiplexing** is on by default: the first connection to a host opens a control socket; subsequent connections reuse it. This speeds up `playbash` fan-out (no repeated handshakes) and makes `scp`/`sftp` after `ssht` instant.

### Per-host configuration

Add host-specific settings in `~/.ssh/config.d/` (one file per host or group):

```
# ~/.ssh/config.d/servers
Host srv1
  HostName 192.168.1.10
  User eugene
  IdentityFile ~/.ssh/id_ed25519

Host srv2
  HostName 192.168.1.11
  User eugene

Host *.internal
  ProxyJump bastion
```

These host aliases are used directly by `ssht`, `playbash`, and all other SSH tools. The `playbash` inventory references the same host names &mdash; SSH-level overrides (user, port, key, proxy) belong here, not in the inventory.

## SSH server hardening

After key-based access is working, disable password authentication and root login on each remote host. **Test your key access first** &mdash; getting this wrong locks you out.

```bash
# Verify key access works BEFORE changing anything
ssh user@host "echo ok"
```

Then on the remote host:

```bash
# Edit sshd_config (use sudoedit if available)
sudoedit /etc/ssh/sshd_config
```

Change or add these lines:

```
PasswordAuthentication no
PermitRootLogin no
```

Restart the SSH daemon:

```bash
# Linux (systemd)
sudo systemctl restart sshd

# macOS
sudo launchctl stop com.openssh.sshd
# (macOS restarts it automatically)
```

**Verify** by trying to connect with a password from another terminal (it should be refused) while keeping your existing session open as a safety net.

### Hardening checklist

- [ ] Key-based login works for your user
- [ ] `PasswordAuthentication no` in `/etc/ssh/sshd_config`
- [ ] `PermitRootLogin no` in `/etc/ssh/sshd_config`
- [ ] `sshd` restarted
- [ ] Password login rejected (tested from a separate session)
- [ ] Other users who need access have their keys in `authorized_keys`

## Connecting

All remote-access helpers attach to (or create) a **tmux** session on the remote host, so disconnections do not kill running commands.

| Command | Transport | Notes |
|---------|-----------|-------|
| `ssht host [session]` | SSH | Primary choice. Works everywhere. |
| `mosht host [session]` | Mosh | Better on high-latency or unreliable links. |
| `ett host [session]` | Eternal Terminal | Survives IP changes and sleep/wake. |
| `kssht host [session]` | Kitty SSH + tmux | Uses Kitty's built-in SSH (`kitten ssh`). |

The default session name is `ssh_tmux`. Using the same name from multiple connections shares the session. Detach with <kbd>Ctrl+b</kbd> <kbd>d</kbd> without closing it.

## Nested tmux sessions

When running tmux both locally and on a remote host, <kbd>Ctrl+b</kbd> is captured by the local session. Press <kbd>Ctrl+b</kbd> twice to send the prefix to the inner (remote) session. For example, to detach the remote session without affecting the local one: <kbd>Ctrl+b</kbd> <kbd>Ctrl+b</kbd> <kbd>d</kbd>.

## Fleet management with playbash

For managing multiple remote hosts &mdash; maintenance playbooks, script deployment, file transfers &mdash; see [Playbash Server Management](Playbash-Server-Management).

**Prerequisite:** every host in the playbash inventory must be reachable via passwordless SSH. The pre-flight connectivity check (`ssh -o ConnectTimeout=2 true`) will fail if a host requires a password. Use `~/.ssh/config.d/` to set the correct user, key, and proxy for each host.

Quick reference:

| Command | What it does |
|---------|--------------|
| `playbash run all daily` | Run the daily maintenance playbook on all hosts. |
| `playbash run all weekly` | Run the weekly maintenance playbook on all hosts. |
| `playbash exec all -- "command"` | Run an ad-hoc command on all hosts. |
| `playbash push all` | Push playbooks to all hosts. |
| `playbash put all local remote` | Transfer a file to all hosts. |
| `playbash log` | View the latest run log. |

### Playbash and SSH requirements

Playbash relies on two SSH features configured by this project:

1. **Passwordless key-based access.** Every host in the inventory must accept key authentication without a password prompt. Playbash detects interactive `sudo`/`doas`/password prompts and kills the connection (by design, to avoid hanging playbooks).

2. **Connection multiplexing.** The `ControlMaster auto` / `ControlPersist 5m` settings in `~/.ssh/config` allow playbash to reuse a single connection per host across multiple operations (pre-flight check, playbook run, sidecar fetch, file transfers). Without multiplexing, each SSH invocation performs a full handshake, which slows fan-out significantly and can trigger rate limits on hosts with `MaxStartups` set.

Other considerations:

- **Vanilla hosts** (not in the inventory) get playbooks auto-pushed to `~/.cache/playbash-staging/`. They still need passwordless SSH access.
- **Sudo on remotes.** Remote hosts should use passwordless `doas` for maintenance commands (`upd`, `cln`, etc.). This is configured automatically by `chezmoi init --apply` via the `doas.conf` template. Hosts without `doas` will trigger playbash's sudo-detection kill.
