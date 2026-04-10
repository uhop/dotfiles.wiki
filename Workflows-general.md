# Workflows: general

## CLI editing

`ghostty`, `kitty`, `tmux`. A fallback: `alacritty` + `tmux`.

`fzf`, <kbd>Ctrl+R</kbd>, command line editing regularly: left, right, home, end, backspace, delete.

Copy: <kbd>Ctrl+Shift+C</kbd>. Paste: <kbd>Ctrl+Shift+V</kbd>. `tmux` copies
a selection automatically.

## Navigating file tree

`z`, `..`.

## Working with files

`mkdir` uses `-p` by default and creates intermediate folders.

`mkz`.

`mic` - a default editor, which is used automatically by programs that use `EDITOR`
or `VISUAL` environment variables. Even `sudoedit`.

## Working with remote computers

`tmux`, `mosh`, `et`, `ssht`, `mosht`, `ett`.

I usually use `ssht`. Two arguments: a computer name (to access), and an optional
`tmux` session name. Using the same name allows to share the same session.
<kbd>Ctrl+b/d</kbd> in `tmux` to detach without closing the current session.

## Help

`help` (`tldr`), `cheat`, `pet`.
