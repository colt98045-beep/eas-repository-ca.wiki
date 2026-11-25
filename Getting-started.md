# Getting started

## Local dashboard

Requirements: Python 3.8 or newer, a network connection, and a modern browser.

```bash
git clone https://github.com/colt98045-beep/eas-repository-ca.git
cd eas-repository-ca
python eas_monitor.py
```

Open <http://localhost:8080> and sign in with the default password `eas`. Change it in Settings. The port can be set with `EAS_PORT` or `PORT`.

## Worker tests (offline)

```bash
for t in tests/*.test.mjs; do node "$t"; done
```

## Self-hosting the hosted stack

To run the Canada Worker together with the US Worker and the launcher on your own Cloudflare account, use the [EAS self-host kit](https://github.com/colt98045-beep/eas-selfhost/wiki/Getting-started). That kit ships with placeholders only.

## Public internet

The local password screen is not real authentication. If you put the dashboard on the public internet, protect it with an access layer. See [SECURITY.md](https://github.com/colt98045-beep/eas-repository-ca/blob/main/SECURITY.md).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).

