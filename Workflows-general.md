# Workflows: general

Everyday workflows provided by this project.
For git-specific workflows see [Workflows: git](Workflows-git).
For remote access see [Workflows: remote](Workflows-remote).
For system maintenance see [Workflows: maintenance](Workflows-maintenance).
For the full alias and function reference see [Shell Environment](Shell-Environment).

## Terminal setup

The primary environment is **Ghostty** or **Kitty** with **tmux**. As a fallback, **Alacritty** + **tmux** works equally well.

All three emulators are configured by this project (`~/.config/ghostty/`, `~/.config/kitty/`, `~/.config/alacritty/`). tmux configuration lives in `~/.config/tmux/` with plugin management via TPM. See [Application Notes](Application-Notes) for tmux plugin installation and Kitty-specific setup.

## CLI editing

The shell uses **fzf** for fuzzy finding everywhere:

- <kbd>Ctrl+R</kbd> &mdash; search command history (with preview; `pet` snippets are accessible via <kbd>Alt+s</kbd> when `pet` is installed).
- <kbd>Ctrl+T</kbd> &mdash; insert a file path from the current tree.
- <kbd>Alt+C</kbd> &mdash; `cd` into a subdirectory.

Standard readline keys work as expected: <kbd>Left</kbd>/<kbd>Right</kbd>, <kbd>Home</kbd>/<kbd>End</kbd>, <kbd>Backspace</kbd>/<kbd>Delete</kbd>.

Clipboard: <kbd>Ctrl+Shift+C</kbd> to copy, <kbd>Ctrl+Shift+V</kbd> to paste. Inside `tmux`, selecting text copies it automatically.

## Navigating the file tree

Navigation uses **zoxide** (`z`), which learns from your `cd` history and jumps to the best match:

| Command | What it does |
|---------|--------------|
| `z foo` | Jump to the most-used directory matching `foo`. |
| `..` | Go up one level (`z ..`). |
| `...` | Go up two levels. `....`, `.4`, `.5` go further. |
| `up N` | Go up exactly N levels. |
| `zl foo` | Jump to a directory and list its contents. |

## Working with files and directories

`mkdir` creates intermediate directories by default (`-pv`).

**`mkz`** (alias `mkcd`) creates a directory and jumps into it in one step:

```bash
mkz new-project
```

The default editor is **Micro** (`mic`), set via `EDITOR` and `VISUAL`. Any program that honors those variables &mdash; `git commit`, `sudoedit`, `crontab -e` &mdash; opens Micro automatically.

Copy, move, and delete have safety nets: `cp` and `mv` are interactive and verbose; `rm` prompts before bulk deletes and protects `/`.

For large transfers, rsync-based aliases show a progress bar:

| Alias | Description |
|-------|-------------|
| `cpg` | Copy with progress bar. |
| `mvg` | Move with progress bar (removes source). |
| `rcp` | Recursive copy with progress. |
| `rmv` | Recursive move with progress. |
| `rup` | Recursive update (skip newer files at destination). |
| `rsy` | Recursive sync (update + delete files absent from source). |

## Getting help

Three tools for quick command references:

| Command | What it is |
|---------|------------|
| `help` (aliased to `tldr`) | Community-maintained cheat sheets with common usage examples. |
| `cheat` | Personal and community cheat sheets, editable. |
| `pet` | Snippet manager &mdash; save, search, and replay commands. <kbd>Ctrl+x Ctrl+r</kbd> to search. |
