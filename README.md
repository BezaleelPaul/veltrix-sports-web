# Veltrix Sports — Web

Web companion for **Veltrix Sports**, an endurance training platform. It pairs real-time activity tracking with TrainingPeaks-style load analytics, purchasable training plans and social challenges.

## Features

- **Live tracking** — GPS route recording with a Leaflet map and weather-aware cockpit.
- **Performance analytics** — CTL / ATL / TSB, heart-rate and power zones, power-pace-duration curves, monthly reports and workout comparison.
- **Training plans** — plan catalogue, checkout flow and purchase management.
- **Social** — activity feed and challenges.
- **AI recovery insights** — optional Gemini-powered analysis, with a deterministic physiological model as the fallback when no key is configured.
- **Auth and payments** — modal auth flow and payment gateway integration.

## Stack

React 19 · TypeScript · Vite · Tailwind CSS 4 · Express · Recharts · Leaflet · Gemini API

## Quick start

```bash
npm install
cp .env.example .env     # optional: set GEMINI_API_KEY
npm run dev              # http://localhost:3000
```

Production:

```bash
npm run build
npm start
```

### Configuration

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | No | Enables AI recovery insights; without it the app uses a deterministic model |
| `APP_URL` | No | Public URL used for self-referential links and callbacks |

## Related

- Mobile app: [veltrix-sports](https://github.com/BezaleelPaul/veltrix-sports)
