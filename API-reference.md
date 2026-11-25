# API reference

`/api/canada` and `/api/active` are equivalent. Both return the current GeoMet weather-alerts FeatureCollection. `GET` and `HEAD` are supported. Other methods return `501`. Unknown `/api/*` paths return `404`.

## `/api/canada` and `/api/active`

- Upstream: `https://api.weather.gc.ca/collections/weather-alerts/items` plus the request query string, or `?f=json&limit=500` when no query is provided
- Response: JSON (GeoJSON FeatureCollection), `Access-Control-Allow-Origin: *`, `Cache-Control: public, max-age=90`
- Cache: 90 seconds (in-memory plus Cloudflare Cache API)
- User-Agent: `EASRepositoryCA/1.0 (https://github.com/colt98045-beep/eas-repository-ca)`

If GeoMet returns a non-success response or the body is not valid JSON, the Worker returns `502` with `Upstream feed unavailable`.

The query string is forwarded to GeoMet. Prefer the default limit; do not use these proxies to harvest or bulk-download the catalogue.

## Other paths

| Path | Behaviour |
| --- | --- |
| `/`, `/index.html` | Dashboard (from static assets) |
| `/privacy` | Bilingual privacy policy (English and French) |
| `/manifest.json`, `/sw.js` | PWA manifest and service worker |

Unlike the US Worker, these routes are not behind a Turnstile check.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

