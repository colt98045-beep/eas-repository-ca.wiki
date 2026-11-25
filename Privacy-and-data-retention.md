# Privacy and data retention

The privacy policy is at **`/privacy`**, in English and French (Quebec Law 25 / Charter of the French Language). Effective date: 24/11/2026. The source is maintained with the launcher (`privacy/policy.html` and `privacy/policy.fr.html`) and generated into `privacy.html`.

The US sister site uses Cloudflare Turnstile; this Canada Worker does not. Turnstile is still described in the shared policy because the policy covers all three sites.

## What the launcher logs (Cloudflare D1)

When logging is bound, the shared launcher database stores:

| Data | What it is | Automated retention |
| --- | --- | --- |
| Visit logs | Full IP address, a salted hash of the IP, path (no query string), time, country derived from the IP, user agent and HTTP status | 30 days, then deleted |
| Admin audit | Panel actions taken by signed-in administrators | 30 days, then deleted |
| Hourly uptime rollups | Aggregated 5-minute availability samples, **no visitor IP addresses** | 35 days, then deleted |
| Incidents and updates | Public status-page incidents | 90 days after the incident closes (open incidents stay until resolved, then 90 days) |

A daily scheduled job on the launcher applies that cleanup. Admin sign-in records kept by Cloudflare Access follow Cloudflare's own retention.

The policy on `/privacy` is the authoritative public text. It is not legal advice.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

