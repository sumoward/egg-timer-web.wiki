# Setup and Build

Use Node.js 22+ and Python 3; there is no npm dependency install.

```sh
npm test
npm run check
npm start
```

`npm run check` runs syntax checks and builds `dist/`; `npm run build` builds it directly. Open http://localhost:4173. Service workers require localhost or HTTPS, not `file://` or remote plain HTTP.

The **Test and deploy** workflow uploads the build for eligible `main` runs and deploys only if repository Pages is configured for GitHub Actions. The published project URL is https://sumoward.github.io/egg-timer-web/. The separate tagged release workflow packages the built site.
