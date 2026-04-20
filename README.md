# demon-slayer

**Demon Slayer (Co-op)** — two-player co-op wave survival. Pick a breathing
style; slay demons through 17 waves, collecting cards between waves.

## Layout

- `server.js` — authoritative Node simulation (exports `{ Game }`)
- `client.js` — browser renderer with HUD overlay, served at `/games/demon-slayer/client.js`
- `meta.js` — registration metadata
- `seed.html` — original single-file HTML used by the Dev Studio

## Platform contract

Dropped under `games/demon-slayer/` in the rhettgames-platform repo (usually
as a git submodule). See the platform README for the full contract.
