# GeoJson-Uzbekistan

GeoJSON boundary data for Uzbekistan's administrative regions (viloyat) and districts (tuman).

![License](https://img.shields.io/badge/license-Apache%202.0-blue)
![Format](https://img.shields.io/badge/format-GeoJSON-brightgreen)
![Status](https://img.shields.io/badge/coverage-in%20progress-yellow)

## About

This repository provides open **GeoJSON** files describing the **administrative boundaries** of **Uzbekistan** — from top-level regions (viloyatlar) down to districts (tumanlar). The data is intended for use in **GIS** software, web maps, and geospatial analysis pipelines that need accurate, ready-to-use **map data** for Uzbekistan.

Each file is a standard `FeatureCollection` with WGS84 (EPSG:4326) coordinates, so it can be dropped directly into most mapping libraries and GIS tools without conversion.

## Coverage

Currently included:

| Region | Level | File | Description |
|---|---|---|---|
| Andijan (Andijon) | ADM2 | [`Andijan-districts.geojson`](Andijan-districts.geojson) | 16 districts/cities of Andijan region |

More of Uzbekistan's 12 regions, the Republic of Karakalpakstan, and the city of Tashkent are planned. See [Contributing](#contributing) to help fill in the rest.

### Data format

Each feature's `properties`:

| Field | Description |
|---|---|
| `shapeName` | District/region name |
| `shapeISO` | ISO 3166-2 code (if available) |
| `shapeID` | Unique shape identifier |
| `shapeGroup` | Country code (`UZB`) |
| `shapeType` | Admin level (`ADM1` = region, `ADM2` = district) |

## Usage

### Leaflet.js

```html
<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script>
  const map = L.map('map').setView([40.7833, 72.35], 8); // Andijan region

  fetch('Andijan-districts.geojson')
    .then(res => res.json())
    .then(data => {
      L.geoJSON(data, {
        style: { color: '#2c7fb8', weight: 1, fillOpacity: 0.1 },
        onEachFeature: (feature, layer) =>
          layer.bindPopup(feature.properties.shapeName)
      }).addTo(map);
    });
</script>
```

### Python (geopandas)

```python
import geopandas as gpd

gdf = gpd.read_file("Andijan-districts.geojson")
print(gdf[["shapeName", "shapeType"]])

gdf.plot(edgecolor="black", column="shapeName", legend=False)
```

### Node.js

```js
const data = require('./Andijan-districts.geojson');
```

Or load directly in any GIS tool — QGIS, Mapbox, ArcGIS, kepler.gl, etc.

## Data Source

Boundary geometries and admin-level metadata follow the schema used by open boundary datasets such as [geoBoundaries](https://www.geoboundaries.org/) and UN OCHA's Common Operational Datasets (COD), cross-referenced with official Uzbekistan administrative-division sources. If you spot a discrepancy with current administrative boundaries, please open an issue.

## Contributing

Contributions are welcome, especially for regions not yet covered. To add a region:

1. Add one file per region, named `<Region>-districts.geojson`.
2. Use the same `FeatureCollection` structure and property fields as the existing files.
3. Keep coordinates in WGS84 (EPSG:4326), `[longitude, latitude]` order.
4. Open a pull request — update the Coverage table above in the same PR.

Fixes to existing boundaries, district names, or metadata are also welcome.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
