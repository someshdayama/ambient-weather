# Ambient Weather

[![CI](https://github.com/someshdayama/ambient-weather/actions/workflows/ci.yml/badge.svg)](https://github.com/someshdayama/ambient-weather/actions/workflows/ci.yml)

**A fast, dark, installable weather app: live conditions, a 24 h chart, a 7-day forecast, air quality, a "rain in ~20 min" nowcast and a live rain-radar map. No API keys, no backend.**

**Live:** <https://ambientweather.netlify.app>

## What it does

- Current conditions, a 24 h chart and a 7-day forecast, with °C/°F (°F also switches wind to mph)
- US AQI with a 24 h trend
- Rain nowcast ("rain in ~20 min") from 15-minute precipitation data
- Map with live rain radar and a satellite layer
- Favourite places, GPS lookup and place search
- Installable PWA with an offline app shell
- Instant start: the last forecast is rendered from `localStorage` while a fresh one loads

## Tech stack

- React 18 + Vite 5, plain CSS (`src/index.css`)
- [Open-Meteo](https://open-meteo.com) — forecast, `minutely_15` precipitation, air quality (`us_aqi`), geocoding. Keyless; free tier is non-commercial / fair use.
- [BigDataCloud](https://www.bigdatacloud.com) client reverse geocoding (keyless)
- Leaflet + Esri tiles (dark canvas, satellite) + [RainViewer](https://www.rainviewer.com/api.html) radar (native zoom ≤ 7 on the free tier, upscaled beyond)
- `vite-plugin-pwa` (Workbox): precached app shell, NetworkFirst cache for Open-Meteo, CacheFirst for map tiles
- Self-hosted Outfit font (`@fontsource/outfit`)
- Vitest (50 tests)

The main JS chunk is 130.7 kB, down from 178.0 kB after lazy-loading motion features. The rain-radar map is a separate chunk. CI enforces an initial-JS budget of 130 kB gzip.

## Architecture

```
src/
├── App.jsx                 # shell: units, favourites, toast, layout
├── hooks/useWeather.js     # all weather state: cache-first boot, latest-request-wins, GPS
├── api/weatherApi.js       # Open-Meteo / BigDataCloud / RainViewer calls (AbortSignal aware)
├── utils/weatherUtils.js   # pure helpers: time parsing, units, AQI bands, nowcast (+ tests)
├── utils/storage.js        # never-throwing localStorage helpers
└── components/             # Sidebar, Dashboard, WeatherMap (lazy), charts, cards, Toast
```

- **Instant start:** the last forecast is kept in `localStorage` and rendered immediately, then refreshed. Opens on the last viewed place → first favourite → Mumbai (first run only).
- **Time:** Open-Meteo returns wall-clock strings in the location's zone. They're parsed by `parseLocalTime` (never `new Date(string)`, which is unreliable in Safari) and formatted with `timeZone: 'UTC'`, so the device timezone never leaks in.
- **Errors** never wipe good data; they show a toast with Retry. Data older than 30 min is flagged.

## Run locally

Requires Node 20+.

```bash
npm ci
npm run dev       # http://localhost:5173
npm run lint
npm test          # Vitest
npm run build && npm run size
```

GitHub Actions runs lint, tests, `npm audit --omit=dev`, build and the bundle budget on every pull request and on pushes to `main`.

Hosted on Netlify (`ambientweather`). `netlify.toml` sets the build, security headers and immutable caching for `/assets/*`.
