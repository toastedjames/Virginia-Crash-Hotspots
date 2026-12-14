# Virginia fatal crash hotspots

![Map of Virginia fatal crashes from 2021 to 2023 with the ten highest-count grid cells highlighted](./map.png)

Open map.png for the overview. Load fatal_crashes.geojson and crash_grid.geojson into QGIS and style the grid by crashes. ranked_grid.csv includes cell centers and annual counts.

Source: https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars

Mapped 2,703 fatal crashes from 2021–2023. Excluded 3 rows with coordinates outside the Virginia bounding check. Each crash counts once. Ranked counts use a fixed 5 km EPSG:5070 grid with deterministic grid-index tie breaks. Counts reflect crash concentration and are unadjusted for traffic volume. Cell ranks can vary with grid placement.

## How to run

Open `map.png` for the overview. In QGIS, load `fatal_crashes.geojson` and
`crash_grid.geojson`. Use `ranked_grid.csv` to compare crash counts by cell and year.

To regenerate the crash and drought outputs, place both project folders alongside
each other under `CGIT`. Run these commands from the crash project folder:

```powershell
py -m pip install numpy matplotlib rasterio
py .\build_vectors.py .. .\source-data
```
