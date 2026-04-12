# Shell Environment

## .bashrc

Executed for every bash session (interactive and non-interactive). The file is organized into two phases: environment setup (always) and interactive setup (gated).

### Interactive detection

The internal variable `__INTERACTIVE` (`yes` or empty) gates interactive-only setup. Non-interactive shells (e.g., `ssh host some-command`) get PATH, exports, and aliases but skip completions, tool initialization, keybindings, and fastfetch. `VISUAL` is exported as `micro` independently.

### Prompt

- Color prompt enabled for `xterm-color`, `xterm-256color`, `screen-256color`
- Uses [bash-git-prompt](https://github.com/magicmonty/bash-git-prompt) (via brew) with `Single_line` theme
- xterm title set to `user@host: dir`

### Brew

Brew shell environment is initialized early. On Linux it uses the standard `/home/linuxbrew/.linuxbrew` path; on macOS it checks `/opt/homebrew` (Apple Silicon) then `/usr/local` (Intel).

### PATH additions

| Path | Purpose |
|---|---|
| `~/bin` | User scripts |
| `~/.local/bin` | Custom CLI utilities |
| `$(brew --prefix)/opt/util-linux/bin` | util-linux tools |
| `$(brew --prefix)/opt/util-linux/sbin` | util-linux admin tools |
| `$PYENV_ROOT/bin`, `$PYENV_ROOT/shims` | pyenv |
| `$BUN_INSTALL/bin` | Bun runtime |
| `~/.lmstudio/bin` | LM Studio |

PATH is deduplicated at the end of `.bashrc` using a bash function `_dedup_path()` that also ensures the nvm path comes first.

### Tool initialization

| Tool | What it does |
|---|---|
| **bash-completion** | Loaded from brew prefix |
| **git-completion** | Loaded from `~/.config/git/git-completion.bash` |
| **nvm** | Node Version Manager — sets `NVM_DIR`, sources nvm and its completions |
| **pyenv** | Python version manager |
| **bun** | JavaScript runtime |
| **doas** | Completion for `doas` command |
| **xc** | Task runner completion |
| **zoxide** | `z` command (`cd` replacement) via `zoxide init bash` |
| **broot** | File manager launcher `br` |
| **fzf** | Fuzzy finder — sets up keybindings and custom completions (see below) |
| **playbash** | Bash completion for the `playbash` runner |
| **pet** | Snippet manager — `ppet`, <kbd>Ctrl+x Ctrl+r</kbd> search, <kbd>Ctrl+n</kbd> next parameter |
| **iterm2** | iTerm2 shell integration (if available) |

### fzf completions

When fzf is available, custom completions are registered:

| Completion type | Commands |
|---|---|
| **Directory** | `z`, `tree`, `ltr`, `zl` |
| **Path** | `cp`, `mv`, `rm`, `cat`, `l`, `ls`, `ll`, `la`, `lla`, `l.`, `mic`, `micro`, `gimme`, `cpg`, `mvg`, `rcp`, `rmv`, `rup`, `rsy` |
| **Host** | `ping`, `prettyping`, `sftp`, `ssht`, `mosh`, `mosht` |

Also sources [fzf-git.sh](https://github.com/junegunn/fzf-git.sh) from `~/.local/vendors/` if available.

### Exports

| Variable | Value | Purpose |
|---|---|---|
| `EDITOR` | `micro` | Default editor |
| `VISUAL` | `micro` | Visual editor |
| `BASH_SILENCE_DEPRECATION_WARNING` | `1` | Suppress macOS zsh warning |
| `FORCE_COLOR` | `3` | Force 256-color support in tools |
| `GITHUB_USERNAME` | *(from chezmoi)* | Used by utilities and `JOT_AWS_S3_BUCKET` |
| `JOT_AWS_S3_BUCKET` | `${GITHUB_USERNAME}-notes` | S3 bucket for `jot` |

### Startup display

On interactive terminals (not inside Windsurf), [fastfetch](https://github.com/fastfetch-cli/fastfetch) is shown at shell level 1 (direct terminal) or level 2 inside tmux.

### .env loading

If `~/.env` exists, its contents are exported via `set -a` / `. ~/.env` / `set +a`.

---

## .bash_aliases

Sourced by `.bashrc` unconditionally (available to both interactive and non-interactive shells). Contains aliases, functions, and safety nets grouped by category.

Git alias completions are declared in `.bash_aliases` via the `__git_alias_completions` associative array (maps alias name to git subcommand), then wired up by `.bashrc` in the interactive block after bash-completion is loaded.

### doas / sudo

If `doas` is installed and configured (`/etc/doas.conf` exists), `sudo` is aliased to `doas`.

### Listing files (eza)

| Alias | Expansion | Description |
|---|---|---|
| `l` | `eza` | Plain listing |
| `ls` | `eza --grid --color auto --icons --sort=type` | Grid with icons |
| `ll` | `eza --long --color always --icons --sort=type` | Long format |
| `la` | `eza --grid --all ...` | All files, grid |
| `lla` | `eza --long --all ...` | All files, long |
| `ltr` | `eza -l -t modified -r` | Long, sorted by modification time (newest last) |

**`l.`** — function that lists dotfiles only: `l. [dir]`

### Directory navigation (zoxide)

| Alias | Expansion |
|---|---|
| `..` | `z ..` |
| `...` | `z ../../` |
| `....` | `z ../../../` |
| `.4` | `z ../../../../` |
| `.5` | `z ../../../../../` |
| `~` | `z ~` |
| `-` | `z -` |

**`up N`** — go up N directories: `up 3` = `cd ../../../`

**`zl [dir]`** — `z` into a directory and list it.

**`mkz`** / **`mkcd`** — create directory and `z` into it.

### File safety nets

| Alias | What it does |
|---|---|
| `rm` | `rm -I --preserve-root` (Linux) or `rm -I` (macOS) |
| `mv` | `mv -iv` (interactive, verbose) |
| `cp` | `cp -iv` |
| `ln` | `ln -i` |
| `chown`, `chmod`, `chgrp` | `--preserve-root` (Linux only) |
| `mkdir` | `mkdir -pv` (create parents, verbose) |
| `wget` | `wget -c` (resume downloads) |

### rsync-based transfers

Available when `rsync` is installed:

| Alias | Description |
|---|---|
| `cpg` | rsync copy with aggregate progress (`--info=progress2 --no-inc-recursive`) |
| `mvg` | rsync move with aggregate progress (same flags + `--remove-source-files`) |
| `rcp` | rsync copy with per-file progress (`-v --progress`) |
| `rmv` | rsync move with per-file progress (same flags + `--remove-source-files`) |
| `rup` | rsync update — skip newer files on receiver (`-u`) |
| `rsy` | rsync sync — update + delete extraneous files on receiver (`-u --delete`) |

### Git shell aliases

Shortcuts that wrap git commands with colored output via `echoRun`:

| Alias | Git command | Completion |
|---|---|---|
| `gst` | `git status` | ✓ |
| `gco` | `git checkout` | ✓ |
| `gcob` | `git checkout -b` | ✓ |
| `gcm` | `git commit` | ✓ |
| `gbr` | `git branch` | ✓ |
| `grs` | `git restore` | ✓ |
| `gpull` | `git pull` | ✓ |
| `gpush` | `git push` | ✓ |
| `gsw` | `git switch` (defaults to main branch) | ✓ |
| `gme` | `git merge` (defaults to main branch) | ✓ |
| `gls` | `git ls` (pretty log) | |
| `gll` | `git ll` (pretty log + numstat) | |
| `glsf` | `git lsf` (pretty log + graph + follow) | |
| `gg` | `git gui` | |
| `gk` | `gitk --all` | |

### Colorized output

| Alias | What it does |
|---|---|
| `grep` | `grep --color=auto` |
| `egrep` | `egrep --color=auto` |
| `fgrep` | `fgrep --color=auto` |
| `diff` | `diff --color=auto` |

### Better replacements

| Alias | Replacement | Notes |
|---|---|---|
| `cat` | `bat` or `batcat` | Syntax highlighting |
| `ping` | `sudo prettyping --nolegend` | Visual ping (only if `prettyping` installed) |
| `top` | `htop` | Interactive process viewer |
| `du` | `ncdu` (no args) / real `du` (with args) | Interactive disk usage when browsing, standard `du` otherwise |
| `help` | `tldr` | Short command examples |
| `duf` | `duf -only local,fuse` | Disk usage overview |
| `bc` | `bc -l` | Calculator with math library |
| `mount` | Pretty-print (no args) / real `mount` (with args) | Shows column-formatted table when listing, passes through for actual mounts |

### System shortcuts

| Alias | Description |
|---|---|
| `h` | `pick` — interactive command reference (see [Utilities &sect; pick](Utilities#pick)) |
| `j` | `jobs -l` |
| `df` | `df -kh` |
| `dd` | `dd status=progress` |
| `free` | `free -m` |
| `env` | `env \| sort` (no args only; with args falls through to standard `env`) |
| `path` | Print `$PATH` entries one per line |
| `mic` | `micro` |
| `lzd` | `lazydocker` |
| `lzg` | `lazygit` |

### Power management

| Alias | Description |
|---|---|
| `poweroff` / `shutdown` / `poff` | Power off (`systemctl poweroff` or `shutdown -h now`) |
| `reboot` | Reboot (`systemctl reboot` or `shutdown -r now`) |

### Process inspection

| Alias | Description |
|---|---|
| `psmem` | Processes sorted by memory (Linux) |
| `psm10` | Top 10 memory consumers (Linux) |
| `psr` | Top CPU-intensive processes |
| `psm` | Top memory-intensive processes |
| `pse` | Process tree (Linux) |
| `psg PATTERN` | Search running processes |
| `pst` | Processes with start time and elapsed |
| `oports` | List open listening ports |
| `oports2` | Open ports via `ss` (Linux) |

### Network / ownership

| Alias/Function | Description |
|---|---|
| `gimme` | `chown $USER:$USER` — take ownership (Linux) |
| `dirty` | Watch dirty memory pages (Linux) |

### Search functions

**`where "pattern" [path/wildcard]`** — recursive grep with glob support, e.g., `where "TODO" "src/*.js"`. Uses `noGlob` to prevent shell expansion.

**`upfind [args]`** — run `find` in current directory and each parent up to `/`. Use `-h` flag to stop at `$HOME`.

**`upfd [args]`** — same as `upfind` but uses `fd` instead of `find`.

**`upsearch pattern`** — shortcut for `upfd -gH pattern` (glob, hidden files).

### Tree / grep filtered

| Alias | Description |
|---|---|
| `tre` | `tree` excluding common junk dirs (node_modules, .git, venv, etc.) |
| `gre` | `grep -r` excluding common dirs |

### Column truncation

**`nowrap [start] [-end]`** — pipe filter to truncate output to terminal width. Positive arg sets start column, negative sets offset from right edge.


### SSH + tmux helpers

| Function | Description |
|---|---|
| `ssht host [session]` | SSH into host and attach/create tmux session |
| `mosht host [session]` | Same via `mosh` |
| `ett host [session]` | Same via `et` (Eternal Terminal) |
| `kssh` | `kitten ssh` (Kitty) |
| `kssht host [session]` | Kitty SSH + tmux |

Default session name is `ssh_tmux`.

---

## .bash_profile / .profile

Both files are identical: they conditionally source `.bashrc` only when `$BASH_VERSION` is set.

- **`.bash_profile`** — sourced by bash login shells. Sources `.bashrc` to get the full interactive environment.
- **`.profile`** — sourced by non-bash login shells (bash prefers `.bash_profile`). Also sources `.bashrc` when running under bash.
