# GTA 6 Discovery Tracker

A tick-off tracker for GTA 6's great discoveries: 10 Biggest Secrets,
10 Unique Loot & Useful Finds, 19 References & Weird Encounters, and all
33 Underwater Discoveries — plus WAiNK and Discovery Log counters.
Map-first: a stylized map of Leonida with a pin for every find, grouped
by area (Vice City, the Keys, Port Gellhorn, Grassrivers, Ambrosia,
Mount Kalaga, and the underwater counties). Drag to pan, pinch or use
the buttons to zoom, tap a pin for details and a big tick button, or tap
an area chip to focus that part of the map. A compact by-area list sits
below the map. Pin positions are area-level, not exact GPS.

**Live:** https://kianng.github.io/gta-6-discovery-tracker/

## How progress saving works

- Every tick, note, counter change, and chapter change saves **immediately**
  to your browser's `localStorage` (key `gta6-tracker-v1`). No account needed.
- Progress is stored per browser/device by default. Use **Export** /
  **Import** to move it between devices as a JSON file.
- For automatic sync across devices, use **Sync & settings** → **Set up sync** in the page:
  create a fine-grained GitHub personal access token scoped to only this
  repository with **Contents = Read and write**, and paste it once per
  device. The token is stored only in that browser's `localStorage`
  (key `gta6-tracker-token`), is sent only to `api.github.com`, and is
  never included in exports. Progress then syncs to `progress.json` on the
  repo's separate `progress` branch (kept out of the Pages-served `main`
  branch). Merging is newest-change-wins per item, so ticking things on
  your phone and desktop doesn't clobber either side. **Disconnect**
  removes the token from that device.
- No token? Everything still works locally, exactly as above.

## How weekly updates work

The discovery catalog lives in `data.json`, which the page fetches fresh
on every load (cache-busted). The catalog is checked weekly for newly
verified discoveries and chapter confirmations; updates only touch
`data.json` (new finds arrive with a **New** badge).

Item slugs in `data.json` are stable and never renamed, and progress is
keyed by slug — so catalog updates never wipe or reset your ticks, notes,
or counters.

## Sources

- https://gta6art.com/gta-6-easter-eggs
- https://www.powerpyx.com/gta-6-all-underwater-discoveries-locations
- https://sixthstar.net/guides/gta-6-waink-guide/

Note: there is no official in-game "Great Discoveries" category — this
tracker follows the community-verified finds, and chapter availability is
marked unconfirmed where guides don't agree.
