# Vexera frontend

Angular 20 frontend for the Vexera technical hardware and homelab storefront.

## Local development

```sh
npm ci
npm start
```

The local development server uses `proxy.conf.json` to forward `/api` requests to the separately run backend at `http://localhost:3001`.

## GitHub Pages

The `Deploy Angular frontend to GitHub Pages` workflow builds the app with the `/Vexera/` base path and deploys `dist/frontend/browser` after pushes to `master`.

Live site: https://stefanutm.github.io/Vexera/

This repository intentionally contains only the Angular frontend. The Node/MySQL backend is not published here. Pages can serve the interface, but API-backed catalog, order, and payment operations require a separately hosted backend and will not work from the static Pages deployment until an API endpoint is configured.
