# GTA 6 Discovery Tracker

A tick-off tracker for GTA 6's great discoveries: 10 Biggest Secrets,
10 Unique Loot & Useful Finds, 19 References & Weird Encounters, and all
33 Underwater Discoveries — plus WAiNK and Discovery Log counters.
Map-first: the real in-game-style Leonida map (gtadb.org "day" tiles)
with a pin for every find at its actual game coordinates, grouped by
area (Vice City, the Keys, Port Gellhorn, Grassrivers, Ambrosia,
Mount Kalaga, and the underwater counties). Drag to pan, pinch or use
the buttons to zoom, tap a pin for a screenshot (where a guide has one),
a light tip on how to find it, and a big tick button — or tap an area
chip to fly to that part of the map. A compact by-area list sits below
the map.

## Map & coordinates

- Base layer: **GTA VI Map Tiles (CC BY 4.0) — https://map.gtadb.org**
  (gtadb.org and contributors; map art © Rockstar Games). Tiles are
  served from the gtadb GitHub repo via jsDelivr
  (`cdn.jsdelivr.net/gh/rolux/gtadb.org@main/maps/tiles/6/day/{z}/{z},{ty},{tx}.jpg`,
  z 0–6) because maps.gtadb.org blocks hotlinking. The map needs an
  internet connection; pins/list still render without tiles.
- Pin coordinates are GTA 6 game coordinates in `data.json` as `gx`
  (east+) / `gy` (north+), in the gtadb system (world 32768 units,
  origin offset 16384). Each item's `coordQuality` is `exact` (guide/
  dataset position), `landmark` (pinned at a named gtadb landmark), or
  `approx` (area/spawn estimate). New catalog items must include
  `gx`/`gy` (and ideally `tip`, plus `img`/`imgSource` when a guide
  screenshot exists) or they won't get a pin.
- Screenshots in pin cards are hotlinked from the credited guide
  (`imgSource`) and hide themselves if the link breaks.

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

- Map tiles & landmark coordinates: GTA VI Map Tiles / Landmarks Data
  (CC BY 4.0) — https://map.gtadb.org
- https://gta6art.com/gta-6-easter-eggs
- https://www.powerpyx.com/gta-6-all-underwater-discoveries-locations
- https://www.gtafinder.com/gta-6/guides/underwater-discoveries (underwater coordinates)
- https://sixthstar.net/guides/gta-6-waink-guide/

Note: there is no official in-game "Great Discoveries" category — this
tracker follows the community-verified finds, and chapter availability is
marked unconfirmed where guides don't agree.
