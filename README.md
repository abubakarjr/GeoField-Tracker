# GeoField Tracker

GeoField Tracker is a browser-based field mapping application for drawing and managing geographic features, searching Nigerian postcodes and places, and working with downloaded map areas while offline.

It is built with vanilla JavaScript, OpenLayers, Vite, IndexedDB, the Cache API, and a web app manifest. The interface is optimized for desktop and mobile use.

## Features

- Draw point, line, and polygon features on an OpenLayers map.
- Measure line lengths and polygon areas while drawing.
- Open a metadata panel to add a title, category, postcode, description, and administrative details.
- Modify existing features and view them using a select tool.
- Switch between OpenStreetMap and Google hybrid satellite imagery.
- Search Nigerian postcodes or place names and move the map to a result.
- Cache a smart 10 km region around the current GPS location or manually manage offline map regions.
- Store features and postcode records in IndexedDB.
- Export the current feature collection as GeoJSON or CSV.
- Use the app as an installable progressive web app with a service worker.
- Switch between light and dark themes.

## Tech Stack

- **Mapping:** OpenLayers 10
- **Build tool:** Vite 8
- **Language:** HTML, CSS, and JavaScript modules
- **Local storage:** IndexedDB and `localStorage`
- **Offline support:** Service Worker and Cache API
- **Postcode/place lookup:** Nigerian postcode API with OpenStreetMap Nominatim fallback

## Requirements

- Node.js 18 or newer
- npm
- A browser that supports IndexedDB and the Cache API
- Location permission and HTTPS or localhost for browser geolocation

## Run Locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, normally `http://localhost:5173`.

## Build

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Offline Behavior

GeoField Tracker separates offline data into browser storage layers:

- **Features and postcode records:** Stored in IndexedDB.
- **Map tiles:** Stored in the Cache API by offline map region.
- **App shell:** Cached by `public/sw.js` so the interface can reload offline.
- **View state:** The last map center and zoom level are saved in `localStorage`.

Download a map region while online before relying on it without a connection. Cached areas can be reviewed and removed from the Offline Map Manager. Tile providers and postcode services may apply their own availability and usage limits.

## Project Structure

```text
.
├── public/
│   ├── icons/           # PWA icons
│   ├── manifest.json    # Installable app metadata
│   └── sw.js            # App-shell and navigation caching
├── src/
│   ├── data/
│   │   └── localdb.js   # IndexedDB stores and operations
│   ├── js/
│   │   ├── draw.js      # Drawing and feature modification
│   │   ├── export.js    # GeoJSON and CSV downloads
│   │   ├── geolocation.js
│   │   ├── map.js       # Map, basemaps, and saved view
│   │   ├── measurement.js
│   │   ├── offlineTiles.js
│   │   ├── postcode.js
│   │   ├── storage.js
│   │   └── ui.js
│   ├── main.js          # Application startup and feature wiring
│   └── style.css
├── index.html
├── package.json
└── vite.config.js
```
