# FILM.UZ

A catalog of filming locations in Uzbekistan: 24 places with photos, an interactive map, golden-hour times for each point, a camera "viewfinder" mode, shooting projects and an AI location guide. The interface is in Russian, English and Uzbek.

## What's inside

| Path | What it is |
|---|---|
| `index.html` | The whole front end: pages, styles, location data, map, viewfinder |
| `map-server.js` | Node server: serves the site, Google sign-in, profiles, AI guide (Claude API) |
| `photos/` | Location photos (see [PHOTO-CREDITS.md](PHOTO-CREDITS.md)) |
| `render.yaml` | Deployment settings for Render |
| `AUTH_SETUP.md` | How to set up Google sign-in |
| `.env.example` | Template for the environment variables |

## Run locally

Requires Node.js 18 or newer.

```bash
npm install
npm start
```

Open http://127.0.0.1:8765/. Use this address rather than opening `index.html` directly: sign-in and the AI guide need the server.

## Environment variables

Copy `.env.example` to `.env` and fill in what you need. **Never commit `.env`.**

| Variable | Needed for |
|---|---|
| `FILMUZ_GOOGLE_CLIENT_ID`, `FILMUZ_GOOGLE_CLIENT_SECRET` | Google sign-in (see [AUTH_SETUP.md](AUTH_SETUP.md)) |
| `FILMUZ_SESSION_SECRET` | Signing session cookies |
| `ANTHROPIC_API_KEY` | The AI guide. Without it, the guide answers with built-in hints |
| `FILMUZ_AI_MODEL` | Optional: a different Claude model |

Without any keys the site still works: catalog, map, location cards and viewfinder.

## Photos

All location photos are from Wikimedia Commons under CC0, CC BY or CC BY-SA licences. The author and licence appear on each opened location card, and the full list is in [PHOTO-CREDITS.md](PHOTO-CREDITS.md). Keep that attribution if you reuse the photos.
