# ATHLIX

**ONE WORLD. EVERY ATHLETE.**

ATHLIX is a responsive, installable web app concept for athletes and sports communities around the world. The interface combines an athlete-first social feed, sports categories, stories, discovery and lightweight messaging/activity entry points.

## Run locally

Serve the repository root over HTTP (service workers do not run from `file://`):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. You can also deploy the repository with GitHub Pages or another static host.

## Install on your device

ATHLIX is a Progressive Web App. Deploy it over HTTPS, then use your browser's **Install app** / **Add to Home Screen** option on supported devices. The app shell is cached for repeat visits; photos currently load from Unsplash and require an internet connection.

## Current prototype

- Responsive mobile and desktop layouts
- Athlete feed with sports filters, search, likes, saves, and comment interactions
- Stories viewer and athlete suggestions with follow interactions
- Create-post composer (prototype posts are kept in memory only)
- PWA manifest, SVG app icon, and service worker for shell caching

This is a front-end prototype. Accounts, real-time messaging, media uploads, persistent posts, moderation, and production security require a backend and are not implemented yet.
