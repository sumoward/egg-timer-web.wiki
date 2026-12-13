# AI & Agent Lessons Learned (Egg Timer Web PWA)

This page records what we learned about working with AI and autonomous coding agents while building **Egg, exactly — the web app** (`sumoward/egg-timer-web`).

## How AI & Agents Interacted with a Zero-Build PWA

- **Splitting `timer.js` from `app.js` unlocks deterministic Node tests:** Keeping countdown math, absolute deadlines, and ice-bath transitions out of DOM handlers allowed agents to verify every edge case in `test/` without needing a headless browser for every edit.
- **Service-worker cache lists drift if unchecked:** In plain-JS PWAs, adding an asset without updating `sw.js` causes silent offline failures. Explicit cache manifests and automated asset-list checks keep agents honest.
- **Explicit `AGENTS.md` guardrails prevent over-claiming:** Documenting clearly that this is a local/optional-Pages PWA (not an app-store listing) kept agent-written docs and UI copy grounded and accurate.

## Verification Boundaries

- **Node unit tests vs. real browser audio & sleep behavior:** Timer math verifies cleanly in Node, whereas mobile browser autoplay policies, Web Audio / `<audio>` unlock on user gesture, and background tab throttling require testing in real desktop and mobile browsers.

## Practical Takeaways

- **Put pure state machines in their own zero-DOM module:** It makes small vanilla-JS apps just as testable as typed framework apps.
- **Verify offline caching after every asset change:** Always test a reload with DevTools set to Offline.
- **Use `AGENTS.md` to state scope and honesty rules:** Clear boundaries keep AI-authored READMEs free of exaggerated deployment claims.
