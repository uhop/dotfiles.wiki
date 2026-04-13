# setup-periodic

Set up periodic scheduled tasks using systemd timers (Linux) or launchd system daemons (macOS). Creates the scheduler config, enables the timer, and checks for msmtp as a prerequisite.

## Usage

```bash
setup-periodic daily "4:00" "playbash run @self daily --report"
setup-periodic weekly "4:00 su" "playbash run @self weekly --report"
setup-periodic --list
setup-periodic --remove daily
```

## Schedule format

Schedule is specified as `<when> [<days>]`:

| Component | Syntax | Examples |
|---|---|---|
| **when** (time of day) | `HH:MM` | `4:00`, `23:30` |
| **when** (interval) | `Nh` (hours), `Nm` (minutes) | `4h`, `15m` |
| **days** (range) | `mo-fr` | `mo-fr`, `sa-su`, `sa-mo` (wrap-around) |
| **days** (list) | `mo,we,fr` | `tu,th`, `mo,we,fr` |
| **days** (day of month) | `1,15` | `1`, `1,15` |

Day names: `mo` `tu` `we` `th` `fr` `sa` `su` (3-char aliases like `mon`, `tue` also accepted).

### Examples

```bash
setup-periodic maint "4:00 mo-sa" "playbash run @self daily --report"
setup-periodic weekly "4:00 su" "playbash run @self weekly --report"
setup-periodic backup 4h "/path/to/backup"
setup-periodic health 15m "health-check"
setup-periodic report "6:00 1,15" "generate-report"
```

## Options

| Option | Description |
|---|---|
| `--email ADDRESS` | Notification email address |
| `--list` | List active periodic tasks |
| `--remove NAME` | Remove a periodic task |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

## Notification wrappers

Three wrappers for different contexts. All email via `sendmail` (msmtp) and are silent on clean success.

| Wrapper | Used by | What it does |
|---------|---------|--------------|
| `notify-playbash` | `setup-periodic` (playbash tasks) | Runs `playbash --report`, emails if exit non-zero or report non-empty |
| `notify-on-failure` | `setup-periodic` (generic tasks on macOS/cron) | Runs a command, emails captured output on non-zero exit |
| `notify-systemd-failure` | `email-notify@.service` (Linux) | Reads `journalctl` for the failed unit, emails via `sendmail` |

See [Workflows: maintenance &mdash; Scheduled maintenance](Workflows-maintenance#scheduled-maintenance) for full setup instructions.
