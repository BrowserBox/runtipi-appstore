# BrowserBox for Runtipi

BrowserBox provides self-hosted remote browser isolation. A BrowserBox license key is required. Validated organizations can request a free 14-day evaluation: https://browserbox.io/go/cat-runtipi?to=evaluate.

Add `https://github.com/BrowserBox/runtipi-appstore` in Runtipi Settings > App Stores. BrowserBox requires four distinct HTTPS hostnames and a reverse proxy forwarding WebSockets to the app port; Runtipi's built-in exposure config covers only one hostname. See the app description for setup details.

The package passed upstream schema and Compose configuration checks with dummy values. It has not yet been tested on a live Runtipi host.
