# My Railway Life — Personal Railway Atlas

A static website generated from your Google Earth KML export.

## Preview
Open `index.html` in a modern browser. An internet connection is needed for the OpenStreetMap basemap and Leaflet library.

## Publish for free with GitHub Pages
1. Create a free account at https://github.com/ if you do not already have one.
2. Create a new **public** repository, e.g. `my-railway-life`.
3. Upload `index.html`, `notes.js`, `routes.geojson`, and (optionally) `source.kml` from this folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will look like `https://YOUR-USERNAME.github.io/my-railway-life/`.

## Notes
- The map's route geometry is embedded in `index.html`, so the site works even if `routes.geojson` is not uploaded. The GeoJSON is provided separately for GIS use.
- `source.kml` is your original upload. If you prefer not to publish your raw source file, do not upload it.
- Route lengths are calculated from the KML coordinates using great-circle distance between consecutive vertices. They are mapped route lengths, not verified passenger mileage.
- Map tiles and the Leaflet library load from third-party services, so an internet connection is required.

## Features
- Selected lines turn amber and thicker on the map and in the list; other lines dim.
- Analysis section: distance and line count per country, by type, longest routes, and distance by year.
- Country filter, random line picker (cycles through unseen lines first), and direct links such as `#route=154`.
- `notes.js`: add a date, note or star rating to any line by its route number.
- Hong Kong and Macau are merged into a single "China" category (together with mainland China).
- A route can carry an `also_in` list in its properties (in `index.html` and `routes.geojson`) to make it appear under a country's filter even if its mapped geometry is not mostly there. `Luxembourg CFL Esch Audun le Tiche` is listed under France this way; its distance still counts as Luxembourg.
- Country and type data are stored in each route's properties in `index.html` and `routes.geojson`. Country borders come from Natural Earth; they are estimates.
