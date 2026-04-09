# Playbash Server Management

Multi-host playbook runner for system maintenance. `playbash` runs bash playbooks across one or many hosts in parallel, captures structured events into a per-host sidecar, and renders a single aggregated summary at the end.

Replaces the previous Ansible-based maintenance stack. Built as a single-file Node entry plus three modules; no external dependencies beyond Node 20+, `ssh`, and `python3` (for the cross-platform PTY wrapper at `~/.local/libs/playbash-wrap.py`). Linux and macOS targets are supported end-to-end.

## Quick start

```bash
playbash list                           # show available playbooks
playbash hosts                          # show inventory entries (marks self)
playbash run daily croc                 # one host
playbash run daily croc,mini,nuke       # comma-separated list
playbash run daily linux                # group from inventory
playbash run daily all                  # implicit `all` group, skips self
playbash run daily all --self           # include self (runs locally, not via ssh)
```

## Commands

| Command | Purpose |
|---|---|
| `playbash run <playbook> <targets>` | run with the live rectangle / status board |
| `playbash debug <playbook> <targets>` | same, with `-n 0` (raw passthrough) and verbose summary (info events shown) |
| `playbash list` | list playbooks installed in `~/.local/bin/playbash-*` |
| `playbash hosts` | list inventory entries with `(self)` markers |
| `playbash log [path]` | view a per-run log file with terminal-hostile escapes stripped (use this instead of `cat`) |

### Run options

| Flag | Meaning |
|---|---|
| `-n, --lines N` | live output rectangle height (default 5; `0` disables) |
| `-p, --parallel N` | max concurrent hosts in fan-out (default 0 = unlimited) |
| `--self` | allow running on the local host (refused by default) |

## Inventory

Lives at `~/.config/playbash/inventory.json` (chezmoi-managed if you want it shared, identical on every host). Plain JSON, three value shapes:

```json
{
  "croc":      "croc.lan",
  "mini":      { "address": "mini.lan", "user": "eugene" },
  "nuke":      "nuke.lan",
  "linux":     ["croc", "mini", "nuke"],
  "databases": ["nuke"]
}
```

- **String** — host shorthand. Equivalent to `{"address": "<string>"}`.
- **Object with `address`** — host with extra attributes. Anything beyond `address` (`user`, `port`, …) is informational; ssh-side overrides should live in `~/.ssh/config`.
- **Array of strings** — group. Members are host names. Groups don't recurse.

The implicit **`all`** group expands to every host entry (alphabetically), excluding groups. Self-exclusion is the default; pass `--self` to include the local host.

## Single-host vs fan-out

A single resolved target uses the **live rectangle** (last N lines of output, sticky to the most recent activity, ANSI-sanitized so the local terminal stays clean).

Multiple targets switch to a **status board**: one line per host updating in place, with the focused host's last N lines shown below. Focus is the most-recently-active running host, sticky for 500ms to avoid thrashing. Each host gets its own log file in `~/.cache/playbash/runs/`.

After the run, per-host summaries print in input order. Cross-host events with the same `(level, kind, target)` are aggregated into one line at the bottom (e.g. `⏵ reboot · 3 hosts: croc, mini, nuke`).

## Self detection

By IP. The runner enumerates `os.networkInterfaces()` plus loopback ranges, then `dns.lookup`s each target. If the resolved IP is on a local interface, the target is self.

- A single self target is **refused** with a hint to either pass `--self` or run the bare script directly (`playbash-daily`).
- A multi-target list with self in it silently drops self (with a one-line `· skipping self (...)` notice) unless `--self` is passed.
- With `--self`, self runs **locally as a child process** (no ssh), reusing the same sidecar/summary pipeline.

Two known blind spots, both deferred fixes:

- VPN false positive (a VPN interface IP is treated as self).
- `~/.ssh/config` Host alias false negative (an alias that resolves only at ssh time is invisible to `dns.lookup`).

## Reporting model

Playbooks emit structured events into a JSON-lines sidecar. Two helper libraries write into the sidecar; both also pretty-print to stderr when `$PLAYBASH_REPORT` is unset (i.e. when the script runs by hand):

- **`~/.local/libs/playbash.sh`** — sourced by playbook scripts (`playbash-daily`, etc.). Provides `playbash_info`, `playbash_warn`, `playbash_error`, `playbash_action`, `playbash_reboot`, `playbash_step`.
- **`~/.local/libs/maintenance.sh`** — sourced by maintenance scripts (`upd`, `cln`). Provides `report_reboot`, `report_warn`, `report_action`. Plus `maintenance::snapshot_apt` / `maintenance::check_apt_since` for detecting docker-related upgrades, AppArmor upgrades (with eager `aa-remove-unknown` and a recovery marker for interrupted runs), and `/run/reboot-required` after the apt step.

The runner aggregates events at the renderer level: identical `(level, kind, target, msg)` events from multiple sources collapse into one user-visible line per host; identical `(level, kind, target)` events across hosts produce one aggregated line at the bottom.

## Built-in playbooks

| Playbook | Runs |
|---|---|
| `playbash-hello` | one-line smoke test |
| `playbash-sample` | exercises the rectangle (sleeps + a fake progress bar + a few sidecar events) |
| `playbash-daily` | `chezmoi update` → `dcms` → `upd -y` |
| `playbash-weekly` | `chezmoi update` → `dcms` → `upd -cy` (with cleanup) |

All playbooks live at `~/.local/bin/playbash-*` on every managed host (chezmoi-deployed). They are **directly runnable by hand** — sourcing `playbash.sh` falls back to pretty-printing on stderr when `$PLAYBASH_REPORT` is unset.

## Per-run logs

Every run writes the full uncut byte stream (including raw ANSI from the remote) to `~/.cache/playbash/runs/<iso>-<host>-<playbook>.log`. **Do not `cat` these files** — the raw stream may include OSC and CPR sequences that hijack your terminal. Use `playbash log` (with no args for the most recent, or with a path):

```bash
playbash log                            # most recent run, sanitized
playbash log ~/.cache/playbash/runs/... # specific file, sanitized
```

`playbash log` strips terminal-hostile escapes and keeps SGR colors.

## Cron / scheduled runs

Add to crontab for scheduled maintenance:

```cron
# Daily at 3 AM
0 3 * * * /home/eugene/.local/bin/playbash run daily all

# Weekly (Sundays at 4 AM)
0 4 * * 0 /home/eugene/.local/bin/playbash run weekly all
```

When cron runs without a tty, the runner falls back to plain (non-rectangle, non-color) output suitable for log capture.

## Design notes

The technical rationale (PTY allocation, OSC-query bug, CRLF rectangle bug, docker-ce silent break, sidecar protocol, etc.) lives in [`dev-docs/playbash-design.md`](https://github.com/uhop/dotfiles/blob/main/dev-docs/playbash-design.md). The milestone log and what's still on the v3 roadmap is in [`dev-docs/playbash-roadmap.md`](https://github.com/uhop/dotfiles/blob/main/dev-docs/playbash-roadmap.md).
