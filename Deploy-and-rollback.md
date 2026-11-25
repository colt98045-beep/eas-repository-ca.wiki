# Deploy and rollback

## Local

Run `python eas_monitor.py` as described in [Getting started](Getting-started).

## Hosted Cloudflare Worker

CI **never** deploys this repository. Deploys are manual (`npx wrangler deploy` from a checkout of `main`, with assets so `index.html`, `privacy.html`, `sw.js` and the Worker script all update together).

Preserve existing bindings: the shared D1 access-log database, its salt secret if used, and the `ASSETS` binding with `run_worker_first`.

For a from-scratch deployment on your own account, use the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Deploy-and-rollback).

## After a Canada deploy

- `/` and `/privacy` return `200`
- The dashboard footer shows the bilingual Open Government Licence – Canada credit and the non-affiliation disclaimer
- `/api/canada` and `/api/active` return `200` GeoJSON with `Cache-Control: public, max-age=90`

## Rollback

Roll back by deploying a previous Worker version from the Cloudflare dashboard. Do not force-push `main`.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

