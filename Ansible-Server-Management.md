# Ansible Server Management

Remote server automation using Ansible. Run maintenance commands across all inventory servers with fail-fast behavior and colored terminal output.

## Quick start

```bash
ansible-daily         # Daily: chezmoi → dcms → upd -y
ansible-weekly        # Weekly: chezmoi → dcms → upd -cy (with cleanup)
```

## Individual commands

| Command | What it runs |
|---------|-------------|
| `ansible-chezmoi` | `chezmoi update` |
| `ansible-dcms` | `dcms` (Docker Compose for all setups) |
| `ansible-upd` | `upd -y` (software updates) |

## Usage

**Limit to specific server:**
```bash
ansible-daily --limit mini
```

**Limit to server group:**
```bash
ansible-daily --limit ubuntu
ansible-daily --limit mac
```

**Dry run (check mode):**
```bash
ansible-daily --check
```

## How it works

Playbooks are stored in `~/ansible/playbooks/`:

| Playbook | Purpose |
|----------|---------|
| `command-chezmoi.yml` | Dotfiles update only |
| `command-dcms.yml` | Docker Compose update only |
| `command-upd.yml` | Software update only |
| `stack-daily.yml` | Full daily sequence |
| `stack-weekly.yml` | Full weekly with cleanup |

**Behavior:**

- `serial: 1` — Runs on one server at a time for clear failure attribution
- `any_errors_fatal: true` — Stops the sequence on first failure
- Colored terminal output shows which server and command failed

## Inventory

Current servers (from `ansible-inventory --list`):

| Group | Hosts |
|-------|-------|
| `ubuntu` | croc, mini, nuke |
| `mac` | mini2 |

**Generate local inventory** (excludes current host to avoid loops):
```bash
ansible-inventory-export
```

**Copy inventory to another server** (excludes target server):
```bash
ansible-inventory-export --to croc
```

Test connectivity:
```bash
ansible all -m ping
```

## Prerequisites

All target servers must have:

- SSH key-based authentication configured
- `chezmoi`, `dcm`, `upd` utilities in `~/.local/bin/`
- `~/servers` directory (for Docker Compose setups)

## Future: Automation

Add to crontab for scheduled runs:

```cron
# Daily at 3 AM
0 3 * * * /home/user/.local/bin/ansible-daily

# Weekly (Sundays at 4 AM)
0 4 * * 0 /home/user/.local/bin/ansible-weekly
```
