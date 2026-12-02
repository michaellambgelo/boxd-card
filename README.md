# ![Boxd Card](public/icons/icon48.png) Boxd Card

[![Latest release](https://img.shields.io/github/v/release/michaellambgelo/boxd-card)](https://github.com/michaellambgelo/boxd-card/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/michaellambgelo/boxd-card/pr-checks.yml?branch=main&label=CI)](https://github.com/michaellambgelo/boxd-card/actions/workflows/pr-checks.yml)
[![Status](https://status.michaellamb.dev/api/badge/12/status)](https://status.michaellamb.dev)
[![Uptime 30d](https://status.michaellamb.dev/api/badge/12/uptime/720?style=flat)](https://status.michaellamb.dev)

A Chrome extension that generates shareable image cards from your Letterboxd profile — last watched films, favorites, diary entries, lists, or reviews.

Open the extension on a supported Letterboxd page, pick a card type, click **Generate Card**, and get a PNG you can download, copy straight to your clipboard, or send to your system share sheet where Chrome supports it.

Custom posters (a Letterboxd Pro/Patron feature) are supported automatically — they're already rendered in the DOM by the time the extension reads them, so no API access is required.

A web app with most features, backed by a Cloudflare Worker, is at [boxd-card.com](https://boxd-card.com) — no install needed, and the only option outside a Chromium browser. The extension is the fuller experience: stats cards are extension-only, and Letterboxd sometimes firewalls the web app's proxied requests.

## Card types

| Type | Required page | Count |
|------|--------------|-------|
| Last Four Watched | `letterboxd.com/<username>/` | 4 |
| Favorites | `letterboxd.com/<username>/` | up to 4 |
| Recent Diary | `letterboxd.com/<username>/diary/` | 4, 10, or 20 |
| List | `letterboxd.com/<username>/list/<slug>/` | 4, 10, or 20 |
| Review | `letterboxd.com/<username>/reviews/` or `…/film/<slug>/` | 1–4 |

The extension icon is always visible. The Generate button is inactive on non-Letterboxd pages. While on Letterboxd, if the selected card type doesn't match the current page, a navigation hint appears pointing to the correct URL.

## How it works

The extension reads film metadata and poster images directly from the Letterboxd page DOM — no backend, no API calls, no CORS workarounds. Poster images are fetched cross-origin by the background service worker (which has the necessary host permissions) and drawn to an HTML5 Canvas to produce the final PNG.

```
Letterboxd page DOM
        │  chrome.runtime.sendMessage
        ▼
  Content Script       reads titles, ratings, poster URLs, username, dates
        │  message response
        ▼
  Popup UI             drives the generation flow
        │
        ├─► Background Service Worker   fetches poster image blobs
        │
        ▼
  Canvas Renderer      draws the card
        │
        ▼
  Download PNG  /  Copy to clipboard  /  Share sheet
```

## Card layouts

Six layout formats are available in the extension settings. See [docs/card-layouts.md](docs/card-layouts.md) for detailed dimensions, grid arrangements, and ASCII diagrams for every layout and film count.

| Layout | Dimensions | Best for |
|--------|-----------|----------|
| Landscape | 1200px wide, variable height | Twitter, Discord |
| Square | 1080 × 1080 | Instagram grid |
| 4:5 | 1080 × 1350 | Instagram feed |
| 3:4 | 1080 × 1440 | Instagram feed |
| Story | 1080 × 1920 | Instagram Stories, TikTok |
| Banner | 1500 × 750 | Twitter header |

For 1-4 films, each layout uses a fixed canvas size with posters and text arranged to fill the space. For 5-20 films, only Landscape grows: its height follows the rows. Every other layout stays its stated size and fits the poster grid to the frame, moving the rating onto the poster and dropping the title, year and date when the posters would otherwise be too small for text.

Review cards use a separate layout system: landscape has dynamic height with poster beside text, story uses a stacked layout (poster above text), and all others use a fixed-height side-by-side layout that clips long reviews.

On `/username/reviews/` the count selector lets you include 1-4 reviews in a single card, stacked vertically. On a single `/username/film/<slug>/` review page the count is always 1.

Toggleable elements: film title, year (requires title), star rating, card date / watch date, card type label, list title, list description, tags (Review and List), backdrop (Review and List).

## Install

**[Get Boxd Card from the Chrome Web Store](https://chromewebstore.google.com/detail/boxd-card/kcholfdhfcojahebmneeeikelffkokdj)** — one-click install with auto-updates.

Prefer to sideload? Download the [latest release](https://github.com/michaellambgelo/boxd-card/releases) ZIP, unzip it, then:

1. Open `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked** → select the unzipped folder

Sideloaded installs don't auto-update, but the extension popup shows an *update available* banner whenever a newer release is published so you'll know when to download a fresh ZIP.

## Development

**Prerequisites:** Node.js 22.19+ (see `engines` in `package.json`)

```bash
npm install
npm run dev        # extension: build in watch mode → dist/
npm run build      # extension: typecheck + one-shot production build
npm run dev:web    # web app dev server on :5174 (start the worker first)
npm run build:web  # web app: typecheck + build → docs/ (the apex)
npm run typecheck  # tsc --noEmit across app, build configs, and worker
npm run lint       # ESLint, zero-warning policy
npm run test       # Vitest in watch mode
npm run test:run   # single test run (CI)
npm run coverage   # v8 coverage report
```

The Cloudflare Worker that backs the web app lives in `worker/`:

```bash
cd worker
npx wrangler dev --port 8787   # local, pairs with npm run dev:web
npx wrangler deploy
```

**Loading the extension in Chrome:**

1. Run `npm run build`
2. Open `chrome://extensions`
3. Enable **Developer mode**
4. Click **Load unpacked** → select the `dist/` folder

After each subsequent `npm run build`, click the **↺ reload** button on the extension card. For content script changes, also refresh the Letterboxd tab.

## Tech stack

- **Chrome Manifest V3** — service worker, content script, popup
- **React + TypeScript** — popup and web app UI
- **Vite + @crxjs/vite-plugin** — build tooling
- **Canvas 2D API** — card image generation (no external image library)
- **Cloudflare Worker** — CORS proxy + TMDB lookup for the web app (`worker/`)
- **Vitest** — unit tests; **ESLint** + **tsc** — zero-warning lint and typecheck gates

## Permissions

| Permission | Reason |
|---|---|
| `activeTab` | Read the URL of the current tab to validate it's a supported Letterboxd page |
| `clipboardWrite` | Copy the generated card image to the clipboard |
| `declarativeContent` | Control Generate button availability based on the active tab URL |
| `scripting` | Read the logged-in Letterboxd username from the active tab to personalize the navigation hint (e.g. "Navigate to letterboxd.com/&lt;you&gt;/diary/") |
| `storage` | Persist display preferences (layout, toggles, TMDB opt-in) across sessions |
| `https://letterboxd.com/*` | Fetch poster redirects from the Letterboxd CDN |
| `https://a.ltrbxd.com/*` | Fetch poster images from the primary Letterboxd image CDN |
| `https://s.ltrbxd.com/*` | Fetch static assets (logo) |
| `https://api.boxd-card.com/*` | Used only when TMDB enrichment is enabled in settings; the extension requests film metadata from this Cloudflare Worker, which proxies to TMDB. No requests are made when the setting is off. |
| `https://image.tmdb.org/*` | Used only when TMDB enrichment is enabled, to fetch the posters and backdrops returned by the worker. |

Privacy policy: [boxd-card.com/privacy](https://boxd-card.com/privacy)

## Attribution

This product uses the [TMDB](https://www.themoviedb.org/) API but is not endorsed or certified by TMDB.

![Alt](https://repobeats.axiom.co/api/embed/a083e2fb1cf2392af08b0800e09b3427b0e2e4f8.svg "Repobeats analytics image")

