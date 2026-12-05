# osailor-cdn

Data files read by [osailor](https://github.com/bricadabra/osailor), served by
GitHub Pages. Generated and replaced as a whole: do not edit, do not open pull
requests.

| File | Content |
| --- | --- |
| `catalog.json` | the races (start, finish, weather window, default boat, milestones) and the boats with a polar |
| `races/<id>/race.json` | a race: course, exclusion zones (approximate, not for navigation), preview limit, how to read its wind, waves and land mask |
| `races/<id>/wind/NN.bin.gz` | wind of day NN, gzipped: per 3-hour step, u then v (kn × 2, int8) on the race grid, north to south |
| `races/<id>/waves/NN.bin.gz` | waves of day NN, gzipped, same layout: significant height towards where they run (m × 10, int8) |
| `races/<id>/land.bin.gz` | land mask: one bit per cell (1/60°), north to south, gzip |
| `races/<id>/land.geojson.gz` | the same land as polygons, simplified (~500 m), for the chart, gzip |
| `boats/<id>.json` | polars: boat speed per sail, true wind angle and speed; `gear`: extra sails (`bsp`) and boosts (`gain`, a speed factor) |

Wind and waves: [ERA5 and ERA5-Ocean](https://cds.climate.copernicus.eu/) reanalyses (Copernicus Climate
Change Service, ECMWF), via [Open-Meteo](https://open-meteo.com/)
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Land:
[Natural Earth](https://www.naturalearthdata.com/) (public domain).
