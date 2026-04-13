# Utilities

Custom CLI utilities in `~/.local/bin/`. Bash utilities use [options.bash](https://github.com/uhop/options.bash) for option parsing and rich terminal output. Node.js utilities use [Bun](https://bun.sh/) as the runtime.

## pick

Interactive command reference. Presents available commands by topic via fzf, shows a doc line with options and arguments, lets you edit the command, then echoes and runs it.

**Usage:**

```bash
pick              # list topics, pick one, then pick a command
pick git          # jump to git commands
pick rsync        # jump to rsync commands
git pick          # same as pick git (via git-pick)
h                 # alias for pick
h git             # alias for pick git
```

**Flow:** fzf shows commands with descriptions. A preview pane shows extended docs (option flags, argument specs). On selection, commands without arguments execute immediately; commands that take arguments present an editable prompt pre-filled with the command — append flags and hit Enter.

**Topics** are JSON files in `~/.local/share/pick/`, one per topic. Adding a topic is adding a file. Each entry has `cmd`, `desc`, optional `doc` (shown in preview), and optional `args` (false = execute immediately).

Complementary to [pet](https://github.com/knqyf263/pet) (personal snippets with gist sync). `pick` is the curated dotfiles reference; `pet` is for ad-hoc snippets you save over time.

## System maintenance

### upd

Update software with all available package managers.

**Usage:**

```
upd [options]
```

**Options:**

| Option | Description |
|---|---|
| `-c, --clean` | Run `cln` after updating |
| `-y, --yes` | Assume "yes" to all prompts |
| `-r, --restart-services` | After a `docker-ce` upgrade, restart `containerd` + `docker` instead of asking for a full reboot |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

**What it updates** (platform-dependent):

- `apt update` + `apt upgrade` (Debian)
- `dnf upgrade` (Red Hat-like)
- `snap refresh` (Debian)
- `flatpak update`
- `softwareupdate` (macOS)
- `mas upgrade` (macOS)
- `brew update` + `brew upgrade`
- tmux plugins (via TPM)
- `bun upgrade`

On Debian, after updating, scans the apt history for docker-related upgrades, AppArmor upgrades, and `/run/reboot-required`, then surfaces structured warnings via [`maintenance.sh`](Playbash-Server-Management) (printed locally; also written to `$PLAYBASH_REPORT` when run under `playbash`). With `-r`, a detected `docker-ce`/`containerd`/`docker-buildx-plugin`/`docker-compose-plugin` upgrade triggers `sudo systemctl restart containerd && sudo systemctl restart docker` (both whitelisted in `/etc/sudoers.d/chezmoi`, or in `doas.conf` if doas is installed — see [Application Notes § passwordless privilege escalation](Application-Notes#passwordless-privilege-escalation-sudoersd-default-and-doas-opt-in)); on failure, falls back to a reboot recommendation.

Use `upd -c` to run a full update followed by cleanup (equivalent to running `upd` then `cln`).

### cln

Clean unused versions and caches of software.

**Usage:**

```
cln [options]
```

**Options:**

| Option | Description |
|---|---|
| `-y, --yes` | Assume "yes" to all prompts |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

**What it cleans** (platform-dependent):

- `apt autoremove` + `apt autoclean` (Debian)
- `dnf autoremove` + `dnf clean all` (Red Hat-like)
- `flatpak uninstall --unused`
- `brew autoremove` + `brew cleanup --prune=all --scrub`
- `docker system prune -a`
- Node.js: updates major versions via `update-node-versions.js`, trims old minor versions via `trim-node-versions.js`

### update-dependencies

Clone or update the [options.bash](https://github.com/uhop/options.bash) library.

If `~/.local/share/libs/scripts` exists, pulls the latest changes. Otherwise, clones it as a sparse worktree (only `*.sh` and `README.md`).

**Usage:**

```
update-dependencies
```

### ollama-sync

Update all installed [ollama](https://ollama.com/) models by pulling the latest version of each.

**Usage:**

```
ollama-sync [options]
```

**Options:**

| Option | Description |
|---|---|
| `-v, --version` | Show version |
| `-h, --help` | Show help |

### dcm

Manage Docker Compose setups. Handles pulling, updating, stopping, and restarting services with automatic AppArmor recovery on Linux.

**Usage:**

```
dcm                          # Update current dir (pull + up)
dcm update ~/servers/monitor # Update specific setup
dcm status ~/servers         # Status for all setups under ~/servers
dcm prune                    # Prune unused Docker images globally
dcm down                     # Bring down current setup
```

**Commands:**

| Command | Description |
|---|---|
| `update`, `u` | Pull images, recreate changed containers (default) |
| `down`, `d` | Compose down (stop and remove) |
| `stop` | Compose stop (pause without removing) |
| `start` | Compose start (resume stopped services) |
| `restart` | Compose restart |
| `status`, `s` | Compose ps (show running services) |
| `prune`, `p` | Prune unused Docker images globally |

**Options:**

| Option | Description |
|---|---|
| `--force` | Pass `--force-recreate` to `docker compose up` |
| `-n, --dry-run` | Show commands without running |

If no command is given, `update` is the default. The optional `[dir]` argument defaults to the current directory. If the directory itself contains a compose file (`compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml`), that stack is used. Otherwise, `dcm` scans immediate subdirectories for compose files and operates on each one.

On Linux, if a Docker operation fails with an AppArmor-related error (`permission denied` / `cannot kill container`), `dcm` automatically runs `sudo aa-remove-unknown` and retries once. This is the *fail-safe* path; the *eager* path is `upd`/`cln` detecting an AppArmor upgrade and running `aa-remove-unknown` immediately, before docker has a chance to fail. Both paths are described under [Playbash Server Management](Playbash-Server-Management).

### dcms

`dcm` against every setup under `~/servers/`. Equivalent to `dcm ~/servers` with the standard `dcm` defaults. Skipped silently if `~/servers` does not exist.

**Usage:**

```bash
dcms
```

Used as the docker step inside `playbash-daily` and `playbash-weekly`.

### clean-completions

Remove bash completion files generated by `options.bash`. Mostly useful when iterating on a script's option set: stale completions can suggest flags that no longer exist.

**Usage:**

```bash
clean-completions
```

> Multi-host orchestration of `upd`, `cln`, `dcm`, `dcms`, and friends is handled by `playbash` &mdash; see [Playbash Server Management](Playbash-Server-Management).

### setup-periodic

Set up periodic scheduled tasks using systemd timers (Linux) or launchd system daemons (macOS). Creates the scheduler config, enables the timer, and checks for msmtp as a prerequisite.

**Usage:**

```bash
setup-periodic daily "playbash run @self daily --report"
setup-periodic weekly "playbash run @self weekly --report"
setup-periodic --list
setup-periodic --remove daily
```

**Options:** `--email ADDRESS` (notification recipient), `--time HH:MM` (default 04:00), `--list`, `--remove NAME`, `-v`, `-h`.

See [Workflows: maintenance &mdash; Scheduled maintenance](Workflows-maintenance#scheduled-maintenance) for full setup instructions.

### Notification wrappers

Three wrappers for different contexts. All email via `sendmail` (msmtp) and are silent on clean success.

| Wrapper | Used by | What it does |
|---------|---------|--------------|
| `notify-playbash` | `setup-periodic` (playbash tasks) | Runs `playbash --report`, emails if exit non-zero or report non-empty |
| `notify-on-failure` | `setup-periodic` (generic tasks on macOS/cron) | Runs a command, emails captured output on non-zero exit |
| `notify-systemd-failure` | `email-notify@.service` (Linux) | Reads `journalctl` for the failed unit, emails via `sendmail` |

## File operations

### imop

Optimize and convert images for the web. Automatically selects the best available tool for each format with fallback chains.

**Usage:**

```
imop photo.jpg                # Optimize in place
imop photo.jpg out.jpg        # Optimize to new file
imop photo.jpg photo.webp     # Convert to WebP
imop images/                  # Batch optimize in place
imop images/ output/          # Batch to output dir
imop --to webp images/        # Batch convert to WebP
```

**Commands:**

| Command | Description |
|---|---|
| `optimize`, `o` | Re-compress in same format (default) |
| `convert`, `c` | Convert to format of output file |
| `batch`, `b` | Process all images in a directory |

Commands can be omitted — `imop` infers the operation from arguments (file vs directory, same vs different extension).

**Options:**

| Option | Description |
|---|---|
| `-q, --quality N` | Quality 0–100 (default: 80) |
| `--lossy` | Force lossy compression |
| `--lossless` | Force lossless compression |
| `--best` | Use slow-but-best compressor (`guetzli`/`zopflipng`) |
| `--to EXT` | Target format for batch conversion |
| `--suffix TAG` | Append tag to output names |
| `-j, --jobs N` | Parallel jobs for batch (default: 1, 0 = nproc) |
| `-n, --dry-run` | Show commands without running |

**Tools (preference order):**

| Format | Mode | Tools |
|---|---|---|
| JPEG | lossless | `jpegoptim` |
| JPEG | lossy | `mozjpeg` (cjpeg) > `jpegoptim` |
| JPEG | best | `guetzli` (very slow, quality ≥ 84) |
| PNG | lossless | `oxipng` > `optipng` |
| PNG | lossy | `pngquant` + `oxipng` > `pngquant` + `optipng` |
| PNG | best | `zopflipng` (very slow) |
| WebP | | `cwebp` |
| AVIF | | `avifenc` |

### arx

View and extract archives of various types. Handles compression and archive formats automatically.

**Usage:**

```
arx archive.tar.gz          # List contents (default)
arx l archive.tar.gz        # List contents
arx list archive.tar.gz     # List contents
arx extract archive.tar.gz  # Extract to current directory
arx x archive.tar.gz ./dir  # Extract to a specific directory
```

**Commands:**

| Command | Description | Arguments |
|---|---|---|
| `list`, `l` | List available files (default) | `file-name` |
| `extract`, `x` | Extract all files | `file-name [path-to]` |

**Options:**

| Option | Description |
|---|---|
| `-v, --version` | Show version |
| `-h, --help` | Show help |

**Supported formats:**

- **Tar archives:** `.tar.br`, `.tar.bz2`, `.tar.gz`, `.tar.xz`, `.tar.zst`, `.tar`, `.tbz2`, `.tgz`
- **Archives:** `.7z`, `.deb`, `.rar`, `.zip`
- **Single files:** `.br`, `.bz2`, `.gz`, `.xz`, `.zst`, `.Z`

### jot

Encrypted notes editor using AWS S3 as storage. Files are decoded by extension — for example, `notes.md.gz.age` is decrypted by `age`, decompressed by `gzip`, edited, then re-encoded and uploaded.

**Usage:**

```
jot                            # List files (default)
jot notes                      # Edit file (prefix match)
jot edit notes.md.gz.age       # Edit file
jot list [prefix]              # List files
jot get notes                  # Download to current directory
jot put local.md remote.md     # Upload file
jot delete notes.md.gz.age     # Delete file
jot rename old.md new.md       # Rename file
```

**Commands:**

| Command | Description | Arguments |
|---|---|---|
| `edit`, `e` | Edit file | `file_name` |
| `list`, `l` | List available files | `[prefix]` |
| `get`, `g` | Download to current directory | `file_name` |
| `put`, `p` | Upload local file | `from_name to_name` |
| `delete`, `del`, `rm`, `d` | Delete file | `file_name` |
| `rename`, `mv`, `r` | Rename file | `from_name to_name` |

**Options:**

| Option | Description |
|---|---|
| `-x, --exact` | Exact file name match (no prefix search) |
| `-y, --yes` | Create new file without confirmation |
| `-n, --no` | Don't create new file |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

**Environment variables:**

| Variable | Default | Description |
|---|---|---|
| `JOT_AWS_S3_BUCKET` | *(required)* | AWS S3 bucket name |
| `JOT_AGE_KEY` | `~/.ssh/age.key` | Age encryption key |
| `JOT_SSH_PUB` | `~/.ssh/id_rsa.pub` | SSH public key (fallback for encryption) |
| `JOT_SSH_PRV` | `~/.ssh/id_rsa` | SSH private key (fallback for decryption) |

**Supported codecs:** `.age`, `.br`, `.bz2`, `.gz`, `.xz`, `.zst`

## Directory operations

### goup

Run a command in the current directory and each parent directory up to `/`.

**Usage:**

```
goup "make test"
goup "ls package.json 2>/dev/null && npm test"
```

**Options:**

| Option | Description |
|---|---|
| `-v, --version` | Show version |
| `-h, --help` | Show help |

The working directory is restored after execution completes.

### mount-raid

Mount a remote NFS filesystem as `/media/raid` (Linux) or `/Volumes/raid` (macOS).

**Usage:**

```
mount-raid server-name
```

**Options:**

| Option | Description |
|---|---|
| `-v, --version` | Show version |
| `-h, --help` | Show help |

Requires `sudo`. Uses `hard,timeo=600,rsize=1048576,wsize=1048576` mount options.

## Bootstrap helpers

### bootstrap-remote

Set up SSH access to a vanilla remote host: copy your public key and harden `sshd_config`.

**Usage:**

```bash
bootstrap-remote newhost              # dry-run (shows what would happen)
bootstrap-remote newhost --apply      # execute for real
bootstrap-remote newhost --apply --skip-harden  # key only, no hardening
```

**Options:**

| Option | Description |
|---|---|
| `--apply` | Execute commands (default: dry-run) |
| `--skip-copy-key` | Skip SSH key distribution |
| `--skip-harden` | Skip sshd_config hardening |
| `-k, --key` | Public key to copy (default: auto-detect) |

Hardening sets `PasswordAuthentication no` and `PermitRootLogin no`, then verifies access. Rolls back automatically on failure. See [Setting Up a New Machine](Setting-Up-a-New-Machine).

### bootstrap-dotfiles

Prepare a remote host for dotfiles installation. Generates a platform-specific install script, uploads it, and prints instructions.

**Usage:**

```bash
bootstrap-dotfiles newhost            # upload install script
ssht newhost                          # then run it interactively
/tmp/install-dotfiles.sh
```

**Options:**

| Option | Description |
|---|---|
| `--github-user` | GitHub username for chezmoi (default: uhop) |

The install script handles prerequisites, brew, and `chezmoi init --apply`. It prompts for sudo, chezmoi config, and offers a reboot at the end. Supports Debian/Ubuntu, Red Hat-like (Fedora, RHEL, CentOS, Rocky, Alma), macOS, and generic Linux (with manual prerequisite step).

## Git helpers

### gpurr

Pull the current repo with submodule recursion, then pull the main branch in each submodule.

```bash
gpurr
```

### gpwiki

Pull the current repo, then pull the main branch in `wiki/` if it exists.

```bash
gpwiki
```

### git-br

Pretty-formatted `git branch` showing branch name, subject, relative date, and author.

```bash
git br           # local branches
git br --all     # all branches
```

### git-brr

Remote branches sorted by committer date (most recent first).

```bash
git brr
```

### git-bs

Branch list sorted by author date in columnar format (date, author, branch, subject).

```bash
git bs           # local branches
git bs --all     # all branches
```

### git-mbs

Filter `git-bs --all` to show only branches by the current git user.

```bash
git mbs
```

### git-pull-main

Auto-detect the default branch from `origin`, checkout, and pull it.

```bash
git pull-main
```

### git-super-clean

Hard reset and deep clean: `git reset --hard` followed by `git clean --force -d -x`.

```bash
git super-clean
```

**Warning:** This removes all untracked files and directories, including ignored ones.

## Node.js helpers

These utilities run on [Bun](https://bun.sh/) and manage Node.js versions installed via [nvm](https://github.com/nvm-sh/nvm).

### update-node-versions.js

Update each installed major Node.js version to its latest release. For example, if Node 18.15.0 and 20.10.0 are installed, it runs `nvm install 18` and `nvm install 20` to get the latest patch versions.

```bash
update-node-versions.js
```

### trim-node-versions.js

Remove old minor/patch versions of Node.js, keeping only the latest version per major. For example, if both 20.10.0 and 20.11.0 are installed, it removes 20.10.0.

```bash
trim-node-versions.js
```

### Supporting modules

Modules live in `~/.local/share/utils/`:

- **`comp.js`** — Sorting comparator and less-function adapters (`adaptLess`, `compareNumbers`, `compareStrings`, `adaptReverse`)
- **`semver.js`** — Semver parsing and comparison (`getVersion`, `compareVersions`, `toVersionString`)
- **`nvm.js`** — nvm integration (`runNvm`, `getNodeVersions`)
