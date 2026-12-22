# Vanuatu — OpenStreetMap places and cities

The named places and the cities of **Vanuatu** (VU), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 3,732 places in 1 part(s) of this repository
- 1,024 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 49 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **3 cities**, **14 towns** and 1,007 smaller settlements, 1,024 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Luganville | city | -15.5121 | 167.1784 |
| Lénakel | city | -19.5316 | 169.2678 |
| Port Vila | city | -17.7415 | 168.3150 |
| Anelghowat | town | -20.2355 | 169.7830 |
| Eton | town | -17.7505 | 168.5628 |
| Green Hill | town | -19.3777 | 169.2980 |
| Ipikel | town | -19.5129 | 169.4600 |
| Ipota | town | -18.8575 | 169.2868 |
| Isangel | town | -19.5411 | 169.2811 |
| Leviamp | town | -16.1494 | 167.2321 |
| Lounapkau Langis | town | -19.5003 | 169.3132 |
| Sola (Sol) | town | -13.8748 | 167.5497 |
| Teouma Ville | town | -17.7722 | 168.4011 |
| Umetch | town | -20.2456 | 169.8511 |
| Unorah | town | -18.9383 | 169.1747 |
| Unpongor | town | -18.8180 | 169.0182 |
| Vao Mainland | town | -15.9089 | 167.3012 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
