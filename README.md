# Data Notebook on Benoa LNG Import Terminal

The Benoa LNG import terminal in Tanjung Benoa, on the south-east tip of Bali, began importing LNG in 2016 and supplies the Pesanggaran power plant. This notebook looks at the small-scale terminal through three lenses: the trade flows of LNG arriving at it, the shipping routes the carriers run, and satellite imagery of the site. Cargo and position data are from Kpler and Global Fishing Watch.

Published notebook: https://research.datadesk.eco/benoa/
Access requires a Data Desk sign-in.

## What it shows

- LNG deliveries to the Benoa floating storage unit by origin installation, in thousand tonnes, for every cargo since 2016
- The vessels carrying Bontang cargoes to Benoa
- A map of vessel tracks on the Bontang to Benoa route, on Esri World Imagery
- A gallery of high-resolution images of the wharf from 2015, 2016, 2019 and 2025, showing the arrival and replacement of the storage unit

## Data

- Kpler cargo-level LNG trades for the Benoa terminal, fetched by `scripts/fetch_benoa_lng.py` into `data/benoa_lng_trades.csv`
- Kpler AIS positions for the Bontang-route vessels, fetched by `scripts/fetch_vessel_tracks.py` into `data/vessel_tracks.geojson`, and a Global Fishing Watch vessel track in `data/gfw_tracks/`
- Historical imagery from Google Earth Pro, stored in `docs/assets/`
- `data/data.duckdb` is rebuilt from the committed CSV by `scripts/build_benoa_lng.sql`

## Working on it

- `make etl` — pull cargo-level LNG trades and vessel tracks from Kpler; needs credentials, run locally and commit the result
- `make data` — rebuild the DuckDB tables from the committed CSV (also run by CI)
- `make preview` — local preview
- `make build` — build the page
