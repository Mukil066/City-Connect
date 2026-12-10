# CityConnect

An offline-first transport tracker for cities with unreliable internet.

**Live demo:** _add your hosted link here_

## Features

**Passengers**
- Route finder (from → to)
- Live vehicle tracking on a map
- Offline ticketing with QR / ticket details
- Crowdsourced reports (queued offline, auto-synced when back online)
- AI travel assistant
- Profile, saved home/work addresses, dark mode

**Transport authorities**
- Dashboard with charts
- Live fleet map, vehicle list and details
- Passenger report monitoring and chat
- Settings

## Tech stack
React 19 · TypeScript · Vite · Tailwind CSS · Leaflet · Recharts · Supabase (auth, database, realtime) · Groq (AI) · Capacitor (Android)

## Screenshots
_Add 3–5 screenshots here (passenger home, live tracking, ticket, authority dashboard)._

## Run locally
```bash
git clone https://github.com/Mukil066/City-Connect.git
cd City-Connect
npm install
cp .env.example .env.local   # then fill in your own keys
npm run dev
```

## Build & deploy (web)
```bash
npm run build   # output in dist/
```
Deploy the repo on Vercel or Netlify (build command `npm run build`, output folder `dist`) and add the environment variables from `.env.example` in the host's settings.

## Build the Android app
```bash
npm run build
npx cap sync android
npx cap open android   # build the APK / AAB in Android Studio
```

## License
Add a LICENSE file (e.g. MIT).
