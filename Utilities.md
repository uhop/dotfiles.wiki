# Utilities

Custom CLI utilities in `~/.local/bin/`. Bash utilities use [options.bash](https://github.com/uhop/options.bash) for option parsing and rich terminal output. Node.js utilities use [Bun](https://bun.sh/) as the runtime.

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
| `-v, --version` | Show version |
| `-h, --help` | Show help |

**What it updates** (platform-dependent):

- `apt update` + `apt upgrade` (Debian)
- `snap refresh` (Debian)
- `flatpak update`
- `softwareupdate` (macOS)
- `mas upgrade` (macOS)
- `brew update` + `brew upgrade`
- tmux plugins (via TPM)
- `bun upgrade`

After updating, checks if a reboot is required (Debian) and warns accordingly.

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
dcm                          # Update current dir (pull + up + prune)
dcm update ~/servers/monitor # Update specific setup
dcm update --all             # Update all setups under ~/servers
dcm status --all             # Show status of all setups
dcm down                     # Bring down current setup
```

**Commands:**

| Command | Description |
|---|---|
| `update`, `u` | Pull images, recreate changed containers, prune (default) |
| `down`, `d` | Compose down (stop and remove) |
| `stop` | Compose stop (pause without removing) |
| `start` | Compose start (resume stopped services) |
| `restart` | Compose restart |
| `status`, `s` | Compose ps (show running services) |

**Options:**

| Option | Description |
|---|---|
| `--all` | Operate on every setup under `~/servers` |
| `--force` | Pass `--force-recreate` to `docker compose up` |
| `--no-prune` | Skip image pruning after update |
| `-n, --dry-run` | Show commands without running |

If no command is given, `update` is the default. The optional `[dir]` argument defaults to the current directory; it must contain a `compose.yaml` (or `compose.yml`, `docker-compose.yaml`, `docker-compose.yml`).

On Linux, if a Docker operation fails with an AppArmor-related error (`permission denied` / `cannot kill container`), `dcm` automatically runs `sudo aa-remove-unknown` and retries once.

### ansible-inventory-transfer

Transfer Ansible inventory to a remote server. Reads current inventory via `ansible-inventory --list`, adds current host to OS-appropriate group (Linux/Darwin), excludes target host, and copies via SSH as `~/ansible/inventory.yml` in YAML format.

**Usage:**

```bash
ansible-inventory-transfer croc    # Transfer to croc (adds current host to its OS group, excludes croc)
```

**Example:**

On a Linux machine `uhop`, running `ansible-inventory-transfer croc` generates inventory for `croc`:

```yaml
all:
  children:
    Linux:
      hosts:
        croc:
        mini:
        nuke:
        uhop:
    Darwin:
      hosts:
        mini2:
```

Note: `croc` is excluded from its own inventory (to prevent self-management), and `uhop` is added to the `Linux` group. The inventory is saved to `~/ansible/inventory.yml` on the target server.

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
