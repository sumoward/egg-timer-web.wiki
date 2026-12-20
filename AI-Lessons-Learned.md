# AI Lessons Learned — Egg, exactly — Web

## Offline files still have to behave like HTTP media

[Devin Review on PR #1](https://github.com/sumoward/egg-timer-web/pull/1) found that a cached `bytes=0-1` probe got the entire alarm with HTTP 200. The worker now returns bounded 206 responses or 416 for unsatisfiable ranges, covered by regression tests. The test did not play audio in Safari.

## Round the display, not the deadline

The same review found that pausing 500 ms into a run and resuming immediately added 500 ms. Paused state now preserves fractional seconds; only the display rounds up. Review also found the MIT notice missing from the build; the build copies it and the worker caches it with both font notices.

## A green build is not a deployment

The initial Pages settings API returned 403. The agent added a configuration guard and verified enabled, legacy, forbidden, missing and server-error responses. CI could pass with deployment skipped at the original merge. Desktop Chrome verified offline use and audible stops; that did not establish physical-phone sleep or Safari playback.
