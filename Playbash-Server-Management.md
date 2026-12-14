# Playbash Server Management

`playbash` runs bash playbooks on many hosts over SSH and ends with one summary of what needs attention. It is a project of its own, [uhop/playbash](https://github.com/uhop/playbash), and the dotfiles install it on every host with Homebrew. This page covers what the dotfiles add to it.

For commands, options, targets, the inventory format, logs, and diagnostics, see [Usage](https://github.com/uhop/playbash/wiki/Usage) in the playbash wiki. To write a playbook, see [Playbooks](https://github.com/uhop/playbash/wiki/Playbooks).

## The fleet's playbooks

The dotfiles deploy three playbooks to `~/.local/bin` on every host. There they win over the bundled examples of the same names:

| Playbook          | Runs                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `playbash-daily`  | `chezmoi update` → `claude-config-update` → local additions → `dcms` → `upd -ry`                 |
| `playbash-weekly` | `chezmoi update` → `claude-config-update` → local additions → `dcms` → `upd -cry` (with cleanup) |
| `playbash-clean`  | `chezmoi update` → `claude-config-update` → local additions → `cln -y`                           |

Run one on the whole fleet, or on this machine alone:

```bash
playbash run all daily
playbash run @self daily
```

When a step fails, the summary names its section, and the name says what kind it is:

| Section                | What failed                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------- |
| `chezmoi`              | `chezmoi update`                                                                                  |
| `claude-config`        | `claude-config-update`                                                                            |
| `docker/STACK`         | The Docker Compose stack in `~/servers/STACK`                                                     |
| `updates/NAME`         | One of `upd`'s steps, such as `updates/apt`, `updates/snap`, `updates/flatpak`, or `updates/brew` |
| `updates/cleanup/NAME` | One of `cln`'s steps in a weekly run; in `playbash-clean` it is `cleanup/NAME`                    |

You can also run `playbash-daily` by hand on a host. Its events then print to the terminal.

When a change to the dotfiles adds a system package, `chezmoi update` needs a password to install it, and a host stops with `needs sudo`. For that run, add `--sudo`:

```bash
playbash run all daily --sudo
```

## Inventory

The inventory lives at `~/.config/playbash/inventory.json` and stays out of the dotfiles repository, which is public: an inventory maps your internal network. Each machine keeps its own copy. After a change, copy it to the others:

```bash
playbash put all ~/.config/playbash/inventory.json ~/.config/playbash/inventory.json
```

## Host-local additions

One host can add steps to a fleet playbook without the repository naming that host. The fleet's playbooks source `~/.config/playbash/local/NAME.sh` right after the two updates, when the host has that file. `NAME` is the playbook's short name, such as `daily` for `playbash-daily`:

```bash
# on host1 only: ~/.config/playbash/local/daily.sh
playbash_section reports  make-reports --daily
```

Like the inventory, the file stays on the host and out of chezmoi. For the details, see [Host-local additions](https://github.com/uhop/playbash/wiki/Playbooks#host-local-additions) in the playbash wiki.

## Helpers for maintenance scripts

`upd`, `cln`, and `dcm` report through the package's helpers, whose folder `playbash --libs` prints. `upd` and `cln` also take their package-manager steps from there, so the bundled playbooks and the fleet's scripts run the same command lines.

If `upd` stops because `playbash` fails, update the package on that host. Homebrew doesn't need `playbash` to do it:

```bash
brew update && brew upgrade playbash
```

`upd` and `cln` add `~/.local/libs/maintenance.sh`, which provides the following:

- `report_reboot`, `report_warn`, and `report_action` print a colored line and, under playbash, report the matching event.
- `maintenance::snapshot_apt` and `maintenance::check_apt_since` read what `apt` upgraded. They detect Docker upgrades and a pending reboot. After an AppArmor upgrade they run `aa-remove-unknown` at once, and a marker file finishes an interrupted cleanup on the next run.

## Scheduled runs

A host can run its own timer, which `setup-periodic` creates:

```bash
setup-periodic add daily "4:00 mo-sa" "playbash run @self daily --report"
setup-periodic add weekly "4:00 su" "playbash run @self weekly --report"
```

For setup, fleet-wide deployment, and notifications, see [Workflows: maintenance](Workflows-maintenance#scheduled-maintenance).

## Passwordless maintenance

chezmoi writes the rules that let `upd` and `cln` run without a password: `/etc/sudoers.d/chezmoi`, and, when doas is installed, the marked section of `/etc/doas.conf`. It overwrites both on each apply, so put your own rules in another file under `/etc/sudoers.d/`, or outside the markers in `/etc/doas.conf`.

To raise the time that `sudo` remembers a password, see [Passwordless sudo and doas](https://github.com/uhop/playbash/wiki/Passwordless-sudo-and-doas) in the playbash wiki.
