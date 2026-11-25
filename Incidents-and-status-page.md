# Incidents and status page

The Canada dashboard does not host the status page. Uptime, incidents and banners come from the **EAS launcher**.

- Public status page: [eas-launcher.colt98045.workers.dev/status](https://eas-launcher.colt98045.workers.dev/status)
- Public incidents API: `/api/incidents` on the launcher

The Canada site can show a maintenance / lockout overlay when the launcher says the site is locked (Outage, Maintenance, Update, or Other). Manual incidents on the status page never lock a site.

To run your own status page, see the [self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Incidents-and-status-page).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

