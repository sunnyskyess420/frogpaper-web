# FrogPaper Web

The browser version of FrogPaper — generate and manage AI wallpapers in the browser. This repo holds the built static web app and serves it with GitHub Pages, kept separate from the marketing site at [sunnyskyess420/frogpaper-website](https://github.com/sunnyskyess420/frogpaper-website).

**Live:** https://sunnyskyess420.github.io/frogpaper-web/

## What's here

| File | What it is |
| --- | --- |
| `index.html`, `manifest.webmanifest`, `icons/`, `favicon.ico` | The PWA shell and home-screen icon |
| `_expo/` | The compiled Expo web bundle |
| `assets/` | Example wallpapers, mascot and navigation icons |
| `.nojekyll` | Lets GitHub Pages serve the `_expo` folder |

There is no build step in this repo. The app source lives in [sunnyskyess420/frogpaper-mobile](https://github.com/sunnyskyess420/frogpaper-mobile), under `mobile-app/` (shared with the Android app).

## Updating

From `frogpaper-mobile/mobile-app`:

```bash
npm run build:web
```

The web build's base path is `/frogpaper-web` — set in `app.json` (`expo.experiments.baseUrl`), `public/manifest.webmanifest` and `scripts/prepare-web-dist.mjs`. After the export, copy the contents of `dist/` into the root of this repo, commit and push. GitHub Pages serves `main` directly.
