# BrowserBox for Runtipi

BrowserBox provides self-hosted remote browser isolation.

**Installed from Runtipi and need a key?** BrowserBox will not start without a valid license key. Commercial licenses are $119 per seat per year. Evaluation options on `browserbox.io/evaluate`: free 14-day validated-organization evaluation via work email (up to 2 concurrent sessions, reviewed), $5 14-day instant evaluation for eligible company domains (2 concurrent sessions, includes a $5 promo code toward a commercial license), or $20 per seat for a 7-day paid evaluation with any email (refunded after a commercial license payment clears; otherwise all sales are final). [**Get your product key**](https://browserbox.io/go/gh-runtipi-readme-key?to=truenas)

Add `https://github.com/BrowserBox/runtipi-appstore` in Runtipi Settings > App Stores. BrowserBox requires four distinct HTTPS hostnames and a reverse proxy forwarding WebSockets to the app port; Runtipi's built-in exposure config covers only one hostname. See the app description for setup details.

The package passed upstream schema and Compose configuration checks with dummy values. It has not yet been tested on a live Runtipi host.
