# AeroCast

Coupled meteorology + chemistry air quality forecasting for Delhi-NCR, built as a
prototype for **Smart India Hackathon 2026 — SIH26082**, *"Air Pollution–Weather
Coupled Forecasting System (Delhi NCR Focus)"* (Disaster Management theme).

AeroCast pulls hourly CAMS pollutant fields and ECMWF meteorology from
[Open-Meteo](https://open-meteo.com/) for 12 Delhi-NCR zones, applies a
dispersion-physics coupling (boundary-layer height, humidity, rain scavenging,
local emission intensity) to turn raw regional PM into a local CPCB AQI, and
attributes each hour's pollution to traffic, dust, industry, biomass, stubble
smoke and firecrackers. A live OpenWeatherMap reading for Connaught Place is
shown alongside the model as an independent cross-check.

## Run locally

```bash
npm install
npm run dev
```

The app runs at `http://localhost:3000`.

## Environment variables

Create a `.env` file (see `.env.example`):

```
OPENWEATHER_API_KEY=your_openweathermap_api_key_here
```

This key is only ever read server-side (`src/lib/owm.server.ts`) and is never
sent to the browser. If it's missing or a request fails, the dashboard still
works — it just skips the "live observed" cross-check badge.

## Deploy to Vercel

1. Push this project to a GitHub repo.
2. In Vercel, "Add New Project" → import the repo.
3. Under **Settings → Environment Variables**, add:
   - `OPENWEATHER_API_KEY` = your key
4. Deploy. Vercel will run `npm install` and `npm run build` automatically
   (see `vercel.json`).

No other configuration is required — Open-Meteo needs no API key.

## Project structure

```
src/
  routes/               # TanStack Router file routes (__root.tsx, index.tsx)
  components/dashboard/  # ZoneMap, ForecastChart, SourceBreakdown, AlertsPanel
  lib/
    ncr-zones.ts          # zone metadata + emission profiles
    coupled-model.server.ts  # the forecasting model (server-only)
    owm.server.ts            # live OpenWeatherMap cross-check (server-only)
    forecast.functions.ts    # server function exposed to the client
    forecast-types.ts        # shared types
    aqi-ui.ts                 # AQI colour/label/GRAP/health helpers
```

## Disclaimer

Forecasts are model estimates for demonstration purposes and are not a
substitute for official CPCB / IMD advisories.
