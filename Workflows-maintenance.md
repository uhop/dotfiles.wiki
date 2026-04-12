# Workflows: maintenance

Keeping systems up to date and healthy. For detailed command options see [Utilities](Utilities). For multi-host orchestration see [Playbash Server Management](Playbash-Server-Management).

## Updating software

A single command updates all package managers on the current machine:

```bash
upd
```

This runs `apt` (or `dnf`), `snap`, `flatpak`, `brew`, `bun`, and tmux plugins. After updating, it scans for docker-related and AppArmor upgrades and surfaces reboot recommendations.

| Variant | What it does |
|---------|--------------|
| `upd` | Update everything. |
| `upd -c` | Update, then clean up (runs `cln` afterward). |
| `upd -r` | Restart `containerd` + `docker` instead of recommending a reboot after a docker-ce upgrade. |
| `upd -cy` | Update, clean up, assume "yes" to all prompts (non-interactive, used by playbash). |

## Cleaning up

```bash
cln
```

Removes unused packages, old caches, stale Node.js versions, and dangling Docker images. Runs `apt autoremove` (or `dnf autoremove`), `flatpak uninstall --unused`, `brew cleanup`, `docker system prune`, and trims old Node.js minor versions.

## Docker Compose stacks

Docker Compose setups live under `~/servers/`. Each subdirectory contains a `compose.yaml`.

| Command | What it does |
|---------|--------------|
| `dcm` | Update the current directory's stack (pull, recreate). |
| `dcm ~/servers` | Update all stacks under `~/servers/` (scans immediate subdirectories for compose files). |
| `dcm status ~/servers` | Show status of all stacks. |
| `dcm down` | Bring down the current stack. |
| `dcm prune` | Prune unused Docker images globally. |
| `dcms` | Shortcut for `dcm ~/servers`. Used by `playbash-daily` and `playbash-weekly`. |
| `lzd` | Open lazydocker for interactive container management. |

On Linux, if Docker fails with an AppArmor error, `dcm` automatically runs `sudo aa-remove-unknown` and retries.

## Multi-host maintenance

Daily and weekly cron jobs run across the fleet via playbash:

```bash
playbash run all daily    # chezmoi update, dcms, upd -ry
playbash run all weekly   # chezmoi update, dcms, upd -cry
```

Each host produces a structured summary (reboots needed, warnings, actions taken). See [Playbash Server Management](Playbash-Server-Management) for inventory setup and log viewing.

## Inspecting the system

Quick aliases for common diagnostic tasks:

| Command | What it shows |
|---------|---------------|
| `top` (aliased to `htop`) | Interactive process viewer. |
| `psg PATTERN` | Search running processes by name. |
| `oports` | List open listening ports. |
| `duf` | Disk usage overview (local and FUSE mounts). |
| `du` (no args, aliased to `ncdu`) | Interactive disk usage browser. |
| `free` | Memory usage in megabytes. |
| `env` | Environment variables, sorted. |
| `path` | Print `$PATH` entries, one per line. |

### Which monitoring tool when?

Several system monitors are installed &mdash; each has a different strength:

| Tool | Best for |
|------|----------|
| `htop` (aliased as `top`) | Day-to-day process inspection &mdash; fast, familiar, lightweight. |
| `btop` | Richer dashboard with CPU/memory/disk/network graphs. Good for at-a-glance health checks. |
| `btm` (bottom) | Detailed per-process resource history, customizable widgets, vim-like keys. |

For disk usage: `duf` gives a one-line-per-filesystem overview; `ncdu` (aliased as `du` with no args) lets you drill into directories interactively.

For network monitoring: `bandwhich` shows per-process bandwidth usage in real time; `bmon` shows interface-level throughput.
