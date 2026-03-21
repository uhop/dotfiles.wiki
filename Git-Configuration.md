# Git Configuration

## Core settings

| Setting | Value | Purpose |
|---|---|---|
| `core.pager` | `diff-so-fancy \| less --tabs=4 -RFX` | Pretty diffs |
| `core.editor` | `micro` | Default editor |
| `core.autocrlf` | `input` | Convert CRLF→LF on commit, keep LF on checkout |
| `core.whitespace` | `trailing-space,-space-before-tab,cr-at-eol` | Whitespace error detection |
| `interactive.diffFilter` | `diff-so-fancy --patch` | Interactive staging diffs |
| `init.defaultBranch` | `main` | Default branch name |
| `pull.rebase` | `false` | Merge on pull (no rebase) |
| `push.autoSetupRemote` | `true` | Auto-track remote on first push |
| `remote "origin".prune` | `true` | Auto-prune stale remote branches on fetch |

## Color scheme

Configured for [diff-so-fancy](https://github.com/so-fancy/diff-so-fancy):

- **Old lines:** red bold, highlight on color 52
- **New lines:** green bold, highlight on color 22
- **Meta:** color 11
- **Fragment headers:** magenta bold
- **Function context:** color 146 bold
- **Commit hash:** yellow bold

## Pretty formats

### `better-oneline`

```
<hash> <decorations> <subject> (<relative date>) [<committer>]
```

Used by: `ls`, `ll`, `lsf`, `tree`

### `detailed-commit`

Multi-line format showing commit hash (short + full), decorations, date (absolute + relative), author, subject, and body.

Used by: `sl`, `last`

## Git aliases

### Navigation and inspection

| Alias | Command | Description |
|---|---|---|
| `git st` | `status` | Status |
| `git ls` | `log --oneline --pretty=better-oneline` | Compact log |
| `git ll` | `log --oneline --pretty=better-oneline --numstat` | Compact log + changed files |
| `git lsf` | `log --oneline --pretty=better-oneline --graph --follow` | Log with graph, follows renames |
| `git tree` | `log --oneline --pretty=better-oneline --all --graph` | Full branch graph |
| `git sl` | `log --graph --pretty=detailed-commit` | Detailed log with graph |
| `git last` | `log -1 --pretty=detailed-commit` | Last commit in detail |
| `git aliases` | List all configured aliases | |

### Branching

| Alias | Command | Description |
|---|---|---|
| `git co` | `checkout` | Checkout |
| `git cob` | `checkout -b` | Create and checkout branch |
| `git del` | `branch -D` | Force-delete branch |
| `git branches` | `br -a` | List all branches (uses custom `git-br`) |
| `git tags` | `tag` | List tags |
| `git remotes` | `remote -v` | List remotes |
| `git trim` | Delete all local branches except `main`/`master`/current, prune origin | Clean up old branches |

### Committing and pushing

| Alias | Command | Description |
|---|---|---|
| `git cm` | `commit` | Commit |
| `git save` | `add -A && commit -m 'chore: savepoint'` | Quick save-all commit |
| `git force-push` | `push --force-with-lease` | Safe force push |
| `git patch` | `--no-pager diff --no-color` | Plain-text patch output |
| `git precommit` | `diff --cached --diff-algorithm=minimal -w` | Review staged changes (ignore whitespace) |
| `git unmerged` | `diff --name-only --diff-filter=U` | List unmerged files |

### Reset and clean

| Alias | Command | Description |
|---|---|---|
| `git nuke` | `reset --hard` | Hard reset |
| `git purge` | `clean -fd` | Remove untracked files and directories |

### Merge inspection

| Alias | Description |
|---|---|
| `git merge-span` | Helper: compute parent range of a merge commit |
| `git merge-log` | Log of commits in a merge |
| `git merge-diff` | Diff of a merge |

### Author statistics

| Alias | Description |
|---|---|
| `git authors-list` | Authors sorted by commit count (with emails) |
| `git authors-count` | Authors sorted by commit count (names only) |

## Custom git commands (in ~/.local/bin)

These are standalone scripts available as `git <command>`:

| Command | Description |
|---|---|
| `git br` | Pretty branch list: name, subject, relative date, author |
| `git brr` | Remote branches sorted by committer date |
| `git bs` | Branch list in columnar format (date, author, branch, subject) |
| `git mbs` | Filter `git bs --all` to show only your branches |
| `git pull-main` | Auto-detect default branch, checkout, and pull |
| `git super-clean` | Hard reset + deep clean (removes all untracked including ignored) |

See [Utilities — Git helpers](Utilities#git-helpers) for details.

## Shell git aliases (in .bash_aliases)

Interactive shortcuts that echo the command before running:

| Shell alias | Git command | Tab completion |
|---|---|---|
| `gst` | `git status` | ✓ |
| `gco` | `git checkout` | ✓ |
| `gcob` | `git checkout -b` | ✓ |
| `gcm` | `git commit` | ✓ |
| `gbr` | `git branch` | ✓ |
| `grs` | `git restore` | ✓ |
| `gpull` | `git pull` | ✓ |
| `gpush` | `git push` | ✓ |
| `gsw` | `git switch` (defaults to main) | ✓ |
| `gme` | `git merge` (defaults to main) | ✓ |
| `gls` | `git ls` | |
| `gll` | `git ll` | |
| `glsf` | `git lsf` | |
| `gg` | `git gui` | |
| `gk` | `gitk --all` | |

## GUI

- **Font:** Hack Nerd Font Mono, size 14
- **Hub protocol:** SSH
- **LFS:** Enabled (clean, smudge, filter-process)

## Work configuration

The `[includeIf]` directive loads `~/.gitconfig-work` for repositories hosted under a specific GitHub organization. This allows separate name/email for work commits.
