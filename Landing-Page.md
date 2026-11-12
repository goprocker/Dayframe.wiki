# Landing Page

The marketing site lives in `landing/`: plain HTML/CSS/JS built with Vite, separate from the desktop app. Current version: **0.9.0** (see `landing/CHANGELOG.md`, or `/changelog` on the site).

```sh
cd landing
npm install
npm run dev       # http://localhost:5180
npm run build     # output in landing/dist (index + changelog pages)
npm run preview
```

## What is on it
- Intro loader: a 24h timeline filling with app sessions.
- Hero: painted meadow with parallax, petals and butterflies, and a CSS retro TV looping the product video. Click the screen for a full player with sound.
- Scroll-driven tour reel, feature cards, "A day, framed" timeline, screenshots and download panel.
- Custom cursor (mouse only; off for touch and reduced motion).
- Changelog page.

## Files
| Path | Purpose |
|---|---|
| `index.html`, `changelog.html` | Pages (two Vite entries) |
| `src/main.js` | Loader, flowers, scroll reveal, version stamp |
| `src/hero.js` | Parallax, petals, butterflies |
| `src/video.js` | Video popup player |
| `src/scroll.js` | Scroll motion, pinned tour |
| `src/clouds.js` | Canvas-painted clouds |
| `src/cursor.js` | Custom cursor |
| `src/downloads.js` | Download counter |
| `public/download/` | Windows installer |
| `public/video/dayframe.mp4` | Hero video |
| `public/img/` | Hero art, timeline illustrations, app screenshots |

## Deploying (Vercel)
`landing/vercel.json` builds with Vite into `dist`, uses clean URLs, and serves `/download/*` as file downloads. Set the Vercel project root directory to `landing`.

## Download counter
Clicks on the installer link add one to an anonymous public counter. Localhost is never counted. Open the live site once with `?me=1` to exclude your own browser; `?me=0` undoes it.

## Versioning
Bump `version` in `landing/package.json`, add a `CHANGELOG.md` entry, and tag the commit `landing-vX.Y.Z`.
