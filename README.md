# World provinces 2026

2,953 first-level divisions (provinces, states, regions) covering the whole world, ready to drop into games and maps.

全世界 2953 个省级行政区，直接能用在游戏和地图里。

## File

`data/provinces_world.geojson` - WGS84 lon/lat, simplified to about 1 km. Each feature has:

| Property | Meaning |
| --- | --- |
| `id` | Province number (0-2952) |
| `name_en`, `name_zh` | Name in English and in Chinese |
| `iso3` | ISO 3166-1 alpha-3 code of the owner |
| `neighbours` | Ids of provinces sharing a land border |
| `neighbours_across_strait` | Ids linked across a narrow strait |

## How it was made

Shapes start from Natural Earth admin-1 boundaries, merged or split where the source does not match current divisions, and snapped so that neighbours share exact edges. The neighbour graph is computed from those shared edges; short sea crossings were added by hand. Made while building a real-world-map grand strategy game.

Notes: 7 provinces that cross the 180 degree meridian span the whole longitude range; split them at +/-180 if your tool needs it. Boundaries are simplified for games and are not authoritative.

## Licence

ODbL 1.0 (see `LICENSE`). Shapes based on Natural Earth (public domain); some internal divisions refined with OpenStreetMap data, (c) OpenStreetMap contributors.
