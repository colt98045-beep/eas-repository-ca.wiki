# Overview

EAS Repository Canada is an independent, open-source dashboard for Canadian weather and emergency alerts from Environment and Climate Change Canada / the Meteorological Service of Canada. It is **for information only**. It is not an official alerting service and is not affiliated with or endorsed by the Government of Canada or ECCC.

## What it does

- Shows live weather alerts from the public MSC GeoMet OGC API
- Province and territory filtering, history, notifications, themes, a map and a national radar loop (MSC GeoMet WMS)
- Runs on your machine with a Python server (`eas_monitor.py`)
- A hosted Cloudflare Worker serves the same dashboard and proxies `/api/canada` and `/api/active`
- A bilingual privacy policy at `/privacy` (English and French)

## What it is not

- Not Alert Ready and not a Government of Canada site
- Not a replacement for official sources or [Alert Ready](https://www.alertready.ca/)
- The dashboard password screen is a convenience lock, not real authentication

Alert data is licensed under the Open Government Licence – Canada. See [Legal and attribution](Legal-and-attribution).

## Licence

Apache License 2.0. See `LICENSE` and `NOTICE` in the repository.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

