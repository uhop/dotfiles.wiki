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

## Sharing sensitive files across machines

Sensitive per-machine files (`~/.env`, `~/.msmtprc`, `~/.ssh/age.key`, API tokens, SSL certificates) can't live in git or chezmoi. When machines can't reach each other directly (different networks, NAT, cloud instances), `jot` serves as a secure intermediary &mdash; files are encrypted at rest on S3 and in transit over HTTPS.

### Naming convention

Use a `sys/` prefix to separate shared system files from personal notes:

```
sys/env.gz.age           # ~/.env
sys/msmtprc.gz.age       # ~/.msmtprc
sys/age-key.age          # ~/.ssh/age.key (tiny, no compression needed)
sys/ssh-config-d.tar.age # ~/.ssh/config.d/* bundled as a tarball
```

`jot list sys/` shows only system files.

### Uploading

```bash
jot put ~/.msmtprc sys/msmtprc.gz.age
```

The extension chain drives encoding: `.gz.age` means gzip then age-encrypt.

### Downloading

```bash
jot get sys/msmtprc
mv msmtprc ~/.msmtprc
chmod 600 ~/.msmtprc
```

Jot does not preserve Unix permissions &mdash; S3 has no concept of file modes. Set permissions explicitly after download.

| File | Permissions |
|---|---|
| `~/.env` | `600` |
| `~/.msmtprc` | `600` |
| `~/.ssh/age.key` | `600` |
| `~/.ssh/config.d/*` | `644` (directory `700`) |

### Updating a shared file

```bash
jot edit sys/env           # download, edit in $EDITOR, re-upload
jot put ~/.env sys/env.gz.age -y   # overwrite without confirmation
```

### Directories

Jot supports directories via `tar`. When the local path is a directory, `jot put` auto-tars it before encoding; `jot get` auto-extracts when the codec chain includes `.tar`:

```bash
# Upload — jot detects a directory, auto-tars
jot put ~/.ssh/config.d sys/ssh-config-d.tar.gz.age

# Download — decrypts, decompresses, extracts
jot get sys/ssh-config-d
```

Prefix matching controls how far the codec chain is unwound:

| Command | Result |
|---|---|
| `jot get sys/ssh-config-d` | directory `ssh-config-d/` (full decode) |
| `jot get sys/ssh-config-d.tar` | file `ssh-config-d.tar` (no extract) |
| `jot get sys/ssh-config-d.tar.gz` | file `ssh-config-d.tar.gz` (decrypt only) |

### Encryption keys

Jot encrypts with the first key it finds: `~/.ssh/age.key`, then `~/.ssh/id_rsa.pub` (fallback). All machines that need to decrypt a file must share the same key. See [Setting Up a New Machine &mdash; Distributing keys](Setting-Up-a-New-Machine#distributing-keys-across-your-own-computers) for key distribution.

### Bootstrap sequence

A brand-new machine has no keys and no AWS credentials. The first secrets must arrive out-of-band &mdash; via `scp`, `playbash put`, USB, or a password manager. Once `~/.env` (AWS creds) and the encryption key are in place, `jot get` unlocks everything else:

```
out-of-band → ~/.env + age.key → jot get sys/msmtprc → jot get sys/... → done
```
