# Troubleshooting

## `/api/canada` returns `502 Upstream feed unavailable`

The Worker could not get a valid GeoJSON body from GeoMet (`api.weather.gc.ca`). The feed can be briefly flaky (connection resets). Try again after the 90-second cache window, and check GeoMet directly. The [status page](https://eas-launcher.colt98045.workers.dev/status) shows whether the hosted Canada API is up.

## Radar is stuck or missing frames

Radar uses normal map viewing (WMS `RADAR_1KM_RRAI`), not a bulk tile dump. Use **Reload frames** on the Radar tab. If the map library fails to load, the page falls back to a single national image.

## The site shows a lockout overlay

The launcher has locked the Canada site (Outage, Maintenance, Update, or Other). This is separate from GeoMet itself. Check the status page.

## Local server will not start

Confirm Python 3.8+ and that the port is free. The default dashboard password is `eas`.

## I need to self-host

See the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Troubleshooting).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

