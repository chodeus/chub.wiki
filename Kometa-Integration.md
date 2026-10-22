[🏠 Home](Home) › Kometa Integration

# Kometa Integration

Kometa manages Plex metadata and collections; CHUB renames the poster files that feed it. This page covers the one-time setup so both tools see the same folders.

## The dataflow

```
  ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
  │   Poster sources    │      │       CHUB          │      │      Kometa         │      │       Plex          │
  │  Google Drive sync, │ ───▶ │  poster_renamerr    │ ───▶ │  reads its asset    │ ───▶ │  shows the posters  │
  │  your own folders   │      │  matches + renames  │      │  folder, applies    │      │                     │
  └─────────────────────┘      └─────────────────────┘      └─────────────────────┘      └─────────────────────┘
```

1. CHUB's `poster_renamerr` (on `apply_method: kometa`) reads your poster sources: the drives in [`sync_gdrive`](Modules#-sync_gdrive) plus any `source_dirs`.
2. It matches each poster against your ARR libraries and writes it, renamed the way Kometa expects, into `destination_dir` — which is Kometa's `asset_directory`.
3. On its next run, Kometa finds the posters in its asset folder and applies them to Plex.

Alternatively, set `apply_method: plex` to skip Kometa and `destination_dir` and upload posters straight to Plex via the API. The two methods are mutually exclusive.

## Kometa side

Point Kometa at an asset folder in your Kometa `config.yml`:

```yaml
settings:
  asset_directory:
    - /config/assets            # the folder CHUB writes into (can be a list)
  asset_folders: true           # one folder per item: Movie (2020)/poster.jpg
  asset_depth: 0
```

`asset_folders` can be `true` or `false`, but CHUB's `asset_folders` must match it (see the gotcha below).

## Docker mount alignment

CHUB must write to the same host folder Kometa reads. Mount it into both containers:

```yaml
services:
  chub:
    volumes:
      - /srv/kometa/assets:/kometa        # Kometa's asset_directory — CHUB's destination_dir
      - /srv/apps/chub/posters:/posters   # your own poster folders (optional)
  kometa:
    volumes:
      - /srv/kometa/assets:/config/assets
```

CHUB's `PUID`/`PGID` must be able to **write** to the Kometa folder, and Kometa must be able to read what CHUB writes — align UIDs or run both containers as the same user. See [Installation](Installation) for PUID/PGID details.

> **Gotcha:** `action_type` controls how files reach the Kometa folder. `move` *removes* files from your source folders, so CHUB needs write access there. `hardlink` is cheapest (no extra disk) but source and destination must be on the same filesystem. `symlink` only works if Kometa's container sees the source at the same path CHUB does. `copy` is the safe choice when unsure.

## CHUB side

In CHUB's `config.yml` (or **Settings → Modules → Poster Renamerr**):

```yaml
poster_renamerr:
  apply_method: kometa             # this page's flow; use "plex" to upload instead
  destination_dir: /kometa         # in-container path of Kometa's asset_directory
  source_dirs: [/posters/custom]   # optional; Sync GDrive drives are added automatically
  action_type: copy                # copy | move | hardlink | symlink
  asset_folders: true              # must match your Kometa setting
  instances: [radarr_main, sonarr_main]
```

| Field | Note |
| --- | --- |
| `destination_dir` | In-container path of Kometa's asset folder. |
| `source_dirs` | Your own poster folders. Multiple entries: **bottom of the list wins** for the same item. Sync GDrive drives are included automatically and rank above unlisted folders. |
| `asset_folders` | Must match your Kometa `asset_folders` setting. |
| `action_type` | How files reach `destination_dir` — see the gotcha above. |
| `apply_method` | `kometa` writes into `destination_dir`; `plex` uploads via the API. Either/or. |

`plex_scope` and **Upload posters to this Plex instance** only matter on `apply_method: plex`.

## Logos & backgrounds via asset_renamerr

[`asset_renamerr`](Modules#-asset_renamerr) extends the same flow to non-poster art. On `apply_method: kometa` it writes Kometa-named `logo`, `background` and `square` files into its `destination_dir` (normally the same Kometa folder):

| Layout | Logo | Background | Square art | Season background |
| --- | --- | --- | --- | --- |
| **`asset_folders: true`** | `<Title (Year)>/logo.ext` | `<Title (Year)>/background.ext` | `<Title (Year)>/square.ext` | `<Title (Year)>/Season##_background.ext` |
| **Flat** | `<Title (Year)>_logo.ext` | `<Title (Year)>_background.ext` | `<Title (Year)>_square.ext` | `<Title (Year)>_Season##_background.ext` |

**Square art requires Kometa 2.4.5 or newer.** Older versions ignore the file rather than erroring, so nothing breaks — the art simply isn't applied.

**Seasons and episodes get backgrounds only.** Kometa's asset reader skips logo *and* square art for season and episode items, so `Season##_logo.ext` is never read. Use `apply_method: plex` if you need season square art.

> **Gotcha:** `asset_folders` must be the same in `poster_renamerr`, `asset_renamerr` and Kometa. Kometa has a single global toggle — *"you can't put some images in folders and some not"* — so a mismatch leaves half the tree unread, and it fails silently as "asset not found". CHUB warns when the two modules disagree.

> **Gotcha:** keep `dimensional_asset_rename` **off** in your Kometa config. It classifies unrecognised asset-folder images by aspect ratio, so a wide `logo.png` becomes `background.png` and a square one becomes `poster.png` when the folder has no poster yet.

See [Modules → asset_renamerr](Modules#-asset_renamerr) for the full source/apply matrix.

## Keeping the Kometa folder tidy

- **Orphans** — set `poster_renamerr.clean_orphan_assets: true`, or run [`poster_cleanarr`](Modules#-poster_cleanarr)'s orphan pass with the Kometa folder in `asset_dirs`, to deal with posters whose media is gone.
- **Stale duplicates** — after a Sonarr/Radarr folder rename, the old-named asset folder lingers. `poster_cleanarr`'s stale-duplicate pass finds it and keeps only the folder that matches the media.

## Cleaning up old Kometa overlays

Kometa leaves the previous poster generation behind in Plex's metadata folder on every overlay pass. [`poster_cleanarr`](Modules#-poster_cleanarr)'s bloat pass sweeps them.

If you also upload custom posters directly through Plex, set `overlays_only: true` on `poster_cleanarr` so deletions are gated on Kometa's EXIF overlay marker (`0x04bc == "overlay"`) — only Kometa-written files get swept. Kometa-only setups can leave the default `overlays_only: false`.

## Verifying it works

1. In CHUB, open **Settings → Modules → Poster Renamerr**, turn on **Dry run**, and click **Run now**.
2. Open the run log (**Logs**) — you should see per-item matches and the paths CHUB would write. No files are touched.
3. Turn dry run off and run again. Renamed posters appear in the Kometa folder.
4. Run Kometa (or wait for its schedule) — it applies them to Plex.

> **Gotcha:** "No matching ARR items" usually means a poster's filename has neither an ID nor a recognisable `Title (Year)`. Set the log level to `debug` to see each match attempt.

---
**Next:** [UI Guide](UI-Guide) · **Related:** [Modules](Modules), [Configuration](Configuration)
