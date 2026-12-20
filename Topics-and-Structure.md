# Topics and Structure

`timer.js` is the pure deadline state machine with separate cooking and bath phases. `app.js` binds the controls, stores timer state in localStorage, primes audio from a user gesture, and manages install prompts and screen wake lock. `index.html` and `styles.css` provide the interface and recipes.

`manifest.webmanifest` identifies the installable project. `sw.js` caches the app shell, licenses, fonts, icons and bell in a project-specific cache. Keep relative paths for project Pages and bump the worker cache version when the shell changes. `scripts/build.mjs` copies deployable files into `dist/`; `test/` covers timer and worker behavior.
