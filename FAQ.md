[🏠 Home](Home) › FAQ

# FAQ

Short answers to common questions. For anything not here, see [Troubleshooting](Troubleshooting).

### What is CHUB?

A self-hosted web app that keeps a Plex library tidy: point it at Radarr, Sonarr, Lidarr and Plex, and it renames posters, finds duplicates, applies borders, searches for upgrades, cleans orphaned files, and more. See [Home](Home).

### How is it different from DAPS?

CHUB is a fork of [DAPS](https://github.com/Drazzilb08/daps): the DAPS modules plus `plex_maintenance` and `asset_renamerr`, a new UI with live status, duplicate review, and tighter security. See [Credits](Credits).

### Can I migrate my DAPS install to CHUB?

Your **`config.yml` carries over**: CHUB converts a DAPS config on first load and keeps the original as `config.yml.legacy-<timestamp>.yml` ([details](Configuration#appendix-full-example--legacy-migration)). Check the paths resolve inside the new container. Nothing else carries over — match state, applied-poster history and hashes are rebuilt on the first runs. DAPS can keep running alongside during the switch.

### Is CHUB safe to expose on the public internet?

**Not directly.** It's built for a LAN or VPN. It has a login (keep it on) and rate limiting, but isn't hardened against a determined attacker. For remote access, put it behind a reverse proxy with TLS and a second auth layer (Authelia, Authentik, Cloudflare Access).

### How do I reset the admin password?

See [Troubleshooting → Reset the admin password](Troubleshooting#reset-the-admin-password).

### How do I connect my Radarr / Sonarr / Lidarr / Plex instances?

See the [First-Run](First-Run) walkthrough.

### Does CHUB work with a 4K-split Plex library?

Yes. Modules pick libraries per Plex instance: `plex_scope` in `poster_renamerr`, `asset_renamerr` and `unmatched_assets`, and `library_mappings` in `nestarr`. List both instances (e.g. `radarr` and `radarr4k`) as a Quality Instance Group on **Settings → General** so shared titles aren't flagged as duplicates. With `apply_method: plex`, a poster or artwork upload goes to every library that holds the title, so a poster or artwork you choose stays in both: the other instance's copy of that title doesn't upload over it.

### Does CHUB support Lidarr?

Yes: `upgradinatorr` (album searches, all three modes), `renameinatorr`, `labelarr`, `nestarr`, `unmatched_assets`, `poster_renamerr` for artist and album art, and `poster_cleanarr`, whose orphan pass keeps that art. A Lidarr card that says **not synced** is normal while no module reads its music: see [Instances](UI-Guide#settingsinstances).

### How do I run a module now instead of waiting for the schedule?

**Dashboard → New run**, or **Run now** on the module's row or settings page.

### How do I stop a running module?

Click the module's **Running** button on the Dashboard. Most stop within seconds; see [Troubleshooting → Cancel doesn't stop a module](Troubleshooting#cancel-doesnt-stop-a-module) for the exceptions.

### Where does CHUB keep its data?

Everything is in the folder mounted at `/config`:

- `config.yml` — settings, including the login
- `chub.db` — database (jobs, media, poster index, edit history)
- `logs/` — per-module log files
- `backups/` — backup zips (unless `general.backup_dir` points elsewhere)

Posters and media stay on their own mounts.

### How do I back it up?

- **UI:** **Settings → System → Backups & database → Back up** downloads a zip of `config.yml` and a `chub.db` dump and keeps a copy in the backups folder. **Automatic config backups** there makes one a day.
- **Files:** stop the container, copy the config folder, start it.

### How do I update?

```bash
docker compose pull
docker compose up -d
```

Database and config changes apply on startup. Pin a `vX.Y.Z` tag if you'd rather update by hand ([Image tags](Installation#image-tags)).

### Can I use CHUB with just one ARR instance?

Yes — configure only what you run.

### Does CHUB have an API key for integrations?

No separate key. Inbound webhooks use `general.webhook_secret` ([Webhooks](Webhooks)). Scripts log in with `POST /api/auth/login` and send the returned token ([REST API](Developer-API)).

### Do I need both Kometa and CHUB?

No. Kometa manages Plex metadata and collections; CHUB manages poster files and media chores. CHUB can apply posters itself (`apply_method: plex`) or feed Kometa's asset folder. See [Kometa Integration](Kometa-Integration).

### Does my media folder/file naming affect poster matching?

No. `poster_renamerr` matches against your *arr's metadata from its API, not your folder names. To improve matching, fix the **poster files'** names. See [Modules → poster_renamerr](Modules#-poster_renamerr).

### Can I disable modules I don't use?

Yes — switch it off on **Settings → Modules**. It's then skipped by the scheduler, can't be run by hand, and its webhook jobs are skipped. (A module with no schedule just doesn't run on its own.)

### What's the container user / permissions model?

CHUB runs as `PUID`/`PGID` (default `99`/`100`, as on Unraid; most Linux hosts want `1000`/`1000`). It fixes ownership inside `/config` at startup; other mounts must already be writable. Rootless with `user:` works too. See [Installation](Installation#puid--pgid--permissions).

### How do I contribute?

See the [Developer Guide](Developer-Guide).

---
**Next:** [Credits](Credits) · **Related:** [Troubleshooting](Troubleshooting), [Modules](Modules)
