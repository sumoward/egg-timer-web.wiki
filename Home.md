# Egg, exactly (Web PWA) — Wiki

Welcome to the documentation Wiki for **Egg, exactly — the web app** (`sumoward/egg-timer-web`), Day 4 of Brian Ward's [egg timer collection](https://github.com/sumoward/egg-timer-site): an installable, offline-capable Progressive Web App (PWA) for soft, medium, and hard-boiled eggs with a 2-minute ice-bath timer.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — zero frameworks, zero tracking, and offline-first static web engineering.

## Quick Navigation

- **[Overview and Setup](Overview-and-Setup)** — File structure (`index.html`, `app.js`, `timer.js`, `sw.js`, `manifest.webmanifest`), local serving, and Node test suite
- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Sharing pure timer logic across platforms, PWA service-worker caching traps, and honest deployment docs

## What Was Explored Here

- Separating pure countdown state math (`timer.js`) from DOM bindings (`app.js`) so timer behavior is unit-testable in Node
- Shipping an offline-capable PWA (`manifest.webmanifest` + `sw.js`) with zero bundler or framework dependencies
- Keeping the same 6 / 8 / 11-minute + 2-minute ice-bath presets consistent across Chrome, Android, and Web
