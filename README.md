# Jalat Map Web

The Jalat Map web app: MapLibre GL JS, TypeScript and Vite. It is built into a small nginx image, `map-web`.

On the server, the platform's edge (jalat-map-config) forwards `/` to this image. The edge also serves, on the same address:

- `/config.json`: the API base URL and the browser API key, which are environment settings
- `/styles`, `/fonts` and `/tiles`: the map
- `/api/v1`: the gateway

So this image is the same in every environment.

## Start here (new developers)

Read in this order:

1. **This README.**
2. **The "Start here" section of the jalat-map-config README.** It covers machine setup, running the whole platform locally, and branches and releases.
3. **In jalat-map-config:**
   - `docs/map-styles.md`, for the styles this app switches between
   - `docs/khmer-labels.md`, for how Khmer map labels are shaped and what to check after a MapLibre upgrade
   - `docs/operations/api.md`, for the API this app calls

You need Node 20.19+ or 22.12+ (`.nvmrc` pins 20.19.1) and **npm 11**: npm 10 fails with an `edgesOut` error. Use `npm i -g npm@11`, or prefix commands with `npx -y npm@11`.

### Code map

```
index.html            the app page (panel, search, stop list)
khmer-labels.html     diagnostic page for Khmer label shaping (src/khmer-labels.ts)
src/
  main.ts             UI wiring and app state: click modes, profile, style and language switch
  config.ts           style list (/styles/index.json), default style and language, Cambodia bounds
  gateway.ts          /config.json, ApiClient, and the gateway geocoder, router and optimiser
  map.ts              MapLibre map: markers, route line, style switching
  search.ts           GeocodingProvider interface + VisibleMapSearch (offline fallback: names in view)
  routing.ts          RoutingProvider interface + StraightLineRouter (offline fallback)
  stops.ts            pickup, delivery and driver stops
  geo.ts              distance and duration formatting, coordinates
  maplibre-setup.ts   points MapLibre at its bundled worker (import before creating a map)
  *.test.ts           unit tests (Vitest)
e2e/demo.spec.ts      Playwright: map loads, search (en/km), trip and ETA, style switch, phone layout
nginx/default.conf    how the image serves the build (no-cache HTML, immutable hashed assets, .mjs type)
Dockerfile            npm test + build, then nginx on port 8080
```

### How it talks to the platform

Everything goes through the same address, the edge:

- The app loads `/styles/index.json` and the chosen style.
- MapLibre then fetches `/tiles` and `/fonts`.
- The app reads `/config.json` (`apiBaseUrl`, `apiKey`) and calls `/api/v1/...` with `x-api-key`.

If `/config.json` has no key, the app still works offline: it searches names in the visible map and draws straight lines. So a blank result usually means no key, not a broken app.

Settings that can be fixed at build time (`.env.local`, for local work only):

| Variable | Default |
|---|---|
| `VITE_STYLE_INDEX_URL` | `/styles/index.json` |
| `VITE_DEFAULT_STYLE` | `osm-bright` |
| `VITE_DEFAULT_LANGUAGE` | `bilingual` (`km`, `en`) |
| `VITE_API_URL`, `VITE_API_KEY` | instead of `/config.json` |

In deployed images, leave them unset: one image serves every environment, and each server's edge supplies its own `/config.json`.

### Run it

```bash
npm install
npm test                                         # unit tests
MAP_EDGE_URL=http://localhost:8080 npm run dev   # http://localhost:5173; proxies /tiles, /styles, /fonts, /api, /config.json
npm run test:e2e                                 # Playwright, against E2E_BASE_URL (default http://localhost:8080)
```

The edge behind `MAP_EDGE_URL` can be:

- the local stack from jalat-map-config, cloned next to this repository (see its README). That stack also builds this app from `../jalat-map-web`, and serves it at http://localhost:8080/.
- the dev server (`MAP_EDGE_URL=https://maps-dev.<domain>`).

**API key under `npm run dev`.** The page runs at `http://localhost:5173`, and browser keys only work from the origins they list. So the key from `/config.json` is refused with `This API key may not be used from this origin` while the map itself still loads. Either:

- **Local stack:** add `http://localhost:5173` to the demo key's `allowedOrigins`. Use `PATCH /admin/v1/api-keys/<id>` on the admin service; see `docs/operations/api.md` in jalat-map-config.
- **Dev server:** put a dev key that lists `http://localhost:5173` in `.env.local` as `VITE_API_KEY`. `.env.local` is git-ignored. Ask whoever runs the dev server for the key.

To check the production build exactly as deployed: `docker compose -f ../jalat-map-config/deploy/docker-compose.yml up -d --build web`, then open http://localhost:8080/.

The first `npm run test:e2e` needs a browser: `npx playwright install chromium`.

### Rules

- Keep it framework-free and small. New UI goes into a module next to `main.ts`, with a `*.test.ts` for its logic.
- Map labels: after changing label text or upgrading MapLibre, open `/khmer-labels.html` and check that Khmer still shapes correctly.
- **Don't put secrets in the build.** Anything in the bundle is public, API keys included. Browser keys must be limited to their site's origin.
- The edge routes (`/config.json`, `/styles`, `/tiles`, `/fonts`, `/api/v1`) and the API's responses are contracts owned by jalat-map-config and jalat-map-api. Ask there before relying on something new.
- Work on a branch from `development`, named after the ticket. Commits use Conventional Commits, e.g. `feat(web): ...`. Open a pull request into `development`.

## Deploy

Releases are git tags. Merge first, then tag the merged commit and push the tag:

| Tag | Deploys to | The commit must be on |
|---|---|---|
| `v1.4.0-dev.1`, `-dev.2`, ... | dev server | `development` |
| `v1.4.0-rc.1`, `-rc.2`, ... | UAT server | `uat` |
| `v1.4.0` | production | `master` |

```bash
git switch development && git pull
git tag -a v1.4.0-dev.1 -m "v1.4.0-dev.1" && git push origin v1.4.0-dev.1
```

- Pushing to a branch no longer deploys. Changes still flow `development` → `uat` → `master`; CI refuses a tag in the wrong format or on a commit that isn't on its environment's branch.
- CI runs the tests and build, pushes `map-web:<tag>` (plus `:<sha>` and `:latest`) to SWR, then runs `deploy.sh --set web=<tag>` on the node.
- Release notes: after the deploy, CI publishes the tag as a GitHub Release (Releases page) with notes grouped from the commit messages (`feat:`, `fix:`, `refactor:` ...) since the previous release of the same kind. `-dev`/`-rc` are pre-releases. Preview before tagging: `scripts/release-notes.sh HEAD <previous tag>`.
- Redeploy a release: run the environment's workflow from the Actions tab and pick the tag under "Use workflow from".
- Rollback, on the node: `sudo /opt/jalat-map/deploy/scripts/deploy.sh --set web=<earlier tag>` (`--show` lists the history).

Repository secrets are the same as the platform's: `DEV_*`, `UAT_*` and `PROD_*`.
