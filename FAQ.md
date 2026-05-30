# FAQ

Short answers to the most common questions. For anything not here, see [Troubleshooting](Troubleshooting).

### What is CHUB?

A self-hosted web app that keeps a Plex library tidy. Point it at Radarr, Sonarr, Lidarr, and Plex and it handles the boring chores: renaming posters, finding duplicates, re-applying borders, searching for quality upgrades, cleaning up orphaned files, and more. See [Home](Home).

### How is it different from DAPS?

Same module set, different direction. CHUB is a fork of [DAPS](https://github.com/Drazzilb08/daps) with a refreshed UI, live status updates, inline metadata editing with an audit trail, duplicate resolution, and tightened-up security. See [Credits](Credits) for the full list.

### Can I migrate my DAPS install to CHUB?

No. CHUB is a clean break — no data migration, no compatibility shims. Pull `ghcr.io/chodeus/chub:latest` into a fresh config directory and reconfigure. Your DAPS install keeps working on its own image alongside CHUB if you want to run both side-by-side during cut-over.

### Is CHUB safe to expose on the public internet?

**Not directly.** CHUB is built for a private network — LAN or VPN. It has built-in login and rate limiting, but nothing to defend against a determined attacker. For remote access, put it behind a reverse proxy with TLS plus a second auth layer (Authelia, Authentik, Cloudflare Access, etc.).

### How do I reset the admin password?

Two options:

Run the reset command and restart CHUB:

```bash
docker compose run --rm chub python3 main.py --reset-auth
```

Or stop CHUB, delete the `auth:` block from `config.yml`, and start CHUB again. Either way the first-run form reappears.

### Does CHUB work with a 4K-split Plex library?

Yes. Use `nestarr` to move items between split libraries based on ARR path mappings, and configure each Plex library separately under `instances.plex`. `poster_renamerr` also accepts a `library_names` list so you can scope each Plex instance.

### Does CHUB support Lidarr?

Yes for `upgradinatorr` — full album search, artist grouping, and all three search modes (`upgrade`, `missing`, `cutoff`). There's no dedicated Lidarr UI because music library browsing is covered by Lidarr itself. Open an issue if you'd like a Lidarr-specific workflow built into CHUB.

### How do I run a module right now instead of waiting for the schedule?

**Dashboard → New run**, pick the module, **Run**.

### How do I stop a running module?

**Settings → Jobs → click the running job → Cancel**. Most modules stop cleanly within a few seconds. `border_replacerr` is the one full exception — it runs to completion. `plex_maintenance` is partial: its PhotoTranscoder cleanup stops, but the three Plex-API tasks (`empty_trash`, `clean_bundles`, `optimize_db`) run to completion since Plex's API has no interrupt. Restart the container if you need to kill one of those.

### Where does CHUB keep its data?

Everything lives under whatever folder you mounted to `/config` in Docker:

- `config.yml` — your settings
- `chub.db` — the database (users, jobs, media, poster index, edit history)
- `logs/` — per-module log files
- `backups/` — backup zips

Your poster and media trees live on the volumes you mount separately.

### How do I back it up?

Two options:

1. **From the UI:** Settings → Backup → **Create backup**. Downloads a zip of your config and database; a copy is also kept under `backups/` in your config folder.
2. **From the filesystem:** stop the container, copy the whole config folder somewhere safe, start it back up.

### How do I update?

```bash
docker compose pull
docker compose up -d
```

Schema changes are applied automatically on startup — no manual migrations.

### Can I use CHUB with just one ARR instance?

Yes. Multi-instance support is optional — configure only the instances you actually run.

### Does CHUB have an API key for integrations?

There's no separate API key. For inbound webhooks from Sonarr/Radarr/Tautulli, set `general.webhook_secret` in `config.yml` (or in **Settings → General**). If you want to script against CHUB itself, see the [Developer Guide](Developer-Guide).

### Do I need both Kometa and CHUB?

No. They solve different problems — Kometa manages Plex metadata and collections, CHUB manages poster file trees and media-asset chores. Many people run both. `poster_renamerr` is explicitly designed to consume Kometa's asset output.

### Does my media folder/file naming affect poster matching?

No. `poster_renamerr` matches against the metadata your *arr already holds (title, year, TVDb/TMDb/IMDb id, season number) — pulled from the Radarr/Sonarr API, **not** parsed from your disk. So `{tvdb-…}`/`{tmdb-…}` in your folders, and `Season 1` vs `Season 01`, make no difference to whether a poster matches. Name your library however the [TRaSH guides](https://trash-guides.info/) recommend — that's for your media server and for where applied posters land. To actually improve matching, focus on the **poster set's** filenames (`Title (Year) - Season N.jpg`, ideally with id tags), not your media folders. See [Modules → poster_renamerr → How matching works](Modules#how-matching-works-and-why-your-media-folder-names-dont-affect-it).

### Can I disable modules I don't use?

Yes. Just don't configure them and don't schedule them. Every module has a sidebar entry, but an unconfigured module simply won't do anything when triggered.

### What's the container user / permissions model?

The image runs as `dockeruser`, with UID/GID set via `PUID`/`PGID` env vars. The defaults are `100` / `99` (matching Unraid). Most other Linux hosts want `1000` / `1000`. Mount paths must be writable by whichever UID/GID you pick.

### How do I contribute?

See the [Developer Guide](Developer-Guide) for the contributing checklist and local dev setup.
