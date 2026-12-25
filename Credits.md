[🏠 Home](Home) › Credits

# Credits

Acknowledgements for the prior work CHUB builds on.

## DAPS — the direct lineage

CHUB is a fork of **[DAPS](https://github.com/Drazzilb08/daps)** by **[Drazzilb08](https://github.com/Drazzilb08)**. Twelve of the sixteen core modules — `poster_renamerr`, `jduparr`, `nohl`, `upgradinatorr`, `labelarr`, `renameinatorr`, `health_checkarr`, `border_replacerr`, `nestarr`, `poster_cleanarr`, `unmatched_assets`, `sync_gdrive` — come from DAPS, as do the Plex/ARR integration patterns, the config layout, and the idea of one dashboard for every chore.

What CHUB adds on top:

- A rebranded identity (logos, palette, typography) and a RoomSketch-inspired UI redesign
- `plex_maintenance` (split out of `poster_cleanarr`), `asset_renamerr` (logos, square art, backgrounds), `queue_cleanarr` (stuck downloads) and `tagarr` (tags for what a file holds)
- Job cancellation on fourteen of the sixteen core modules
- Live run-state updates over server-sent events
- Duplicate and folder-collision review
- System-health snapshots captured every 6 hours with 30-day retention
- Token-bucket login rate limiter, SSRF guard, path-safety validation, expanded log redaction
- Webhook origin tracking and optional shared-secret authentication
- Time-windowed stats, a low-resolution poster filter, poster optimizing
- Activity digest and cleanup-candidates endpoints

None of this replaces what DAPS is — it's a fork with a different direction, not a successor. If you want the original, go to [Drazzilb08/daps](https://github.com/Drazzilb08/daps).

## Inspiration

- **[RoomSketch dashboard](https://dribbble.com/shots/27040128)** — visual reference for the floating content panel, pastel quick-start badges, and small-caps sidebar sections.
- **[sl1ckbe3ts palette](https://lospec.com/palette-list/sl1ck-bets)** — source for the cool/indigo theme colours.
- **Kometa / PMM** — the asset folder conventions `poster_renamerr` targets.
- **The Servarr family** (Radarr / Sonarr / Lidarr) — the API surface CHUB integrates against.

## Artwork sources

- **[fanart.tv](https://fanart.tv)** — logos and backgrounds applied by `asset_renamerr` are sourced from fanart.tv. The images and their metadata are provided by fanart.tv and its community of contributors. Using the `fanart` source requires your own free [personal API key](https://fanart.tv/get-an-api-key/).

## Tools in the image

- **[hdrprobe](https://github.com/matthane/hdrprobe)** and **[dovi_tool](https://github.com/quietvoid/dovi_tool)** — read a movie's Dolby Vision profile and layer for `tagarr`.

## Third-party Python libraries

From `requirements.txt`:

- `fastapi` + `starlette` + `uvicorn` — HTTP server and routing
- `pydantic` — config schema + validation
- `PlexAPI` — Plex client
- `Pillow` — image resize, border painting, format conversion
- `bcrypt` + `PyJWT` — auth primitives
- `croniter` — cron expression evaluation
- `requests` — outbound HTTP (ARR, notifications, artwork sources)
- `watchdog` — filesystem watching
- `PyYAML` — config I/O
- `pathvalidate` + `Unidecode` — filename sanitisation
- `tqdm` — progress output

Full list with versions in `requirements.txt`.

## Third-party frontend libraries

From `frontend/package.json`:

- **React 19** + **React DOM** — UI runtime
- **React Router 8** — routing
- **Vite 8** — dev server and build tool
- **PropTypes** — runtime prop validation

## Icons and fonts

- The fonts and the icon set load from **Google Fonts** (see `frontend/index.html`).

## Contributors

See the [chodeus/chub contributors graph](https://github.com/chodeus/chub/graphs/contributors). PRs welcome — open an issue first for anything larger than a small patch.

## License

CHUB is MIT-licensed. See [LICENSE](https://github.com/chodeus/chub/blob/main/LICENSE).

DAPS is also MIT-licensed. CHUB's license text acknowledges the original copyright holder alongside chodeus.

Thanks to everyone whose work made CHUB possible.

---
**Related:** [Home](Home), [Developer Guide](Developer-Guide)
