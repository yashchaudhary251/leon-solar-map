# Leon County Solar Site Suitability Map

An interactive web map that ranks land parcels in Leon County, Florida for small solar installations.

**Live map:** https://yashchaudhary251.github.io/leon-solar-map/

## What it does

- Shows county parcels colored by a solar suitability score
- Lets you filter by minimum score
- Click any parcel to see owner, address, area, score, flood status, and distance to the nearest major road
- Download the filtered parcels as GeoJSON

## Scoring

Parcels start with a size-based score:
- About 10+ acres → 100
- About 2.5–10 acres → 70

Then these adjustments are applied:
- −30 points if the parcel overlaps a high-risk flood zone (FEMA Zone A or AE)
- +20 points if the parcel is within 500 meters of a major road (maximum 100)
- −30 points if the parcel is over ~200 acres (applied last)

The web map shows parcels with a final score of 40 or higher.

## Data sources

- Parcel boundaries: Leon County Property Appraiser / Tallahassee-Leon County GIS
- Flood zones: FEMA National Flood Hazard Layer (high-risk zones A and AE)
- Major roads: OpenStreetMap (motorway, trunk, primary, secondary) via Geofabrik Florida extract  
  © OpenStreetMap contributors

## How I built it

1. Cleaned and scored the official parcel data in QGIS
2. Extended the scoring in Python with GeoPandas (flood zones, road distance, large-parcel penalty)
3. Loaded the data into PostgreSQL/PostGIS
4. Built the web map with Leaflet and published it on GitHub Pages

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
