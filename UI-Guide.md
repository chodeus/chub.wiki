[🏠 Home](Home) › UI Guide

# UI Guide

A page-by-page tour of CHUB's web interface, in sidebar order.

## On this page
- [Dashboard](#dashboard)
- [Library](#library)
- [Assets](#assets)
- [Settings](#settings)
- [Logs](#logs)
- [Conventions](#conventions)

## Dashboard

![Dashboard](images/dashboard-light.png)

The landing page: what's running, what ran, what's next.

- **Header** — module and instance counts, and **live** (updates pushed over SSE) or **polling**. **Refresh** reloads everything; **New run** opens a module picker, then asks you to confirm the run.
- **Status strip** — Scheduler, Running, Pending, Failed, Instances, and Last failure.
- **Modules table** — one row per module with its Schedule, Last run, Next run, and an Action button: **Run now**, or **Running** while a run is in progress (click it to cancel). Rows with profiles or schedule blocks expand.
- **Up next** — upcoming scheduled runs, with running modules at the top.
- **Storage** — disk usage of the mounted folders.

Which modules show, the refresh rate, and the **Up next** count are set on **Settings → General**.

## Library

Pages under `/media/…`.

### `/media/search` — Search

![Media search](images/media-search.png)

- One search box across every Radarr, Sonarr, and Lidarr instance. A Lidarr whose card says **not synced** is left out: see [Instances](#settingsinstances).
- Filter by type (movies / shows / artists / albums), sort, and order — remembered per browser. An artist's name also finds their albums.
- **Recent searches** on this device.
- Each result links out to IMDb, TMDB, TVDB or MusicBrainz, and can be deleted from its ARR.

### `/media/manage` — Manage

- **Refresh** re-syncs all media from your instances into CHUB's cache; **Export** downloads the library data as JSON.
- **Duplicate Files** — the same title found in more than one place. **Resolve** keeps the copy you pick and removes the others, optionally deleting their files. Instances you list as a Quality Instance Group on **Settings → General** (for example `radarr` and `radarr4k`) aren't flagged. Bulk delete is available too.
- **Folder collisions** — items with the same title but missing or unclear external IDs; review them before resolving.
- **Unmatched & Nested Media** — the [`nestarr`](Modules#-nestarr) results, with a button to scan now. Scan waits while a Refresh is in progress.
  - One table per issue type. Click a table's title to close or open it; a table with more than 10 rows and no buttons starts closed.
  - The type chips show one table at a time, and the box beside them filters every table by name. On a wide screen, click a column header to sort.
  - **Unmatched in Plex: films and shows** — **Match** shows what Plex found and matches after you confirm. For **Unmatched in Plex: artists**, the table says where to fix it in Plex.
  - **Match Incomplete in Plex** — **Refresh** asks Plex to complete the match.
  - **Nested Folder** — **Fix** shows the move out of the other title's folder and does it after you confirm.
- **Collections** — rename or delete a collection (its media is not deleted).
- **Library Maintenance** — orphaned cache rows (cache entries whose ARR item is gone, with a purge) and movies and shows with incomplete metadata.

### `/media/queue` — Stuck Downloads

Every download that Radarr, Sonarr or Lidarr won't import, read live from the instances picked in [`queue_cleanarr`](Modules#-queue_cleanarr). The page moves nothing.

- **Needs You** — import or remove these in their own app. Each row gives CHUB's reason and the app's own message.
- **Could Not Check** — a read failed, so CHUB leaves them alone. Refresh to try again.
- **Not Needed** — your library already has as good a file. The next Queue Cleanarr run takes these out of the queue, unless Dry Run is on.
- **Waiting** — the same, but grabbed less than the minimum age ago.

### `/media/statistics` — Library Statistics

- Totals across Radarr, Sonarr, Lidarr and Plex: total media, in library, missing, monitored, upcoming. Sonarr is counted at the episode level, with series and seasons as context. A Lidarr whose [card](#settingsinstances) says **not synced** is not counted.
- **By type** and **By instance** cards.
- **Breakdowns** by genre, decade, rating, language, status, studio, runtime, root folder and tags. These and the **Monitored Titles** card count titles: a show or artist counts once, not once more per season or album.
- **Recently Added** lists films, shows, artists and albums. A new show is listed once, without its seasons.

### `/media/labelarr` — Label Sync

- One card per [`labelarr`](Modules#-labelarr) mapping: ARR instance, labels, Plex targets, status and last sync.
- Add, edit, enable or remove mappings inline.
- **Sync now** starts a Labelarr run.

## Assets

Pages under `/poster/…`.

### `/poster/search/gdrive` — GDrive Sources

- Every drive configured in [`sync_gdrive`](Modules#-sync_gdrive): folder, source, poster count, last sync, and status (Synced, Syncing, Stale over 7 days, Never synced).
- Filter and sort the list, or sync one folder on its own.

### `/poster/search/assets` — Assets Search

- Browse every indexed poster and additional artwork image; filter by image type. Filters are remembered per browser.
- Each matched poster shows which configured drive supplied it.
- Toolbar: run Poster Renamerr, scan the poster folder for file count and size, optimize (resize oversized posters and compress), and upload a poster.
- Per poster: download, delete, or add it to a collection.

### `/poster/cleanarr` — Poster Cleanarr

![Poster Cleanarr](images/poster-cleanarr.png)

- Browse Plex's Metadata folder by title and find poster variants Plex no longer uses ("bloat"). Filter by title or type (movies/shows/collections); click a title for its variant grid (active / bloat / in use). Libraries in `excluded_libraries` are hidden.
- Pills on each card: **red ● N bloat** (unused variants) and **amber ⧉ N stale** (outdated Kometa asset folders for that item).
- **Orphaned assets** below the grid lists asset files with no media, with a delete button each.
- **Run scan** runs the passes you tick — **Bloat**, **Stale**, **Orphan** — in the chosen mode: **Report**, **Move** (to `<plex_path>/Poster Cleanarr Restore/`), **Remove**, **Restore**, **Clear** (empty the restore folder) or **Nothing**. Remove and Clear can't be undone. **Overlays only** spares your own uploads. See [Modules → poster_cleanarr](Modules#-poster_cleanarr).
- When a run finishes, a message says what it moved, removed, restored or cleared. With **Overlays only** on, it also says how many bloat images it skipped because they lack Kometa's overlay tag. If a check you ticked could not run, the message says so; the log says why. After a bloat run the grid rescans.
- If the scan cannot read an asset folder, a warning names it: the Stale and Orphan lists did not check that folder.
- Deleting a variant here first checks Plex's database. If Plex's folder reaches CHUB through a network share or Unraid's `/mnt/user`, CHUB cannot check it safely: a warning says so and the variant Delete buttons are off. Give CHUB and Plex the same disk path to Plex's folder (e.g. `/mnt/cache/appdata/plex` for both, not `/mnt/user`), or remove bloat with a Remove run.

> `/poster/manage` is an old bookmark path that redirects here.

### `/poster/border-replacerr` — Border Replacerr

- **Default border colors** — the colors used outside any holiday window.
- **Holidays** — per-holiday colors and themed border art (**Bundled** or **Custom** thumbnails). Add holidays and their date windows in the module settings.
- **Preview** — real posters before and after, with the default colors, today's state, or any holiday. Needs at least one `poster_renamerr` run.

### `/poster/unmatched` — Unmatched Assets

Items missing a poster or other artwork. Switch between **Posters** and **Additional artwork**, and filter by movies, series, seasons or collections. **Artists** and **Albums** appear when there is music to list: a Lidarr counts only when Poster Renamerr has it under **Instances** too. Four tabs:

- **Unmatched** — nothing linked. The **Why** column says why: the nearest poster and the check it failed (for example *Year differs (poster 2019, item 2022)*), or that no poster has the item's title or id. **Ignore** a row, or just one season of a series. **Request** on a movie or series copies a Discord-ready request; music has none. An album names its artist, and both link to MusicBrainz.
- **Needs Review** — a match with a real identity conflict. **Choose a poster** (applies it at once, to the destination and Plex), **Approve** the current match, or **Ignore**.
- **Locked** — items you chose or approved; later runs leave them alone. **Unlock** lets the next run match again.
- **Ignored** — grouped by show, kept across re-scans. **Restore** un-ignores.

On the `full` image, artwork rows also offer a CL2K build action.

An unmatched collection in a Plex movie library shows its TMDB collection (for example *tmdb collection 404609*), linked to its TMDB page. A `poster_renamerr` run finds it by name: the one TMDB collection named the same, or the name plus "Collection". Needs a [TMDB API key](Configuration#tmdb). On the `full` image, the CL2K action opens the maker on that collection.

### `/poster/statistics` — Poster Statistics

- Summary cards: cached assets, matched, unmatched, and synced size, for the last 7, 30 or 90 days or all time.
- **Low-resolution posters** below a width you choose (default 1000 px). Each full Poster Renamerr run reads the sizes of new or changed posters; a Sync GDrive run does the same for the folders it changes.
- **Poster Breakdown** — the poster variants applied to your library. Click one to list its items; the button on a row copies a Discord-ready request (music has none). The items without a poster are on [Unmatched Assets](#posterunmatched--unmatched-assets).

### `full` image pages

- **`/poster/cl2k-maker` — CL2K Poster Maker** — search a title, pick art, frame the backdrop, preview, and save. See [Modules → cl2k_maker](Modules#-cl2k_maker).
- **`/poster/heal-review` — Poster Healer Review** — apply or dismiss [`poster_self_heal`](Modules#-poster_self_heal) proposals.

## Settings

### `/settings/general`

- **Appearance** — theme (light, dark, or follow system) and accent color. Sets the server-wide default; each browser remembers its own choice.
- **General** — log level, max log files, webhook delay/retries, webhook secret, trusted proxies, the webhook base URL, dashboard modules and refresh, the **Up next** count, and Quality Instance Groups. See [Configuration → general](Configuration#general).
- **TMDB** and **fanart.tv** — API keys and cache lifetimes.
- **Access** — turn the login on or off, with the current password. See [Configuration → auth](Configuration#auth).
- **First-run setup** — run the setup wizard again.

`/settings/interface` redirects here.

### `/settings/modules`

- Every module with an on/off switch and a short description. A module switched off is skipped by the scheduler, can't be run by hand, and its webhook jobs are skipped.
- Click a module for its settings page (`/settings/modules/<module>`): **Dry run**, **Run now** and **Save** in the header, then the module's settings in cards. A warning appears when something the module needs is missing.

### `/settings/schedule`

- Each module's schedule and next run time. Edit it with the hourly / daily / weekly / monthly / cron picker.
- **Schedule blocks** — extra schedules for one module, each with its own settings overrides. Upgradinatorr **profiles** with their own schedule are listed too.
- Saving updates the live scheduler — no restart. A schedule that could never run is refused.

### `/settings/instances`

- One card per Radarr, Sonarr, Lidarr, and Plex connection, with a health dot and ping: **Test**, **Sync**, **Edit** (including renaming the instance), **Delete**, and an enable switch.
- **Delete** also removes the instance's media from the Library, with its locked matches. The media stays when another instance has the same name, and the message says so.
- **Two apps with one name** (an old config or backup can hold a Radarr and a Sonarr both called *Main*) — CHUB renames the second one, for example to *Main (Sonarr)*, when it starts and after a restore. The modules that used it list the new name, except Upgradinatorr and Labelarr: pick the app there yourself. The log names the change and the copy of `config.yml` from before it. An app without a URL or API key keeps its name.
- Expand a card for the last test time and cache freshness. A Plex card also lists its libraries: tick the ones CHUB may use, or refresh the list.
- **Not synced** on a Lidarr card — no module reads its music, so CHUB does not copy its artists and albums into the media cache. Modules that ask Lidarr directly, such as `upgradinatorr` and `renameinatorr`, still work. To sync it, select it under **Instances** in Poster Renamerr, under **Library Instances** in Poster Cleanarr, or in an enabled Labelarr mapping or a Nestarr mapping. When you take it out again, the next media sync removes its artists and albums from the cache, except the ones you ignored or locked. Nothing changes in Lidarr.
- **Force re-upload on webhook** (Radarr and Sonarr) — see [Webhooks → Force re-uploads per instance](Webhooks#force-re-uploads-per-instance).
- The media-sync cadence (Off, Every 6 hours, Daily, Weekly) is set here too.

See [First Run](First-Run) for connecting instances.

### `/settings/notifications`

- One row per destination (Discord or Notifiarr): name, target, the modules it covers, **On success** / **On failure** switches, and an enable switch.
- **Test** sends a real notification to that destination. See [Configuration → notifications](Configuration#notifications).

### `/settings/jobs`

- Queue view with filters for status, module, and type; the trigger column shows what started each job.
- Expand a row for its details (phases, error). Finished jobs can be retried. **Clear** removes completed jobs older than 30 days.

### `/settings/webhooks`

- **Auto-setup** — CHUB adds its poster webhook to each Radarr/Sonarr for you, with instance routing and your secret built in. **Fix all** repairs connections that have drifted.
- Ready-to-paste URLs for Sonarr / Radarr / Tautulli, with the secret applied if set.
- **Recent callers** shows which hosts/endpoints fired webhooks in the last 7 days. See [Webhooks](Webhooks).

### `/settings/system`

- **Version** — the running version and **Check for updates**.
- **Logging** — log level and how long rotated logs are kept.
- **Backups & database** — automatic daily backups and where they go, a manual backup download and restore, and the database: size, row count per table, applied schema migrations, and **Vacuum** to reclaim space.
- **Danger zone** — **Clear poster cache** wipes `poster_cache`; the next `poster_renamerr` run rescans and repopulates it.

## Logs

### `/logs`

Combined log viewer — pick a module (and one of its rotated files) and the page tails it. `/logs?module=<name>` opens a module directly.

- **Level filter** (critical/error/warning/info/debug) — pills toggle independently.
- **Hide heartbeat** — hides repetitive progress lines (scheduler ticks, rclone stats, merge progress); on by default.
- **Search** — case-insensitive text filter.
- **Download** or copy the file; jump to the top or bottom.

Secrets (API keys, tokens, webhook URLs) are replaced with placeholders before anything is written to disk — log excerpts are safe to paste into issue reports.

## Conventions

- **Deep links** — every page is URL-addressable; media/poster filters persist per browser.
- **Theme** — toggle in the header; applies instantly, remembered per device.
- **Responsive** — below 768px the sidebar collapses to a drawer; grids reduce to one or two columns.
- **Shortcuts** — `/` → `/dashboard`, `/media` → `/media/search`, `/poster` → `/poster/search/gdrive`, `/settings` → `/settings/general`. Unknown URLs bounce to the dashboard.

---
**Next:** [Webhooks](Webhooks) · **Related:** [Modules](Modules), [Troubleshooting](Troubleshooting)
