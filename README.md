# BrowserBox for Runtipi

BrowserBox provides self-hosted remote browser isolation.

**Installed from Runtipi and need a key?** BrowserBox will not start without one. A commercial license is $119 per seat per year. To try it first: $20 per seat for 7 days with any email (refunded when you buy), or $5 for 14 days with a company domain. [**Get your product key**](https://browserbox.io/go/gh-runtipi-readme-key?to=truenas)

Add `https://github.com/BrowserBox/runtipi-appstore` in Runtipi Settings > App Stores. BrowserBox requires four distinct HTTPS hostnames and a reverse proxy forwarding WebSockets to the app port; Runtipi's built-in exposure config covers only one hostname. See the app description for setup details.

The package passed upstream schema and Compose configuration checks with dummy values. It has not yet been tested on a live Runtipi host.
