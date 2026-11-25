# FAQ

**Is this an official Government of Canada or Alert Ready site?**  
No. It is an independent project for information only. Follow official sources and [Alert Ready](https://www.alertready.ca/).

**Which licence covers the alert data?**  
The [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada). Credit lines are on the dashboard and in `NOTICE`.

**Does the site scrape or harvest ECCC data?**  
No. It relays the public GeoMet alerts API, identifies itself with a repository User-Agent, and caches responses for 90 seconds.

**Is this the same as the US dashboard?**  
No. The US app uses GWES and NOAA / NWS and has a Turnstile check on the hosted Worker. This app uses GeoMet only and has no Turnstile gate.

**How do I run it with the US site and a status page?**  
Use the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

