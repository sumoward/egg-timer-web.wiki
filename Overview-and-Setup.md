# Overview and Setup

## Repository Layout

- `index.html`, `styles.css`, `app.js` — Zero-build responsive UI and DOM event wiring
- `timer.js` — Pure countdown state and phase-transition logic (shared mental model with `egg-timer-chrome` and `egg-timer-android`)
- `manifest.webmanifest` & `sw.js` — PWA installability and offline asset caching
- `assets/` — Icons and alarm bell audio
- `test/` & `scripts/` — Automated Node tests and packaging/verification helpers

## Running Locally

Serve the repository root over HTTP (required for service workers and PWA testing):

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Run tests with `npm test` (see `package.json`).
