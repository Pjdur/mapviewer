# mapviewer

A 3D city viewer built with MapLibre GL JS and OpenStreetMap data.
Tilted 3D buildings, search by address/postcode, day/night modes.

## Usage

Access it from the [Github Pages site](https://pjdur.github.io/mapviewer) or
run it yourself:

```bash
python -m http.server 8000
# open http://localhost:8000 # Linux
# start http://localhost:8000 # PowerShell
```

> **Note:** Must be served over HTTP (not `file://`) due to CORS.

## Features
- 3D extruded buildings (OSM data)
- Pitch / bearing / opacity controls
- Day & night modes
- Nominatim search (address, postcode, landmark)

## Stack
- [MapLibre GL JS](https://maplibre.org) v5.15
- [OpenFreeMap](https://openfreemap.org) tiles (no API key)
- [Nominatim](https://nominatim.org) geocoding
