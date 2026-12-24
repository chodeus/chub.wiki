[🏠 Home](Home) › Troubleshooting

# Troubleshooting

Find your symptom, jump to the fix. For anything else, open the module's log under **Logs** or [open an issue](#still-stuck).

## On this page

- [Symptom finder](#symptom-finder)
- [Startup & container](#startup--container)
- [Login & auth](#login--auth)
- [Instances & connections](#instances--connections)
- [Modules](#modules)
- [Webhooks](#webhooks)
- [Database](#database)
- [Still stuck?](#still-stuck)

## Symptom finder

| Symptom | Likely cause | Jump to |
| --- | --- | --- |
| Container won't start | Bad config, port clash, or permissions | [Container won't start](#container-wont-start) |
| Docker healthcheck keeps failing | Slow first launch or a changed `PORT` | [Health check keeps failing](#health-check-keeps-failing) |
| Setup wizard never appears | Install already marked as set up | [First-run page doesn't appear](#first-run-page-doesnt-appear) |
| Forgot the admin password | — | [Reset the admin password](#reset-the-admin-password) |
| Login returns `429` | Rate limiter fired | [Login returns 429](#login-returns-429) |
| Logged out mid-session | Session expired | [JWT expired mid-session](#jwt-expired-mid-session) |
| Instance test fails | URL, key, or network | [Instance test fails](#instance-test-fails) |
| Plex returns `401` | Wrong token | [Plex returns 401](#plex-returns-401) |
| Healthy probe but module run fails | Probe is connectivity-only | [Healthy probe, module fails](#healthy-probe-but-a-module-run-fails) |
| Dashboard doesn't update live | Reverse-proxy buffering breaks SSE | [Dashboard doesn't update live](#dashboard-doesnt-update-live) |
| Cancel doesn't stop a module | Cooperative cancellation | [Cancel doesn't stop a module](#cancel-doesnt-stop-a-module) |
| `poster_renamerr` moves nothing | Dry run, paths, or no matches | [poster_renamerr moves nothing](#poster_renamerr-runs-but-nothing-moves) |
| `poster_cleanarr` does nothing | Wrong mode or instances | [poster_cleanarr does nothing](#poster_cleanarr-does-nothing) |
| `jduparr` runs forever | First full hash | [jduparr runs forever](#jduparr-runs-forever) |
| `sync_gdrive` "Refusing unsafe … value" | Path-safety guard | [sync_gdrive invalid path](#sync_gdrive-fails-with-invalid-path) |
| Thumbnails slow / low-res filter empty | No full Poster Renamerr run since the upgrade | [Posters slow or filter empty](#posters-slow-or-low-res-filter-empty) |
| Webhooks return `401` | Missing secret | [Webhooks return 401](#webhooks-return-401) |
| Sonarr "Test connection failed" | Sonarr can't reach CHUB | [Sonarr test fails](#sonarr-says-test-connection-failed) |
| `database is locked` | Concurrent writer | [chub.db is locked](#chubdb-is-locked) |
| Database is huge | Old jobs not purged | [Database is huge](#database-is-huge) |

## Startup & container

### Container won't start

Read the logs (`docker compose logs chub`) and match the error:

| Log line | Fix |
| --- | --- |
| `FATAL: /config is not writable by <puid>:<pgid> after ownership correction` | The entrypoint couldn't fix ownership (often a network share). Run `chown -R <puid>:<pgid> <config-dir>` on the host, or correct `PUID`/`PGID`. See [Installation → permissions](Installation#puid--pgid--permissions). |
| `ERROR loading config: validation failed` | Each bad field is listed below that line. Fix it in `config.yml`, or delete the section (it falls back to defaults), and restart. |
| `Invalid YAML syntax in /config/config.yml at line …` | Fix the YAML at that line and restart. |
| `port is already allocated` | Host port `8000` is taken. Free it or change the host side of `ports:`, e.g. `"8080:8000"`. |
| `address already in use` | Something else listens on `PORT` (host networking or bare metal). Stop it or set another `PORT`. |

A missing `config.yml` is not an error: CHUB starts on defaults and writes the file on the first save.

### Health check keeps failing

Test from the host: `curl http://localhost:8000/api/health`.

- **Works, but Docker says unhealthy** — the built-in check always calls port `8000` inside the container. If you changed `PORT`, override the `healthcheck:` test, or keep `PORT` at `8000` and change only the host side of `ports:`.
- **Times out on first launch** — database setup is slow. Raise `start_period` to `90s`.

### First-run page doesn't appear

The wizard only shows on a fresh install. Check `curl http://localhost:8000/api/setup/status`: if `data.completed` is `true`, CHUB treats this as an existing install (an older `config.yml` with a login, an instance, or a TMDB key is marked complete automatically). To run the wizard again, use **Settings → General → First-run setup**, or set `general.setup_completed: false`. Locked out? [Reset the admin password](#reset-the-admin-password).

## Login & auth

### Reset the admin password

Both methods remove the login. Reload the UI — it opens without asking, and the sidebar shows **Login off** — then set a new login under **Settings → General → Access → Turn on login**.

**Option A — reset command (recommended):**

```bash
docker compose exec chub python3 main.py --reset-auth
docker compose restart chub
```

The restart hands `config.yml` back to `PUID`/`PGID`, since `exec` runs as root (unless you set `user:`). On bare metal, run `python3 main.py --reset-auth` from the repo and restart the service.

**Option B — edit config:** stop CHUB, delete the whole `auth:` block from `config.yml`, start CHUB.

**Still signed in?** Use **Settings → General → Access → Turn off login** (needs the current password), then **Turn on login**.

> **Gotcha:** every method ends all sessions (the JWT secret is cleared), and until you turn the login back on, anyone who can reach CHUB can change its settings.

### Login returns `429`

The login rate limiter fired. Wait a few seconds and retry. In a script, log in once and reuse the token (24 h by default; raise `auth.token_expiry_hours` for automation).

### JWT expired mid-session

The UI sends you to the login page on a `401`. Scripts call `POST /api/auth/login` again.

## Instances & connections

> First connection? See [First-Run](First-Run). This section is for a connection that stopped working.

### Instance test fails

Click **Test** on the instance under **Settings → Instances**:

| Result | Cause & fix |
| --- | --- |
| Connection refused | Wrong URL/port. `http://radarr:7878` only resolves if both containers share a Docker network. |
| Timeout | ARR down or firewalled. Check from inside CHUB: `docker compose exec chub curl -sS <url>/api/v3/system/status -H 'X-Api-Key: <key>'`. |
| `401` / `403` | Wrong API key. Copy it from the ARR's **Settings → General → Security**. |
| `URL refused: …` | The SSRF guard blocked it: a scheme other than `http`/`https`, a cloud-metadata host, a link-local / multicast / reserved address, or a name that doesn't resolve. Use a normal IP or hostname. |

### Plex returns 401

A Plex instance's `api` field is the `X-Plex-Token`, not your Plex login. See [Finding a Plex token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).

### Healthy probe but a module run fails

The 6-hour health probe only checks connectivity. The module's run log shows the exact endpoint and status code that failed.

### Dashboard doesn't update live

The dashboard listens on `/api/modules/events` (server-sent events) and falls back to polling when that breaks. Behind a reverse proxy:

- **Buffering** — add `proxy_buffering off;` (nginx) for `/api/modules/events`.
- **Gzip** — compression breaks event framing; turn it off for that path.
- **Expired session** — the stream reconnects after 5 seconds, which needs a valid login. Log in again.

## Modules

### Cancel doesn't stop a module

Cancel with the module's **Running** button on the Dashboard. Cancellation is cooperative:

- **Most modules** stop at the next item.
- **`jduparr`** stops after the current `jdupes` scan.
- **`border_replacerr`** runs to completion.
- **`plex_maintenance`** stops PhotoTranscoder cleanup, but `empty_trash`, `clean_bundles` and `optimize_db` run to completion (Plex's API can't interrupt them). Restart the container to kill one.

### `poster_renamerr` runs but nothing moves

Check, in order:

1. Dry run is on.
2. `apply_method: plex` — posters go straight to Plex and nothing is written to `destination_dir`.
3. No sources: `source_dirs` is empty or wrong, and no Sync GDrive drive is set up.
4. `destination_dir` isn't writable by `PUID`/`PGID`.
5. No matches — set `log_level: debug` and re-run to see each match attempt.
6. `action_type: hardlink` across filesystems. Use `copy`, or put both paths on one volume.

### `poster_cleanarr` does nothing

Each pass has its own switch — see [Modules → poster_cleanarr](Modules#-poster_cleanarr).

- **Bloat** — `mode`: `report` only lists. With **Overlays only** (`overlays_only: true`) a run moves or removes only images that carry Kometa's overlay tag; the message after the run says how many it skipped. Untick it to clean up the rest. Needs `plex_path` set to Plex's `Plex Media Server/` folder (the one containing `Metadata/`), as seen inside the container.
- **Orphan** — `orphan_assets_enabled: true`, `asset_dirs` filled in, and `orphan_instances` naming your Radarr/Sonarr instances.
- **Stale duplicates** — `stale_duplicates_enabled: true`, with the same `asset_dirs` and `orphan_instances`.

> **Gotcha:** "Library title set is empty…" or "No canonical folders for the configured instances…" in the log means `orphan_instances` doesn't name your Radarr/Sonarr instances. The pass skips rather than risk mass deletion.

> **Gotcha:** "CHUB has not read the whole library of …" in the log means that a listed instance was never synced, or was deleted and added again and not synced since. The orphan check skips, because it cannot tell which posters are in use. **Sync** the instance in Settings → Instances; for a Plex, turn its libraries on first.

### `jduparr` runs forever

The first run hashes the whole library and can take hours; one `jdupes` scan is stopped after 6 hours. Set `hash_database` so later runs reuse the hashes. A cancel takes effect when the current scan ends, before any relinking.

### `sync_gdrive` fails with "invalid path"

The log reads `Refusing unsafe <field> value: …`: a drive's location, folder ID, or `gdrive_sa_location` contains a null byte or starts with `-`. Change the value.

### Posters slow or low-res filter empty

Thumbnails are built on first view, so the first look at a poster is slow. The low-resolution filter needs each poster's size, which the last step of each full Poster Renamerr run (**poster sizes** in **Settings → Jobs**) reads for new or changed posters. Run Poster Renamerr once after upgrading. A poster that is not a readable image, or that CHUB may not open, is left out; the run's log names the first one.

## Webhooks

> Setup, `webhook_secret` and retry tuning: [Webhooks](Webhooks).

### Webhooks return 401

`general.webhook_secret` is set but the caller isn't sending it. Copy the URL from **Settings → Webhooks** (it carries `?secret=`), send the `X-Webhook-Secret` header, or re-run auto-setup.

### Sonarr says "Test connection failed"

Sonarr can't reach CHUB. Check from inside Sonarr's container:

```bash
docker compose exec sonarr curl -fsS http://chub:8000/api/health
```

## Database

### `chub.db is locked`

The log reads `database is locked`. SQLite allows one writer, and CHUB waits up to 30 seconds for the lock. If it persists, something else holds the file open — usually a backup script or another container mounting it.

### Database is huge

On **Settings → Jobs**, **Clear > 30d** removes completed jobs older than 30 days; health snapshots older than 30 days prune themselves. Then **Vacuum** under **Settings → System → Backups & database** shrinks the file.

> **Gotcha:** logs can fill the disk too. Lower `general.max_logs` (default 9 rotated files per module) or set `general.log_retention_days` (**Settings → System → Logging**).

## Still stuck?

1. Set the module to `log_level: debug` and reproduce.
2. Copy the log excerpt (CHUB scrubs secrets before writing).
3. [Open an issue](https://github.com/chodeus/chub/issues) with what you expected vs. what happened, the CHUB version (**Settings → System**), your image tag or install method, and the excerpt.

---
**Next:** [FAQ](FAQ) · **Related:** [Configuration](Configuration), [Modules](Modules)
