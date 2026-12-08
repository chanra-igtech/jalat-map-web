# Jalat Map Web

The Jalat Map web app: MapLibre GL JS, TypeScript and Vite. It is built into a small nginx image, `map-web`.

On the server, the platform's edge ([Jalat-Map-Service](https://github.com/Jalat-Parcel-Delivery/Jalat-Map-Service)) forwards `/` to this image. The edge also serves, on the same address:

- `/config.json`: the API base URL and the browser API key, which are environment settings
- `/styles`, `/fonts` and `/tiles`: the map
- `/api/v1`: the gateway

So this image is the same in every environment.

## Develop

```bash
npm install
npm test                                   # unit tests
MAP_EDGE_URL=http://localhost:8080 npm run dev   # proxies /tiles, /styles, /fonts, /api, /config.json to an edge
npm run test:e2e                           # Playwright, against E2E_BASE_URL (default http://localhost:8080)
```

The edge can be the local stack from Jalat-Map-Service (`docker compose up`) or the dev server. To build this app into the local stack, set `WEB_SRC=../../Jalat-Map-Web` in that repository's `deploy/.env`.

## Deploy

- Push to `development` to deploy to the dev server, or to `master` for production (`.github/workflows/`).
- CI runs the tests and build, pushes `map-web:<sha>` to SWR, then runs `deploy.sh --set web=<sha>` on the node.
- Rollback, on the node: `sudo /opt/jalat-map/deploy/scripts/deploy.sh --set web=<earlier sha>`.

Repository secrets are the same as the platform's: `DEV_*` and `PROD_*`.
