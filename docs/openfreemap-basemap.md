# OpenFreeMap basemap (replaces tile.openstreetmap.org + CARTO)

MapGap's basemap now comes from OpenFreeMap vector styles (light: liberty; dark: positron, because OpenFreeMap has no dark style) drawn by `@maplibre/maplibre-gl-leaflet`. Isochrones, markers, heat layers and popups remain react-leaflet. Attribution: OpenFreeMap © OpenMapTiles Data from OpenStreetMap.

## Before this PR can leave draft (needs a shell; none was available)
1. `npm install` to regenerate `package-lock.json` (maplibre-gl 5.14.0 and @maplibre/maplibre-gl-leaflet 0.1.4 were added to package.json only), then `npm run build` and `npm run test`.
2. **Response headers.** The live site sends `Content-Security-Policy: default-src 'self'; script-src 'self'; ... img-src 'self' data: blob: https://*.tile.openstreetmap.org https://*.basemaps.cartocdn.com; connect-src 'self' https://*.tile.openstreetmap.org https://*.basemaps.cartocdn.com; ...`. Those headers are not defined in this repo (not in netlify.toml), so whoever owns the header config must: add `https://tiles.openfreemap.org` to `connect-src` and `img-src`; add `worker-src 'self' blob:` (and `child-src blob:` if the policy sets one); then drop the two OSM/CARTO tile hosts.
3. Check: html-to-image capture of #mapiso-capture (WebGL canvas; preserveDrawingBuffer is on), dark theme, the z-order of RasterIsochroneLayer over the GL layer, and mobile pan/zoom.

## Weight
maplibre-gl is about 261 KB gzip (bundlephobia, 5.14.0) plus 1.8 KB for the plugin and roughly 10 KB of CSS (estimate); the OSM/CARTO raster tiles go away. Consider code-splitting the map route.
