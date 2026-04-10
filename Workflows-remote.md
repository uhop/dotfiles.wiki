# Workflows: remote

Working with remote computers. See [Application Notes](Application-Notes) for tmux configuration details and Kitty terminal setup.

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

For managing multiple remote hosts &mdash; running maintenance playbooks, pushing scripts, transferring files &mdash; see [Playbash Server Management](Playbash-Server-Management).

Quick reference:

| Command | What it does |
|---------|--------------|
| `playbash run all daily` | Run the daily maintenance playbook on all hosts. |
| `playbash run all weekly` | Run the weekly maintenance playbook on all hosts. |
| `playbash exec all -- "command"` | Run an ad-hoc command on all hosts. |
| `playbash push all` | Push playbooks to all hosts. |
| `playbash put all local remote` | Transfer a file to all hosts. |
| `playbash log` | View the latest run log. |
