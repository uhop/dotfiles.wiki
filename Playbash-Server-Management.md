# Playbash Server Management

Multi-host playbook runner for system maintenance. `playbash` runs bash playbooks across one or many hosts in parallel, captures structured events into a per-host sidecar, and renders a single aggregated summary at the end.

Replaces the previous Ansible-based maintenance stack. Built as a single-file Node entry plus three modules; no external dependencies beyond Node 20+, `ssh`, and `python3` (for the cross-platform PTY wrapper at `~/.local/libs/playbash-wrap.py`). Linux and macOS targets are supported end-to-end.

## Quick start

```bash
playbash list                           # show available playbooks
playbash hosts                          # show the fleet, other hosts, and groups (marks self)
playbash run host1 daily                 # one host
playbash run host1,host2,host3 daily       # comma-separated list
playbash run linux daily                # group from inventory
playbash run all daily                  # the fleet (`all` group), skips self
playbash run all,-host2 daily           # the fleet without host2
playbash run all,@self daily            # the fleet and this machine (runs locally, not via ssh)
playbash run @self daily                # local run
playbash run @self daily --report       # local run + plain-text report on stdout
playbash exec all -- uname -a           # one-shot command on every host
playbash push host3 ./setup.sh           # upload and run a custom script
playbash put all ./config.json /etc/app/config.json  # distribute a file
playbash get all /etc/hostname /tmp/hostname-{host}.txt  # fetch per-host
```

## Commands

All commands follow `playbash <cmd> <targets> <rest>` — targets always come first. Targets are a comma-separated list of hosts and groups from the [inventory](#inventory), `-name` removals, and `@self`.

| Command | Purpose |
|---|---|
| `playbash run <targets> <playbook>` | run a named playbook (managed path for hosts in `all`, auto-push for other inventory hosts) |
| `playbash push <targets> <script-path>` | upload a local script and run it — like `put` + execute |
| `playbash debug <targets> <playbook>` | same as `run` with `-n 0` (raw passthrough) and verbose summary (info events shown) |
| `playbash exec <targets> [--] <command...>` | one-shot command through the same wrapper / fan-out pipeline, no playbook |
| `playbash put <targets> <local-path> [<remote-path>]` | upload a file or directory to targets |
| `playbash get <targets> <remote-path> [<local-path>]` | download a file or directory from targets |
| `playbash list` | list playbooks installed in `~/.local/bin/playbash-*` |
| `playbash hosts` | list the fleet, the hosts outside `all`, and the groups, with `(self)` markers |
| `playbash log [host] [command]` | view a per-run log (most recent for that host/command; a path containing `/` is read directly) |
| `playbash log [host] [command] --stats` | show log file counts and sizes (per-host or per-command) |
| `playbash log [host] [command] --prune AGE` | delete logs older than AGE; dry-run by default, `--apply` to execute |
| `playbash doctor` | run a diagnostic checklist over the operator environment + per-host connectivity |

### Options

| Flag | Meaning |
|---|---|
| `-n, --lines N` | live output rectangle height (default 5 for run/push/debug; 0 for exec) |
| `-p, --parallel N` | max concurrent hosts in fan-out (default 0 = unlimited) |
| `--sudo` | prompt for a password and inject it when sudo/doas asks (see [Sudo support](#sudo-support)) |
| `--report` | write a plain-text summary of actionable events to stdout (run/push only) |
| `-N, --no-precheck` | skip the ssh connectivity pre-flight check |
| `--stats` | show log file counts and sizes (log subcommand only) |
| `--by-command` | break stats down by command within each host |
| `--prune AGE` | delete logs older than AGE, e.g. `2w`, `7d`, `24h`; dry-run by default |
| `--apply` | actually delete when used with `--prune` |
| `--verbose` | list individual files in `--prune` dry-run |

### Path templates

`put`, `get`, and `push` support `{host}` in paths, expanded per-target:

```bash
playbash get all /etc/hostname /tmp/hostname-{host}.txt
playbash put all /tmp/hostname-{host}.txt /etc/hostname
playbash push all /tmp/{host}/setup.sh    # skips hosts with missing files
```

For multi-host `get`, the local path must contain `{host}` to avoid overwrites. Default local path: basename for single target, `{host}-<basename>` for multiple.

### Custom playbook paths

If the playbook argument to `run` or `debug` contains `/`, it is treated as a file path to a custom script — always pushed (upload mode), no `playbash-` prefix required:

```bash
playbash run host3 ./check-disk.sh       # auto-push with notice
playbash push host3 ./check-disk.sh      # explicit push
```

#### Directory playbooks

The same slash-convention path may also point at a **directory**. This is for ad-hoc playbooks that need to ship private helpers — the whole directory is bundled and uploaded as one artifact.

```bash
playbash run  host3 ./reports/disk/      # auto-push with notice
playbash push host3 ./reports/disk/      # explicit push
```

Conventions:

- The directory must contain an executable **`main.sh`** entry point. `playbash` validates this up front and dies with `chmod +x ./reports/disk/main.sh` (or similar) before any ssh work starts if the bit is missing.
- The entire tree is `tar`'d and extracted into `~/.cache/playbash-staging/<dirname>/` on the remote.
- Sibling files in the directory are reachable from `main.sh` via `SCRIPT_DIR=$(cd "$(dirname "$0")" && pwd)` — the wrapper exec's `main.sh` by absolute path, so the standard idiom works.
- The playbash helper library is sourced the same way as in the single-file case: `source "${PLAYBASH_LIBS:-$HOME/.local/libs}/playbash.sh"`. `PLAYBASH_LIBS` is set by the runner to point at the staging root, where the staged `playbash.sh` lives.
- Templated paths like `./reports/{host}/` work — each host gets its own per-host directory pushed.
- Same caveat as single-file `push`: only self-contained playbooks work. A directory playbook that depends on chezmoi-managed scripts (`upd`, `cln`, `dcms`) will not run on hosts that lack them.

Sample layout:

```text
reports/disk/
├── main.sh        # entry point, executable, sources playbash.sh + helper.sh
└── helper.sh      # sibling helper, sourced by main.sh
```

## Inventory

Lives at `~/.config/playbash/inventory.json`. It names everything playbash may reach: a name the inventory does not list is refused before anything connects, so a server you only `ssh` to needs no marking to stay out.

The file stays out of the dotfiles repository, which is public: an inventory maps your internal network. Each machine keeps its own copy, and you copy a change to the others yourself:

```bash
playbash put all ~/.config/playbash/inventory.json ~/.config/playbash/inventory.json
```

```json
{
  "linux": ["host1", "host2", "host3"],
  "mac":   ["host4"],
  "all":   ["linux", "mac"],
  "web":   ["web1", "web2"],
  "web1":  { "address": "10.0.0.5", "user": "deploy" }
}
```

- **Array of strings**: a group. A member names a group, a host, or, after `-`, a host or a group to remove. A member that names no group is a host whose address is its name.
- **String**: a host's address, needed only when it differs from the name: `"web2": "web2.example.com"`.
- **Object with `address`**: the same, with extra attributes. Anything beyond `address` (`user`, `port`, …) is informational; ssh-side overrides belong in `~/.ssh/config`. A `managed` key is an error since playbash 3.7.0: delete the entry.

A host or group name can't be empty, hold a comma, or start with `-` or `@`.

### The `all` group is the fleet

`all` is an ordinary group, and the inventory must define it whenever it names a host. A fan-out over `all` reaches its hosts and nothing else, and those hosts are **managed**: `run` expects the playbooks pre-deployed at `~/.local/bin/playbash-*` by chezmoi (zero staging overhead).

A host outside `all` is reachable only when you name it or one of its groups. `run` pushes the playbook, helper library, and PTY wrapper to `~/.cache/playbash-staging/` there, with a notice (`· web1 not in all — pushing playbook`), so `exec`, `run`, and `push` need `python3` on such a host, while `put` and `get` need only ssh. `push` always uploads, in or out of `all`. Groups outside `all` suit servers playbash does not maintain: copy files to them with `put`, read files with `get`, and fan commands out with `exec`.

Keep the fleet's hosts in OS groups and build `all` from them, so a host added without an OS group stays out of the fleet. Written the other way round, with the hosts in `all` and `"linux": ["all", "-mac"]`, a new Mac forgotten in `mac` would land in `linux`.

### Group arithmetic

- A group's hosts are its additions, in order and without duplicates, minus its removals. A removal applies wherever it stands: `["-host2", "all"]` is the same as `["all", "-host2"]`.
- A group may name any group, anywhere in the file. A cycle is an error that names it.
- Removing a name that is neither a host nor a group is an error, so a typo can't leave a host in.
- Target lists on the command line follow the same rules: `playbash run all,-host2 daily`. Start the list with an addition, since a leading `-host2` reads as an option.

Tab completion offers `@self`, the groups, and the inventory's hosts, and completes a removal after a `-`. Until 3.7.0 any `~/.ssh/config` alias was a target and a completion candidate, and a `"managed": false` entry kept one out by hand.

### `@self`

The special target **`@self`** is the local machine, under its hostname. It runs **locally as a child process** (no ssh) and is the standard form for scheduled local runs (`playbash run @self daily --report`). It works in mixed lists too: `playbash run @self,host2 daily`, `playbash run all,@self daily`. Any other name for the local machine is skipped (see [Self detection](#self-detection)). `@self` belongs to the command line: a group can't name it.

### Offline host detection

Before any ssh work, the runner probes all targets with `ssh -o ConnectTimeout=2 true` (parallelized). Offline hosts are shown with a distinct `offline` status and excluded from success/failure counts. Use `-N` / `--no-precheck` to skip the probe.

### Compressed transport for `put` / `get` / staging

Every byte-transport pipeline in playbash compresses with zstd when both sides of the SSH connection can speak it:

- **`put`** / **`get`** on **directories** &mdash; the tar stream runs through zstd before/after ssh.
- **`put`** / **`get`** on **single files** &mdash; the file content runs through zstd directly; no tar involved.
- **Directory-playbook staging** &mdash; same as directory `put` (tar + zstd).
- **Single-file staging** (pushing the PTY wrapper, the helper library, or a custom playbook script to a vanilla host) &mdash; same as single-file `put`.

On text-heavy content (shell scripts, configs, logs, dotfiles) this typically sends 3-5&times; fewer bytes at near-zero CPU cost. Single-file transfers compress **unconditionally** when zstd is available &mdash; we trade ~1-2% framing overhead on already-compressed content (tarballs, jpegs) for the simpler "if the capability is there, it gets used" rule. `exec` is the only transfer-like command that never compresses because it doesn't send a byte payload at all.

The local side uses Node's built-in **`zlib.createZstdCompress`** / **`createZstdDecompress`** (available since Node 22.15, April 2025). No `zstd` binary on the operator's box is required &mdash; every supported Node LTS carries the codec. "Supported" here means the set still in security-support per [endoflife.date/nodejs](https://endoflife.date/nodejs); end-of-life Nodes may lack the codec and fall back to raw transport transparently. The remote side still uses the `zstd` binary because the remote is a raw shell, not a Node process.

Capability is detected per host:

- **Local check** is static: `typeof zlib.createZstdCompress === 'function'`. Present on any in-support Node release; only returns false on end-of-life Nodes.
- **Remote probe** is a single `command -v zstd` over ssh, cached on disk at `~/.cache/playbash/capabilities/<host>.json`. First transfer to a host costs one extra ssh round trip for the probe; subsequent transfers (any process, any day) read the cache.
- **`playbash doctor`** probes every reachable host and warms the cache &mdash; each host shows a `zstd: present` or `zstd: missing on remote` line. If you install zstd on a host that previously lacked it, run `playbash doctor` to refresh the cache, or delete the JSON file directly.
- **Missing zstd on the remote**, or a Node old enough to lack `createZstdCompress`, falls through to raw transport silently &mdash; a capability miss never fails a transfer. No gzip fallback; the choice is zstd-or-nothing.

## Single-host vs fan-out

A single resolved target uses the **live rectangle** (last N lines of output, sticky to the most recent activity, ANSI-sanitized so the local terminal stays clean).

Multiple targets switch to a **status board**: one line per host updating in place, a dim `─` separator, then the focused host's last N lines below. Focus is the most-recently-active running host, sticky for 500ms to avoid thrashing. `exec` disables the rectangle by default (output is shown per-host in the summary instead); opt in with `-n 5`. Each host gets its own log file under `~/.cache/playbash/runs/<host>/<command>/`.

After the run, per-host summaries print in input order. Cross-host events with the same `(level, kind, target)` are aggregated into one line at the bottom (e.g. `⏵ reboot · 3 hosts: host1, host2, host3`).

## Interrupt a run with Ctrl+C

A single Ctrl+C interrupts the current section of the host on screen, and the run goes on. Use it when one host shows something wrong while the others still work. A second Ctrl+C within 2 seconds cancels the whole run, which is what every Ctrl+C did before 3.8.0. The details follow:

- **The host on screen** is the one the status board showed a second before the press, because focus can move to another host just before the press lands. The board keeps that host on screen for 3 seconds and names it on the row under the header. In a single-host run, it's that host.
- **What stops** is the section that host is running. Its playbook goes on to the next section, the summary lists `section interrupted`, and the host ends with `exit 1`. With `exec`, the command itself stops, since it has no sections.
- **A host with an older wrapper** stops as a whole and shows `interrupted`, under `run` and `exec` alike. A host runs the wrapper it had when the run started, so the first run after an update meets the old wrapper on every managed host.
- **Without a terminal**, as under a scheduler, and during `put` and `get`, a single Ctrl+C cancels everything.

A playbook run by hand on a host works the same way: one Ctrl+C ends the running section, and two within 2 seconds end the playbook.

## Self detection

By IP. The runner enumerates `os.networkInterfaces()` plus loopback ranges, then `dns.lookup`s each target. If the resolved IP is on a local interface, the target is self.

- A target that is self is dropped from the list with a one-line `· skipping self (...); add @self to include` notice, unless the list names `@self`.
- A list of nothing but self is **refused** with the same hint; running the bare script directly (`playbash-daily`) works too.
- With `@self`, self runs **locally as a child process** (no ssh), reusing the same sidecar/summary pipeline. Its address is `localhost`, so it runs locally even when DNS can't place the machine.
- The `--self` flag is gone since 3.7.0, and passing it fails with a pointer to `@self`.

Two known blind spots, both deferred fixes:

- VPN false positive (a VPN interface IP is treated as self).
- `~/.ssh/config` Host alias false negative (an alias that resolves only at ssh time is invisible to `dns.lookup`). `@self` runs the local machine locally anyway.

## Reporting model

Playbooks emit structured events into a JSON-lines sidecar. Two helper libraries write into the sidecar; both also pretty-print to stderr when `$PLAYBASH_REPORT` is unset (i.e. when the script runs by hand):

- **`~/.local/libs/playbash.sh`** — sourced by playbook scripts (`playbash-daily`, etc.). Provides `playbash_info`, `playbash_warn`, `playbash_error`, `playbash_action`, `playbash_reboot`, `playbash_step`, `playbash_section` and `playbash_section_report` (a step that may fail without stopping the rest), and `playbash_local` (below).
- **`~/.local/libs/maintenance.sh`** — sourced by maintenance scripts (`upd`, `cln`). Provides `report_reboot`, `report_warn`, `report_action`. Plus `maintenance::snapshot_apt` / `maintenance::check_apt_since` for detecting docker-related upgrades, AppArmor upgrades (with eager `aa-remove-unknown` and a recovery marker for interrupted runs), and `/run/reboot-required` after the apt step.

The runner aggregates events at the renderer level: identical `(level, kind, target, msg)` events from multiple sources collapse into one user-visible line per host; identical `(level, kind, target)` events across hosts produce one aggregated line at the bottom.

## Built-in playbooks

| Playbook | Runs |
|---|---|
| `playbash-hello` | one-line smoke test |
| `playbash-sample` | exercises the rectangle (sleeps + a fake progress bar + a few sidecar events) |
| `playbash-daily` | `chezmoi update` → `claude-config-update` → local additions → `dcms` → `upd -ry` |
| `playbash-weekly` | `chezmoi update` → `claude-config-update` → local additions → `dcms` → `upd -cry` (with cleanup) |
| `playbash-clean` | `chezmoi update` → `claude-config-update` → local additions → `cln -y` (fleet cleanup) |

All playbooks live at `~/.local/bin/playbash-*` on every managed host (chezmoi-deployed). They are **directly runnable by hand** — sourcing `playbash.sh` falls back to pretty-printing on stderr when `$PLAYBASH_REPORT` is unset.

## Host-local additions

One host can add steps to a fleet playbook without the repository naming that host. When the playbook calls `playbash_local`, it sources `~/.config/playbash/local/<name>.sh` if this host has one, where `<name>` is the short name you give `playbash run`: `daily.sh` for `playbash-daily`. The built-in playbooks call it right after `chezmoi update` and `claude-config-update`.

```bash
# on host1 only: ~/.config/playbash/local/daily.sh
playbash_section reports  make-reports --daily
```

```bash
playbash put host1 ./daily.sh ~/.config/playbash/local/daily.sh   # copy it there
```

- The file is a fragment, not a command: it is not executable and not on `PATH`. It sits beside the inventory and, like it, stays out of chezmoi.
- Its `playbash_section` steps appear in the run summary like any other. A file that does not parse is skipped with an error, and a failure inside it fails the run; neither stops the rest of the playbook.
- A directory playbook (`main.sh`) names itself: `playbash_local weekly`.
- `playbash doctor` lists each host's additions and flags one that does not parse.

## Per-run logs

Every run writes the full uncut byte stream (including raw ANSI from the remote) to `~/.cache/playbash/runs/<host>/<command>/<timestamp>.log`. **Do not `cat` these files** — the raw stream may include OSC and CPR sequences that hijack your terminal. Use `playbash log`:

```bash
playbash log                            # most recent run across all hosts
playbash log host3                       # most recent run for this host
playbash log host3 daily                 # most recent daily run for host3
playbash log ~/.cache/playbash/runs/... # specific file (backward compat)
```

`playbash log` strips terminal-hostile escapes and keeps SGR colors.

### Log stats

```bash
playbash log --stats                    # per-host breakdown
playbash log host3 --stats               # per-command breakdown for one host
playbash log --stats --by-command       # per-host + per-command breakdown
```

### Log pruning

```bash
playbash log --prune 7d                 # dry-run: show what would be deleted
playbash log --prune 7d --verbose       # dry-run with file listing
playbash log --prune 7d --apply         # actually delete
playbash log host3 --prune 3d --apply    # prune one host only
```

Age units: `w` (weeks), `d` (days), `h` (hours), `m` (minutes). Empty directories are cleaned up automatically after pruning. Suitable for scheduling via `setup-periodic`:

```bash
setup-periodic add prune-logs "5:00 su" "playbash log --prune 2w --apply"
```

## Diagnostics

`playbash doctor` runs a one-shot health check over the operator environment and per-host connectivity, with remediation hints under any failures. Use it when something feels off — before reaching for `ssh -vvv`.

```bash
playbash doctor
```

What it checks:

**Environment** (operator-side, sequential):

- `~/.ssh/config` exists.
- Effective `ControlMaster auto`, `ControlPersist`, `ControlPath` (queried via `ssh -G` so `Host *` and `Match` blocks apply).
- A private key exists in `~/.ssh` (`id_ed25519`, `id_rsa`, `id_ecdsa`, or `id_dsa`).
- `ssh-agent` has at least one identity loaded (best-effort — macOS keychain may bypass this and that's fine).
- Inventory file is present and valid, reported as hosts in `all`, other hosts, and groups.
- Local playbooks at `~/.local/bin/playbash-*` are executable.
- `~/.local/libs/playbash.sh` and `~/.local/libs/playbash-wrap.py` are deployed.
- `python3` is on `PATH` (needed for `@self` runs).
- Run logs: file count and total size under `~/.cache/playbash/runs/`.

**Hosts** (per host in `all`, in parallel; hosts outside the fleet aren't playbash's to keep healthy):

- Connectivity probe via `ssh -o BatchMode=yes -o ConnectTimeout=5 <host> true`. Failures are classified (`auth`, `timeout`, `refused`, `unknown host`, `host key`, …) and each gets a tailored remediation hint.
- Short-name hosts (no `.` or `:` in the address) get a warning if there's no matching `Host` entry in `~/.ssh/config` or any `Include`'d file. FQDNs and IPs skip this check — they resolve directly via DNS.
- Self entries are skipped with `(self) — skipped`.

The output is a green/orange/red checklist with a `N ok · N warn · N fail` summary. Exit code is `0` if everything is OK or only warnings, `1` if any check fails.

```text
playbash doctor

environment:
  ✓ ssh config      /home/eugene/.ssh/config
  ✓ ControlMaster   auto
  ✓ ControlPersist  300
  ✓ ssh-agent       1 key loaded
  ✓ inventory       7 hosts in all, 3 groups
  ✓ playbooks       4 found, all executable
  ...

hosts:
  ✓ host1  host1  reachable in 0.4s
  ✗ host4  host4  unknown host
      → host not resolving — fix DNS / /etc/hosts, or set `HostName` in
        the matching ~/.ssh/config Host entry
  ✓ host2  host2  reachable in 0.6s
  ✓ host5  host5  (self) — skipped

17 ok · 0 warn · 1 fail
```

## Scheduled runs

Each managed host runs its own timer via `setup-periodic`:

```bash
setup-periodic add daily "4:00 mo-sa" "playbash run @self daily --report"
setup-periodic add weekly "4:00 su" "playbash run @self weekly --report"
```

`@self` resolves to the local hostname and runs locally (no SSH). `--report` produces a plain-text summary of actionable events for the notification wrapper. See [Workflows: maintenance](Workflows-maintenance#scheduled-maintenance) for full setup instructions, fleet-wide deployment, and notification details.

Fleet-wide setup from an operator machine:

```bash
playbash exec all -- setup-periodic add daily "4:00 mo-sa" "playbash run @self daily --report"
```

When running without a tty, the runner falls back to plain (non-rectangle, non-color) output suitable for log capture.

## Sudo support

By default, playbash detects interactive password prompts (sudo, doas, generic `Password:`) and kills the process — hosts that need a password show `needs sudo` in the summary. This is the right default for managed hosts where NOPASSWD sudoers rules are pre-configured.

Since 3.6.0 the kill reaches the **remote** side too: on any stuck cancel (`needs sudo`, wrong password, `stuck (idle)`) the runner terminates the remote PTY wrapper over a fresh ssh channel, and the wrapper's signal handler kills its whole bash subtree — no more orphaned `sudo` waiting on the target, no manual `pkill -f playbash` afterward. Playbook steps are idempotent by contract, so after a stuck kill it is safe to re-run the playbook on that host as-is.

For hosts that require a password, pass `--sudo`:

```bash
playbash exec host3 --sudo 'sudo apt update'
playbash run all daily --sudo
```

The operator is prompted once (before the run starts, with echo disabled). The password is injected into each host's PTY when the sudo/doas prompt appears. In fan-out mode, the same password is used for all hosts.

- **Correct password:** sudo authenticates, the playbook continues normally.
- **Wrong password:** detected via `Authentication failed` / `Sorry, try again` or a second prompt. The host is killed with `wrong password` status within ~3 seconds.
- **Multiple sudo calls in one playbook:** the runner injects the password on the **first** prompt only. This works because sudo natively caches the credential for ~5 minutes within the same PTY session — subsequent `sudo` calls reuse the cache and never re-prompt. If a playbook spaces sudo calls more than 5 minutes apart (the default `timestamp_timeout`), the cache expires and the next prompt is misidentified as a wrong-password retry. In practice this is not an issue: typical playbooks finish well within the window, and managed hosts use NOPASSWD sudoers rules so no prompt appears at all.
- **Security:** the password lives only in Node process memory for the run's lifetime. It travels through the encrypted ssh channel to the PTY wrapper's stdin relay, never written to disk or logs. Sudo disables terminal echo before reading, so the password does not appear in the PTY output stream (verified with sudo-rs).

### Sudo for `put` and `get`

`put` and `get` also accept `--sudo` for transferring files to/from root-owned paths:

```bash
playbash put host3 --sudo ./nginx.conf /etc/nginx/nginx.conf
playbash get host3 --sudo /etc/shadow
playbash put all --sudo ./conf.d/ /etc/nginx/conf.d/
```

The mechanism differs from run/exec/push/debug: transfers use `sshRun` (non-PTY, `BatchMode=yes`), not the PTY wrapper; `@self` runs the same commands through a local `sh`, no ssh. With `--sudo`, the remote command is wrapped in `sudo -k -S sh -c '...'` (`-k` so a cached sudo ticket never skips the password read) and the password is prepended to stdin as a single line ahead of the file content. `sudo -S` reads the password from stdin, then the remainder flows to the wrapped command (`cat >` for uploads, `cat`/`tar` for downloads).

- **Wrong password** is detected via stderr patterns (`Sorry, try again` / `Authentication failed`), same as the PTY path.
- **Local sudo** (reading a local root-owned file for `put`, or writing to a local root-owned path for `get`) is not supported. Workaround: `sudo cp /etc/shadow /tmp/shadow && playbash put ...`.

### Extending the sudo cache window

If a playbook legitimately runs longer than 5 minutes between sudo calls, you can raise sudo's `timestamp_timeout` on the target host. Create a **separate** sudoers drop-in — do not edit `/etc/sudoers.d/chezmoi` (that file is chezmoi-managed and will be overwritten on next apply):

```bash
# Allow 30-minute sudo credential cache (default is 5)
echo 'Defaults timestamp_timeout=30' | sudo tee /etc/sudoers.d/timeout
sudo chmod 0440 /etc/sudoers.d/timeout
sudo visudo -cf /etc/sudoers.d/timeout   # validate syntax
```

Doas uses a hardcoded 5-minute persist window (compile-time constant) — there is no `doas.conf` knob to change it. For long-running doas playbooks, the only workaround is NOPASSWD rules for the specific commands involved.

**Coexistence with chezmoi-managed files:** chezmoi manages `/etc/sudoers.d/chezmoi` (NOPASSWD rules only, fully overwritten on each apply) and, if doas is installed, the marked section of `/etc/doas.conf` (between `# BEGIN chezmoi-managed` / `# END chezmoi-managed`). Neither file sets cache timeouts. A separate drop-in like `/etc/sudoers.d/timeout` is safe — chezmoi never touches it. For doas, custom rules placed outside the chezmoi markers are also preserved across applies.

## Design notes

The technical rationale (PTY allocation, OSC-query bug, CRLF rectangle bug, docker-ce silent break, sidecar protocol, etc.) lives in [`dev-docs/playbash-design.md`](https://github.com/uhop/dotfiles/blob/main/dev-docs/playbash-design.md). The milestone log is in the project vault (v1–v3 complete).
