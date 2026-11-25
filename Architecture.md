# Architecture

## Two ways to run it

1. **`eas_monitor.py`** — a local Python HTTP server that serves the dashboard and proxies `/api/canada` and `/api/active` to GeoMet.
2. **`src/index.js`** — a Cloudflare Worker that serves the same dashboard and the same two API routes. There is no Turnstile gate on the Canada site.

Static assets published by the Worker are allow-listed in `.assetsignore` (`index.html`, `manifest.json`, `privacy.html`, `sw.js`). `assets.run_worker_first` is set so the Worker handles `/api/*` first.

## Upstream source

The only Canadian alerts upstream used by the Worker is:

`https://api.weather.gc.ca/collections/weather-alerts/items` (default query `f=json&limit=500`)

This is MSC GeoMet, not Alert Ready / Pelmorex NAAD.

Radar on the dashboard is normal map viewing: OpenStreetMap tiles plus the MSC GeoMet WMS layer `RADAR_1KM_RRAI` (1 km rain-rate composite, last two hours, 6-minute frames). The site does not bulk-download radar tiles.

## Caching and identification

- Successful GeoMet alert responses are cached for **90 seconds** in memory and in the Cloudflare Cache API, so Environment Canada is queried about once per window rather than once per visitor
- API responses are served with `Cache-Control: public, max-age=90`
- Requests send `User-Agent: EASRepositoryCA/1.0 (https://github.com/colt98045-beep/eas-repository-ca)` and `Accept: application/geo+json`
- The Worker does not send `Cache-Control: no-cache` or `Pragma: no-cache` upstream

## Access logs

When a D1 binding is present, the Worker writes visit logs (including IP addresses). See [Privacy and data retention](Privacy-and-data-retention).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

