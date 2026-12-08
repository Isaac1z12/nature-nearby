# Nature Nearby （附近的自然）

Find nature around any place on Earth. Type a place name and see the
mountains, lakes, forests, beaches, waterfalls, and national parks
within 10–100 km of it — sorted by distance, each with a short intro
and a navigation link.

## Try it

Open `index.html` in any browser, or serve the folder and open it:

```bash
python3 -m http.server
```

One-tap presets to try first: Kyoto, Reykjavik, Queenstown, Banff.

## How it works

Everything runs in the browser. No backend, no API key, nothing to
install.

- **Place search:** Nominatim (OpenStreetMap) turns a place name into
  coordinates.
- **Nature data:** the Overpass API (OpenStreetMap) queries natural
  features — peaks, water, woods, beaches, waterfalls, national parks
  — around that point. It tries three Overpass mirrors in turn, so one
  slow mirror does not block the search.
- **Radius:** 10 / 25 / 50 / 100 km.

The app needs internet access: the map, the place search, and the
nature data are all fetched live. Nothing you type or click is saved
anywhere.

## Data & attribution

- Map data © OpenStreetMap contributors
- Nature data via the Overpass API
- Place search via Nominatim

## Why this exists

Most "what's nearby" tools answer city questions — restaurants,
transit, rentals. This one answers the other question: what does the
natural world look like around here? It works for any place on Earth,
not one city.
