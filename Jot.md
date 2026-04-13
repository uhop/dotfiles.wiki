# jot

Encrypted notes editor using AWS S3 as storage. Files are decoded by extension &mdash; for example, `notes.md.gz.age` is decrypted by `age`, decompressed by `gzip`, edited, then re-encoded and uploaded.

## Usage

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

If no arguments are provided, `jot` lists available files. If only one argument is provided, `jot` edits that file. Commands `edit`, `get`, and `rename` treat their 1st argument as a prefix unless `--exact` is specified.

## Commands

| Command | Description | Arguments |
|---|---|---|
| `edit`, `e` | Edit file | `file_name` |
| `list`, `l` | List available files | `[prefix]` |
| `get`, `g` | Download to current directory | `file_name` |
| `put`, `p` | Upload local file | `from_name to_name` |
| `delete`, `del`, `rm`, `d` | Delete file | `file_name` |
| `rename`, `mv`, `r` | Rename file | `from_name to_name` |

## Options

| Option | Description |
|---|---|
| `-x, --exact` | Exact file name match (no prefix search) |
| `-y, --yes` | Create new file without confirmation |
| `-n, --no` | Don't create new file |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `JOT_AWS_S3_BUCKET` | *(required)* | AWS S3 bucket name |
| `JOT_AGE_KEY` | `~/.ssh/age.key` | Age encryption key |
| `JOT_SSH_PUB` | `~/.ssh/id_rsa.pub` | SSH public key (fallback for encryption) |
| `JOT_SSH_PRV` | `~/.ssh/id_rsa` | SSH private key (fallback for decryption) |
| `VISUAL` | | Editor for notes (checked first) |
| `EDITOR` | `nano` | Editor for notes (fallback) |

## Supported codecs

| Extension | Description |
|---|---|
| `.age` | Age encrypted file |
| `.br` | Brotli compressed file |
| `.bz2` | Bzip2 compressed file |
| `.gz` | Gzip compressed file |
| `.xz` | XZ compressed file |
| `.zst` | Zstandard compressed file |
