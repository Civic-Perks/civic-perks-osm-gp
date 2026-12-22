# Guadeloupe — OpenStreetMap places and cities

The named places and the cities of **Guadeloupe** (GP), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 18,971 places in 2 part(s) of this repository
- 1,243 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 1,376 transport stops and 98 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **28 towns** and 1,214 smaller settlements, 1,243 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Pointe-à-Pitre | city | 16.2409 | -61.5334 |
| Anse-Bertrand | town | 16.4736 | -61.5060 |
| Baie-Mahault | town | 16.2679 | -61.5871 |
| Baillif | town | 16.0225 | -61.7454 |
| Basse-Terre | town | 16.0001 | -61.7333 |
| Bouillante | town | 16.1320 | -61.7700 |
| Capesterre-Belle-Eau | town | 16.0423 | -61.5697 |
| Capesterre-de-Marie-Galante | town | 15.8927 | -61.2216 |
| Deshaies | town | 16.3062 | -61.7939 |
| Gourbeyre | town | 15.9950 | -61.6919 |
| Goyave | town | 16.1340 | -61.5743 |
| Grand-Bourg | town | 15.8836 | -61.3147 |
| Lamentin | town | 16.2703 | -61.6303 |
| Le Gosier | town | 16.2072 | -61.4931 |
| Le Moule | town | 16.3314 | -61.3440 |
| Les Abymes | town | 16.2706 | -61.5058 |
| Morne-à-l'Eau | town | 16.3311 | -61.4579 |
| Petit-Bourg | town | 16.1914 | -61.5904 |
| Petit-Canal | town | 16.3776 | -61.4878 |
| Pointe-Noire | town | 16.2328 | -61.7896 |
| Port-Louis | town | 16.4184 | -61.5289 |
| Saint-Claude | town | 16.0255 | -61.6981 |
| Saint-François | town | 16.2532 | -61.2751 |
| Saint-Louis | town | 15.9540 | -61.3167 |
| Sainte-Anne | town | 16.2257 | -61.3859 |
| Sainte-Rose | town | 16.3327 | -61.6981 |
| Trois-Rivières | town | 15.9767 | -61.6442 |
| Vieux-Fort | town | 15.9503 | -61.6958 |
| Vieux-Habitants | town | 16.0593 | -61.7637 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
