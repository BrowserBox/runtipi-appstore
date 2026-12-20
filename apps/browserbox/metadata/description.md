## BrowserBox (BYOL)

BrowserBox is commercial remote browser isolation software (not open source). This Runtipi package runs the official container image (`ghcr.io/browserbox/browserbox:21.1.10`, multi-arch `amd64` and `arm64`, digest `sha256:dea4940c2262fd9700903d8d89407ecd088e765731684e4943333a637f883084`) and requires your own BrowserBox license key (bring your own license).

### Licensing and evaluation

- Evaluation options: 14-day free evaluation for validated organizations, or a paid 7-day evaluation.
- Commercial license: starts at $149/seat/year with no 25-seat minimum.
- Non-Commercial license: $49/seat/year with a 25-seat minimum ($1,225/year).
- Request an evaluation or buy a license: https://browserbox.io/go/cat-runtipi?to=evaluate

### Required configuration and limits

1. **Four distinct HTTPS hostnames (`BBX_SERVICE_HOSTS`):** BrowserBox splits its main UI, audio stream, document viewer, and DevTools across four distinct hostnames (`main`, `audio`, `docs`, `devtools`). When `BBX_SERVICE_HOSTS` is set, the container runs an internal Nginx ingress on port `8080` and rejects unknown `Host` headers with HTTP `421`.
2. **Runtipi Traefik caveat:** Runtipi automatically wires only a single `APP_DOMAIN` route when `exposable: true`. Because BrowserBox needs all four hostnames routed over HTTPS with WebSocket support to container port `8080` (mapped to `${APP_PORT}`, default `8888`), add the remaining three hostnames in your external reverse proxy or Runtipi custom Traefik config pointing at this app.
3. **Host resources and login link:** Allocate at least 4 GB RAM. The container needs `CAP_SYS_NICE` (`capAdd: ["SYS_NICE"]`) and `shmSize: "1gb"`, and writes the authenticated viewer URL to `${APP_DATA_DIR}/home/.config/dosaygo/bbpro/login.link`.
