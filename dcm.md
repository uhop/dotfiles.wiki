# dcm

Manage Docker Compose setups. Handles pulling, updating, stopping, and restarting services with automatic AppArmor recovery on Linux. After pulling, reports which images changed and shows a compact service status summary.

Requires `docker` and `jq`.

## Usage

```
dcm                          # Update current dir (pull + up)
dcm update ~/servers/monitor # Update specific setup
dcm status ~/servers         # Status for all setups under ~/servers
dcm prune                    # Prune unused Docker images globally
dcm down                     # Bring down current setup
```

## Commands

| Command | Description |
|---|---|
| `update`, `up`, `u` | Pull images, recreate changed containers (default) |
| `down`, `d` | Compose down (stop and remove) |
| `stop` | Compose stop (pause without removing) |
| `start` | Compose start (resume stopped services) |
| `restart` | Compose restart |
| `status`, `s` | Compact per-service status (✓ / ✗, including stopped) |
| `prune`, `p` | Prune unused Docker images globally |
| `rollback`, `r` | Re-tag pre-update image versions and recreate containers |

## Options

| Option | Description |
|---|---|
| `--force` | Pass `--force-recreate` to `docker compose up` |
| `-n, --dry-run` | Show commands without running |

## Change detection

After `docker compose pull`, `dcm` compares image digests before and after the pull and reports which services got new images. Example output:

```
  updated: nginx
  unchanged: postgres
  unchanged: redis
```

When no images changed, it prints `no images changed`.

## Service status

`dcm status` and the post-update display share the same compact per-service summary — one line per service, much shorter than `docker compose ps`'s tabular output. Stopped/exited containers are included so a fully-down stack is visible at a glance.

```
Status: monitor
  ✓ nginx: Up 2 hours (healthy)
  db: running (unhealthy)
  ✗ worker: exited — Exited (0) 30 seconds ago
  ✓ cache: Up 1 day
```

- `✓` (green) — running normally.
- No symbol, warning color — running but the healthcheck reports `unhealthy`.
- `✗` (red) — not running (`exited`, `created`, `dead`, etc.); the trailing text is the raw status string for context.
- `(no services)` — the stack defines no services, or `docker compose ps` returned nothing.

When the target directory contains multiple compose stacks (or you point `dcm status` at a parent dir), each stack gets its own `Status: <name>` heading and the dispatcher prints a final `Results: N succeeded, M failed` line.

## Rollback

`dcm update` records a snapshot of the current `image:tag` → image-ID mapping for each service into `<dir>/.dcm-rollback.json` **before** running `docker compose pull`. `dcm rollback` reads that snapshot, re-tags the recorded image IDs back to the references the compose file uses, then `docker compose up -d --force-recreate`s the stack so it picks up the re-tagged image.

```bash
dcm update                  # pull + up; snapshot saved as .dcm-rollback.json
# ...something broken in the new image...
dcm rollback                # tag old IDs back, recreate containers
dcm -n rollback             # dry-run (show what would be re-tagged)
```

Behavior:

- Only one step of history is kept — the next `dcm update` overwrites the snapshot.
- The snapshot file is plain JSON; safe to inspect (`jq . .dcm-rollback.json`) and to delete by hand.
- If any recorded image ID is no longer present locally (e.g. you ran `dcm prune` or `docker image prune -a` since the update), rollback aborts cleanly and lists the missing images. There's nothing to roll back to in that case — re-pull and restore manually.
- A brand-new stack with no images yet (first `dcm update` ever) skips the snapshot — there's nothing to remember.
- The snapshot file should be git-ignored if your compose tree is in a repo (it's host-local recovery state, not configuration).

The `--force` and `-n, --dry-run` flags work on `rollback` the same way as on `update`.

## Directory scanning

If no command is given, `update` is the default. The optional `[dir]` argument defaults to the current directory. If the directory itself contains a compose file (`compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml`), that stack is used. Otherwise, `dcm` scans immediate subdirectories for compose files and operates on each one.

## AppArmor recovery

On Linux, if a Docker operation fails with an AppArmor-related error (`permission denied` / `cannot kill container`), `dcm` automatically runs `sudo aa-remove-unknown` and retries once. This is the *fail-safe* path; the *eager* path is `upd`/`cln` detecting an AppArmor upgrade and running `aa-remove-unknown` immediately, before docker has a chance to fail. Both paths are described under [Playbash Server Management](Playbash-Server-Management).

## Related

- **`dcms`** &mdash; `dcm` against every setup under `~/servers/`. Equivalent to `dcm ~/servers` with the standard `dcm` defaults. Skipped silently if `~/servers` does not exist. Used as the docker step inside `playbash-daily` and `playbash-weekly`.

> Multi-host orchestration of `dcm` and `dcms` is handled by `playbash` &mdash; see [Playbash Server Management](Playbash-Server-Management).
