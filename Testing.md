# Testing

`npm test` covers precise pause/resume, suspended/reloaded state, invalid storage, manually starting the bath, cache isolation and cached-audio range responses. `npm run check` adds syntax and staging-build checks. PR checks run on Node 22; deployment is a separate, gated job.

[PR #1](https://github.com/sumoward/egg-timer-web/pull/1) records desktop Chrome installation, cross-tab controls, 360px emulation, offline reload with the server stopped and HTTP cache disabled, and a natural six-minute cook plus two-minute bath. Playback and stopping were checked with media state and a system audio monitor. A later regression explicitly shortened completion deadlines; it was not a second full-duration run.

Physical-phone installation and sleep behavior, and real Safari audio, were not verified. A simulated Safari-style request is not a Safari playback test.
