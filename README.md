# Uzbekistan GeoJSON

GeoJSON boundary data for Uzbekistan's administrative regions and districts.

## Contents

| File | Level | Description |
|---|---|---|
| `Andijan-districts.geojson` | ADM2 | 16 districts/cities of Andijan region |

## Data format

Standard `FeatureCollection`. Each feature's `properties`:

| Field | Description |
|---|---|
| `shapeName` | District/city name |
| `shapeISO` | ISO 3166-2 code (if available) |
| `shapeID` | Unique shape identifier |
| `shapeGroup` | Country code (`UZB`) |
| `shapeType` | Admin level (`ADM2` = district) |

Coordinates are `[longitude, latitude]`, WGS84 (EPSG:4326).

## Usage

```js
const data = require('./Andijan-districts.geojson');
```

Or load directly with any GIS tool (QGIS, Leaflet, Mapbox, geopandas, etc).

## Contributing

PRs adding other regions/districts of Uzbekistan in the same format are welcome. Keep one file per region, named `<Region>-districts.geojson`.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
