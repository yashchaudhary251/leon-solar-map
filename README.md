# Leon County Solar Site Suitability Map

An interactive web map that ranks land parcels in Leon County, Florida for small solar installations based on parcel size.

**Live map:** https://yashchaudhary251.github.io/leon-solar-map/

## What it does

- Shows county parcels colored by a simple solar score (based on area)
- Lets you filter by minimum score
- Click any parcel to see owner, address, area, and score
- Download the filtered parcels as GeoJSON

## How I built it

1. Cleaned and scored the official parcel data in QGIS
2. Repeated the process in Python with GeoPandas
3. Loaded the data into PostgreSQL/PostGIS
4. Built the web map with Leaflet and published it on GitHub Pages

## Data

Official Leon County parcel boundaries (public data).  
Only parcels with a solar score of 70 or higher are included in the web version to keep the file size reasonable.

## Tools

- QGIS
- Python (GeoPandas)
- PostgreSQL + PostGIS
- Leaflet
- GitHub Pages

## Run it locally

1. Download the repository
2. Open a terminal in the folder
3. Run `python -m http.server 8000`
4. Open http://localhost:8000 in your browser
